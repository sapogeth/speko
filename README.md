# Speko · Voice API clients

A Go streaming client and React hooks for Speko voice sessions, with a Next.js demo that keeps service credentials on the server.

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/visuals/workflow-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/visuals/workflow.png">
  <source media="(max-width: 600px)" srcset="docs/visuals/workflow-mobile.gif">
  <img src="docs/visuals/workflow.gif" alt="Capture browser audio, open a service session with routing preferences, and read the resulting stream and routing data." width="1200">
</picture>

[Go client](packages/go/README.md) · [React hooks](packages/react/README.md) · [Next.js demo](apps/demo)

## Reproduce locally

**Verified locally.** Eight Go fixture tests passed. The React workspace type check and production build passed on the [publication branch](https://github.com/sapogeth/speko/pull/1). Live voice provider calls were outside that review.

With the Go toolchain declared in [go.mod](packages/go/go.mod), run the HTTP fixture tests. They use loopback and require no API key.

```sh
cd packages/go
go test ./...
```

From the repository root, use pnpm for the React workspace.

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
```

For a live demo, copy [the environment template](apps/demo/.env.example) to `apps/demo/.env.local`, set your own Speko API key and agent ID, and run `pnpm --filter demo dev`. The checked-in React package is named `spekoai-react`. This README uses the source workspace as its installation path.

Routing decisions come from the service. The SDK submits routing preferences and returns the service's routing metadata. Local tests establish client behavior on controlled responses. Live provider comparisons require a configured account and a separately documented workload.
