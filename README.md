# mantis-docs

Mantis documentation site (MkDocs) and design context notes.

Split from [Netflix/mantis](https://github.com/Netflix/mantis) at upstream commit
`a62cebaf833a65463b3e0222640701525950e2b7`. The Git history of the retained files is preserved,
including their earlier paths; filtering rewrites commit IDs.

## Contents

- `docs/` - the MkDocs sources of the Mantis documentation site (`mkdocs serve -f docs/mkdocs.yml`).
- `context/` - design and behaviour notes on the control plane, the Task Executor and scaling.
- `AGENTS.md`, `.claude/` - guidance written for the upstream monorepo; module paths there refer to the monorepo layout (see the repository map below).

## Repository map

| Repository | Kind | Upstream modules |
|---|---|---|
| [mantis-common](https://github.com/mantis-mr/mantis-common) | library | `mantis-common-serde`, `mantis-common` |
| [mantis-shaded](https://github.com/mantis-mr/mantis-shaded) | library | `mantis-shaded` |
| [mantis-runtime](https://github.com/mantis-mr/mantis-runtime) | library | `mantis-network`, `mantis-remote-observable`, `mantis-runtime` |
| [mantis-publish](https://github.com/mantis-mr/mantis-publish) | library | `mantis-discovery-proto`, `mantis-publish-core`, `mantis-publish-netty`, `mantis-publish-netty-guice` |
| [mantis-control-plane-api](https://github.com/mantis-mr/mantis-control-plane-api) | library | `mantis-control-plane-core`, `mantis-control-plane-client`, `mantis-control-plane-dynamodb`, `mantis-server-worker-client`, `mantis-client` |
| [mantis-executor](https://github.com/mantis-mr/mantis-executor) | library | `mantis-runtime-loader`, `mantis-rxcontrol`, `mantis-runtime-autoscaler-api`, `mantis-jm-akka`, `mantis-runtime-executor` |
| [mantis-connectors](https://github.com/mantis-mr/mantis-connectors) | library | `mantis-connector-iceberg`, `mantis-connector-job-source`, `mantis-connector-kafka`, `mantis-connector-publish`, `mantis-source-job-kafka`, `mantis-source-job-publish` |
| [mantis-control-plane](https://github.com/mantis-mr/mantis-control-plane) | service | `mantis-control-plane-server`, `mantis-common-akka` |
| [mantis-server-agent](https://github.com/mantis-mr/mantis-server-agent) | service | `mantis-server-agent` |
| [mantis-examples](https://github.com/mantis-mr/mantis-examples) | applications | `mantis-examples-core`, `mantis-examples-groupby-sample`, `mantis-examples-jobconnector-sample`, `mantis-examples-mantis-publish-sample`, `mantis-examples-sine-function`, `mantis-examples-synthetic-sourcejob`, `mantis-examples-twitter-sample`, `mantis-examples-wordcount` |
| [mantis-testcontainers](https://github.com/mantis-mr/mantis-testcontainers) | integration-tests | `mantis-testcontainers` |
| [mantis-docs](https://github.com/mantis-mr/mantis-docs) | documentation | docs, context |

## Origin

See [UPSTREAM-README.md](UPSTREAM-README.md) for the original project overview and [split.json](split.json) for the split manifest.

## License

Apache License 2.0; see [LICENSE](LICENSE).
