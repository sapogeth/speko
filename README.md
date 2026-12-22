# Speko SDK workspace

Go client, React hooks, and a Next.js demo for Speko voice APIs. The Go package exposes streaming transcription and completions, speech synthesis, and session management. The React hooks connect the browser to a voice session, with the API key kept in the demo's server route.

| Path | Start here |
| --- | --- |
| [packages/go](packages/go/README.md) | API client, streaming and cancellation examples |
| [packages/react](packages/react/README.md) | Hooks for voice sessions, transcription, synthesis, and microphone input |
| [apps/demo](apps/demo) | Next.js app with a server-side session endpoint |

## Reproduce locally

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
