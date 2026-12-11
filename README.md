# AlertiGate

AlertiGate is a free, self-hosted reliability platform for Kubernetes. It catches trouble early, investigates with evidence you can re-run, and gates every fix.

**Website:** [alertigate.com](https://alertigate.com/) ·
**Docs:** [alertigate.com/docs](https://alertigate.com/docs/) ·
**Live demo:** [v2demo.alertigate.com](https://v2demo.alertigate.com/) ·
**Helm chart:** [Artifact Hub](https://artifacthub.io/packages/helm/alertigate/alertigate)

AlertiGate sits above the monitoring, deployment and alerting tools you already run and works the whole incident:

- early warnings from scheduled and post-deployment health checks, and forecasts of memory, quota, disk and certificate exhaustion
- alerts grouped into incidents, with recurrence and cross-incident correlation
- the likely causes tested against your own data, with every refuted cause recorded
- a fix that a person approves, behind a policy gate
- a cited postmortem at the end, and NIS2 / DORA report drafts

Every finding cites a query you can run again. Confidence is computed by code from the evidence, never by the model. AlertiGate is not an observability backend, a paging tool or a chatbot: it stores no metrics or logs of its own.

## Install

You need Kubernetes 1.25 or later, Helm 3 and a model: a provider key, or your own OpenAI-compatible endpoint. The chart brings PostgreSQL 16, or uses yours.

```sh
helm install alertigate \
  oci://ghcr.io/feresberbeche/charts/alertigate --version 2.4.0 \
  --namespace alertigate --create-namespace --wait
helm test alertigate --namespace alertigate
```

Then get the first admin token and open the UI:

```sh
kubectl -n alertigate get secret alertigate-admin-token \
  -o jsonpath='{.data.token}' | base64 -d; echo
kubectl -n alertigate port-forward svc/alertigate 8000:8000
```

The [documentation](https://alertigate.com/docs/) covers the model, sign-in and SSO, connectors, more clusters, remediation, the air-gapped bundle and how to check the signatures.

## What it can do to your cluster

Out of the box, nothing but read. The worker runs as a ServiceAccount that can get, list and watch, with nothing on Secrets, and every tool is classified as a read before an investigation may use it.

A fix needs three things: a separate write credential with a Role only in the namespaces you open, a tenant policy allowing that action in that environment, and approval from a person other than the one who proposed it. A kill switch refuses any write that has not started.

## Where your data goes

AlertiGate queries your telemetry in place and stores evidence about it, not the telemetry itself. The only thing that leaves your network is the call to the model you configured. Point it at a model you host and nothing leaves.

## Price

Free. There is no licence fee, per-seat price or usage meter. You pay your model provider directly, or run your own model.

## Status

Version 2.4.0 is released, and not yet proven on production incidents. It was built and measured on a lab cluster with seeded faults, so every number on the website is a lab number. The [limits](https://alertigate.com/docs/#limits-h) section of the docs lists what is not built yet.

The Helm chart and its three images are public on GHCR, signed by digest, each image with a signed SBOM, for linux/amd64 and linux/arm64. The application source is not public.

AlertiGate is built on [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) (the agentic loop and tools) and [Keep](https://github.com/keephq/keep) (alert deduplication and correlation), used as upstream projects.

## What this repository is for

- **Bugs and questions:** [open an issue](../../issues/new/choose).
- **An investigation that got it wrong:** use the "Wrong investigation" issue template. It is the most useful report you can send.
- **Running it on real alerts:** the [beta programme](https://alertigate.com/beta/) comes with a guided install.
- **Security findings:** see [SECURITY.md](SECURITY.md), and please don't open a public issue.
