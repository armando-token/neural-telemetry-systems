# Neural Telemetry Systems — 30 kHz Synapse Stress Benchmarks, 4-Layer Loss Audit & `#126` Patch

Reproducible 30 kHz broadband telemetry stress benchmarks (`32` to `512` channels), **4-layer frame-conservation accounting** (`emitted == persisted + network/ZMQ + client_queue`), bufferbloat vs. drop-rate characterization across the **Synapse** protocol (`sciencecorp/synapse-python` & `sciencecorp/synapse-api`), and a verified surgical fix for `sciencecorp/synapse-python#126`.

> **Source availability:** This public repository publishes the sealed 152-cell benchmark report, figures, raw CSV/JSON metrics, cryptographic checksums (`SHA256SUMS`), and the standalone `#126` patch. The full private C99/Python benchmark suite (`synapse_emu`, `synapse_sink`, `impair_proxy`, and `ip netns` harness) is available upon request during technical review.

---

## 1. Key Engineering Findings (`152 / 152` Sealed Cells · `0` Unexplained Frames)

Every cell streamed `600,000` frames (`20 s` at `30,000 fps`) over isolated Linux network namespaces (`ns_scifi` ↔ `ns_host` via `veth`), auditing all 4 layers (`emitted`, `ZMQ/wire`, `writer queue`, `HDF5 on disk`) with `0` unexplained frames and `0` corrupted channel-0 integrity frames across all `152` runs.

### Per-Channel Scaling Breakdown on Clean Link (`N0`, `30,000 fps`, `n=3` seeds/cell)

| Channels | Client Profile | Mean FPS | Net Drops | Queue Drops | Total Drop Rate | `p50` Latency | `p99` Latency |
|---:|---|---:|---:|---:|---:|---:|---:|
| **32 ch** | `python_stock` (HDF5+gzip) | `29,999.8` | `0` | `0` | `0.00%` | `218.5 µs` | `3.28 ms` |
| **128 ch** | `python_stock` (HDF5+gzip) | `29,999.8` | `0` | `0` | `0.00%` | `258.8 µs` | `13.73 ms` |
| **256 ch** | `python_stock` (HDF5+gzip) | `29,999.8` | `0` | **`493,290`** | **`27.41%`** | `11.43 ms` | `99.44 ms` |
| **256 ch** | `python_tuned` (10 MB / `RCVHWM` / no-gzip) | `29,999.8` | `0` | **`0`** | **`0.00%`** | **`6.21 ms`** | **`35.19 ms`** |
| **256 ch** | `c99_sink` (`libzmq` batch drain) | `29,999.4` | `0` | **`0`** | **`0.00%`** | **`458.3 µs`** | **`697.6 µs`** |
| **512 ch** | `python_stock` (HDF5+gzip) | `29,999.7` | `0` | **`1,085,550`** | **`60.31%`** | `17.17 ms` | `239.66 ms` |
| **512 ch** | `python_tuned` (10 MB / `RCVHWM` / no-gzip) | `29,999.7` | `0` | **`337,050`** | `18.73%` | `324.23 ms` | **`1,133.02 ms`** *(bufferbloat)* |
| **512 ch** | `c99_sink` (`libzmq` batch drain) | `29,999.4` | `0` | **`0`** | **`0.00%`** | **`367.7 µs`** | **`596.8 µs`** |

