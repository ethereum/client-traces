# Standardizing Ethereum Client Tracing

**Version:** 1.0.0
**Status:** Draft
**Last Updated:** 2026-02-18

---

## 1. Overview

This document defines the conventions and guidelines for standardized OpenTelemetry traces across Ethereum clients. It establishes namespace conventions, design principles, and exporter requirements that all trace specifications in this repository follow.

Individual trace specifications (e.g., [EIP-7928 BAL traces](bal-traces.md)) define the specific spans and attributes for their respective features.

### 1.1 Scope

This specification covers three core flows:

1. **Block proposal** — The full lifecycle of proposing a new block
2. **Attestation** — Creating and publishing attestations
3. **Block import** — Receiving, validating, and importing a block

---

## 2. Design Principles

1. **Implementation agnostic** — Traces are derived from protocol specifications, not client internals
2. **Minimal overhead** — Balance insight with performance cost (see [Section 7](#7-performance-requirements))
3. **Avoid high cardinality** — Limit per-item spans to optional or sampled modes
4. **No sensitive data** — Never include private keys, plaintext secrets, or PII
5. **Client extensibility** — Clients MAY add prefixed spans for internal use (see [Section 3.3](#33-client-specific-extensions))
6. **Versioned** — Breaking changes require a version increment (see [Section 9](#9-versioning))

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
- All spans use kind `INTERNAL`
- Examples: `beacon.validate_block`, `execution.new_payload`, `beacon.update_fork_choice`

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

## 4. Resource Attributes

Set once per client instance:

| Attribute | Type | Required | Example |
|-----------|------|----------|---------|
| `service.name` | string | Yes | `lighthouse`, `prysm`, `teku`, `lodestar`, `nimbus`, `grandine` |
| `service.version` | string | Yes | `5.0.0` |
| `deployment.environment` | string | Yes | `mainnet`, `sepolia`, `holesky` |
| `ethereum.chain.id` | int64 | Yes | `1` |

---

## 5. Trace Definitions

### 5.1 Block Import Flow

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

### 5.2 Block Proposal Flow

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

### 5.3 Attestation Flow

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

## 6. Exporter Requirements

### 6.1 Required

Clients MUST support:

| Exporter | Protocol | Description |
|----------|----------|-------------|
| OTLP/gRPC | `grpc://host:4317` | For Grafana Tempo visualization and trace collection |

### 6.2 Recommended

Clients MAY support:

| Exporter | Description |
|----------|-------------|
| JSON file | For offline validation and analysis. Format should follow the OpenTelemetry JSON specification for trace data. |

### 6.3 Configuration

Clients MUST support:

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.endpoint` | `localhost:4317` | OTLP gRPC endpoint |
| `--tracing.enabled` | `false` | Enable/disable tracing |
| `--tracing.sample-rate` | `1.0` | Sampling rate (0.0–1.0) |

---

## 7. Performance Requirements

| Requirement | Threshold |
|-------------|-----------|
| Tracing disabled overhead | < 0.1% |
| Tracing enabled overhead | < 2% |
| Per-span creation | < 1μs |

---

## 8. Validation

Implementations can be validated against this checklist:

- [ ] All resource attributes present (`service.name`, `service.version`, `deployment.environment`, `ethereum.chain.id`)
- [ ] Span names follow `namespace.operation` format in snake_case
- [ ] Span kind is `INTERNAL` for all spans
- [ ] Span hierarchy matches specification (correct parent relationships)
- [ ] All 0x-prefixed strings are lowercase hex
- [ ] OTLP/gRPC exporter functional
- [ ] Client-specific spans use client name prefix

---

## 9. Versioning

This specification uses semantic versioning:

- **MAJOR** — Breaking changes to span names, required attributes, or namespace conventions
- **MINOR** — New optional spans, attributes, or flows
- **PATCH** — Clarifications, typo fixes

Current version: **1.0.0**

Standardizing traces will break existing trace names in clients that already have tracing (e.g., Lighthouse, Prysm). This is acceptable as traces are not relied upon in production nodes.

### Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-02-18 | Initial specification |

---

## 10. References

1. [Ethereum Consensus Specs](https://github.com/ethereum/consensus-specs)
2. [Ethereum Execution Specs](https://github.com/ethereum/execution-specs)
3. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
5. [Cross-Client Metrics Discussion](https://ethresear.ch/t/a-small-step-towards-data-driven-protocol-decisions-unified-slowblock-metrics-across-clients/23907)

### Feature-Specific Trace Specifications

- [EIP-7928 Block-Level Access Lists](bal-traces.md)
