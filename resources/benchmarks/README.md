# Benchmark Tests

This directory contains benchmark tests for the following workload managers and schedulers:

- Kueue
- Volcano
- Yunikorn
- Kai
- Run:ai

The benchmark tests involve submitting workloads intended to evaluate the scheduler's performance under specific scenarios.

These workloads are designed to fully utilize the cluster under optimal scheduling conditions.

One approach to benchmarking is to run this workload on clusters with different schedulers and then compare the average GPU occupancy of the nodes.

For all workload managers except Run:ai, the benchmark test involves two sequential workflows. The first workflow registers the CRDs, and the second workflow runs the common part of the test.
Run:ai requires additional customization and thus has a separate workflow

## Gang Scheduling Benchmark Test

The gang-scheduling benchmark workflow operates on 32 virtual GPU nodes, submitting a burst of 53 jobs with replica numbers ranging from 1 to 32 in a [predetermined order](gang-scheduling/workflows/run-test.yaml).

#### Example

To run the benchmark test for Kueue:

```bash
./scripts/benchmarks/gang-scheduling/run-kueue.sh
```

To run the benchmark test for Run:ai

```bash
./scripts/benchmarks/gang-scheduling/run-runai.sh
```

## Mixed Trace Benchmark Test

The mixed trace benchmarks replay a day of inference and training on 64 virtual GPU nodes with a [`SubmitTrace`](../../docs/task_management.md#submittrace) task. The classes compete for the same GPUs, so a run shows how a scheduler trades inference latency against gang progress. With `-results`, `wait_by_class` reports each class's wait separately.

- [`mixed`](mixed/workflows/run-mixed.yaml) is a steady trickle. Inference is 600 short, high-priority, single-GPU jobs. Training is 200 long, low-priority jobs on 2 to 8 GPUs, about a quarter of them gangs of up to 48 nodes, all arriving at random.
- [`burst`](mixed/workflows/run-burst.yaml) adds bursts on top of a steady trickle. Inference and part of the training arrive evenly over the day, 40 training jobs land at once at hours 0 and 12, and gangs of 48 and all 64 nodes arrive at fixed hours. Gang sizes do not divide the fleet evenly, and a 64-node gang can only start once every node is free.

The run scripts replay a trace at 60 times speed and pass extra flags through to Knavigator. `TRACE=burst` selects the burst trace. Volcano and Kueue are supported.

#### Example

```bash
./scripts/benchmarks/mixed/run-volcano.sh -results ./results-volcano
TRACE=burst ./scripts/benchmarks/mixed/run-volcano.sh -results ./results-volcano-burst
```

## Scaling Benchmark Test

The scaling benchmark workflow operates on 700 virtual GPU nodes with tho workflows. The first [workflow](scaling/workflows/run-test-multi.yaml) submits is a job with 700 replicas, the second [workflow](scaling/workflows/run-test-single.yaml) submits a batch of 700 single-node jobs.

### Example

To run the benchmark test for Volcano:

```bash
./bin/knavigator -workflow 'resources/benchmarks/scaling/workflows/{config-nodes.yaml,config-volcano.yaml,run-test-multi.yaml}'
```

To run the benchmark test for Run:ai

```bash
./bin/knavigator -workflow 'resources/benchmarks/scaling/workflows/{config-nodes.yaml,config-runai.yaml,runai-test-single.yaml}'
```

## Network Topology Benchmark Test

The network topology benchmark workflow runs on 12 virtual GPU nodes, arranged to simulate a tree-like network topology.
Out of these, 5 nodes are marked as busy, leaving 7 nodes available. The workflow submits a job with 3 replicas.

From a network connectivity standpoint, the optimal assignment would be nodes n5, n7, and n8, as shown in the following diagram.

![network aware scheduling](../../docs/assets/network-aware-scheduling.png)

### Example

To run the benchmark test for Run:ai

```bash
./bin/knavigator -workflow 'resources/benchmarks/nwtopo/workflows/{config-nodes.yaml,runai-test.yaml}'
```

## Topology Shapes Benchmark Test

The topology-shapes benchmark checks that a job asking for one topology domain lands in the right one when the domains are not a plain grid. It has three shapes, each its own fleet of virtual nodes and each run on a fresh cluster. Every job asks for its level through the scheduler's own API, at the same node label: KAI's `kai.scheduler/topology-required-placement` or `-preferred-placement` on the Job, and Kueue's `kueue.x-k8s.io/podset-required-topology` or `podset-preferred-topology` on the pod template. Both schedulers get a `Topology` with the same levels, top level first, from `-var levels`, which the run scripts set per shape.

Each shape is built so that exactly one domain at a job's level has room for the job. An occupier job runs first and takes most of every node labelled `knavigator.nvidia.com/occupier=gap`, leaving room for one of the jobs' 2-GPU pods there. A placement blind to topology fills the fullest nodes first, so it puts the checked jobs on those gaps, spread over several domains. KAI bin-packs that way (`pkg/scheduler/plugins/nodeplacement/pack.go:47-66`), and so does Kueue for a job with no topology annotation, placed host by host from the fullest (`pkg/cache/scheduler/tas_flavor_snapshot.go:1944-1949`, `:2457-2483`). Each checked job then has a CheckPod `nodeLabels` check ([task management](../../docs/task_management.md)) that names the one domain with room: every pod Running, on a node with that label value. Knavigator stops at the first check that fails. Line numbers are KAI v0.19.0 and Kueue v0.20.2.

| Shape | Fleet | Job | Pods x GPUs | Asks for | Must land in | What it shows |
|---|---|---|---|---|---|---|
| three-level | 2 blocks x 4 racks x 4 hosts, 8 GPUs each | `t1-required-host` | 4 x 2 | one host, required | the one empty host | the host level works, with `kubernetes.io/hostname` as a level |
| | | `t2-preferred-rack` | 6 x 2 | one rack, preferred | `rack1` | the middle level |
| | | `t3-required-block` | 18 x 2 | one block, required | `block1` | the top level |
| | | `p-larger-than-rack` | 17 x 2 | one rack, required | stays pending | a job larger than any rack waits while the cluster has room for 35 pods |
| uneven | racks of 2, 4, 6 and 10 nodes, 8 GPUs each | `v1-required-rack` | 32 x 2 | one rack, required | `rack4`, the largest | a job larger than an average rack (5.5 nodes) still fits the one rack big enough |
| | | `v2-preferred-rack` | 7 x 2 | one rack, preferred | `rack1`, the smallest | with `v1` holding `rack4`, only the smallest rack has room |
| nvl72 | 2 blocks x 2 NVLink domains x 18 nodes, 4 GPUs each | `n1-fill-domain` | 36 x 2 | one domain, required | `nvl1` | a job of exactly one domain, 72 GPUs, fits it |
| | | `n2-spill-preferred` | 38 x 2 | one domain, preferred | `block1` | one node too big for any domain, it spills, staying in the one block with room |
| | | `p-spill-required` | 38 x 2 | one domain, required | stays pending | the same job, required, waits while the cluster has room for 90 pods |

### Room per domain

Each count is the number of the jobs' 2-GPU pods a domain holds once the occupier runs. A gap node holds 1 and an empty 8-GPU node holds 4.

[`three-level`](topology-shapes/workflows/config-nodes-three-level.yaml) has 32 nodes of 8 GPUs. Every node but one is a gap node, with a 6-GPU occupier pod; two such pods do not fit one node, so each gets one. The one empty node, labelled `knavigator.nvidia.com/target-host=true`, is in `rack1`:

- hosts: the empty host holds 4, every other host 1. `t1` (4 pods) fits only the empty host.
- racks: `rack1` holds 4 + 3 = 7, every other rack 4 x 1 = 4. `t2` (6) fits only `rack1`.
- blocks: `block1` holds 7 + 3 x 4 = 19, `block2` 4 x 4 = 16. `t3` (18) fits only `block1`.
- `p-larger-than-rack` (17) fits no rack even when empty (4 hosts x 4 = 16), while the cluster holds 31 + 4 = 35.

A blind placement of `t1` takes 4 gap hosts, of `t2` 6 gap hosts while `rack1` has only 3, and of `t3` 18 gap hosts while `block1` has only 15. The host check uses the label `knavigator.nvidia.com/target-host`, which only the empty host carries, because host names are generated.

[`uneven`](topology-shapes/workflows/config-nodes-uneven.yaml) has 22 nodes of 8 GPUs in racks of 2, 4, 6 and 10 nodes. `rack2`, `rack3` and 2 nodes of `rack4` are gap nodes:

| Rack | Nodes | Room, start | Room, `v1` running |
|---|---|---|---|
| `rack1` | 2 empty | 8 | 8 |
| `rack2` | 4 gap | 4 | 4 |
| `rack3` | 6 gap | 6 | 6 |
| `rack4` | 8 empty, 2 gap | 34 | 2 |

`v1` (32 pods, 8 nodes' worth) fits only `rack4`, and fits no other rack even when empty: `rack3` would hold 6 x 4 = 24. A scheduler that sized racks as uniform would see no rack for it. `v1` runs 2 minutes, so it still holds `rack4` when `v2` (7) arrives, which then fits only `rack1`, the smallest rack. `v1-held` checks that `v1` still ran when `v2` was placed. Blind, `v1` would take the 12 gap slots first, 10 of them outside `rack4`, and `v2` the 12 gap slots left in racks 2 to 4.

[`nvl72`](topology-shapes/workflows/config-nodes-nvl72.yaml) has 72 nodes of 4 GPUs, 144 CPUs each, labelled `cloud.provider.com/topology-nvlink-domain` in domains of 18 nodes, 72 GPUs. The jobs use 2-GPU pods, so a node holds 2. With 4-GPU pods a node is either free or not, and a blind placement would have no gaps to prefer. Every node outside `nvl1` is a gap node: its occupier pod takes 2 GPUs and 100 CPUs, so two do not fit one node, and each keeps room for one 2-GPU pod.

- domains: `nvl1` holds 18 x 2 = 36, `nvl2`, `nvl3` and `nvl4` 18 each. `n1` (36) fits only `nvl1`, and fills it.
- blocks: `block1` (`nvl1`, `nvl2`) holds 36 + 18 = 54, `block2` 18 + 18 = 36. `n2` (38) fits no domain, so it falls back a level, where only `block1` fits it.
- `p-spill-required` (38) fits no domain even when empty, while the cluster holds 36 + 54 = 90.

Blind, `n1` and `n2` take gap nodes first, and `block2` alone has 36 of them, so at least 20 of `n2`'s pods land there.

### Jobs that must wait

The last job of `three-level` and of `nvl72` must wait. [`check-pending-kai.yaml`](topology-shapes/workflows/check-pending-kai.yaml) checks that all its pods are Pending, waits `-var pending_window` (default 60s), and checks again. A pod never goes back to Pending, so the two checks cover the window. Kueue creates no pods for a job it has not admitted: the Job stays suspended. [`check-pending-kueue.yaml`](topology-shapes/workflows/check-pending-kueue.yaml) therefore checks the Job's `spec.suspend` the same way, which Kueue sets to false only on admission (`pkg/controller/jobs/job/job_controller.go:377-378`). Both then delete the job so the run can drain.

### Scheduler behavior these checks rely on

- KAI decides whether a domain fits a job by counting, node by node, how many of its pods each node holds (`pkg/scheduler/plugins/topology/job_filtering.go:217-269`). The counts above are what it sees. A preferred level falls back through every level above it up to the whole cluster, and lower levels are tried first (`:427-470`, `:580-598`). KAI's topology plugin is on by default (`pkg/scheduler/conf_util/scheduler_conf_util.go:60`).
- Kueue waits when no single domain at a required level has room (tasks doc `site/content/en/docs/tasks/run/topology_aware_scheduling.md:75-77`; `tas_flavor_snapshot.go:1956-1973`). A preferred level that does not fit moves up one level at a time (tasks doc `:92-94`; `tas_flavor_snapshot.go:1975-1977`).
- Kueue places a job with no topology annotation by TAS anyway, as unconstrained, because the ClusterQueue's only flavor is a TAS flavor (`pkg/scheduler/flavorassigner/tas_flavorassigner.go:257-259`). Read from the code, an unconstrained job that fits one host whole goes to the fullest such host (`tas_flavor_snapshot.go:1944-1949`). So with `t1`'s annotation dropped, Kueue should still put it on the empty host and pass `t1-on-empty-host`, unlike KAI. That is Kueue packing a small job, not a gap in the check. Every other job is too large for one host, and dropping its annotation should fail its check on both schedulers.
- Kueue frees a job's room only once the Job has its `Complete` condition (`pkg/controller/jobframework/reconciler.go:552-553`, `pkg/controller/jobs/job/job_controller.go:418-425`), a moment after its last pod succeeds. A job is submitted 10 seconds after the one before it has finished. If that were too short, the next preferred job could find its domain still full and spread, and its check would fail.
- KAI must be v0.19.0. `scripts/schedulers/kai.sh` installs v0.4.7, which has no topology plugin, so install KAI v0.19.0 from its own chart instead.

### Example

The run scripts take the shape, a results directory, and extra flags for Knavigator. Each run needs a fresh cluster with one scheduler: the jobs keep their names after a run, and a ResourceFlavor's `topologyName` cannot change.

```bash
helm upgrade -i kai-scheduler oci://ghcr.io/kai-scheduler/kai-scheduler/kai-scheduler \
  -n kai-scheduler --create-namespace --version v0.19.0 --wait
./scripts/benchmarks/topology-shapes/run-kai.sh three-level ./results-kai-three-level
```

On another fresh cluster, with Kueue:

```bash
./scripts/schedulers/kueue.sh
./scripts/benchmarks/topology-shapes/run-kueue.sh nvl72 ./results-kueue-nvl72
```

The shapes are `three-level`, `uneven` and `nvl72`. Each checked job's level comes from a `-var`, named after the job: `t1_required`, `t2_preferred`, `t3_required`, `v1_required`, `v2_preferred`, `n1_required`, `n2_preferred`, and `pending_required` for the job that must wait. An empty value, such as `-var t2_preferred=`, drops that job's topology annotations, so a run can show that its check fails when the scheduler is not asked for topology. The results record `-results.rack-label` as the rack, or the NVLink domain on `nvl72`.
