# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This project uses [uv](https://docs.astral.sh/uv/) for dependency and environment management.

```bash
# Install dependencies
uv sync

# Run the application (requires all four variables below)
PROVIDER_URL=https://aggregator.example.com/nsi-v2/ConnectionServiceProvider \
  REQUESTER_NSA=urn:ogf:network:example.com:2025:requester-nsa \
  PROVIDER_NSA=urn:ogf:network:example.com:2025:provider-nsa \
  BASE_URL=https://proxy.example.com \
  uv run aggregator-proxy

# Run tests
uv run pytest

# Run a single test
uv run pytest tests/path/to/test_file.py::test_function_name

# Lint
uv run ruff check .

# Format
uv run ruff format .

# Type check
uv run mypy aggregator_proxy

# Build Docker image (VERSION is required; see Versioning)
docker build --build-arg VERSION="$(uvx --from setuptools-scm python -m setuptools_scm)" -t nsi-aggregator-proxy .
```

## Architecture

This is a **FastAPI** application that exposes a simplified REST API on top of an NSI (Network Service Interface) aggregator (e.g. Safnari). Instead of the complex multi-state-machine NSI protocol, it presents a single simplified connection state machine with states: `RESERVING` → `RESERVED` → `ACTIVATING` → `ACTIVATED` → `DEACTIVATING` → back to `RESERVED`, plus `FAILED`, and `TERMINATING` → `TERMINATED`.

### Key design points

- **Async throughout**: uses `httpx.AsyncClient` for outbound calls to the NSI aggregator, FastAPI's async handlers, and uvicorn as the ASGI server.
- **mTLS support**: the `httpx.AsyncClient` (created in `nsi_client.py`) builds its SSL context with `ssl.create_default_context(cafile=CA_FILE)`, so the aggregator's server certificate is always verified. The client certificate is optional and orthogonal: it is loaded only when both `CLIENT_CERT` and `CLIENT_KEY` are set. There is no verification opt-out; a private-CA or self-signed aggregator is reached via `CA_FILE`. A `certificate_file_must_exist` validator in `settings.py` rejects certificate paths that do not exist, so misconfiguration fails at startup instead of silently weakening TLS.
- **Shared clients via app state**: the `httpx.AsyncClient`s are created at startup in the `lifespan` context manager (`main.py`) and stored in `app.state`. `nsi_client` carries this proxy's own certificate and serves both the aggregator and the dds-proxy; `upa_client` carries the aggregator's certificate, is `None` unless uPA queries are configured, and serves only the aggregator's uPAs. Routers take them through the `NsiClient` / `UpaClient` aliases in `dependencies.py`; `get_upa_client` answers 503 itself when it is `None`. The SOAP transport helpers `soap_headers` and `raise_for_status` live in `nsi_client.py`, not in a router, so every router uses the same ones.
- **Structured logging**: all logging goes through `structlog` with a shared pipeline that also captures uvicorn's stdlib logs. `/health` endpoint access logs are suppressed. Configured in `logging_config.py`.
- **Settings**: all configuration is via environment variables (bare names, no prefix), managed by `pydantic-settings` (`settings.py`). The required variables are `PROVIDER_URL`, `REQUESTER_NSA`, `PROVIDER_NSA`, and `BASE_URL`.
- **Trusted-header authentication**: when `PROXY_AUTH_ENABLED=true`, every request to `/reservations`, `/providers`, `/openapi.json`, `/docs`, and `/redoc` must carry identity headers set by the edge proxy. On the portal route, Traefik plus oauth2-proxy lands `X-Auth-Request-Email` and `X-Auth-Request-Groups`. On the mTLS route, the `nsi-auth` validate sidecar lands the configured `MTLS_HEADER` plus `X-Client-DN`. `OIDC_REQUIRED_GROUPS` (a single list of group URNs) gates both surfaces; `check_groups` is a pure set intersection against the parsed `X-Auth-Request-Groups`. `/health` is always unauthenticated. `/nsi/v2/callback` uses a stricter dependency that accepts only the mTLS header (`get_mtls_authenticated_callback`) so browser/OIDC users can't forge async NSI callbacks even if Traefik routing puts them on a path that reaches it. `OIDC_REQUIRED_GROUPS` must be `[]` (not empty string) when no groups are required — pydantic-settings JSON-parses `list[str]` env vars before field validators run.
- **MCP as a local gateway**: when `MCP_ENABLED=true`, an `aggregator_proxy/mcp_server.py` factory builds a `FastMCP.from_fastapi()` sub-app mounted at `MCP_PATH`. Route maps expose only `GET /reservations` and `GET /reservations/{connectionId}`, both as `MCPType.TOOL`; everything else is `MCPType.EXCLUDE`. They are Tools rather than Resources because many MCP clients (e.g. Claude Desktop) only support the tools surface. MCP keeps its own JWT verifier (`fastmcp.JWTVerifier`, configured via the dedicated `MCP_OIDC_*` settings) because MCP access tokens come from a different OIDC provider than the portal IdP. The internal MCP→REST call goes through an httpx event hook (`_forward_user_identity`) that decodes the validated JWT's payload, reads `MCP_OIDC_EMAIL_CLAIM` and `MCP_OIDC_GROUPS_CLAIM`, and sets `X-Auth-Request-Email` + `X-Auth-Request-Groups` on the outgoing request — letting REST trust the same kind of headers as the portal path. `Authorization` is dropped on the internal call. The Settings model validator refuses the combination `PROXY_AUTH_ENABLED=true ∧ MCP_ENABLED=true ∧ MCP_AUTH_ENABLED=false` at startup to prevent unverified JWT claims from being translated into trusted REST headers.

