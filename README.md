# Ruslan Shaydullin

**Senior DevOps Engineer · Kubernetes, GitOps & reliability**

I build and operate delivery platforms for fintech systems, and contribute fixes to the tools behind them. Six years in production infrastructure; currently at **Innotech**, based in **Astana, Kazakhstan**.

[![Merged PRs in Helm](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Ahelm&label=Helm%20merged&logo=helm&color=0F1689&style=flat-square)](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Ahelm)
[![Merged PRs in Flux](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Afluxcd&label=Flux%20merged&logo=flux&color=5468FF&style=flat-square)](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Afluxcd)
[![Merged PRs in OpenTelemetry](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Aopen-telemetry&label=OpenTelemetry%20merged&logo=opentelemetry&color=425CC7&style=flat-square)](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Aopen-telemetry)
[![Merged PRs in KubeAI](https://img.shields.io/github/issues-search?query=author%3Aruslan-shaydullin%20is%3Apr%20is%3Amerged%20org%3Akubeai-project&label=KubeAI%20merged&logo=kubernetes&color=326CE5&style=flat-square)](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+org%3Akubeai-project)

[LinkedIn](https://www.linkedin.com/in/ruslan-shaydullin-80030a28b) · [Email](mailto:shaydullin.r.d@outlook.com) · [Contribution notes](https://github.com/ruslan-shaydullin/ruslan-shaydullin/blob/main/CONTRIBUTIONS.md)

## Selected upstream work

These changes were **merged upstream**, and the release is noted where one already ships them. Each link opens the implementation, tests, and maintainer discussion.

| Project | What I contributed |
| :--- | :--- |
| **[Flux helm-controller · #1605](https://github.com/fluxcd/helm-controller/pull/1605)** | Fixed a failed rollback after a canceled health check ([#1557](https://github.com/fluxcd/helm-controller/issues/1557)). With `CancelHealthCheckOnNewRevision` enabled, rollback remediation ran on the already canceled context and left a second failed release in Helm storage. The reconciler now requeues and rolls back on a fresh context. Added tests for rollback and uninstall remediation and for history beyond the revision limit, then fixed a race in two of them in [#1610](https://github.com/fluxcd/helm-controller/pull/1610). The reporter tested the final build on a live cluster before the merge. |
| **[Helm · #32281](https://github.com/helm/helm/pull/32281)** | Implemented Go parsing of GnuPG `pubring.kbx` keyrings for chart provenance verification, with bounds checks, malformed-input tests, and legacy-keyring compatibility. Released in Helm v4.3.0. |
| **[OpenTelemetry Collector · #50507](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50507)** | Finished removing the Elasticsearch exporter's deprecated `flush` and `num_workers` options, tracked since 2025 in [#42718](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/42718). Old configs are now rejected instead of being migrated automatically; added tests and a breaking changelog entry. Released in v0.162.0. |
| **[KubeAI · #733](https://github.com/kubeai-project/kubeai/pull/733)** | Fixed the Ollama startup probe, which could pass without pulling or preloading the model ([#721](https://github.com/kubeai-project/kubeai/issues/721)). Rewrote the probe script, added regression tests that execute the generated probe, and extended the PVC end-to-end test. Released in v0.23.5. |
| **[Flux source-controller · #2127](https://github.com/fluxcd/source-controller/pull/2127)** | Added OCI source revisions to event metadata so notification consumers can correlate artifacts with source commits; included controller tests and documentation. |
| **[Flux CLI · #5885](https://github.com/fluxcd/flux2/pull/5885)** | Added `--add-ignore-paths` to artifact build, push, and diff commands to extend existing exclusions; covered flag combinations with tests. |

Also merged: a [golangci-lint upgrade for Helm CI](https://github.com/helm/helm/pull/32744) after Go 1.27.2 broke the lint job, and [test cleanup in the OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49676). [Browse my merged pull requests →](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin)

## In review

- **OpenTelemetry Collector:** three fixes for partial receiver reloads: a status leak ([#16186](https://github.com/open-telemetry/opentelemetry-collector/pull/16186)), a panic on the fallback to a full reload ([#16187](https://github.com/open-telemetry/opentelemetry-collector/pull/16187)), and receivers shared across signals that could stop trace ingestion ([#16188](https://github.com/open-telemetry/opentelemetry-collector/pull/16188)).
- **cert-manager:** `spec.deletionPolicy` on Certificate, to choose whether the Secret is deleted with it ([#9481](https://github.com/cert-manager/cert-manager/pull/9481)).
- **Argo Workflows:** release a deleted pod's status finalizer only after its node is persisted ([#17211](https://github.com/argoproj/argo-workflows/pull/17211)).
- **Argo CD:** select resources to sync straight from the diff panel ([#28659](https://github.com/argoproj/argo-cd/pull/28659)).
- **in-toto go-witness:** a PKCS#11 signer without cgo ([#840](https://github.com/in-toto/go-witness/pull/840)).

[All my open pull requests →](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aruslan-shaydullin+-user%3Aruslan-shaydullin)

## Production experience

- **Migration:** led the move of 100+ microservices from OpenShift to Kubernetes across 10 clusters serving 15,000+ RPS, with a zero-downtime production traffic cutover.
- **Delivery:** replaced Jinja2/Ansible deployment flows with versioned Helm charts and unified rollback procedures; built a pipeline that halved publication time.
- **Efficiency:** reduced private-cloud resource consumption by 25% while maintaining a 99.9% SLO.
- **Operations:** Istio mTLS and authorization policies, TLS rotation, production on-call, blameless incident reviews, and mentoring seven engineers.

## What I build

**[helm-hook-preflight](https://github.com/ruslan-shaydullin/helm-hook-preflight)**: an alpha Python CLI that reads a rendered Helm bundle and flags pre-install hook Jobs that depend on a ServiceAccount or Secret the chart creates too late for a fresh first install. Works offline, without cluster access. Listed in [Kubetools](https://github.com/collabnix/kubetools) under testing tools.

**[Crewboss](https://github.com/ruslan-shaydullin/crewboss)**: an experimental framework for coordinating coding agents with role-based permissions, task orchestration, a web dashboard, and review/CI gates. The repository contains the reference runtime, tests, and architecture notes.

**[Contribution Notebook](https://github.com/ruslan-shaydullin/contribution-notebook)**: a local Python CLI for collecting public GitHub activity, writing Markdown reports, and keeping contribution plans alongside evidence. Includes an offline demo, tests, and CI; GitHub access is read-only.

**Quarter**: a personal finance app in development. Building the native iOS client with SwiftUI and SwiftData, a transactional outbox for sync retries, and budget indicators that compare spending with elapsed time. Source is currently private.

## Reproducible investigations

**[Ops reproductions](https://github.com/ruslan-shaydullin/ops-reproductions)** contains runnable examples from my community troubleshooting: kube-bench authorization checks with process fixtures, and Data Prepper metrics checked against an official container. Each example documents its pinned versions, expected results, and verification limits. [Investigation notes →](https://github.com/ruslan-shaydullin/ruslan-shaydullin/blob/main/CONTRIBUTIONS.md#reproducible-investigations)

## Toolbox

| Area | Tools |
| :--- | :--- |
| Platforms | Kubernetes, OpenShift, Docker, Istio, Linux |
| Delivery & infrastructure | Helm, Terraform, Ansible, Jenkins, TeamCity, AWS, OpenStack |
| Observability & data | Prometheus, Grafana, Elastic Stack, Kafka, PostgreSQL, Redis |
| Code | Go for upstream contributions; Python, Bash, Groovy, Java, SQL |

## Work with me

Interested in Senior DevOps, SRE, and infrastructure roles: **remote from Kazakhstan** through B2B/EOR, or employer-sponsored relocation. English C1; Russian native.

[Get in touch](mailto:shaydullin.r.d@outlook.com) · [Professional background on LinkedIn](https://www.linkedin.com/in/ruslan-shaydullin-80030a28b)
