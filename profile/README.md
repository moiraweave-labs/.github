# MoiraWeave Labs

MoiraWeave is a self-hosted dashboard and CLI for running AI workloads.
Connect an agent, send a message and follow the run from dispatch to its
response. If a request stalls, the same console shows worker health,
events and deployment status.

[Quickstart](https://moiraweave-labs.github.io/moiraweave-docs/quickstart/) · [Local model guide](https://moiraweave-labs.github.io/moiraweave-docs/local-assistant/) · [Architecture](https://moiraweave-labs.github.io/moiraweave-docs/architecture/)

![A local deployment with the echo agent and an Ollama assistant, both healthy](https://raw.githubusercontent.com/moiraweave-labs/.github/main/assets/workloads.png)

## Try the demo agent

Use Git, uv and Docker with Compose. The PyPI release 0.3.1 lacks
`moira up`. This command replaces any existing uv installation of the CLI
with a tested revision that binds local services to 127.0.0.1. No provider key is needed.

```bash
uv tool install --force --python 3.13 git+https://github.com/moiraweave-labs/moiraweave-cli.git@ce2987d1df9dd62719e22ce5fbec80a3f381c1b3
mkdir my-moiraweave-workspace
cd my-moiraweave-workspace
moira up
moira agent chat demo-agent "hello" --watch
```

Open [Agent Console](http://localhost:3000/agents) with `admin` /
`demo-password` for local testing. The demo echoes the message and registers metadata for
`demo-reply.json`. Choose **Inspect** to see events and artifact details.

For a model-generated reply, [connect Ollama](https://moiraweave-labs.github.io/moiraweave-docs/local-assistant/).

Run `moira doctor` to diagnose startup issues. To stop the demo and retain
its data, run this from the workspace. Restart with `moira up`.

```bash
docker compose -f docker-compose.yml -f .moiraweave/deploy/docker-compose.workloads.yml down
```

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
