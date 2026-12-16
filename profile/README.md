# MoiraWeave Labs

MoiraWeave is a self-hosted dashboard and CLI for running AI workloads.
Connect an agent, send a message and follow the run from dispatch to its
response. If a request stalls, the same console shows worker health,
events and deployment status.

[Quickstart](https://moiraweave-labs.github.io/moiraweave-docs/quickstart/) · [Local model guide](https://moiraweave-labs.github.io/moiraweave-docs/model-agent/) · [Architecture](https://moiraweave-labs.github.io/moiraweave-docs/architecture/)

![A local deployment with the echo agent and an Ollama assistant, both healthy](https://raw.githubusercontent.com/moiraweave-labs/.github/main/assets/workloads.png)

## Try the demo agent

Use Git, uv and Docker with Compose. The first command replaces an existing
uv tool installation of the CLI. Setup chooses free local ports. The demo
works without a model or provider credentials.

```bash
uv tool install --force --python 3.13 git+https://github.com/moiraweave-labs/moiraweave-cli.git@87c94efab41c2c1990f5616dd61399937ee15e1d
moira setup my-moiraweave-workspace --defaults
cd my-moiraweave-workspace
docker compose pull api-gateway worker ui
moira up
moira agent chat demo-agent "hello" --watch
```

Open the URL printed by setup (usually [Agents](http://localhost:3000/agents)).
Sign in with `admin` / `demo-password` for local testing. The demo echoes the
message. Choose **Inspect** to see events and the `demo-reply.json` artifact.

For generated replies, [create a model agent](https://moiraweave-labs.github.io/moiraweave-docs/model-agent/).
You can [schedule a follow-up](https://moiraweave-labs.github.io/moiraweave-docs/schedules/)
and check for incidents with `moira schedule check --json`.

Run `moira doctor` to diagnose startup issues. Use `moira down` to stop the
workspace and retain its data. Restart with `moira up`.

## Repositories

| Repo | Description |
|------|-------------|
| [moiraweave](https://github.com/moiraweave-labs/moiraweave) | Main product runtime, API gateway, workers, Helm, Compose, and control-plane storage |
| [moiraweave-cli](https://github.com/moiraweave-labs/moiraweave-cli) | User CLI for workspace init, workload manifests, runs, agents, and deploys |
| [moiraweave-ui](https://github.com/moiraweave-labs/moiraweave-ui) | Integrated Ops dashboard for workloads, runs, sessions, artifacts, and health |
| [moiraweave-docs](https://github.com/moiraweave-labs/moiraweave-docs) | Product and architecture documentation |

## Tech Stack

FastAPI · Postgres · Redis Streams · Qdrant · React · Kubernetes · Helm ·
Prometheus · Jaeger · Python 3.13

## Links

- [Documentation](https://moiraweave-labs.github.io/moiraweave-docs/)
- [Report an issue](https://github.com/moiraweave-labs/moiraweave/issues)
- [Discussions](https://github.com/moiraweave-labs/moiraweave/discussions)
