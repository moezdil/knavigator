# Scale Trace Benchmark

The scale trace asks how a scheduler handles a large fleet that is both busy and asked to drain. It replays the [mixed trace](../README.md#mixed-trace-benchmark-test) on 4096 virtual 8-GPU nodes with jobs arriving 64 times as fast, and adds five gangs of more than three quarters of the fleet at the highest priority. The last of them takes the whole fleet. No two of the five can run at once, so each one needs the fleet drained, while thousands of small jobs could keep the GPUs busy in the meantime.

| Class | Jobs | Arrivals | GPUs per pod | Pods per job |
| --- | --- | --- | --- | --- |
| inference | 9600 | every 0.375 s on average | 1 | 1 |
| training | 3200 | every 2.5 s on average | 2, 4 or 8 | 1, or a gang of 2 to 48 whole nodes for 22.5% |
| huge | 4 | at 1200 s, then every 1500 s | 8 | 3200, 3328, 3456 or 3584 |
| fleet | 1 | at 2400 s | 8 | 4096 |

That is 12805 jobs and 39009 pods, about 217000 GPU-hours. The work exceeds what the fleet can run while jobs arrive, so a perfect scheduler would keep every GPU busy until the queue empties.

Every scheduler replays the same [`run-trace.yaml`](workflows/run-trace.yaml) on the same [fleet](workflows/config-nodes.yaml). Only the job template and the scheduler's own setup differ. With the default settings, `results.json` reports `trace_digest: dbe907b7a896`. Compare runs only when their digests match.

| File | Purpose |
| --- | --- |
| `workflows/config-nodes.yaml` | The fleet and the trace's priority classes |
| `workflows/run-trace.yaml` | The trace; the scheduler's template comes in as `BENCHMARK_TEMPLATE` |
| `workflows/config-kueue.yaml`, `templates/kueue/` | Kueue queue and job template |
| `kwok-stage.yaml` | Completes each pod after its runtime, counted from the container start |
| `kind.yaml` | A kind cluster with the controller-manager rate limit raised |
| `presets/` | The smoke and high-pressure settings |

slurm-bridge replays the same workflow from its own harness, `hack/benchmark/scale-trace` in the slurm-bridge repository.

## Fairness

The configuration gives every scheduler the same chance:

- No scheduler preempts. The priority classes are the trace priority plus 100, so they keep the trace's order. The Kueue queue sets preemption to `Never`. Slurm runs without a `PreemptType`.
- Quota never limits a job. The Kueue quota is the fleet's GPUs.
- The nodes publish their GPUs only as the `nvidia.com/gpu` resource by default. With a DRA ResourceSlice as well, a scheduler that reads both counts 16 GPUs per node and can place two 8-GPU pods on one node. Set `BENCHMARK_GPU_DRA=true` only for a scheduler that reads one or the other.
- The KWOK stage counts each runtime from the container start. A scheduler that updates a running pod does not lengthen its runtime.
- `-results` fails a run that places more GPUs on a node than it has.

The trace priorities give the five big gangs priority 1000. A scheduler that honors priority strictly drains for them, which costs utilization. That is part of what the trace measures.

## Prerequisites

The published runs used a 24-core host with 64 GB of memory and a kind cluster of one control plane and nine workers. A 4096-node run needs:

- Host limits for kind: `fs.inotify.max_user_instances=65535` and `kernel.keys.maxkeys=2000`. With lower limits, kind workers do not register.
- kube-controller-manager at `--kube-api-qps=200 --kube-api-burst=400`. At the default 20 QPS, the Job controller creates about 7 pods per second, and the run measures pod creation instead of scheduling. [`kind.yaml`](kind.yaml) sets both.
- KWOK with more workers than its default 4. The published runs raised `podPlayStageParallelism` and `nodeLeaseParallelism` in the KWOK controller's configuration to 16, and ran the controller on the control plane.
- A node chart that never names a node with an all-digit suffix. Slurm read such names as host numbers and left 22 of 4096 nodes out of its partition, so the 4096-node gang never started. The chart has done this since [#231](https://github.com/NVIDIA/knavigator/pull/231). The run scripts use this checkout's `charts/virtual-nodes`.
- Memory. Cap each kind node (`docker update --memory`) so one runaway component cannot take the host. The published runs used 20 GB for the control plane and 12 GB for each worker. Keep Prometheus, if you run it, off the node of any large scheduler component.
- `make build`, for `bin/knavigator`.

## Run

Each run script sets up the KWOK stage, builds the fleet, configures the scheduler and replays the trace. Extra flags go to knavigator. `-results DIR` waits for every job and writes `results.json`.

### Smoke test, 64 nodes

A plumbing check that fits a laptop. It scales the fleet, the big gangs and the arrival rates down by 64, replays 180 jobs at 60 times speed, and should take about 10 minutes. Its numbers say nothing about scale.

```bash
kind create cluster --config resources/benchmarks/scale-trace/kind.yaml
source scripts/env.sh && deploy_kwok
./scripts/schedulers/kueue.sh
PRESET=smoke ./scripts/benchmarks/scale-trace/run-kueue.sh -results ./results-kueue-smoke
```

### 4096 nodes

For a dedicated host or CI. Building the fleet takes about 70 minutes, since nodes are added 128 at a time. The trace then runs for 75 to 115 minutes of wall time at the default 7 times speed. Deleting the 39009 pods afterwards takes another 15 to 30 minutes. A second run on the same fleet skips the build; adding no nodes takes a few minutes.

```bash
./scripts/benchmarks/scale-trace/run-kueue.sh -results ./results-kueue -results.timeout 240m
```

The Kueue configuration has not been run at 4096 nodes yet. Its quota covers 4096 nodes; set `BENCHMARK_KUEUE_GPUS` to eight times the node count for another fleet size.

## Results

`results.json` reports simulated seconds. Divide by the speedup for wall time.

| Field | Meaning |
| --- | --- |
| `trace_digest` | Must match between runs you compare; `dbe907b7a896` for the defaults |
| `jobs_started`, `pods_unscheduled`, `pods_failed` | A valid run starts all 12805 jobs, including the 4096-node gang |
| `gpu_utilization` | GPU time used over the fleet's GPU time, from the first submit to the last finish |
| `makespan_sec` | First submit to last finish; the capacity bound for the default trace is about 23800 s |
| `job_wait_sec` | Mean, p95 and max of each job's wait for its last pod to start |
| `wait_by_class` | The same per class; `huge` and `fleet` show when the big gangs started |
| `idle_waiting_gpu_hours` | GPU time left idle while jobs waited |

## Knobs

Every setting is a workflow variable. Set it with `-var NAME=VALUE` on the run script, or as an environment variable, which slurm-bridge's harness reads too. The defaults are the published 4096-node run.

| Knob | Default | Variable |
| --- | --- | --- |
| Fleet size | 4096 nodes of 8 GPUs | `BENCHMARK_NODES`, `BENCHMARK_GPUS_PER_NODE` |
| Arrival rate | 0.375 s and 2.5 s mean gaps | `BENCHMARK_INFERENCE_ARRIVAL_INTERVAL`, `BENCHMARK_TRAINING_ARRIVAL_INTERVAL` |
| Job count | 9600 inference, 3200 training, 4 huge | `BENCHMARK_INFERENCE_JOBS`, `BENCHMARK_TRAINING_JOBS`, `BENCHMARK_HUGE_JOBS` |
| Gang mix | 22.5% of training as gangs of `[2, 2, 4, 8, 16, 48]` | `BENCHMARK_TRAINING_FRACTION`, `BENCHMARK_TRAINING_SIZES` |
| Big gangs | `[3200, 3328, 3456, 3584]` from 1200 s every 1500 s; `[4096]` at 2400 s | `BENCHMARK_HUGE_SIZES`, `BENCHMARK_HUGE_START`, `BENCHMARK_HUGE_INTERVAL`, `BENCHMARK_FLEET_SIZES`, `BENCHMARK_FLEET_START` |
| Runtimes | log-normal, mu 5.0 and 8.4, sigma 0.9 and 1.1, capped at 1200 s and 14400 s | `BENCHMARK_INFERENCE_RUNTIME_MU`, `_SIGMA`, `_MAX`, and the same for `TRAINING` |
| Time limit | twice the runtime | `BENCHMARK_TIMELIMIT_FACTOR` |
| Random draw | seed 0 | `BENCHMARK_SEED` |
| Replay speed | 7 | `SPEEDUP`, or `-speedup` |

Scale the big gang sizes with the fleet. Each must stay above three quarters of it, and the fleet gang equal to it, or the trace no longer forces a drain.

### High pressure

`PRESET=pressure` doubles both arrival rates on the same fleet, with the same jobs:

```bash
PRESET=pressure ./scripts/benchmarks/scale-trace/run-kueue.sh -results ./results-kueue-pressure -results.timeout 240m
```

The same work arrives in half the time, so about twice as many jobs wait at the peak. That stresses how the scheduler sorts and scans a deep queue, the API load of a backlog, and whether small jobs still backfill around the drains. The trace digest changes, so compare pressure runs only with each other.