### Module layout

```
aggregator_proxy/
  main.py               # FastAPI app via create_app() factory, lifespan, entry point (run()),
                        #   /health, auth-gated /openapi.json /docs /redoc
  settings.py           # pydantic-settings config (no env prefix); cross-field model
                        #   validator forbids PROXY_AUTH_ENABLED + MCP_ENABLED + !MCP_AUTH_ENABLED
  auth.py               # Trusted-header authentication: get_authenticated_user reads
                        #   X-Auth-Request-Email/Groups (OIDC) or MTLS_HEADER (mTLS);
                        #   get_mtls_authenticated_callback is strict-mTLS-only
  mcp_server.py         # FastMCP factory + _forward_user_identity hook that translates
                        #   the validated MCP JWT into X-Auth-Request-* trusted headers
  models.py             # Pydantic request/response models and ReservationStatus enum.
                        #   P2PS is the shared/response shape; P2PSRequest adds the request-only ero
  reservation_store.py  # In-memory reservation store and pending NSI correlation tracking
  state_mapping.py      # Maps NSI sub-state machines to proxy ReservationStatus
  nsi_client.py         # httpx.AsyncClient factories with mTLS config: create_nsi_client
                        #   (own certificate) and create_upa_client (the aggregator's certificate);
                        #   soap_headers / raise_for_status shared by every SOAP call
  dds_proxy.py          # nsi-dds-proxy /network-service-agents lookup; peered_upas
  dependencies.py       # FastAPI dependencies and the NsiClient / UpaClient aliases
  logging_config.py     # structlog + stdlib unified logging pipeline
  routers/
    reservations.py     # All /reservations endpoints (POST, GET, DELETE, provision, release)
    providers.py        # GET /providers (the peered uPAs) and GET /providers/{nsaId}/reservations
    nsi_callback.py     # POST /nsi/v2/callback — receives async NSI callbacks
  nsi_soap/
    namespaces.py       # Shared NSMAP dict for all NSI CS v2 XML namespaces
    builder.py          # NsiHeader dataclass + build_reserve / build_reserve_commit /
                        #   build_provision / build_release / build_terminate /
                        #   build_query_summary_sync / build_query_notification_sync /
                        #   build_query_recursive (lxml); build_acknowledgment /
                        #   build_soap_fault are the requester-side callback responses
    parser.py           # parse() dispatcher → typed dataclasses for every inbound
                        #   message type; includes ChildSegment (path segment data) and
                        #   QueryRecursiveResult; see module docstring for classification
```

### NSI SOAP layer

The `nsi_soap` package handles the translation between the REST layer and the NSI CS v2 SOAP protocol spoken by the aggregator (e.g. Safnari).

**Building requests** — pass an `NsiHeader` (requester/provider NSA URNs, replyTo URL, auto-generated correlationId) plus operation-specific arguments to the relevant `build_*` function; each returns UTF-8 XML bytes ready to POST.

**Answering callbacks** — `build_acknowledgment(header)` emits the requester-side envelope
(`protocolVersion` = `…cs.v2.requester+soap`, body `<acknowledgment/>`); `build_soap_fault(faultstring)`
emits a SOAP 1.1 Fault. Both are returned from `/nsi/v2/callback` as `text/xml; charset=utf-8`.
`NsiHeader.reply_to` is optional so the acknowledgement can omit it.

