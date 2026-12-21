# Surgical Patch for `sciencecorp/synapse-python#126`

## Root Cause

1. **`synapse/client/device.py` (`Device.stream_query`)**:
   - `self.rpc.StreamQuery(stream_request)` was iterated directly without storing the gRPC `call` (`_MultiThreadedRendezvous`) or calling `call.cancel()` in a `finally:` block.
   - When the caller broke out of the stream early (e.g., failed self-test) or aborted via `KeyboardInterrupt` / `GeneratorExit`, the server-side `StreamQuery` RPC remained active (`context.is_active() == True`) instead of cancelling immediately.
2. **`synapse/cli/query.py` (`StreamingQueryClient`)**:
   - `self.log_thread`, `self.log_stop_event`, and `self.new_log_event` were only initialized when `verbose=True`, causing `AttributeError` when calling `close()` with `verbose=False`. Furthermore, `__main__` never called `client.close()` in a `finally:` block.
   - `asyncio.Event()` was used across OS threads instead of `threading.Event()`.
   - `update_status()` and `update_progress()` spun in tight 100% CPU busy loops polling `self.new_log_event.is_set()`.
   - `handle_self_test_stream()` and `handle_impedance_stream()` did not wrap their `stream_query` loops in `try ... finally`, leaking `status_thread` / `progress_thread` on early `return False` or exceptions.
   - `tail_logs_background()` could block in `for log in self.device.tail_logs():` during `close()` without cancelling the log stream call.

## Surgical Fix

Branch: `fix/stream-query-cancel-126` (based on `main`) in `synapse-python`, exported in [`fix_126.patch`](./fix_126.patch):

- **`synapse/client/device.py`**:
  - Store `call = self.rpc.StreamQuery(stream_request)` before iterating `for response in call:` and call `call.cancel()` in `finally:` (guarded by `call is not None and hasattr(call, "cancel")`), preserving existing `grpc.RpcError` / `Exception` handling.
- **`synapse/cli/query.py`**:
  - Replace `asyncio.Event()` with `threading.Event()` throughout (`log_stop_event`, `new_log_event`, `stop_tailing_logs`).
  - Initialize `self.log_stop_event`, `self.new_log_event`, `self.log_thread = None`, `self._log_lock = Lock()`, `self._log_call = None`, and `self.last_log_line = ""` unconditionally in `StreamingQueryClient.__init__`.
  - Synchronize `close()` and `tail_logs_background()` via `self._log_lock`: `tail_logs_background()` checks `self.log_stop_event.is_set()` before opening `tail_logs()` and again under `self._log_lock` before publishing `self._log_call`, immediately cancelling the call if `close()` already set `log_stop_event` (eliminating the immediate-close hang/thread-leak race), and clears `self._log_call = None` / cancels `call` in `finally:`.
  - Guard `close()` with `if self.log_thread is not None and self.log_thread.is_alive():`, cancel `call` grabbed under `self._log_lock`, and join with a bounded timeout (`1.0 s`). Suppress expected `CANCELLED` RPC errors in `tail_logs_background()` when `self.log_stop_event.is_set()`.
  - Replace 100% CPU busy loops in `update_status()` and `update_progress()` with `self.new_log_event.wait(timeout=0.05)`.
  - Wrap `for response in self.device.stream_query(request):` in `try ... finally` in both `handle_self_test_stream()` and `handle_impedance_stream()` to always set `stop_tailing_logs` and join `status_thread` / `progress_thread`.
  - Call `client.close()` in `finally:` in `__main__`.
- **`synapse/tests/cli/test_stream_query_cancel.py`**:
  - Real local `grpc.server` regression tests covering `Device.stream_query` cancellation on `gen.close()`, `SIGINT` cancellation latency `< 50 ms` with clean CSV closure and safe `verbose=False` `close()`, `handle_self_test_stream()` early failure joining `status_thread` and `log_thread`, and immediate `close()` after `verbose=True` init with idle `TailLogs` (no hang or leaked thread).

## Verification Commands & Measured Results

Executed inside an isolated Python 3.11 virtual environment with generated protobufs (`./setup.sh generate`) and `ruff >= 0.9.0`:

1. **Full `synapse-python` test suite**:
   ```bash
   pytest -v
   # 435 passed, 1 skipped in 4.16s (0 failures)
   ```
2. **Benchmark repo Gate S3 suite (`tests/test_issue_126_cancel.py`)**:
   ```bash
   uv run pytest -v tests/test_issue_126_cancel.py
   # 6 passed in 0.72s (includes test_streaming_query_client_immediate_close_verbose_no_race_or_leak)
   ```
2. **Real `grpc.server` cancellation latency measurements**:
   - `Device.stream_query` `gen.close()` -> server `context.is_active() == False`: **`0.30 ms`** (`< 50 ms`)
   - `StreamingQueryClient` `SIGINT` after 3 impedance batches -> server `context.is_active() == False`: **`2.34 ms`** (`< 50 ms`), CSV closed with header + saved rows, `verbose=False` `close()` raises no `AttributeError`
   - `handle_self_test_stream` early `kQueryFailed` response with `verbose=True`: returns `False`, cancels `StreamQuery`, joins `status_thread`, and `client.close()` completes in `< 1.0 s`
3. **Lint & formatting (`ruff 0.17.8`)**:
   - `ruff format --check synapse/client/device.py synapse/cli/query.py synapse/tests/cli/test_stream_query_cancel.py`: **0 errors** (`3 files already formatted`)
   - `ruff check --select E4,E7,E9,F synapse/client/device.py synapse/cli/query.py synapse/tests/cli/test_stream_query_cancel.py`: **0 errors** (`All checks passed!`)
   - `ruff check synapse/tests/cli/test_stream_query_cancel.py`: **0 errors** (`All checks passed!`)
   - Note: repo-wide `ruff check .` / `ruff format --check .` on unmodified upstream files in `main` reports pre-existing findings outside the scope of `#126`; all modified and added files are clean under `ruff format --check` and `E4,E7,E9,F`.
