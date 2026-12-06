# Dev agent bridge

Status: implemented 2026-12-05. Dev server only. Production builds and `vite preview` do not include it.

A browser tab on a phone, tablet, headset, or another computer cannot listen for an agent. The running FOSS Earth page connects back to the Vite dev server, and the agent talks to that server over HTTP.

This follows the same shape as the BalaX dev bridge (`balax-remote`): a Vite middleware that is the only listener, loopback for control, and a bearer when a LAN agent is explicitly allowed. It does not import that app. The page side reuses FOSS Earth's settings registry, `reportSecrets`, and `redactIssueReport`.

## Path

```text
phone / headset / desktop tab
        |  SSE + POST  /__foss-earth/agent/...
        v
Vite dev server (apply: serve, not preview, not build)
        |  HTTP JSON, loopback by default
        v
npm run agent:inspect   or any local HTTP client
```

The page script is injected only while `npm run dev` is running, the same way the headset emulator is injected. Nothing in `src/main.tsx` imports it. The production bundle does not contain the route or the client.

## What an agent can read

| Command | Route | Result |
| --- | --- | --- |
| `clients` | `GET /__foss-earth/agent/clients` | Live tabs: id, device, viewport, redacted page URL, focus, visibility, channel, last heartbeat |
| `settings` | `GET /__foss-earth/agent/settings` | Effective settings, or `scope=changed`, or `scope=inspect&id=` with provenance layers |
| `state` | `GET /__foss-earth/agent/state` | Map mode, active and displayed basemap, elevation, `map.ocean`, sea/land tile counts, camera `latDeg` `lonDeg` `zoomMeters` `headingDeg` `pitchDeg`, tile and imagery summary, renderer backend, fps, rendering. `zoomMeters` is the camera distance, not altitude above the ground |
| `diagnostics` | `GET /__foss-earth/agent/diagnostics` | `diagnostics.report()`, passed through `redactIssueReport` |
| `logs` | `GET /__foss-earth/agent/logs` | Recent visit-trail lines and console warnings/errors |

With one connected tab, that tab is the target. With several, a tab that is visible and focused is the target when it is the only one. Otherwise pass `client`.

`diagnostics.report()` follows the issue-report rules, so coordinates inside that text are redacted. Camera coordinates are on `state`, which is the live view and is not an issue report.

## Guarded actions

Off unless the body contains `"confirm": true`. The CLI sends that only with `--allow-actions`.

| Command | Effect |
| --- | --- |
| `set-setting <id> <value> --allow-actions` | `settings.set`. Refuses `sensitive: true` and known key ids (`map.source.googleKey`, `map.source.cartoKey`) |
| `set-view --lat --lon --zoom --heading --pitch --allow-actions` | `runtime.setViewState` for the fields you name |
| `screenshot --out frame.jpg --allow-actions` | JPEG of the current map via a render target, so a cleared WebGL buffer still has the frame |

From this computer, confirm is enough unless `FOSS_EARTH_AGENT_BRIDGE_ACTIONS=off`. From the LAN, actions also require `FOSS_EARTH_AGENT_BRIDGE_ACTIONS=on`.

## Access

`FOSS_EARTH_AGENT_BRIDGE`:

| Value | Meaning |
| --- | --- |
| `local` (default) | Agent routes accept this computer only. Pages on the LAN can still register, because that is how a phone is inspected from the desktop |
| `lan` | A non-loopback agent must send `Authorization: Bearer` the token printed at startup and stored in `node_modules/.cache/foss-earth-agent-bridge.json` (mode `0600`) |
| `off` | The plugin is not installed |

`X-Forwarded-For` is ignored. There is no CORS header, so another website cannot read the bridge. The bearer is not the page token. The page token is injected into the dev module and is never written next to the bearer. A tab that reconnects after HMR must present the reconnect token from its first hello, so another tab cannot take its id.

A backgrounded or closed tab fails the request after a short timeout instead of hanging. Its row stays until the channel closes and the heartbeat goes stale, then it is removed. Pending requests are dropped with the tab.

## Usage

Start the app as usual (`npm run dev` in `~/gh/foss-earth/app`). In another terminal, from that directory:

```sh
npm run agent:inspect -- clients
npm run agent:inspect -- state
npm run agent:inspect -- settings --changed
npm run agent:inspect -- settings --inspect map.ocean
npm run agent:inspect -- logs --level warning
npm run agent:inspect -- set-setting map.ocean off --allow-actions
npm run agent:inspect -- set-view --lat 44.9778 --lon -93.2650 --zoom 2500 --pitch -35 --allow-actions
npm run agent:inspect -- screenshot --out build/agent-frame.jpg --allow-actions
```

The dev server's self-signed certificate is the CA (`node_modules/.cache/foss-earth-dev-https/cert.pem`). The CLI does not disable TLS checks. If HTTPS is off, it tries `http://127.0.0.1:3600`. `--origin` selects another dev server. A LAN agent also needs `FOSS_EARTH_AGENT_BRIDGE=lan` and the printed bearer (`--token` or `FOSS_EARTH_AGENT_TOKEN`).

Sea and land counts come from the raster runtime's visible tiles (`getOceanTiles`). They are null while Google 3D Tiles or the fallback globe is the active mode. Imagery URLs are not copied; a basemap is id and label only, so a key embedded in a tile template cannot leave with the snapshot.
