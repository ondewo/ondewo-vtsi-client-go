# Release History

*****************

## Release ONDEWO VTSI Go Client 9.8.0

### Improvements

* Tracking API Version [9.8.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.8.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.7.0

### Improvements

* Tracking API Version [9.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.7.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every speech-to-speech and SIP setting that changes
  how a call behaves is settable per call through `CommonServicesConfig`. Every new scalar is `optional`: left unset
  it keeps the deployment's setting, a set value wins over it. New fields: `InterruptionHandlingConfig` 10-15,
  `TurnDetectionConfig` 16-20, `ResponseTimingConfig` 6-9, `NluVtsiConfig` 11-13,
  `S2tVtsiConfig.failure_sip_trigger = 3`, `DtmfConfig` 5-6, the new `BotTransferConfig`
  (`VoiceInteractionConfig.bot_transfer_config = 7`) and the new `SipVtsiConfig`
  (`CommonServicesConfig.sip_vtsi_config = 6`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.dialed_number = 30` (output only): the inbound
  number a carrier-trunk caller dialled.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The AI Teams push backlog
  `NluVtsiConfig.ai_teams_push_max_age_seconds = 14` (default 30 s) and `ai_teams_push_max_spoken = 15` (default 2),
  `0` switching each off; `T2sVtsiConfig.synthesize_timeout_seconds = 4` and `cache_retention = 5`;
  `ResponseTimingConfig.nlu_call_stream_turn_timeout_seconds = 10` and `nlu_call_stream_turn_quiet_seconds = 11`; and
  `CommonServicesConfig.max_call_duration_seconds = 7`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Documented: the dictation hold of ondewo-csi is on by
  default only for a turn whose NLU answer asks for a value (`DictationConfig.hold_enabled` unset), and
  `expected_input_enabled` defaults to `true`.

### Improvements

* Tracking API Version [9.6.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.6.0)
  ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) ). Field names are the proto names; the accessors
  follow each language's naming.

*****************

## Release ONDEWO VTSI Go Client 9.5.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Offline-token start-up, as the python ondewo-vtsi-client 9.5.2 has it: the client config accepts a Keycloak *offline* refresh token (`RefreshToken`) instead of a password. The token provider then starts with one `grant_type=refresh_token` exchange, auto-refreshes exactly as on the password path and never sends a password grant, not even as a fallback for a refused token.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak config needs a password OR a refresh token; when both are set the token wins. The token is redacted from every rendering of the config like the password, and it takes part (hashed) in the key of the shared-provider registry, so two configs of different tenants never share a provider. The `token_expiration_in_s` window is armed on both paths.

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: a failed refresh no longer ends the background refresh; it survives every failure and retries with one full-jitter backoff (5 s doubling up to 300 s) that the background refresh and the per-call path share, and a success resets it. Concurrent callers share one in-flight refresh. A still-valid token keeps being served while its refresh fails; only an EXPIRED token raises.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every token failure is a `KeycloakAuthenticationError` with the cause kept: a network error, a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` and a non-numeric `expires_in`. A malformed response changes no provider state, and a token response without an `access_token` is reported by its field names only, never by its values. A password login whose response carries no `refresh_token` is accepted, as in the python SDK.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The token-endpoint request timeout is 10 s, and quoted Keycloak error bodies are cut at 500 characters.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Behaviour aligned with the python SDK and every other ONDEWO client SDK, pinned by the shared cross-SDK test catalogue (T01-T62) and its edge cases.
* Tracking API Version [9.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.5.0

### Improvements

* Tracking API Version [9.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )
* Generated with ondewo-proto-compiler 5.17.0; runtime floors: `google.golang.org/grpc` v1.85.0, `google.golang.org/protobuf` v1.36.12, `go 1.26.0`.

*****************

## Release ONDEWO VTSI Go Client 9.3.0

### Improvements

* Tracking API Version [9.3.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.3.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.2.0

### Improvements

* Tracking API Version [9.2.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.2.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.1.0

### Improvements

* Tracking API Version [9.1.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.1.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Go Client 9.0.0

### Breaking changes

* Generated from [ONDEWO VTSI API 9.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.0.0)
  (was 8.7.0), a major release: binary wire-compatible in both directions, source-breaking.
* **The module path is now `github.com/ondewo/ondewo-vtsi-client-go/v9`** (was `/v8`), as Go
  requires for a new major version. Migration: `go get github.com/ondewo/ondewo-vtsi-client-go/v9@v9.0.0`
  and replace `ondewo-vtsi-client-go/v8/` with `ondewo-vtsi-client-go/v9/` in every import. The `/v8`
  module stays published and can be used side by side.
* `AsteriskConfigsFiles.sip_conf_file_string` is renamed to `pjsip_conf_file_string` (field number 1
  and type unchanged). Migration: `SipConfFileString` -> `PjsipConfFileString`,
  `GetSipConfFileString()` -> `GetPjsipConfFileString()`; the protojson key moves from
  `sipConfFileString` to `pjsipConfFileString`.
* Eleven scalars of `ondewo/vtsi/calls.proto` gained `optional`, so their Go fields are pointers now:
  `InterruptionHandlingConfig.TranscribeOnDisabledInterruptions`,
  `TurnDetectionConfig.TurnDetectionSystemPrompt` / `TurnDetectionUserPrompt`,
  `AudioObjectStorageConfig.ActivateAudioObjectStorage`,
  `AudioObjectStorageServicesActivationConfig.ActivateS2T` / `ActivateT2S`,
  `MessageBrokerConfig.ActivateMessageBroker` and
  `MessageBrokerServicesActivationConfig.ActivateS2T` / `ActivateNlu` / `ActivateT2S` / `ActivateSip`.
  Migration: assign `proto.Bool(...)` / `proto.String(...)` instead of a plain value; the `Get...()`
  accessors keep returning the plain value (the default when unset). An explicitly set default is now
  transmitted, which an 8.x client could not express.

### New Features

* New services, each with its generated `New<Service>Client` in `api/ondewo/vtsi/`:
  * `ondewo.vtsi.Softphones` (`softphones.proto`): SIP accounts for humans using a softphone, with
    their own credentials and client certificates, and their provisioning data.
  * `ondewo.vtsi.Campaigns` (`campaigns.proto`): named sets of outbound calls run with at most
    `max_parallel_calls` at a time; create/get/update/delete/list, statistics, start/stop/hard
    stop/resume and the `StreamCampaignStatus` stream.
  * `ondewo.vtsi.Events` (`events.proto`): VTSI event subscriptions, webhooks (incl. `TestWebhook`)
    and the `SubscribeVtsiEvents` stream over the new `VtsiEvent` enum.
* New `Calls` RPCs: `AddCallersToCampaign`, `AddScheduledCallersToCampaign`, the status streams
  `StreamCallerStatus`, `StreamListenerStatus`, `StreamScheduledCallerStatus`, and call control
  `InviteToCall`, `RemoveCallParticipant`, `SetCallMediaControl`, `StreamCallAudio`,
  `ListenCallAudio`.
* `calls.proto`: answering machine detection config for pooled persistent callers
  (`AnsweringMachineDetectionConfig`, `AmdAction`, `AmdSensitivity`), `Call.redial_recommended` /
  `redial_reason`, call participants, media control state, last transfer and `sip_call_id` on
  `Call`, typed transfers (`CallTarget`, `TransferMode`), and `idempotency_key` on the five
  batch-creating `Calls` requests.
* `projects.proto`: `AsteriskConfigsVariables` gained the SIP trunk transport
  (`sip_trunk_transport`, `sip_trunk_source_cidr`), carrier TLS verification
  (`sip_trunk_ca_certificates_pem`, `sip_trunk_verify_server`) and `softphone_permit_cidrs`.
* The vendored SIP API moves to 5.5.0 (answering machine detection, call identity, call media
  control, live call audio, truthful transfers); see the ONDEWO SIP Go Client 5.5.0 release. The
  vendored NLU, QA, S2T and T2S protos are unchanged.
* See the [ONDEWO VTSI API 9.0.0 release notes](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.0.0)
  for the server behaviour behind each change (rolling-update caveats, permissions of
  `TransferCall`, secrets returned once by `Softphones`).

### Improvements

* The stubs are generated by version 5.15.5 of the
  [ONDEWO Proto Compiler](https://github.com/ondewo/ondewo-proto-compiler) (was 5.15.2).
* `tests/api_surface_test.go` wires the three new services into the service, constructor and RPC
  tables (26 services, 28 protos; the unary sweep now calls 450 generated stubs over the wire), pins
  the new `Calls` and `Sip` RPCs, and adds tests for the `pjsip_conf_file_string` rename (8.x bytes
  still parse) and for explicit presence on a formerly plain scalar.

*****************

## Release ONDEWO VTSI Go Client 8.7.1

### New Features

* `client.NewChannel(cfg client.Config, opts ...grpc.DialOption)` opens the gRPC connection for
  plaintext, TLS or mutual TLS, following the TLS contract of the python SDKs
  (`ondewo-client-utils` 4.1.1), so one set of certificates works with every ONDEWO client.
  `client.Config` carries `Host`, `Port`, `Insecure`, an optional `Logger` and the PEM **content**
  (never a file path) of the CA (`GrpcCert`, empty = system roots) and of an optional client
  identity (`GrpcClientCert` / `GrpcClientKey`).
* Refused with an error before gRPC sees them: half a client identity, a certificate and key that
  do not form a pair, a `GrpcCert` that holds no PEM certificate (typically a path), and
  `Insecure: true` combined with a client identity. No error message contains a PEM, a key or the
  whole `Config`; they name the field and `host:port`.
* A plaintext connection logs a warning naming `host:port` through `log/slog` (`Config.Logger`, or
  `slog.Default()`); the package never configures logging. Every `fmt` verb and `slog` rendering of
  a `Config` redacts the client key.
* Bare IPv6 literal hosts are bracketed (`::1` -> `[::1]:<port>`); bracketed hosts and hosts with a
  scheme are used as they are. PEMs with CRLF line endings work.
* Connection defaults of the python SDKs that grpc-go exposes: keepalive pings every 30 s with a
  20 s timeout, only while an RPC is active; 5 s maximum reconnect backoff; 2^31-1 byte maximum
  message size in both directions. Every `grpc.DialOption` passed in is applied after them and wins.
  Documented gaps: grpc-go has no `http2.max_pings_without_data` and only one keepalive timeout, and
  no per-method retry policy is configured (only gRPC's transparent retries apply).

### Improvements

* `tests/tls_test.go` runs real TLS and mutual-TLS handshakes against an in-process server with a
  PKI generated per run; the 100% coverage gate now spans `auth/` and `client/`.
* `tests/release_notes_test.go` pins the `RELEASE.md` slice the GitHub release body is built from:
  the Makefile's perl range, the spelling of every release heading, the `*****` separator closing
  every section, and non-empty notes for the current version.
* README: new section "TLS, mutual TLS and certificates" (modes, connection defaults, a test PKI with
  openssl, TLS security notes, troubleshooting).
* The ONDEWO proto compiler submodule is pinned to 5.15.2 (was 5.15.1).

*****************

## Release ONDEWO VTSI Go Client 8.7.0

### New Features

* Initial release of the ONDEWO VTSI (Virtual Telephony Server Interface) gRPC client for Go. The module
  ships the stubs generated from the [ONDEWO VTSI API](https://github.com/ondewo/ondewo-vtsi-api)
  by version 5.15.1 of the
  [ONDEWO Proto Compiler](https://github.com/ondewo/ondewo-proto-compiler): one `*.pb.go` of
  messages and one `*_grpc.pb.go` of service stubs per `.proto` — 48 files from 25 protos, below
  `api/ondewo/{vtsi,nlu,qa,s2t,sip,t2s}/` — compiled against the `google.golang.org/protobuf` and
  `google.golang.org/grpc` runtimes pinned by the compiler image. It exposes 23 services — its own `ondewo.vtsi.{Calls,Logs,Projects}` plus the sixteen `ondewo.nlu.*`, `ondewo.qa.QA`, `ondewo.s2t.Speech2Text`, `ondewo.sip.Sip` and `ondewo.t2s.Text2Speech` that `ondewo-vtsi-api` vendors.
* The generated stubs are **committed**. A Go module is resolved straight from its version control
  tree — `go get` clones the tag and compiles what is in it — so a module that generated its code at
  build time would publish nothing.
* A hand-written `auth` package carries the ONDEWO credential: `auth.WithBearerToken(token)` is a
  `grpc.DialOption` that sends the Keycloak access token as `authorization: Bearer <token>` on every
  call, and refuses to attach itself to a plaintext connection.
* `make build` reproduces the whole client from the two submodules — proto compiler image, stub
  generation and `go build` — and `make check_build` asserts that every `.proto` of the API
  produced a stub.

### Improvements

* A real test suite under `tests/`, run by `.github/workflows/ci.yml` on go 1.25 and go 1.27. It
  needs no network and no ONDEWO server: gRPC connections are made over an in-memory `bufconn`
  listener, so a generated client stub, a generated server stub and a real HTTP/2 connection are
  exercised in-process. Messages round-trip on the wire, the two generators' views of every service
  are cross-checked against each other, and all 411 generated unary stubs are called for real.
* `make test_coverage` gates the build on the coverage of the **hand-written** packages
  (`COVERAGE_THRESHOLD`, currently 100%) and fails if it ends up measuring no function at all, so a
  deleted package cannot turn the gate into a green no-op. `make test_coverage_generated` reports
  the generated stubs' figure without gating it.
* `make check_stubs` runs first in CI and fails unless `api/` holds both message and service stubs
  alongside `go.mod`/`go.sum` — no later step is allowed to pass by finding nothing to do.
* The module path carries the `/v8` major-version suffix its release number requires
  (`github.com/ondewo/ondewo-vtsi-client-go/v8`). Go resolves a module straight from its VCS path,
  and from major version 2 on that path has to carry the major
  ([module reference](https://go.dev/ref/mod#major-version-suffixes)): a `8.7.0` tag on a module
  declared without `/v8` is invisible to `go get`.
* The release targets tag each release twice on the same commit: with the ONDEWO release number
  (`8.7.0`) that the rest of the fleet uses, and with the `v`-prefixed spelling (`v8.7.0`) that is
  the only tag shape the Go module resolver accepts. `make publish_go_module` then warms
  `proxy.golang.org` so the new version is immediately installable with `go get`.

*****************
