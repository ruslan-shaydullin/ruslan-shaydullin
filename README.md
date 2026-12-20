# Ruslan Shaydullin

**Senior DevOps Engineer** · Kubernetes, GitOps & reliability

I build delivery platforms for fintech teams. I led the migration of 100+ microservices from OpenShift to Kubernetes across 10 clusters handling 15,000+ requests per second. We switched production traffic with zero downtime.

[LinkedIn](https://www.linkedin.com/in/ruslan-shaydullin-80030a28b) · [Email](mailto:shaydullin.r.d@outlook.com) · [Engineering notes](https://github.com/ruslan-shaydullin/ruslan-shaydullin/blob/main/CONTRIBUTIONS.md)

## Open source

I work on failure recovery in Kubernetes controllers and on the data systems behind them. Here are five changes that shipped upstream.

| Merged change | What it fixed | Released in |
| :--- | :--- | :--- |
| [Argo Workflows #16905](https://github.com/argoproj/argo-workflows/pull/16905) | Archiving recovers after a database outage exhausts the retry budget, without restarting the controller. | [v4.1.8](https://github.com/argoproj/argo-workflows/releases/tag/v4.1.8) |
| [Lance #9243](https://github.com/lance-format/lance/pull/9243) | Fixed BM25 scoring for a class of filtered searches where indexing the same documents could change the top result. | [v15.0.0](https://github.com/lance-format/lance/releases/tag/v15.0.0) |
| [Flux helm-controller #1605](https://github.com/fluxcd/helm-controller/pull/1605) | When a new revision cancels a health check, the controller defers rollback to the next reconciliation so it can use a fresh context. | [v1.7.0](https://github.com/fluxcd/helm-controller/releases/tag/v1.7.0) |
| [Helm #32281](https://github.com/helm/helm/pull/32281) | Helm can verify chart signatures directly against GnuPG’s file-based `pubring.kbx` keyring. | [v4.3.0](https://github.com/helm/helm/releases/tag/v4.3.0) |
| [OpenTelemetry Collector #16188](https://github.com/open-telemetry/opentelemetry-collector/pull/16188) | Removing a shared OTLP receiver from the metrics pipeline during a partial reload no longer silently stops trace ingestion. | [v0.166.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.166.0) |

I also co-authored a [Prometheus change](https://github.com/prometheus/prometheus/commit/09a4da8ba9953928af7b1bcc286217ceecefcb22) that lets the scrape cache reuse stored series labels after a restart. It shipped in [v3.17.0](https://github.com/prometheus/prometheus/releases/tag/v3.17.0).

[All merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin+-user%3Astratch1989&type=pullrequests) · [Open PRs](https://github.com/search?q=is%3Apr+is%3Aopen+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin+-user%3Astratch1989&type=pullrequests) · [How I reproduced and tested these fixes](https://github.com/ruslan-shaydullin/ruslan-shaydullin/blob/main/CONTRIBUTIONS.md)

[![Merged PRs in Argo](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Aargoproj&label=Argo&logo=argo&color=C44024&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Aargoproj&type=pullrequests)
[![Merged PRs in Lance](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Alance-format&label=Lance&color=633BBC&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Alance-format&type=pullrequests)
[![Merged PRs in Flux](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Afluxcd&label=Flux&logo=flux&color=5468FF&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Afluxcd&type=pullrequests)
[![Merged PRs in Helm](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Ahelm&label=Helm&logo=helm&color=0F1689&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Ahelm&type=pullrequests)
[![Merged PRs in OpenTelemetry](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Aopen-telemetry&label=OpenTelemetry&logo=opentelemetry&color=425CC7&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Aopen-telemetry&type=pullrequests)
[![Merged PRs in KubeAI](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Akubeai-project&label=KubeAI&logo=kubernetes&color=326CE5&style=flat-square)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Akubeai-project&type=pullrequests)

## Platform engineering

- Replaced Jinja2 and Ansible deployment workflows with versioned Helm charts and a shared rollback procedure. Built a pipeline that cut publication time in half.
- Reduced private cloud resource consumption by 25% while maintaining a 99.9% service-level objective.
- Operated Istio mutual TLS and authorization policies, rotated certificates, took production on-call shifts, and mentored seven engineers.

I use Go for upstream work and Python and Bash for automation. My infrastructure stack includes Terraform, AWS, OpenStack, Prometheus, and Grafana.

## Tools I build

- [helm-hook-preflight](https://github.com/ruslan-shaydullin/helm-hook-preflight) checks rendered charts for pre-install Jobs that depend on a ServiceAccount or Secret Helm creates too late. Runs offline.
- [Ops reproductions](https://github.com/ruslan-shaydullin/ops-reproductions) contains runnable investigations of kube-bench authorization checks and Data Prepper metrics, with pinned versions and expected results.
- [Contribution Notebook](https://github.com/ruslan-shaydullin/contribution-notebook) turns public GitHub activity into local Markdown reports using a read-only client.
- [Crewboss](https://github.com/ruslan-shaydullin/crewboss) is my experimental framework for coordinating coding agents with role-based permissions and review gates.

Outside infrastructure, I’m building **Quarter**, a personal finance app for iOS. I use SwiftUI and SwiftData with a transactional outbox to retry sync operations.
