# Standardizing Ethereum Client Tracing

**Version:** 1.1.0
**Status:** Draft
**Last Updated:** 2026-05-13

---

## 1. Overview

This document defines the conventions and guidelines for standardized OpenTelemetry traces across Ethereum clients. It establishes namespace conventions, attribute conventions, span semantics, context propagation, and exporter requirements that all trace specifications in this repository follow.

Individual trace specifications (e.g., [EIP-7928 BAL traces](bal-traces.md)) define the specific spans and attributes for their respective features.

### 1.1 Scope

This specification covers three core flows:

1. **Block proposal** — The full lifecycle of proposing a new block
2. **Attestation** — Creating and publishing attestations
3. **Block import** — Receiving, validating, and importing a block

---

## 2. Design Principles

1. **Implementation agnostic** — Traces are derived from protocol specifications, not client internals
2. **Minimal overhead** — Balance insight with performance cost (see [Section 10](#10-performance-requirements))
3. **Avoid high cardinality** — Limit per-item spans to optional or sampled modes
4. **No sensitive data** — Never include private keys, plaintext secrets, or PII
5. **Client extensibility** — Clients MAY add prefixed spans for internal use (see [Section 3.3](#33-client-specific-extensions))
6. **Versioned** — Breaking changes require a version increment (see [Section 12](#12-versioning))

---

## 3. Namespace Conventions

### 3.1 Standard Namespaces

| Namespace | Scope |
|-----------|-------|
| `beacon` | Consensus layer operations |
| `p2p` | Networking and gossip |
| `execution` | Execution layer operations |

Additional namespaces MAY be introduced for specific features (e.g., `execution.bal` for Block-Level Access Lists).

### 3.2 Span Naming

- Format: `namespace.operation` (snake_case)
- Examples: `beacon.validate_block`, `execution.new_payload`, `beacon.update_fork_choice`

Span kind is covered in [Section 6.1](#61-span-kind).

### 3.3 Client-Specific Extensions

Clients MAY add implementation-specific spans prefixed with their client name:

```
lighthouse.beacon.blst_verify
prysm.beacon.state_cache_lookup
teku.beacon.ssz_deserialize
lodestar.beacon.epoch_cache
```

These client-specific spans are NOT part of the cross-client specification but allow teams to add detailed internal tracing.

---

## 4. Resource & Scope Attributes

### 4.1 Resource Attributes

Set once per client instance:

| Attribute | Type | Required | Example |
|-----------|------|----------|---------|
| `service.name` | string | Yes | `lighthouse`, `prysm`, `teku`, `lodestar`, `nimbus`, `grandine` |
| `service.version` | string | Yes | `5.0.0` |
| `ethereum.network` | string | Yes | `mainnet`, `sepolia`, `holesky`, `hoodi` |
| `ethereum.chain.id` | int64 | Yes | `1` |
| `ethereum.fork` | string | Recommended | Currently active fork (`deneb`, `electra`, `prague`, …) |
| `node.role` | string | Recommended | `validator`, `beacon`, `execution`, `archive`, `rpc` |
| `host.name` | string | Recommended | Hostname of the machine |
| `deployment.environment` | string | Optional | Operator-defined environment (`prod`, `staging`) |

Operators MAY supply additional resource attributes via the standard `OTEL_RESOURCE_ATTRIBUTES` environment variable; clients SHOULD honor it. This is the recommended way to attach operator-defined labels (e.g., `datacenter=eu-west`) — a dedicated CLI flag is not required.

### 4.2 Instrumentation Scope

Each emitting library SHOULD set its instrumentation scope:

| Attribute | Required | Description |
|-----------|----------|-------------|
| `scope.name` | Yes | Stable identifier of the emitting package (e.g., `beacon_chain`, `execution_engine`) |
| `scope.version` | Recommended | Version of the emitting package |
| `schema_url` | Optional | URL identifying the schema version used |

---

## 5. Attribute Conventions

This section defines how span attributes (sometimes called "tags") are named, typed, and encoded across all flows. Every span MUST carry the attributes specified for it — attributes are what make a trace queryable.

### 5.1 Naming

- All attribute names use `snake_case`
- Use dot notation to group hierarchical attributes: `block.hash`, `tx.gas_used`
- Feature-specific attributes MUST be prefixed with the feature namespace: `bal.hash`, `bal.size_bytes`
- Attribute names MUST NOT contain spaces or uppercase letters

### 5.2 Types

| Type | Description |
|------|-------------|
| `string` | UTF-8 text |
| `int64` | 64-bit signed integer |
| `double` | 64-bit floating point |
| `bool` | Boolean |
| `string[]` | Array of strings |

### 5.3 Hex-Encoded Values

- All hex strings MUST be `0x`-prefixed and lowercase
- Hashes, roots, addresses, and public keys MUST NOT be truncated
- Standard lengths:

| Value | Bytes | Hex chars (incl. `0x`) |
|-------|-------|------------------------|
| Address | 20 | 42 |
| Block / state / tx root or hash | 32 | 66 |
| BLS public key | 48 | 98 |
| BLS signature | 96 | 194 |

### 5.4 Common Attributes

The following attributes appear across multiple flows. When the underlying concept is present, use the canonical name verbatim:

| Attribute | Type | Description |
|-----------|------|-------------|
| `slot` | int64 | Beacon slot number |
| `epoch` | int64 | Beacon epoch number |
| `block_root` | string | Beacon block root (0x-prefixed) |
| `state_root` | string | Beacon state root (0x-prefixed) |
| `proposer_index` | int64 | Validator index of the block proposer |
| `validator_index` | int64 | Validator index |
| `committee_index` | int64 | Attestation committee index |
| `subnet_id` | int64 | Gossip subnet ID |
| `block_hash` | string | Execution block hash (0x-prefixed) |
| `block_number` | int64 | Execution block height |
| `tx_hash` | string | Transaction hash (0x-prefixed) |
| `valid` | bool | Result of a validation check |

Feature specifications extend this set with prefixed attributes (e.g., `bal.*`).

### 5.5 Required, Conditional, Optional

Each attribute defined in this spec is labeled:

- **Required** — MUST be present on every emission of the span
- **Conditional** — MUST be present when a stated condition holds (e.g., `bal.enabled=true`)
- **Optional** — MAY be set

### 5.6 Units

For numeric quantities outside of span attributes (e.g., metrics), follow [OpenTelemetry unit conventions](https://opentelemetry.io/docs/specs/semconv/general/metrics/#instrument-units): `s` for seconds, `By` for bytes, `{tx}` / `{block}` / `{slot}` for counts.

---

## 6. Span Conventions

### 6.1 Span Kind

- Spans defined in this specification use kind `INTERNAL` by default
- Spans that cross a process boundary SHOULD use the appropriate kind:
  - Engine API outgoing calls (CL → EL): `CLIENT`
  - Engine API incoming calls (EL ← CL): `SERVER`
  - Gossip publish: `PRODUCER`
  - Gossip receive: `CONSUMER`
- Feature specs MUST document the kind when deviating from `INTERNAL`

### 6.2 Span Status

| Status | When |
|--------|------|
| `UNSET` | Default — operation completed without an explicit success/failure determination |
| `OK` | Explicit success (use sparingly; `UNSET` is fine for the happy path) |
| `ERROR` | Operation failed |

On `ERROR`, clients SHOULD:
- Set a short, machine-readable `error` or `validation_error` attribute (e.g., `invalid_signature`, `unknown_parent`, `state_root_mismatch`)
- Optionally record an exception via the standard OTel `recordException` API

### 6.3 Span Events

Span events mark in-span occurrences without creating a child span. Event names use `snake_case`. Suggested events:

| Event | When |
|-------|------|
| `block_received` | Block first observed from gossip or sync |
| `attestation_seen` | Attestation first observed from gossip |
| `cache_miss` | An expected cache lookup missed |
| `slot_skipped` | Slot processed without a block |
| `head_changed` | Fork choice produced a new head |

### 6.4 Span Links

Use span links to connect related traces that are not in a parent/child relationship:

- `beacon.create_attestation` SHOULD link to the `beacon.import_block` span of the head block it attests to
- Spans that import a block received via gossip MAY link to the publisher's span when correlation context is available out of band (see [Section 7.3](#73-p2p--gossip))

---

## 7. Context Propagation

### 7.1 In-Process

Use the OpenTelemetry active context for parent–child relationships within a process. No additional configuration is required.

### 7.2 CL ↔ EL (Engine API)

Clients SHOULD propagate trace context across the Engine API:

- Outgoing (CL → EL) requests SHOULD include W3C `traceparent` and `tracestate` headers
- Incoming requests SHOULD extract these and use them as the parent of the resulting `execution.*` span

This allows a single trace to span both consensus and execution clients (e.g., `beacon.import_block` → `execution.new_payload`).

### 7.3 P2P / Gossip

- Trace context MUST NOT be propagated in gossip messages — doing so leaks operator identity and changes wire format
- Use [span links](#64-span-links) to correlate publisher and receiver spans when correlation is available out of band

---

## 8. Trace Definitions

### 8.1 Block Import Flow

```
beacon.import_block (root)
│   Attributes: slot, proposer_index
│
├─ beacon.validate_block
│  │  Attributes: valid, validation_error
│  │
│  ├─ beacon.verify_signature
│  │     Attributes: valid
│  │
│  └─ beacon.check_proposer
│        Attributes: proposer_index, expected_proposer
│
├─ beacon.state_transition
│  │  Attributes: pre_state_root, post_state_root
│  │
│  ├─ beacon.process_operations
│  │  │
│  │  ├─ beacon.process_attestations
│  │  │     Attributes: attestation_count, valid_count
│  │  │
│  │  └─ beacon.process_deposits
│  │        Attributes: deposit_count
│  │
│  └─ beacon.process_execution_payload
│     │  Attributes: payload_hash, gas_used
│     │
│     └─ execution.new_payload
│           Attributes: block_hash, block_number, status
│
└─ beacon.update_fork_choice
   │  Attributes: head_root, justified_epoch
   │
   ├─ beacon.fork_choice_on_block
   │     Attributes: block_root, slot
   │
   └─ beacon.fork_choice_get_head
         Attributes: head_root, head_slot
```

### 8.2 Block Proposal Flow

```
beacon.propose_block (root)
│   Attributes: slot, proposer_index
│
├─ beacon.prepare_block
│  │  Attributes: slot
│  │
│  ├─ beacon.get_eth1_data
│  │     Attributes: deposit_root, deposit_count
│  │
│  ├─ beacon.pack_attestations
│  │     Attributes: attestation_count
│  │
│  └─ execution.get_payload
│        Attributes: payload_id, block_hash, gas_used
│
├─ beacon.sign_block
│     Attributes: slot, proposer_index
│
└─ p2p.publish_block
      Attributes: block_root, slot
```

### 8.3 Attestation Flow

```
beacon.create_attestation (root)
│   Attributes: slot, committee_index, validator_index
│
├─ beacon.get_attestation_data
│     Attributes: slot, beacon_block_root, source_epoch, target_epoch
│
├─ beacon.sign_attestation
│     Attributes: slot, committee_index
│
└─ p2p.publish_attestation
      Attributes: slot, committee_index, subnet_id
```

---

## 9. Exporter Requirements

### 9.1 Required

Clients MUST support:

| Exporter | Protocol | Description |
|----------|----------|-------------|
| OTLP/gRPC | `grpc://host:4317` | For Grafana Tempo visualization and trace collection |

### 9.2 Recommended

Clients SHOULD also support:

| Exporter | Description |
|----------|-------------|
| OTLP/HTTP | `http://host:4318` — protobuf or JSON over HTTP, easier to proxy and debug |
| JSON file | For offline validation and analysis. Format should follow the OpenTelemetry JSON specification for trace data. |

### 9.3 Configuration

Clients MUST support:

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.endpoint` | `localhost:4317` | OTLP endpoint |
| `--tracing.enabled` | `false` | Enable/disable tracing |
| `--tracing.sample-rate` | `1.0` | Sampling rate (0.0–1.0) |

Clients SHOULD also support:

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.protocol` | `grpc` | One of `grpc` or `http/protobuf` |
| `--tracing.tls` | `false` | Enable TLS for OTLP transport |
| `--tracing.headers` | _(empty)_ | Comma-separated `key=value` headers (e.g., for auth) |
| `OTEL_RESOURCE_ATTRIBUTES` (env) | _(empty)_ | Standard OTel env var for operator-defined resource attributes |

### 9.4 Sampling

`--tracing.sample-rate` applies head-based probabilistic sampling. Clients MAY additionally support:

- **Always-on error sampling** — failed/erroring spans exported regardless of sample rate
- **Per-flow sampling** — different rates for `beacon.*`, `execution.*`, `p2p.*`
- **Per-slot sampling** — sample every Nth slot to bound volume while preserving full traces

Tail-based sampling is the responsibility of the OTel collector, not the client.

### 9.5 Batch & Buffer

Clients SHOULD use the OTLP `BatchSpanProcessor` and expose:

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.batch.max-queue-size` | `2048` | Max spans buffered in memory |
| `--tracing.batch.timeout` | `5s` | Max time before flushing a partial batch |

If the exporter is unreachable, spans MUST be dropped. Clients MUST NOT block protocol-critical operations on trace export.

---

## 10. Performance Requirements

| Requirement | Threshold |
|-------------|-----------|
| Tracing disabled overhead | < 0.1% |
| Tracing enabled overhead | < 2% |
| Per-span creation | < 1μs |

---

## 11. Validation

Implementations can be validated against this checklist:

- [ ] All required resource attributes present (`service.name`, `service.version`, `ethereum.network`, `ethereum.chain.id`)
- [ ] `scope.name` set on every emitting library
- [ ] Span names follow `namespace.operation` format in snake_case
- [ ] Default span kind is `INTERNAL`; cross-process spans use the appropriate kind (§6.1)
- [ ] Attribute names follow snake_case / dot-notation conventions (§5.1)
- [ ] All `0x`-prefixed strings are lowercase hex (§5.3)
- [ ] Common attribute names from §5.4 are used verbatim where applicable
- [ ] Span hierarchy matches the relevant flow in §8
- [ ] Errors set span status to `ERROR` and include an `error` attribute (§6.2)
- [ ] W3C trace context is propagated across the Engine API (§7.2)
- [ ] OTLP/gRPC exporter functional
- [ ] Exporter failure does NOT block protocol operations (§9.5)
- [ ] Client-specific spans use a client name prefix

---

## 12. Versioning

This specification uses semantic versioning:

- **MAJOR** — Breaking changes to span names, required attributes, or namespace conventions
- **MINOR** — New optional spans, attributes, or flows
- **PATCH** — Clarifications, typo fixes

Current version: **1.1.0**

Standardizing traces will break existing trace names in clients that already have tracing (e.g., Lighthouse, Prysm). This is acceptable as traces are not relied upon in production nodes.

### Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-05-13 | Add attribute conventions (§5), span status/events/links semantics (§6), context propagation (§7), OTLP/HTTP exporter, sampling and batch options; expand resource attributes (`ethereum.network`, `ethereum.fork`, `node.role`, instrumentation scope) |
| 1.0.0 | 2026-02-18 | Initial specification |

---

## 13. References

1. [Ethereum Consensus Specs](https://github.com/ethereum/consensus-specs)
2. [Ethereum Execution Specs](https://github.com/ethereum/execution-specs)
3. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
4. [W3C Trace Context](https://www.w3.org/TR/trace-context/)
5. [Cross-Client Metrics Discussion](https://ethresear.ch/t/a-small-step-towards-data-driven-protocol-decisions-unified-slowblock-metrics-across-clients/23907)

### Feature-Specific Trace Specifications

- [EIP-7928 Block-Level Access Lists](bal-traces.md)
