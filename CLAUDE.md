# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Hoop.dev public documentation, built with Mintlify. External agents read it, so keep the product split below exact.

## Product: sidecar first

1. **The Sidecar** (`hoop start sidecar`): the way to run hoop. One binary next to each database or API, one config file. Guardrails, Data Masking (in-process alcatraz engine), the AI Analyzer, Reviews and the audit trail run inside it. No gateway, no agent, no Presidio. An optional **Control Plane** (`hoop start control-plane`, the gateway binary) manages a fleet.
2. **The gateway** (`hoop start gateway` + agents): the fallback for human access with per-user identity, session recording and replay, runbooks, the web terminal, RDP, AWS SSM, generic TCP and custom command connections. Gateway masking runs on the agent through `DLP_PROVIDER` (`alcatraz`, `mspresidio` or `gcp`, the default when unset). Presidio is optional.

Lead every page and answer with the Sidecar. The "use the gateway when" list lives in `introduction/sidecar-or-gateway.mdx` and `gateway/overview.mdx`; keep both in step with `README.md` ("Use the gateway when") in `hoophq/hoop`. Verify facts against the hoop code (`sidecar/README.md`, `client/cmd/startsidecar.go`, `gateway/appconfig/appconfig.go`), not against other pages here.

## Commands

```bash
npm run dev                  # dev server on http://localhost:3000/docs
npm run build                # production build
npx mint broken-links        # broken-link check; /api-reference is generated at build and always reported
npm run process-connections  # regenerate quickstart MDX from YAML
```

## Navigation

`docs.json` holds navigation, redirects and the theme. Navigation is manual: add every new page there.

- Anchor "Documentation" (visible): Getting Started, Sidecar, Features, Control Plane Setup.
- Anchor "Hoop Gateway" (`hidden: true`): every gateway page. Hidden pages stay out of the auto-generated `llms.txt`, but they build and are reachable by URL and search.
- Delete or move a page: add an entry to `docs.json > redirects`. The `_redirects` file is only the local Decap admin redirect.

## Gateway pages

Every gateway-only page imports `snippets/GatewayFallback.mdx` and renders `<GatewayFallback />` right after its imports, and its frontmatter `description` starts with `Gateway:`. Do both for a new gateway page. Do not add them to pages the visible anchor shares (`install/cli`, `setup/configuration/idp/*`), nor to `clients/cli-versions` or `setup/license-management`, which cover both products.

## Connection Template System

Gateway connection quickstarts are **generated**:

1. Source: `store/connections/*.yml`
2. Script: `scripts/process-connections.js` (YAML to MDX; it also emits the `GatewayFallback` note)
3. Output: `quickstart/*/`
4. Catalog: `store/connections.json`, which the gateway web app also reads, so YAML descriptions are product copy

Never edit quickstart MDX directly; edit the YAML or the script. The CI workflow `.github/workflows/process-connections.yml` regenerates and commits when YAML changes. `quickstart/applications/tcp.mdx` has no YAML source and is not regenerated.

## Content Structure

| Directory | Purpose |
|-----------|---------|
| `introduction/` | Landing, quickstart, sidecar or gateway, architecture |
| `core-concepts/`, `features/`, `install/` | Sidecar concepts, features and install |
| `setup/configuration/hoop-sidecar/` | Sidecar reference and protocol guides |
| `control-plane/` | Control Plane install and setup |
| `gateway/`, `learn/`, `clients/`, `concepts/`, `setup/` (rest), `quickstart/` | Gateway (fallback) |
| `snippets/` | Reusable MDX and JSX components |

## Mintlify Notes

- MDX with Mintlify components (`<Steps>`, `<Card>`, `<CardGroup>`, `<Frame>`, `<Note>`, `<Warning>`).
- Images go in `images/` with light and dark variants where needed.
- The API reference is generated from `https://use.hoop.dev/api/openapiv3.json`.

## Writing

No em dashes. One term per concept ("Sidecar", "gateway", "listener"). One claim per paragraph.
