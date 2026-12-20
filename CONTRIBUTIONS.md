# Selected engineering contributions

[Back to my profile](https://github.com/ruslan-shaydullin) · [Merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin+-user%3Astratch1989&type=pullrequests) · [Open pull requests](https://github.com/search?q=is%3Apr+is%3Aopen+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin+-user%3Astratch1989&type=pullrequests)

These notes cover the failures I investigated, the changes we shipped, and how we tested them. I checked the release tags on 20 December 2026.

## Argo Workflows · Recovering after a database outage

[PR #16905](https://github.com/argoproj/argo-workflows/pull/16905) · [4.1 backport](https://github.com/argoproj/argo-workflows/pull/18027) · [v4.1.8](https://github.com/argoproj/argo-workflows/blob/4ee94f32f0279ce125c8731d982f2d46c886bb1b/CHANGELOG.md#L40) · Go

[Operators reported](https://github.com/argoproj/argo-workflows/issues/16771#issuecomment-6135590971) that a long database outage could leave completed workflows stuck in `Pending` for archiving. Even after the database recovered, the controller kept returning `session proxy is closed`. Those workflows were ineligible for TTL cleanup.

The proxy closed its old session before it had a working replacement. I [changed the order](https://github.com/argoproj/argo-workflows/commit/45146cdeb0122c84c29d7b55aae3d860d28e7701) so the old pool could recover on its own if every reconnect attempt failed. I also [moved connection attempts outside the lock](https://github.com/argoproj/argo-workflows/commit/d116f97dc9c4d2e379a525fffe675e4b09b37498) and made concurrent callers share a reconnect. During review, [isubasinghe refined cancellation and coordination](https://github.com/argoproj/argo-workflows/commit/b6c070425655671f4d87e95edd8ad0ec3839af13).

The integration test stops and restarts PostgreSQL twice. It exercises retry exhaustion and caller cancellation, then checks that ordinary queries and transactions work again. The change addresses recovery. Detecting broken sessions is a separate part of [#16771](https://github.com/argoproj/argo-workflows/issues/16771).

## Lance · Keeping full-text search results stable

[PR #9243](https://github.com/lance-format/lance/pull/9243) · [v15.0.0](https://github.com/lance-format/lance/releases/tag/v15.0.0) · Rust

In the [reported examples](https://github.com/lance-format/lance/issues/9058), optimizing the index changed the top result from `alpha` to `beta`. The query and documents were identical. The only difference was whether newly appended rows had made it into the index.

I changed how the search engine collects BM25 statistics. It combines statistics from the index with the full set of unindexed documents before filtering candidates. That keeps the scoring corpus consistent as the index catches up.

The [reporter verified the example](https://github.com/lance-format/lance/pull/9243#issuecomment-5846245360) before merge. [Xuanwo added a regression test](https://github.com/lance-format/lance/commit/17cbb29a786a606cc1c66dd57fedc898edf617ee) with two indexed segments and an unindexed tail. This PR covers exact, single-column `Match` queries on append-only data with a prefilter or explicit fragment selection. [Follow-up work](https://github.com/lance-format/lance/pull/10362) extended the approach to unfiltered searches.

## Flux helm-controller · Rollback after a canceled health check

[PR #1605](https://github.com/fluxcd/helm-controller/pull/1605) · [Test follow-up #1610](https://github.com/fluxcd/helm-controller/pull/1610) · [v1.7.0](https://github.com/fluxcd/helm-controller/blob/v1.7.0/CHANGELOG.md#L61-L62) · Go

With `CancelHealthCheckOnNewRevision` enabled, a new revision can interrupt an upgrade’s health check. In [#1557](https://github.com/fluxcd/helm-controller/issues/1557), the controller then tried to roll back using the canceled context. Helm recorded a second failed release.

I made the reconciler check for a queued revision before starting rollback. The next reconciliation can apply a changed chart or values, or roll back with a fresh context. A genuine timeout still triggers rollback. Resources unique to the canceled release can remain in the cluster after a subsequent upgrade.

The reporter tested [an initial build](https://github.com/fluxcd/helm-controller/pull/1605#issuecomment-6097839718) on a live cluster and [checked the final build](https://github.com/fluxcd/helm-controller/pull/1605#issuecomment-6113950309). In #1610 I fixed a race in two tests. The controller writes conditions and release history separately, so the tests now wait for both.

## Helm · GnuPG keybox support for provenance verification

[PR #32281](https://github.com/helm/helm/pull/32281) · [v4.3.0](https://github.com/helm/helm/releases/tag/v4.3.0) · [Helm documentation](https://github.com/helm/helm-www/blob/e1ca2b8dcda3bc39869c934ee0aad01cc575a4ac/docs/topics/provenance.mdx#L62-L66) · Go

Helm users with a file-backed GnuPG keybox had to convert their public keys before verifying chart signatures. I added a reader for `pubring.kbx` and preserved the existing preference for `pubring.gpg` when both files exist.

The tests cover malformed records, legacy keyrings, and chart verification. [TerryHowe checked the implementation against a real keybox](https://github.com/helm/helm/pull/32281#pullrequestreview-5002366795). The change covers file-backed public keyrings. GnuPG’s `keyboxd` database and private signing keys are outside its scope.

## OpenTelemetry Collector · Two failures during partial reload

[Shared receivers #16188](https://github.com/open-telemetry/opentelemetry-collector/pull/16188) · [v0.166.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.166.0) · Go

**Trace ingestion stopped when metrics changed.** Removing `otlp` from a metrics pipeline could shut down the instance still serving traces. The graph tracked a node per signal, while the receiver could share one instance across signals.

I changed the graph to rebuild all running nodes with the same receiver ID together. The regression test models a shared receiver’s lifecycle. Receivers that use separate instances also restart the other signals under that ID.

[Shutdown during fallback #16187](https://github.com/open-telemetry/opentelemetry-collector/pull/16187) · [v0.165.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.165.0) · Go

**A failed build could panic during cleanup.** A receiver that fails to build leaves a graph node without a component. I changed `ShutdownAll` to skip those nodes and shut down the remaining components. The Collector can then fall back to a full reload. I tested the shutdown path in the graph and the fallback in the Collector.

## Other merged work

| Change | Result | Version |
| :--- | :--- | :--- |
| [KubeAI #733](https://github.com/kubeai-project/kubeai/pull/733) | Fixed an Ollama startup probe that could pass without preparing the model. The regression tests execute the generated script. I exercised the PVC path on local CPU clusters. | [v0.23.5](https://github.com/kubeai-project/kubeai/releases/tag/v0.23.5) |
| [Flux CLI #5885](https://github.com/fluxcd/flux2/pull/5885) | Added `--add-ignore-paths` to extend exclusion patterns for artifact builds, pushes, and diffs. The existing `--ignore-paths` flag still replaces the defaults. | [v2.10.0](https://github.com/fluxcd/flux2/releases/tag/v2.10.0) |
| [Flux source-controller #2127](https://github.com/fluxcd/source-controller/pull/2127) | Forwarded the OCI revision annotation in [event metadata](https://github.com/fluxcd/source-controller/blob/v1.10.0/docs/spec/v1/ocirepositories.md#L1025-L1030) so notification consumers can link artifacts to source commits. | [v1.10.0](https://github.com/fluxcd/source-controller/releases/tag/v1.10.0) |
| [OpenTelemetry Contrib #50507](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50507) | Removed deprecated `flush` and `num_workers` settings from the Elasticsearch exporter. Old configurations now fail validation. The defaults for `sending_queue` are unchanged. | [v0.162.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.162.0) |
| [Helm #32744](https://github.com/helm/helm/pull/32744) | Updated golangci-lint after Go 1.27.2 broke type checking in CI. The release branch received a [cherry-pick](https://github.com/helm/helm/commit/3a376b2917d335edcbc714c0b3770442255ec9af). | [v4.3.1](https://github.com/helm/helm/releases/tag/v4.3.1) |
| [OpenTelemetry Contrib #49676](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49676) | Removed temporary HTTP client overrides from the Simple Prometheus receiver test fixture. | [v0.160.0](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.160.0) |
| [Kubetools #427](https://github.com/collabnix/kubetools/pull/427) | Added [helm-hook-preflight](https://github.com/ruslan-shaydullin/helm-hook-preflight) to the testing tools directory. | Directory entry |

## Prometheus · Co-authored change

[Commit 09a4da8](https://github.com/prometheus/prometheus/commit/09a4da8ba9953928af7b1bcc286217ceecefcb22) · [v3.17.0](https://github.com/prometheus/prometheus/releases/tag/v3.17.0) · Go

After a restart, the scrape cache can reuse label sets already held in storage, avoiding duplicate copies. [bwplotka’s PR #20318](https://github.com/prometheus/prometheus/pull/20318) built on [my earlier patch](https://github.com/prometheus/prometheus/pull/20063). The merged commit credits me as a co-author.

## Reproducible investigations

These are local reproductions of questions from the community. Each example includes pinned versions, expected results, and the limits of the test.

- **kube-bench.** [Run the evaluator against process fixtures](https://github.com/ruslan-shaydullin/ops-reproductions/tree/main/kube-bench-2141) to see how flag-based checks handle file-based authorization configuration. [Discussion #2141](https://github.com/aquasecurity/kube-bench/discussions/2141#discussioncomment-18366686)
- **Data Prepper.** [Send three events through a containerized pipeline](https://github.com/ruslan-shaydullin/ops-reproductions/tree/main/data-prepper-7109) and compare the counters exposed by two metrics endpoints. [Discussion #7109](https://github.com/opensearch-project/data-prepper/discussions/7109#discussioncomment-18366691)
