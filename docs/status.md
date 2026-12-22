# Status and scope

Reviewed source and tests are included. Private operational records are excluded.

## Supported features

- Capsule tenant inventory and stable Grafana identity-based portal authorization.
- Tenant policy, up to three namespaces and one verified KAI queue.
- Bounded DRA GPU smoke requests, idempotent execution journal and conditional cancellation.
- Observed device allocation and waiting-job counts with explicit unknown/error states.
- A local synthetic quota simulator and authenticated demo UI.
- Persistent, guarded quota changes for two specifically bound Kueue queues kept on Hold.

## Scope of this release

- GPU sharing between tenants is controlled through quotas and KAI queues; GPU memory is not partitioned.
- Quota reductions are applied as held changes; running workloads are not evicted.
- GPU execution in the console uses DRA requests for whole GPUs or MIG instances.
- Borrowing and reclaim between tenants are outside the scope of this release.
- Tests use fake Kubernetes clients and local HTTP servers; a new installation is validated in its own environment (see [deployment](deployment.md)).

The broader policy design distinguishes a default budget, a maximum boundary, shared excess, current admission budget and measured usage. The supported features above are the parts of this design included in this release.

Performance indicators were measured separately with an evaluation tool outside this repository; see [Performance evaluation](../README.md#performance-evaluation).

Source-file fingerprints and verified revisions are listed in [provenance](provenance.md).
