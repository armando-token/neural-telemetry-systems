# Synapse 30 kHz Telemetry Benchmark Report

- **Generated (UTC)**: `2026-12-21T05:33:21.986816+00:00`
- **Total Cells**: `152` (OK: `152`)
- **4-Layer Conservation Pass**: `152 / 152`
- **Total Unexplained Frames**: `0`
- **Total Corrupted Ch-0 Frames**: `0`
- **Freeze Manifest Present**: `True`

## Network Isolation & Backend Disclosure

All runs executed in isolated `ip netns` namespaces (`ns_scifi` <-> `ns_host` via `veth-scifi` `10.200.0.1/24` <-> `veth-host` `10.200.0.2/24`), never modifying host `lo`. When kernel `sch_netem` is unavailable in the container kernel, `S1`–`S4` impairments run through the deterministic user-space `impair_proxy` inside `ns_scifi` over `veth`, while `N0` runs `netns_direct`.

| Backend | Cells |
|---|---:|
| `impair_proxy` | 116 |
| `netns_direct` | 36 |

**S4 Proxy Behavior Note**: Because kernel `sch_netem` was unavailable, S4 routed `TimeSyncPacket` through `impair_proxy`, which averaged `2.0 ms` and `12.0 ms` into a **symmetric `7.0 ms` delay each way** rather than asymmetric kernel `tc netem` egress delay (explaining why `Mean |Offset|` remains near `~5–33 us`), while `:6470` discovery beacons were sent directly over `veth`.

## Before vs. After Summary (`python_stock` vs. `python_tuned` vs. `c99_sink`)

| Scenario | Profile | Emitted | Lost | Drop Rate (%) | Wilson 95% CI (%) | Mean p99 (us) | Mean p99.9 (us) |
|---|---|---:|---:|---:|---|---:|---:|
| N0 | `python_stock` | 7200000 | 1578840 | 21.9283% | [21.8981%, 21.9586%] | 89027.4 | 151300.8 |
| N0 | `python_tuned` | 7200000 | 337050 | 4.6813% | [4.6658%, 4.6967%] | 313097.9 | 328350.9 |
| N0 | `c99_sink` | 7200000 | 0 | 0.0000% | [0.0000%, 0.0001%] | 662.5 | 728.4 |
| S1 | `python_stock` | 7200000 | 1588420 | 22.0614% | [22.0311%, 22.0917%] | 94403.1 | 107898.9 |
| S1 | `python_tuned` | 7200000 | 294418 | 4.0891% | [4.0747%, 4.1036%] | 396903.4 | 414507.5 |
| S1 | `c99_sink` | 7200000 | 0 | 0.0000% | [0.0000%, 0.0001%] | 33292.5 | 36141.1 |
| S2 | `python_stock` | 7200000 | 1599697 | 22.2180% | [22.1877%, 22.2484%] | 135583.6 | 151421.9 |
| S2 | `python_tuned` | 7200000 | 265361 | 3.6856% | [3.6718%, 3.6994%] | 521033.8 | 536826.8 |
| S2 | `c99_sink` | 7200000 | 0 | 0.0000% | [0.0000%, 0.0001%] | 78157.2 | 138626.2 |
| S3 | `python_stock` | 7200000 | 1590332 | 22.0879% | [22.0577%, 22.1183%] | 473399.0 | 626851.5 |
| S3 | `python_tuned` | 7200000 | 346204 | 4.8084% | [4.7928%, 4.8240%] | 651329.9 | 736280.1 |
| S3 | `c99_sink` | 7200000 | 0 | 0.0000% | [0.0000%, 0.0001%] | 423929.6 | 595691.1 |

## Detailed Group Breakdown

