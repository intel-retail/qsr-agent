# Configuration

## How Settings Are Applied

Edit `.env.example` in the repository root. Every `make up` copies it to `.env`,
so changes made directly to `.env` are overwritten.

| What you changed | Apply with |
| --- | --- |
| `.env.example` | `make up` |
| `agent-config/hermes/*.yaml` or `qsr-skills/` | `make restart` |

`make restart` restarts the agent with its current settings. It does not apply
`.env.example` changes, including service URLs; use `make up` for those.

## Settings You Must Change

| Where | Setting | Why |
| --- | --- | --- |
| Agent `.env.example` | Service URLs, for example `QSR_KIOSK_MCP_URL` | Empty means the agent has no data from that service |
| Agent `.env.example` | `QSR_EXTRA_NO_PROXY` (behind a proxy) | Lists the service hosts so the agent reaches them directly |
| Agent `.env.example` | `MODEL_ROOT`, `MODEL_ID` (if not the defaults) | Must point at a downloaded model, or `make up` stops |
| Each service host | Agent event URL and store ID | Without them the service sends no events, or they are rejected |
| Every host | NTP time synchronization | A clock two minutes off makes every decision for that host's events fail |

See [Connect Store Services](#connect-store-services) and
[Send Events From Store Systems](#send-events-from-store-systems).

## Main Settings

| Variable | Default | Description |
| --- | --- | --- |
| `MODEL_ROOT` | `./models` | Host directory that holds downloaded models |
| `MODEL_ID` | `OpenVINO/Qwen3-30B-A3B-Instruct-2507-int4-ov` | Model served by the OpenVINO™ Model Server. Use an OpenVINO™ model with tool-calling support, for example `OpenVINO/Qwen3-8B-int4-ov`. After changing it, run `make download-models` and `make up` |
| `QSR_UI_HOST` | `0.0.0.0` | Interface the operator UI listens on. Use `127.0.0.1` for local-only access |
| `QSR_UI_PORT` | `8600` | Operator UI port |
| `OVMS_PORT` | `4444` | Host port for the model server API (loopback only) |
| `OVMS_IMAGE` | `openvino/model_server:2026.2-gpu@sha256:…` | Model server image for `make up`, pinned by digest. The host install (`scripts/setup.sh`) uses the image agent-harness-install recommends unless `HARNESS_OVMS_IMAGE` is set |
| `COMPOSE_PROFILES` | empty | Set to `router` to also run the Inference Router container in front of the model server (the host install always runs it). Set `QSR_MODEL_BASE_URL=http://inference-router:8000/v1` with it |
| `QSR_MODEL_BASE_URL` | `http://ovms:8000/v3` | Endpoint the agent runtime sends model requests to |
| `WEATHER_PORT` | `8090` | Host port for the weather service (loopback only) |
| `HERMES_TIMEOUT` | `300` | Seconds to wait for one agent answer |
| `QSR_EXTRA_NO_PROXY` | empty | Comma-separated LAN hosts the agent must reach without the proxy |

## Image Source

| Variable | Default | Description |
| --- | --- | --- |
| `REGISTRY` | `true` | `true` pulls the published image; `false` builds it locally |
| `REGISTRY_URL` | `intel/` | Registry and namespace prefix |
| `TAG` | `latest` | Image tag |

```bash
make up                                            # pull intel/qsr-agent:latest
make up REGISTRY_URL=myreg.io/team/ TAG=2026.2.0   # custom registry and tag
```

To build locally, see [Build from Source](./build-from-source.md).

## Weather

By default the weather service is a simulator that you control with
`make weather`. To report live conditions for the store location instead, add
these lines to `.env.example`:

```bash
WEATHER_BACKEND=open-meteo
WEATHER_LATITUDE=12.97
WEATHER_LONGITUDE=77.59
WEATHER_LOCATION_NAME=My Restaurant
WEATHER_STORE_ID=qsr-001
```

> [!IMPORTANT]
> Open-Meteo's free API is for non-commercial use. Commercial deployments need a
  paid key or a self-hosted instance.

## Connect Store Services

Store systems connect to the agent as MCP services. They are listed in
`agent-config/hermes/remote-mcp.example.yaml`. Each entry needs a URL that the
agent container can reach:

```yaml
mcp_servers:
  your-service:
    url: https://your-service.example.internal/mcp
    transport: streamable-http
    enabled: true
    connect_timeout: 15
    timeout: 120
    headers:
      Authorization: Bearer ${YOUR_SERVICE_MCP_TOKEN}
```

- **Same machine:** use `host.docker.internal` instead of `127.0.0.1`. Inside
  the container, `127.0.0.1` refers to the container itself.
- **Another machine:** use its IP address or DNS name. If a proxy is set, add
  the host to `QSR_EXTRA_NO_PROXY`.
- **Disable a service:** set `enabled: false`.

With `make up`, each `${VARIABLE}` in an entry, such as a URL or token, is read
from `.env.example`. To use a variable of your own, add it there and run
`make up`. A variable that is not set is empty: a service with an empty URL is
not registered, and an empty token makes the connection fail.

The preconfigured entries read their URLs from `.env.example`. Leave a URL
empty to skip that service. After changing a URL, run `make up`:

| Service | Purpose | Setting |
| --- | --- | --- |
| `weather` | Store-location weather | `QSR_WEATHER_MCP_URL` |
| `suspicious-activity` | Kitchen food-safety events | `QSR_SAD_MCP_URL` |
| `loss-prevention` | Self-checkout loss events | `QSR_LP_MCP_URL` |
| `order-accuracy-take-away` | Take-away order accuracy | `QSR_ORDER_ACCURACY_TAKE_AWAY_MCP_URL` |
| `order-accuracy-dine-in` | Dine-in order accuracy | `QSR_ORDER_ACCURACY_DINE_IN_MCP_URL` |
| `kiosk` | Queue, menu, and kiosk settings | `QSR_KIOSK_MCP_URL` |
| `digital-signage` | In-store advertising | `QSR_DIGITAL_SIGNAGE_MCP_URL` |
| `store-activity-service` | Café-day orders, customers, and queue | `EDGEMART_SIM_MCP_URL` |
| `table-occupancy-service` | Table occupancy and cleaning | `EDGEMART_TABLE_SIM_MCP_URL` |
| `footfall-service` | Zone footfall and busy hours | `EDGEMART_FOOTFALL_SIM_MCP_URL` |

Services that are not running appear as unavailable in **Connected apps**. The
agent keeps working with the services it can reach.

After editing `agent-config/hermes/remote-mcp.example.yaml`, run
`make restart`. Self-signed HTTPS certificates on service endpoints are trusted
automatically each time the agent starts. If a service regenerates its
certificate, run `make restart`.

### Remote Services on a Host Install

`scripts/setup.sh` does for the host install what the container does at start:

- **Proxy bypass.** The host of every reachable service is added to `NO_PROXY`
  and `no_proxy` in `~/.hermes/.env`, together with loopback, your shell's
  `NO_PROXY`, `QSR_EXTRA_NO_PROXY` (export it before running `setup.sh`), and
  any entries already in that file. Hermes then reaches the service directly,
  the same way the setup reachability check does.
- **Self-signed HTTPS certificates.** `setup.sh` logs the SHA-256 fingerprint of
  the certificate each reachable HTTPS service presents but does not trust it.
  Compare the fingerprint with the service's certificate, then rerun with
  `QSR_TRUST_REMOTE_CERTS=1 scripts/setup.sh` to trust the current certificates.
  `setup.sh` writes them, with the system CAs, to
  `~/.hermes/remote-mcp-ca-bundle.pem`, sets `SSL_CERT_FILE` to that file in
  `~/.hermes/.env`, and starts the operator UI with it. This trusts whatever
  certificate the service presents at that moment, so use it on a trusted
  network only. An `SSL_CERT_FILE` you already set in `~/.hermes/.env` for
  another bundle is left alone, and then you must add the service certificate
  to that bundle yourself.

The operator UI restarts when either file changes. If a service regenerates its
certificate (some do on every restart), tools from that service fail with
`CERTIFICATE_VERIFY_FAILED` until you rerun `QSR_TRUST_REMOTE_CERTS=1 scripts/setup.sh`.

## Send Events From Store Systems

Store systems send events to the agent with an HTTP `POST` to
`http://<agent-host>:8600/autonomy/events`. See the
[API Reference](../api-reference.md#post-autonomyevents) for the event format.
On each service host:

- Set the service's event URL to the agent's `/autonomy/events` endpoint.
- Set the store ID to the agent's `QSR_RESTAURANT_ID` (default `qsr-001`), or
  the agent rejects the events.
- Behind a proxy, let the service reach the agent host directly.
- Send only events that may need a decision. Each event costs a model run and
  an operator review.

To check the connection, run `curl -s http://localhost:8600/status?force=1`:
every connected service is listed with `"ok": true`. Ask a question about the
service in **Operator Chat**, then send an event from the service and confirm
it appears in **Autonomy Decisions**.

### Operating Notes

- **Restarts:** after restarting a service, run `make restart` so the agent
  reconnects.
- **Clocks:** keep the agent and service hosts synchronized (NTP). The agent
  refuses to act on a service snapshot more than 120 seconds old, so a host
  whose clock is behind makes every decision for its events fail with a
  clock-skew error.
- **Security:** `/autonomy/events` has no authentication. Keep it on the store
  network or behind an authenticating proxy.

## Proxy

Export proxy variables in the shell before `make up`. They are passed to image
builds and containers:

```bash
export http_proxy=http://proxy.example.com:8080
export https_proxy=$http_proxy
export no_proxy=localhost,127.0.0.1,::1
```

If your proxy intercepts TLS, configure the system or Docker daemon to trust
the organization's CA. Do not disable TLS verification.

## Secure Network Access

The operator UI has no built-in login. Anyone who can reach port 8600 can chat
with the agent and approve actions. For any deployment beyond a lab:

- Set `QSR_UI_HOST=127.0.0.1` and reach the UI through an SSH tunnel or an
  authenticating reverse proxy:

  ```bash
  ssh -L 8600:127.0.0.1:8600 user@agent-host
  ```

- Restrict port 8600 to the store network and the systems that send events.
- Use HTTPS and authentication (a bearer token or mTLS) on every remote store
  service.

---

[Back to Get Started](../get-started.md)