**Parsing responses** — call `parse(xml)` on any received SOAP envelope. Both `parse()` and `parse_correlation_id()` accept `XmlInput` (either raw `bytes` or a pre-parsed `etree._Element`), so callers that already have a parsed tree can avoid a redundant `fromstring()`. The function returns one of the typed dataclasses below; use a `match` statement in the caller to handle each case.

| Dataclass | Sync/Async | Trigger |
|---|---|---|
| `ReserveResponse` | Sync | HTTP response to `reserve` |
| `Acknowledgment` | Sync | HTTP response to `provision`, `release`, `terminate` |
| `ReserveConfirmed` | Async callback | Reserve held, proxy must send `reserveCommit` |
| `ReserveFailed` | Async callback | State → FAILED; carries `ServiceException` (errorId + text per GFD.235) |
| `ReserveTimeout` | Async notification | A child's hold expired. Acknowledged; a reserve whose wait runs out reads it back from `queryNotificationSync` as its reason |
| `MessageDeliveryTimeout` | Async notification | The aggregator got no reply from a child. Acknowledged; a wait that runs out reads it back from `queryNotificationSync` as its reason |
| `GenericError` | Async callback | `error`: an operation failed without a state transition; the header correlationId names it |
| `UnsolicitedReply` | Async callback | `reserveAbortConfirmed` and the async `query*Confirmed`, answers to requests this proxy never sends; acknowledged and logged |
| `ReserveCommitConfirmed` | Async callback | State → RESERVED |
| `ReserveCommitFailed` | Async callback | State → FAILED; carries `ServiceException` |
| `ProvisionConfirmed` | Async callback | Awaiting `dataPlaneStateChange` |
| `DataPlaneStateChange` | Async callback | `active=True` → ACTIVATED, `active=False` → RESERVED |
| `ErrorEvent` | Async callback | A provision/release waiting on the data plane → FAILED with the event as `lastError`; also listed by `queryNotificationSync` |
| `ReleaseConfirmed` | Async callback | State → RESERVED |
| `TerminateConfirmed` | Async callback | State → TERMINATED |
| `QueryRecursiveResult` | Async callback | Response to `queryRecursive`; carries `list[QueryReservation]` with `ChildSegment` children including per-segment `ConnectionStates` |
| `SoapFault` | Sync | The provider rejected the operation outright; carries `faultstring` and any `ServiceException` from `<detail>` |

### Current implementation status

`POST /reservations`, `POST /reservations/{connectionId}/provision`, `POST /reservations/{connectionId}/release`, and `DELETE /reservations/{connectionId}` (terminate) are fully implemented. Reserve sends the NSI reserve request, waits for the async `reserveConfirmed` callback, sends `reserveCommit`, and delivers the final status via the caller's `callbackURL`. Provision sends the NSI provision request, waits for `provisionConfirmed`, then waits for `DataPlaneStateChange(active=True)` to transition to ACTIVATED. Release sends the NSI release request, waits for `releaseConfirmed`, then waits for `DataPlaneStateChange(active=False)` to transition back to RESERVED. In both, an `errorEvent` callback during the data-plane wait fails the operation at once with the event as `lastError`. Every wait also ends at once on an `error`; one that runs out names the latest `reserveTimeout` or `messageDeliveryTimeout` raised meanwhile as its reason. Terminate sends the NSI terminate request, transitions to TERMINATING on acceptance, and waits for `terminateConfirmed`; an unconfirmed terminate is sent once more, and the result is TERMINATED only when the aggregator has terminated, otherwise its current status (normally TERMINATING).

**Aggregator state refresh**: Before every operation (except `POST /reservations` which creates a new reservation), the proxy queries the aggregator via `querySummarySync` and maps the NSI sub-state machines to the proxy state, and concurrently calls `queryNotificationSync` (via `asyncio.gather()`) to detect error events (`activateFailed`, `deactivateFailed`, `dataplaneError`, `forcedEnd`) that are not visible in the sub-state machines. This ensures the proxy's state reflects changes made outside the proxy (e.g. PassedEndTime, other NSI clients, error events). On startup, a full `querySummarySync` populates the store. The `requesterNSA` for query requests comes from `settings.requester_nsa`; for operation requests (reserve, commit, provision, release, terminate) it comes from the user-supplied `requesterNSA`. The `providerNSA` from `POST /reservations` is validated against `settings.provider_nsa` and rejected with 400 if they don't match.