### Why `python_tuned` Wins at `256 ch` — and Hits Bufferbloat at `512 ch`
1. **At `32–128 ch`:** `python_stock` handles `30 kHz` with `0` drops.
2. **At `256 ch`:** `python_stock` overflows `BroadbandFrameWriter` (`gzip` compression on a single thread), dropping **`~493K–520K` frames (`27–29%`)** across `N0`, `S1`, `S2`, and `S3`. Tuning buffers + disabling `gzip` (`python_tuned`) achieves **`0.00%` drops across all 4 network profiles** and cuts `N0` `p99` latency by **`2.8×`** (`99.4 ms -> 35.2 ms`).
3. **At `512 ch` (`~43 MB/s`, `15.36M samples/s`):** Enlarging queues/buffers in `python_tuned` cuts drops by **69%** (`1.08M -> 337K`), **but exposes classic queue bufferbloat** (`p99` rises to `1.13–1.81 s`) because single-threaded Python deserialization + HDF5 ingestion falls behind wire rate and stays permanently queued near capacity. Moving ingestion to a compiled C99 `libzmq` sink (`c99_sink`) holds **`0.00%` drops across all 4 scenarios (`N0`–`S3`)** with **`596.8 µs` `p99` on `N0`**, **`32.4 ms` on `S1`**, **`78.6 ms` on `S2`**, and **`434.2 ms` across `600 ms` blackouts (`S3`)**.

### Aggregate Scenario Summary (`32–512 ch` pooled, `7.2M` emitted frames / row)

| Scenario | `python_stock` Drops | `python_tuned` Drops | `c99_sink` Drops | `c99_sink` Mean `p99` |
|---|---:|---:|---:|---:|
| **N0** (Clean `veth` link) | `21.93%` | `4.68%` *(0% at ≤256 ch)* | **`0.00%`** | **`662.5 µs`** |
| **S1** (Mild WiFi impairment) | `22.06%` | `4.09%` *(0% at ≤256 ch)* | **`0.00%`** | **`33.3 ms`** |
| **S2** (Burst loss + jitter) | `22.22%` | `3.69%` *(0% at ≤256 ch)* | **`0.00%`** | **`78.2 ms`** |
| **S3** (`600 ms` link blackout) | `22.09%` | `4.81%` *(0% at ≤256 ch)* | **`0.00%`** | **`423.9 ms`** |

*(Methodological disclosure: when kernel `sch_netem` was unavailable in the container kernel, `S1`–`S4` executed via a deterministic user-space proxy inside `ns_scifi` over `veth`; `S4` averaged `2 ms`/`12 ms` into a symmetric `7 ms` delay each way, documented transparently in [`results/REPORT.md`](results/REPORT.md).)*

![Before vs After Drop Rates](assets/fig1_drop_rates_before_after.png)

![p99 Latency Scaling](assets/fig2_p99_latency_scaling.png)

![4-Layer Loss Breakdown](assets/fig3_four_layer_breakdown.png)

Full 152-cell report: [`results/REPORT.md`](results/REPORT.md) · Tabular data: [`results/results.csv`](results/results.csv) · Summary JSON: [`results/summary.json`](results/summary.json)

---

## 2. Surgical Patch for `sciencecorp/synapse-python#126` (`< 2.5 ms` gRPC Cancellation)

Root-caused and fixed `sciencecorp/synapse-python#126` (pressing `Ctrl-C` during an impedance measurement left the server-side `StreamQuery` RPC active on the SciFi headstage), along with three co-located concurrency defects in `synapse/cli/query.py` (`AttributeError` in `close()` when `verbose=False`, `asyncio.Event` misused across OS threads, and 100% CPU busy-spin loops):

- **Verified cancellation latency (real local `grpc.server`):** `Device.stream_query` `gen.close()` -> `0.30 ms`; `StreamingQueryClient` `SIGINT` -> **`2.34 ms`** (`< 50 ms` gate) with clean CSV flush and zero leaked threads.
- **Test & lint verification:** `435 passed, 1 skipped` on `synapse-python` (`pytest -v`) + clean `ruff format --check` and `ruff check` on all modified files.
- Patch & detailed verification notes: [`patches/synapse_python_126/README.md`](patches/synapse_python_126/README.md) · [`patches/synapse_python_126/fix_126.patch`](patches/synapse_python_126/fix_126.patch)

---

## 3. Verify Integrity

```bash
sha256sum -c results/SHA256SUMS
```

## License

MIT — see [`LICENSE`](LICENSE).
