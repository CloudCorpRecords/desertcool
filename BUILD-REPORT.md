# BUILD REPORT — desertcool

Clean-room rebuild of `com.elpasoair/booking` v1.0.0
(remote-only MCP server at `https://elpasoair.com/mcp`),
built 2026-10-28 as a forwarding client. Package:
`@reneturcios/desertcool` 0.1.0, registry name
`io.github.CloudCorpRecords/desertcool`.

## Surface built

Labelled subset: **2 of 3 captured tools built**, 1 omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `get_service_info` | (none) |
| `check_service_area` | `zip` |

Each served tool carries exactly the keys `name`, `title`,
`description`, `inputSchema`, exactly as captured: the capture's
tools carry `title` keys and they are served verbatim. The tool
literals were generated programmatically from
`harness/fixtures/elpasoair-tools.json` by the script at
`/tmp/b52-desertcool-scratch/gen.py` (parse + re-serialise; the
generator's round-trip assertion confirmed the emitted literal
parses back deep-equal to the fixture's tool objects) — never
retyped — and the registration-integrity test suite plus the
parity harness confirmed the served literals deep-equal the
fixture's tool objects. Tools are registered via the MCP SDK
low-level Server API (`ListToolsRequestSchema` /
`CallToolRequestSchema` handlers), not McpServer+zod.

**Omitted: `request_service`.** It books AC repair for a real
person: it takes the person's real name, the phone number a
vetted local pro should call, the ZIP where the work is, and
what they need, and a pro calls them back — a PII
booking/callback send, outside this package's read-only
referral-facts surface. The omission is asserted in tests at
registry level (`request_service` not in `TOOL_DEFS` /
`TOOL_NAMES`, `isKnownTool` false), MCP level (tools/list over
the wire returns exactly the 2 served tools; a tools/call for
`request_service` is rejected as unknown with MethodNotFound
and no network hop), and CLI level (`request_service` is not a
valid subcommand → usage on stderr, exit 2).

## Fixture conflicts

**None.** The spec and the fixture agree on the tool names,
titles, descriptions, required fields and property shapes for
both served tools, and on the identity of the omitted tool.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://elpasoair.com/mcp`.
- Env override `DESERTCOOL_MCP_URL` — labelled reconstruction.
- The upstream record declares NO auth headers and the capture
  was taken keyless: no auth header is ever sent. Tests assert
  that no `Authorization` header is sent under any environment —
  including with key-like env vars (`DESERTCOOL_API_KEY`,
  `API_KEY`, `AUTHORIZATION`) set — and that no `X-API-Key`
  header is ever sent; upstream requests carry only
  `Content-Type`, `Accept` and, when issued, `Mcp-Session-Id`.
- Error rendering `desertcool error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `structuredContent`, `isError` and extra fields. tools/call is
  forwarded as streamable-HTTP JSON-RPC: initialize
  (protocolVersion `2025-03-26`) → notifications/initialized →
  tools/call, honouring `Mcp-Session-Id` when issued; plain-JSON
  and SSE replies are both parsed. The forwarding core takes an
  injectable fetch; tests stub the upstream — no live network
  calls in tests.

## Deviations

**None.**

## Lockfile

- Route: Route 3 (offline) succeeded on the first attempt:
  `npm install --package-lock-only --ignore-scripts --offline`,
  generated clean from birth in the build dir with no
  `node_modules` and no pre-existing lockfile.
- Parses as JSON; `name` == `@reneturcios/desertcool`.
- Package entries: **128**.
- sha256: `1a5598cbcd4c193801d09c0352cd9c2f8b4288046637a2f8531f09588839964e`
  (re-verified unchanged after the subsequent full `npm install`).

## server.json

- Description exactly: "El Paso AC repair referral facts: services, typical prices, hours, and service-area checks by ZIP." —
  **98 characters** (verified programmatically from the file).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/desertcool:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/desertcool"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/desertcool`
  and its smoke test asserts the server name `desertcool`.

## Verification (all run 2026-10-28)

1. `tsc --noEmit` (direct binary) → exit 0.
2. `tsc` build → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0`.
4. Tests (`tsx --test test/forward.test.ts`, fake-fetch only) →
   **60 tests, 60 pass, 0 fail** (registration-integrity suite
   deep-equals the served tools/list against the fixture's 2
   tools, including title/description verbatim checks,
   required-key exactness, the captured `zip` pattern and
   `additionalProperties: false`; the request_service absence
   suite at registry, MCP-wire and CLI level; session
   handling/reuse, env override, the no-Authorization /
   no-X-API-Key assertions under any environment, verbatim
   argument forwarding for both tools and result pass-through
   including structuredContent and upstream isError, SSE
   parsing, error rendering for both the JSON-RPC-error and
   transport-failure paths, MCP-layer validation, and CLI
   behaviour including a working subcommand for each of the 2
   served tools against a local stub server).
5. Parity: `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/elpasoair-tools.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/desertcool/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/desertcool/parity-out` → **verdict PASS, parity 100.0**
   (2/2 identical, 0 missing, 0 extra, no schema diffs). Output in
   `parity-out/`.