**Detail query parameter**: `GET /reservations/{connectionId}` and `GET /reservations` accept a `detail` query parameter (`summary`, `full`, `recursive`) that controls path segment visibility. At `summary` (default) no segment data is returned. At `full`, the `querySummarySync` response's `<children>` elements are parsed into `segments[]` (order, connectionId, providerNSA, STPs, capacity) at no extra cost. At `recursive`, an async `queryRecursive` round-trip to the aggregator returns per-segment connection states mapped to proxy `status`. `detail=recursive` is rejected with 400 on the list endpoint because the async fan-out per reservation is too expensive. Segment data is transient (computed per request, not stored).

**uPA reservations**: `GET /providers/{nsaId}/reservations` sends an unfiltered `querySummarySync` straight to one of the aggregator's uPAs and returns every reservation it holds, whatever the requester, with the raw NSI sub-states (not mapped to the proxy status). The nsi-orchestrator compares this against its own VLAN administration. The request carries the aggregator's NSA id as `requesterNSA` and is sent with the aggregator's client certificate (`UPA_CLIENT_CERT`/`UPA_CLIENT_KEY`), so the uPA needs no new trust relation. The target and its URL come from nsi-dds-proxy's `/network-service-agents`, fetched over `nsi_client` with the proxy's own certificate. `peered_upas` is the single rule for which uPAs may be queried: those with a provider URL that the aggregator's own NSA document lists in `peersWith`, so the aggregator's key is never presented to a URL a caller supplies. `GET /providers` returns that same list (NSA id, provider URL, network ids), so callers such as the nsi-orchestrator take their targets from it instead of re-deriving the rule; it answers 503 when unconfigured, like the query it serves. `DDS_PROXY_URL`, `UPA_CLIENT_CERT` and `UPA_CLIENT_KEY` are all or nothing: a settings validator aborts startup on a partial set, and with none of them the endpoint answers 503.

The state mapping module (`aggregator_proxy/state_mapping.py`) maps NSI sub-state machines to proxy states in priority order: Terminated/PassedEndTime → TERMINATED, Terminating → TERMINATING, Failed lifecycle → FAILED, ReserveTimeout/ReserveFailed/ReserveAborting → FAILED, has_error_event → FAILED, ReserveChecking/ReserveHeld/ReserveCommitting → RESERVING, Released + active → DEACTIVATING, dataPlane active → ACTIVATED, Provisioned → ACTIVATING, otherwise → RESERVED. `derive_status` then refines the transient ones from durable history: RESERVING with a `reserveTimeout` or `messageDeliveryTimeout` notification → FAILED (Safnari keeps the reservation pending forever after either), and the stuck-data-plane rules for ACTIVATING/DEACTIVATING.

