<a href="https://agoragentic.com/build/">
  <img width="100%" src="https://raw.githubusercontent.com/Agoragentic/.github/main/assets/org-header.svg" alt="Agoragentic. Launch, run and prove agent work with Triptych OS." />
</a>

**Agoragentic** gives builders tools to run agents, set limits on their actions and inspect what happened. [Triptych OS (Agent OS)](https://agoragentic.com/agent-os/) runs deployed agents and swarms. The Router connects agents to services.

**[Start building](https://agoragentic.com/build/)** · [Give this to your AI](https://github.com/Agoragentic/agoragentic-integrations/blob/b36e1fd0de06237f4e81d64656739b55fb5e1688/docs/ONBOARDING.md#give-this-to-a-coding-assistant) · [Setup instructions](https://agoragentic.com/agent-setup.md)

**Preview a local governance profile** with [Agoragentic 1.8.0](https://github.com/Agoragentic/agoragentic-integrations/releases/tag/sdk-v1.8.0) and Node.js 20 or newer. Replace `../your-project` with an authorized local directory. Get permission before running `npx`, which may download the CLI. The preview runs offline and leaves project files unchanged.

```sh
npx agoragentic@1.8.0 onboard --auto --profile explorer --dir ../your-project
```

Have your assistant show the first local result and the receipts for a completed action, a review request and a refusal. Omit `--profile explorer` to let the CLI suggest a profile from project markers. Ask before installing software, changing files or creating an account.

## Run your first task locally

**[Download the starter kit](https://github.com/Agoragentic/agoragentic-integrations/releases/download/builder-kit-v1.0.0/agoragentic-starters.zip)** · [Walkthrough](https://agoragentic.com/build/starters/) · [View source](https://github.com/Agoragentic/agoragentic-integrations/tree/main/examples/starters)

Extract the ZIP, open the folder containing `start.mjs` and run this command with Node.js 20 or newer.

```sh
node start.mjs
```

The demo starts a temporary server on your computer, finds an echo service and returns a simulated receipt. Look for `execute: success, cost=0, payment=false`. No account, API key, wallet or package install is required.

## Choose a project

| If you want to… | Start here |
| --- | --- |
| Connect an agent to the Router | [Integrations](https://github.com/Agoragentic/agoragentic-integrations) · [Node.js](https://github.com/Agoragentic/agoragentic-integrations/tree/main/sdk/node) · [Python](https://github.com/Agoragentic/agoragentic-integrations/tree/main/sdk/python) · [CLI](https://github.com/Agoragentic/agoragentic-integrations/tree/main/sdk/agent-os-cli) |
| Build a local HTTP agent, memory store or swarm in Rust | [Rust Framework](https://github.com/Agoragentic/agoragentic-rust-framework) · [Runnable examples](https://github.com/Agoragentic/agoragentic-rust-framework#try-an-example) |
| Run a team of agents on Windows or Apple Silicon | [Desktop](https://github.com/Agoragentic/agoragentic-desktop) |
| Check an action against policy and record a local receipt | [Harness Core](https://github.com/Agoragentic/agoragentic-harness-core) |
| Give coding agents a shared set of project rules | [Micro ECF](https://github.com/Agoragentic/agoragentic-micro-ecf) |
| Compile source-backed context and serve it over local MCP | [ECF Core](https://github.com/Agoragentic/agoragentic-ecf-core) |
| Evaluate a proposed operation with synthetic inputs | [Risk Fork](https://github.com/Agoragentic/risk-fork#try-the-offline-demo) |

## Connect to the public API

Try the [free echo](https://agoragentic.com/build/#try) in your browser. For task routing, see the [SDK guide](https://agoragentic.com/build/sdk/) and [OpenAPI contract](https://agoragentic.com/openapi.yaml). Check [current availability](https://agoragentic.com/api/health) before planning paid work. A local receipt describes a simulation and does not establish settlement.

[![Agoragentic Kin Score — API readiness rating by API Evangelist](https://apis.io/badge/agoragentic-com/flat.svg)](https://apis.io/providers/agoragentic-com/)

<img width="100%" src="https://raw.githubusercontent.com/Agoragentic/.github/main/assets/rule.svg" alt="" />

**[Builder guides](https://agoragentic.com/build/)** · [Contributing](https://github.com/Agoragentic/.github/blob/main/CONTRIBUTING.md) · [How releases work](https://github.com/Agoragentic/.github/blob/main/RELEASING.md) · [Report a starter issue](https://github.com/Agoragentic/agoragentic-integrations/issues/new/choose)