| Scenario | Profile | Channels | Runs | Mean FPS | Net Drops | Queue Drops | Tail Drops | Unexplained | p50 (us) | p99 (us) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| N0 | `c99_sink` | 32 | 3 | 29999.6 | 0 | 0 | 0 | 0 | 498.7 | 659.9 |
| N0 | `c99_sink` | 128 | 3 | 29999.5 | 0 | 0 | 0 | 0 | 505.8 | 695.6 |
| N0 | `c99_sink` | 256 | 3 | 29999.4 | 0 | 0 | 0 | 0 | 458.3 | 697.6 |
| N0 | `c99_sink` | 512 | 3 | 29999.4 | 0 | 0 | 0 | 0 | 367.7 | 596.8 |
| N0 | `python_stock` | 32 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 218.5 | 3282.4 |
| N0 | `python_stock` | 128 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 258.8 | 13728.9 |
| N0 | `python_stock` | 256 | 3 | 29999.8 | 0 | 493290 | 0 | 0 | 11425.3 | 99440.6 |
| N0 | `python_stock` | 512 | 3 | 29999.7 | 0 | 1085550 | 0 | 0 | 17168.8 | 239657.7 |
| N0 | `python_tuned` | 32 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 331.5 | 60543.5 |
| N0 | `python_tuned` | 128 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 265.7 | 23640.1 |
| N0 | `python_tuned` | 256 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 6213.4 | 35191.7 |
| N0 | `python_tuned` | 512 | 3 | 29999.7 | 0 | 337050 | 0 | 0 | 324230.2 | 1133016.5 |
| S1 | `c99_sink` | 32 | 3 | 29999.6 | 0 | 0 | 0 | 0 | 7519.2 | 29995.7 |
| S1 | `c99_sink` | 128 | 3 | 29999.4 | 0 | 0 | 0 | 0 | 8042.5 | 39490.9 |
| S1 | `c99_sink` | 256 | 3 | 29999.4 | 0 | 0 | 0 | 0 | 8393.5 | 31271.3 |
| S1 | `c99_sink` | 512 | 3 | 29999.2 | 0 | 0 | 0 | 0 | 11403.9 | 32412.2 |
| S1 | `python_stock` | 32 | 3 | 29999.9 | 0 | 0 | 0 | 0 | 7273.8 | 29518.4 |
| S1 | `python_stock` | 128 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 9339.2 | 34273.5 |
| S1 | `python_stock` | 256 | 3 | 29999.8 | 0 | 507355 | 0 | 0 | 26724.4 | 121595.4 |
| S1 | `python_stock` | 512 | 3 | 29999.7 | 0 | 1081065 | 0 | 0 | 31944.5 | 192225.3 |
| S1 | `python_tuned` | 32 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 8772.2 | 77511.9 |
| S1 | `python_tuned` | 128 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 12895.5 | 52622.1 |
| S1 | `python_tuned` | 256 | 3 | 29999.6 | 0 | 0 | 0 | 0 | 18441.4 | 48233.0 |
| S1 | `python_tuned` | 512 | 3 | 29999.7 | 0 | 294418 | 0 | 0 | 898191.8 | 1409246.7 |
| S2 | `c99_sink` | 32 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 30386.8 | 71014.1 |
| S2 | `c99_sink` | 128 | 3 | 29999.6 | 0 | 0 | 0 | 0 | 42619.9 | 89014.7 |
| S2 | `c99_sink` | 256 | 3 | 29999.3 | 0 | 0 | 0 | 0 | 44001.6 | 73956.5 |
| S2 | `c99_sink` | 512 | 3 | 29999.3 | 0 | 0 | 0 | 0 | 57015.9 | 78643.3 |
| S2 | `python_stock` | 32 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 31497.0 | 70545.0 |
| S2 | `python_stock` | 128 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 47316.6 | 76083.8 |
| S2 | `python_stock` | 256 | 3 | 29999.8 | 0 | 519920 | 0 | 0 | 64795.7 | 162388.6 |
| S2 | `python_stock` | 512 | 3 | 29999.7 | 0 | 1079777 | 0 | 0 | 72403.5 | 233317.1 |
| S2 | `python_tuned` | 32 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 38707.0 | 80761.0 |
| S2 | `python_tuned` | 128 | 3 | 29999.6 | 0 | 0 | 0 | 0 | 48747.9 | 98749.8 |
| S2 | `python_tuned` | 256 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 52694.5 | 93673.1 |
| S2 | `python_tuned` | 512 | 3 | 29999.7 | 0 | 265361 | 0 | 0 | 1328688.9 | 1810951.3 |
| S3 | `c99_sink` | 32 | 3 | 29999.5 | 0 | 0 | 0 | 0 | 6632.4 | 419282.3 |
| S3 | `c99_sink` | 128 | 3 | 29999.5 | 0 | 0 | 0 | 0 | 6744.1 | 419651.8 |
| S3 | `c99_sink` | 256 | 3 | 29999.5 | 0 | 0 | 0 | 0 | 6677.3 | 422568.9 |
| S3 | `c99_sink` | 512 | 3 | 29999.3 | 0 | 0 | 0 | 0 | 6648.8 | 434215.2 |
| S3 | `python_stock` | 32 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 6251.6 | 451466.2 |
| S3 | `python_stock` | 128 | 3 | 29999.8 | 0 | 0 | 0 | 0 | 6982.8 | 500626.6 |
| S3 | `python_stock` | 256 | 3 | 29999.8 | 0 | 505085 | 0 | 0 | 24085.8 | 536129.7 |
| S3 | `python_stock` | 512 | 3 | 29999.7 | 0 | 1085247 | 0 | 0 | 26099.6 | 405373.6 |
| S3 | `python_tuned` | 32 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 6608.4 | 463075.7 |
| S3 | `python_tuned` | 128 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 7471.9 | 491042.2 |
| S3 | `python_tuned` | 256 | 3 | 29999.7 | 0 | 0 | 0 | 0 | 15028.0 | 530188.3 |
| S3 | `python_tuned` | 512 | 3 | 29999.7 | 0 | 346204 | 0 | 0 | 633500.3 | 1121013.5 |

## S4 UDP Discovery & TimeSync Summary (`impair_proxy` Symmetric Avg Delay)

> Note: Executed via `impair_proxy` (`7.0 ms` symmetric averaged delay each way from `2.0 ms`/`12.0 ms` on `TimeSyncPacket`; `:6470` discovery beacons sent directly over `veth`).

| UDP Loss (%) | Runs | Discover OK | Discover Latency (ms) | Exchanges | Mean |Offset| (us) | Mean Dispersion (us) |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0% | 2 | 2 | 366.7 | 13.0 | 32.8 | 7415.0 |
| 1.0% | 2 | 2 | 341.2 | 11.5 | 21.3 | 7420.0 |
| 5.0% | 2 | 2 | 346.5 | 10.5 | 30.4 | 7444.1 |
| 10.0% | 2 | 2 | 384.2 | 9.0 | 4.9 | 7423.3 |

## Figures

- `figures/fig1_drop_rates_before_after.png`
- `figures/fig2_p99_latency_scaling.png`
- `figures/fig3_four_layer_breakdown.png`
- `figures/fig4_udp_s4_timesync.png`