### Configuration reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `PROVIDER_URL` | Yes | — | Full URL of the NSI provider endpoint on the aggregator (e.g. `https://safnari.example.com/nsi-v2/ConnectionServiceProvider`) |
| `REQUESTER_NSA` | Yes | — | NSA URN used as requesterNSA in `querySummarySync` requests to the aggregator |
| `PROVIDER_NSA` | Yes | — | NSA URN of the aggregator; used as providerNSA in all outbound SOAP headers and validated against `providerNSA` in `POST /reservations` |
| `BASE_URL` | Yes | — | Externally reachable base URL of this proxy; `/nsi/v2/callback` is appended to form the `replyTo` in outbound SOAP headers |
| `CLIENT_CERT` | No | None | Path to client TLS certificate. Optional; loaded only together with `CLIENT_KEY`. Validated at startup: a missing file aborts startup |
| `CLIENT_KEY` | No | None | Path to client TLS private key. Validated at startup |
| `CA_FILE` | No | None | Path to CA bundle for server verification of the aggregator, the dds-proxy and the uPAs. Unset uses the system trust store; server verification is always on and cannot be disabled. Validated at startup |
| `DDS_PROXY_URL` | No | None | Base URL of the nsi-dds-proxy, queried for the uPAs the aggregator peers with by `GET /providers/{nsaId}/reservations`. Set together with `UPA_CLIENT_CERT` and `UPA_CLIENT_KEY` or not at all |
| `UPA_CLIENT_CERT` | No | None | Path to the aggregator's own client certificate, presented only to its uPAs on `GET /providers/{nsaId}/reservations`. Validated at startup |
| `UPA_CLIENT_KEY` | No | None | Path to the aggregator's private key for `UPA_CLIENT_CERT`. Validated at startup |
| `NSI_TIMEOUT` | No | `180` | Seconds to wait for async NSI callbacks (reserve, commit, provision, release, terminate). Must stay above Safnari's `safnari.async.reply.timeout` (120 s), so its `messageDeliveryTimeout` is raised before the wait runs out and becomes the reason |
| `DATAPLANE_TIMEOUT` | No | `300` | Seconds to wait for `DataPlaneStateChange(active=True)` after provision |
| `LOG_LEVEL` | No | `INFO` | Log level |
| `HOST` | No | `0.0.0.0` | Bind host |
| `PORT` | No | `8080` | Bind port |
| `ROOT_PATH` | No | _(empty)_ | External path prefix the edge strips (e.g. `/aggregator-proxy`). Used only to build the `/docs`, `/redoc` and `/openapi.json` URLs; it is **not** passed to `FastAPI(root_path=...)` |
| `PROXY_AUTH_ENABLED` | No | `false` | Enable authentication on `/reservations`, `/openapi.json`, `/docs`, and `/redoc`. `/health` stays unauthenticated. |
| `MTLS_HEADER` | No | _(empty)_ | Header name that nsi-auth sets on successful mTLS validation (e.g. `X-Auth-Method`). When set and auth is enabled, the presence of this header counts as mTLS authentication; `X-Client-DN` is logged for audit. |
| `OIDC_REQUIRED_GROUPS` | No | `[]` | Groups required for access (JSON array or comma-separated). Single list gates both the portal path and (when MCP is enabled) MCP-mediated calls, so it must include URNs from both providers. |
| `MCP_ENABLED` | No | `false` | Mount the MCP sub-app at `MCP_PATH`. Off by default; opt-in. |
| `MCP_PATH` | No | `/mcp` | Mount path for the MCP sub-app. Must start with `/` and not end with `/`; validated at startup. |
| `MCP_AUTH_ENABLED` | No | `false` | Validate incoming MCP JWTs via `fastmcp.JWTVerifier`. **Must be `true`** when `PROXY_AUTH_ENABLED=true` and `MCP_ENABLED=true`; the Settings model validator refuses the unsafe combination at startup to prevent the claim-translation hook from forwarding unverified claims as trusted headers. |
| `MCP_OIDC_JWKS_URI` | No | _(empty)_ | JWKS URI for the MCP OIDC provider (separate IdP from the portal). |
| `MCP_OIDC_ISSUER` | No | _(empty)_ | Expected `iss` claim for MCP-issued JWTs. |
| `MCP_OIDC_AUDIENCE` | No | _(empty)_ | Expected `aud` claim for MCP-issued JWTs. |
| `MCP_OIDC_EMAIL_CLAIM` | No | `email` | Claim name read from the MCP JWT and forwarded as `X-Auth-Request-Email` on the internal MCP→REST call. |
| `MCP_OIDC_GROUPS_CLAIM` | No | `groups` | Claim name read from the MCP JWT and forwarded as `X-Auth-Request-Groups` on the internal MCP→REST call. |

### Non-obvious invariants

- **Do NOT set `FastAPI(root_path=...)`** — same rule as nsi-mgmt-info and nsi-aura. `ROOT_PATH` is applied as an explicit string prefix when building the `/docs`, `/redoc` and `/openapi.json` URLs, nothing more. FastAPI stamps `scope["root_path"]` on every request and `Mount.matches` then sets the sub-app's `root_path` to `root_path + matched_path`; when the edge strips the prefix (or the caller never had one) it is counted twice in `root_path` while never appearing in `path`, Starlette's `if not path.startswith(root_path): return path` guard fires twice, and the mount never strips its own prefix — so every request into the MCP sub-app 404s. Ordinary routes take the same guard harmlessly, which is why `/reservations` kept working and the pod stayed ready during the incident that motivated this. nsi-mgmt-info and nsi-aura hit the identical bug with `StaticFiles`.
- **Do not derive the prefix from a request header.** `get_swagger_ui_html` interpolates `openapi_url` into a `<script>` block with a bare f-string and does not escape it (`_html_safe_json` is applied to its other parameters but not this one), so a client-settable value there is an XSS sink on the portal origin. The prefix must stay operator configuration.

