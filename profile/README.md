# MoiraWeave Labs

**Self-hosted AI workload and agent operations platform.**

MoiraWeave deploys and operates model services, pipelines, and long-running
agent runtimes from one manifest model. It manages the control plane around
agents: sessions, messages, runs, events, logs, cancellation, health, and
artifacts. The agent runtime keeps its own reasoning loop, tools, memory, and
domain behavior.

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
`demo-password` for local testing. The demo echoes the message and writes
`demo-reply.json`. Open the run to inspect its events and artifact.

Run `moira doctor` to diagnose startup issues. To stop the demo and retain
its data, run this from the workspace. Restart with `moira up`.

```bash
docker compose -f docker-compose.yml -f .moiraweave/deploy/docker-compose.workloads.yml down
```

[Connect your own agent](https://moiraweave-labs.github.io/moiraweave-docs/quickstart/) once the demo works.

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