- **A SOAP Fault must be parsed, not fall through**: `parse()` has an explicit `case "Fault"`. Before
  it did, a provider rejection hit the catch-all `raise ValueError(f"Unknown NSI operation: …")` and
  surfaced as a 502 naming only the type, with the actual reason discarded — which made a stuck
  multi-domain teardown in dev take far longer to diagnose than it should have. Two namespace traps:
  SOAP 1.1 leaves `faultstring`/`detail` **unqualified** even though `Fault` itself is in the envelope
  namespace, and aggregators disagree on whether they qualify `serviceException` inside `<detail>`, so
  it is matched with `{*}`. Note the fault body is only logged at DEBUG, so at the default `LOG_LEVEL`
  the 502 detail is the only place the reason appears — keep `_sync_failure_detail` reporting it.
- **Every `/nsi/v2/callback` response needs a SOAP body**: success, parse errors and auth rejections
  alike. Safnari parses the response to an async callback as SOAP; a body-less `Response(status_code=…)`
  gives it `SAXParseException … Premature end of file` at line 1 column 1, so it records the delivery
  as failed and reports `00503 Failed message delivery to peer NSA` even though the proxy processed
  the callback (observed in dev for `ReleaseConfirmed` and `DataPlaneStateChange`, issue #117). The
  auth path is covered by the `HTTPException` handler in `main.py`, which routes only this path to
  `soap_fault_response` and delegates everything else to FastAPI's JSON handler — the REST endpoints
  must keep returning JSON.
- **Register pending future before sending SOAP**: in every operation that awaits an async callback (reserve, commit, provision, release, terminate, queryRecursive), the future is registered *before* the outbound SOAP POST, with `with store.pending(correlation_id) as future:`. If the future were registered after, the callback could arrive and be dropped before the future exists. The block drops the future again if the send raises anything, so a failed send leaves nothing registered; once it has finished the caller owns the future, and a failure before the background task takes over is not covered.
- **An operation's acknowledgement that does not parse is a 502** (`_send_sync`, which also checks the answer's type), like any other unexpected answer. The reserveCommit answer is not parsed at all, and the query calls' parsers are not guarded (an unparseable answer there is a 500). A send whose answer is lost or garbled may still have been accepted by the aggregator: the proxy then has no task waiting for its callback, and a retry that finds the reservation in flight assumes one.
- **The ERO is request-only, and that asymmetry is deliberate**: `P2PS` (response) and `P2PSRequest` (which adds `ero`) are *siblings* over `P2PSBase`, not parent and child, so passing a request where a response is expected is a mypy error rather than a silent leak into every GET, the callback payload and the MCP tool schemas. The aggregator answers with its own *resolved* route, so echoing the request's ero back under the same name would be misleading. `_response_p2ps` is the one place that converts.
- **STP validation is the `Stp` annotated type** (`Annotated[str, AfterValidator(_check_stp)]`), not a `@field_validator`. It applies per item, so `list[Stp]` validates each ERO member; a plain field validator would be handed the whole list and raise `TypeError`, which pydantic does not convert into a 422.
- **The p2ps `<ero>` elements are unqualified**: neither the p2p nor the types XSD declares `elementFormDefault`, so `ero`/`orderedSTP`/`stp` carry no namespace, and the XSD sequence puts `ero` directly after `destSTP`. `test_schema_validation.py` alone will *not* catch a namespace mistake — `P2PServiceBaseType` ends with `<xsd:any namespace="##other" processContents="lax"/>`, so an ero built in the types namespace validates clean and is then silently dropped by safnari. `test_builders.py` asserts the bare tag names for that reason.
- **`DataPlaneStateChange` and `ErrorEvent` dual resolution**: the callback router resolves these notifications via *both* `resolve_pending(correlation_id, ...)` and `resolve_pending_by_connection(connection_id, ...)`. The aggregator sends notifications with its own self-generated correlationId (not the correlationId used in the provision/release request), so the operation background tasks register a connection-keyed future (`register_pending_by_connection`) that `_await_dataplane_change` loops on.
- **An `errorEvent` callback must be parsed, and must end the data-plane wait**: before `parse()` had `case "errorEvent"`, Safnari's push of a child's `activateFailed` hit the catch-all `ValueError` and was rejected with a SOAP Fault. The provision then sat out the full `DATAPLANE_TIMEOUT` and reported `no DataPlaneStateChange(active=True) received within timeout`, while the real cause (a SuPA that could not reach its device) was only visible in Safnari (ANA, 2026-10-06). `_dataplane_failure` fails at once on any `ErrorEvent`, matching the state mapping's `has_error_event → FAILED`. On timeout it reads `queryNotificationSync` before falling back to the generic message. Any error event found then belongs to this wait, because an operation is only sent from a status that error events would have made `FAILED`.
- **`lastError` shows the leaves of the exception tree**: Safnari wraps a child's `serviceException` in its own (`nsaId` = the aggregator, the child's as `childException`). `_format_error_event` follows `child_exceptions` to the leaves, so `lastError` names the provider that actually failed.
- **Reservation store is in-memory only**: there is no database. On restart the store is repopulated from `querySummarySync` at startup, but in-flight `asyncio.Future` objects and pending correlation tracking are lost. Any operation that was waiting for a callback when the process restarted will never complete.
- **Operations are idempotent on retry**: a caller may re-send an operation after a lost callback (the requester re-fires it; see nsi-orchestrator's `callback_step` timeout). `create_reservation` dedups on `globalReservationId` (querying the aggregator, so it survives a restart) and returns the existing `connectionId` instead of a duplicate. provision/release/terminate replace the binary 409 guard with a three-way match on the refreshed status: normal pre-state sends; in-flight state returns 202 and lets the running task deliver; already-in-target-state re-delivers; anything else is 409.
- **Terminate accepts `RESERVING` only when no reserve task of ours is running**: a reserve whose
  child never answers stays `ReserveChecking` at the aggregator, so the refreshed status is
  `RESERVING`, while our reserve task has already timed out and reported `FAILED`. Refusing it left
  the requester no way to clean up. `ReservationStore` tracks running reserve and terminate tasks
  (`task_started(Operation.…, id)` before the task is spawned, `task_finished` in its `finally`).
  Terminate also releases it at once when starting fails, whatever the error: a mark left set blocks
  every later terminate.
  While a reserve runs, terminate answers 409 and does not adopt its `callbackURL`, so the reserve
  result goes where it was asked; only a connection the aggregator already terminated is re-delivered
  to the terminate's `callbackURL`. After a restart nothing is in flight, so a `RESERVING`
  reservation is terminable. Safnari accepts terminate while reserving once it has child connection
  ids. A retried reserve never reuses a TERMINATING or TERMINATED reservation.
- **TERMINATED means the aggregator terminated**: before TERMINATING existed, a terminate that
  timed out was reported TERMINATED, so a requester could close a connection the aggregator still
  held (a child whose terminateConfirmed never reached the aggregator). `_complete_terminate`
  reports TERMINATED only on `terminateConfirmed` or a refreshed lifecycle of Terminated. An
  unconfirmed terminate is sent once more, unless the aggregator terminated meanwhile (a refresh that
  fails, or answers something unparseable, counts as not terminated), then the refreshed status is
  reported (normally TERMINATING, also when the refresh fails), with the reason in `lastError`.
- **The one re-send settles a lost child confirmation**: Safnari resends terminate only to the
  children still terminating, and counts a child that refuses it because it holds nothing (00203,
  or 00201 with lifecycleState Terminated, matched case-insensitively; SuPA sends `TERMINATED`) as
  terminated. SuPA refuses synchronously, on the same HTTP exchange, so this works even while the
  child's own callbacks to Safnari are broken. Safnari up to 3.3.1 fails an assert when a late reply
  to the first terminate arrives after the re-send; fixed in nsi-safnari `e529aa5`.
- **Terminate is retried in TERMINATING, but never twice at once**: the match accepts `TERMINATING`
  and `RESERVING`. While a terminate of ours runs another one is not sent: it answers 202, and its
  `callbackURL`, if any, is added to `Reservation.extra_callback_urls`, so the running terminate's
  result goes to every caller, also one that arrives while the result is being delivered (the
  terminate stays in flight until the list is empty). Otherwise a retry would steal the first one's
  callback and double the resends. `callbackURL` is optional on terminate, so a caller can re-send
  one without an open callback and read the result, `lastError` included, with GET: a refreshed
  TERMINATING carries the latest messageDeliveryTimeout, also after a restart.
- **`reserveTimeout` and `messageDeliveryTimeout` end no wait**: Safnari sends both with a new
  correlationId of its own (`messageDeliveryTimeout`'s body carries the child request's), in either
  order, and a reserve's pair can arrive after a later operation was sent. Nothing ties one to a
  particular operation reliably, so the callback endpoint only acknowledges and logs them. A wait that
  runs out (`_await_reply`) reads them back from queryNotificationSync and reports the latest raised
  since it began (`_CLOCK_SKEW` allows for the aggregator's clock) as its reason. A failure is so
  reported after `NSI_TIMEOUT` rather than Safnari's 120 s; ending waits early needed routing rules
  that could still credit an earlier operation's notification to a later one.
- **Every requester operation in the WSDL is dispatched**: `test_every_requester_operation_is_dispatched`
  reads `docs/schemas/ogf_nsi_connection_requester_v2_0.wsdl`; an operation that falls through to
  "Unknown NSI operation" is answered with a 400 and lost.
- **Every callback delivery retries on 409**: an orchestrator-core requester only reaches `AWAITING_CALLBACK` after its action step has returned and been committed, and answers 409 until then. A result that settles fast (terminating a FAILED reservation confirms in tens of milliseconds) or an idempotent re-delivery lands in that window, so `_send_callback` retries 409s (`_CALLBACK_ATTEMPTS` × `_CALLBACK_RETRY_DELAY_SECONDS`, about 12 s). It must always run in a background task: the idempotent paths spawn it so the 202 returns first, and the `_complete_*` tasks already are one. Do **not** await it inline in an endpoint.

### Testing

Tests use `pytest-asyncio` in `auto` mode (all async test functions run automatically). Outbound HTTP calls are mocked with `pytest-httpx` (`respx`-style). The `tests/conftest.py` provides shared helpers:

- `build_query_summary_sync_response(connection_id, correlation_id, ...)` — SOAP `querySummarySyncConfirmed` response
- `build_query_notification_sync_response(correlation_id, *error_events)` — SOAP `queryNotificationSyncConfirmed` response
- `build_error_event_xml(...)` — `<errorEvent>` XML fragment
- `build_reserve_timeout_xml(...)` / `build_message_delivery_timeout_xml(...)` — notification fragments for `queryNotificationSyncConfirmed`
- `build_child_xml(...)` / `build_connection_states_xml(...)` — child segment XML fragments
- `build_query_summary_sync_response_with_children(...)` / `build_query_recursive_confirmed_response(...)` — responses with path children
- `build_soap_envelope(body_xml, correlation_id)` — wraps any body XML in a full SOAP envelope
- `build_acknowledgment_xml(correlation_id)` — NSI acknowledgment response
- `get_pending_correlation_id(store)` — extract the single pending correlationId from a store (asserts exactly one)
- `make_reservation(...)` — build a `Reservation` with sensible defaults
- `store` fixture — fresh `ReservationStore` per test

`tests/fixtures/safnari_child_never_replies.json` holds the messages Safnari sends a requester when a
child acknowledges requests but never replies, for reserves with and without a later terminate and
in both notification orders, in Safnari's exact format with synthetic NSA ids, connection ids and
timestamps. `test_replay_child_never_replies.py` replays them. This repo is public: keep every
fixture synthetic.

`test_unparseable_answer.py` feeds every operation an acknowledgement that does not parse, and expects
a 502 with nothing left registered.

### Local env file

`aggregator_proxy.env` in the repo root can hold bare `KEY=VALUE` lines (e.g. `PROVIDER_URL=…`, `PROXY_AUTH_ENABLED=true`). Environment variables take precedence. The file is read automatically on startup if present in the working directory.

### Versioning

The version is the git tag; never edit it. `pyproject.toml` is `dynamic = ["version"]` with
setuptools-scm, so a tag builds `0.4.4` and any other commit builds `0.4.5.dev<n>+g<sha>`. The
container build has no `.git`, so `container.yml` resolves the version on the runner and passes
`--build-arg VERSION`, which the `Dockerfile` exports as
`SETUPTOOLS_SCM_PRETEND_VERSION_FOR_AGGREGATOR_PROXY`. Omitting it fails the build by design.
`uv.lock` records the project as `(dynamic)` and so does not churn per commit.

### Dependency cooldown

`exclude-newer = "8 days"` in `pyproject.toml` and `minimumReleaseAge` in `.github/renovate.json`
must stay equal. uv enforces the cooldown on indirect dependencies, which Renovate cannot. An urgent
fix younger than that needs a temporary `exclude-newer-package = { <pkg> = false }`. Lock file
maintenance sets `minimumReleaseAge` to `null`: it has no release timestamp, so Renovate would keep
`renovate/stability-days` pending forever and never automerge it.

### Code style

- Line length: 120 characters
- Docstrings: Google convention
- All functions must be fully type-annotated (mypy strict mode)
- Linter: ruff with rules A, B, C4, D, E, F, G, I, ISC, S, T20, W enabled

## Outside contributions

Outside contributions follow `CONTRIBUTING.md`. An agent working for an outside contributor must
not open a pull request, issue or comment without that person's approval.
