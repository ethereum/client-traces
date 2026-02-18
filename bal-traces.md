# EIP-7928 Block-Level Access Lists: OpenTelemetry Tracing Specification

**Version:** 1.0.0
**Status:** Draft
**Last Updated:** 2026-01-29

This specification follows the conventions defined in [Standardizing Ethereum Client Tracing](./general-traces.md).

---

## 1. Overview

### 1.1 Purpose

This specification defines standardized OpenTelemetry traces for EIP-7928 Block-Level Access Lists (BAL) in Ethereum execution clients. It follows the cross-client tracing guidelines established by the Ethereum community to ensure implementation-agnostic, comparable metrics across all clients.

### 1.2 What BAL Enables

EIP-7928 Block-Level Access Lists record all state accessed during block execution:
- **Accounts** — addresses read or modified (balance, nonce, code)
- **Storage** — slots read (`storage_reads`) or modified (`storage_changes`)
- **Code** — contract bytecode deployed or modified

The BAL hash is stored in the block header. This enables:

| Capability | Without BAL | With BAL |
|------------|-------------|----------|
| State prefetch | On-demand during execution | Batch read before execution |
| Transaction execution | Sequential | Parallel |
| Storage trie updates | Sequential per account | Parallel across accounts |

### 1.3 What We Need to Measure

1. **Prefetch effectiveness** — Cache hit rate after prefetch
2. **Execution time** — Per-transaction and total block duration
3. **BAL overhead** — Size of BAL data
4. **Throughput impact** — MGas/sec with vs without BAL

---

## 2. Terminology

| Term | Definition |
|------|------------|
| **BAL** | Block-Level Access List per EIP-7928 |
| **Prefetch** | Batch reading state into cache before execution using BAL data |
| **Span** | A unit of work in a trace with start time, duration, and attributes |
| **Attribute** | Key-value metadata attached to a span |

---

## 3. Namespace

BAL traces use the `execution.bal` sub-namespace under the `execution` namespace:

| Namespace | Scope |
|-----------|-------|
| `execution` | Execution layer operations |
| `execution.bal` | BAL-specific operations |

Client-specific extensions use the client name prefix:

```
geth.execution.bal.trie_prefetch
reth.execution.bal.parallel_commit
besu.execution.bal.cache_warmup
nethermind.execution.bal.state_preload
```

---

## 4. Span Specification

### 4.1 Span Hierarchy

```
execution.block (root)
│   Attributes: block.number, block.hash, block.gas_used, block.tx_count
│   BAL Attributes: bal.enabled, bal.hash, bal.accounts_count,
│                   bal.storage_slots_count, bal.code_count, bal.size_bytes
│
├── execution.bal.prefetch
│   │   Attributes: accounts_count, storage_slots_count, code_count,
│   │               code_bytes, cache_hits, cache_misses
│   │
│   ├── execution.bal.prefetch.account (optional, per account)
│   │       Attributes: address, cache_hit
│   │
│   └── execution.bal.prefetch.slot (optional, per slot)
│           Attributes: address, key, cache_hit
│
├── execution.tx.execute (per transaction)
│       Attributes: tx.index, tx.hash, tx.gas_used
│
└── execution.stateroot
        Attributes: accounts_updated, storage_slots_updated
        BAL Attributes: bal.parallel
```

### 4.2 Processing Flow

```
┌─────────────────────────────────────────────────────────┐
│ execution.block                                          │
│                                                         │
│  ┌──────────────────┐                                   │
│  │ bal.prefetch     │  Batch load state using BAL      │
│  └────────┬─────────┘                                   │
│           │                                             │
│           ▼                                             │
│  ┌──────────────────┐                                   │
│  │ tx.execute (x N) │  Execute transactions (parallel) │
│  └────────┬─────────┘                                   │
│           │                                             │
│           ▼                                             │
│  ┌──────────────────┐                                   │
│  │ stateroot        │  Compute state root              │
│  └──────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Span Definitions

### 5.1 `execution.block`

Root span for block processing.

**Parent:** None (root span)

**Cross-Client Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `block.number` | int64 | Yes | Block height |
| `block.hash` | string | Yes | Block hash (0x-prefixed) |
| `block.gas_used` | int64 | Yes | Total gas consumed |
| `block.tx_count` | int64 | Yes | Transaction count |

**BAL Extension Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `bal.enabled` | bool | Yes | Whether BAL was used for this block |
| `bal.hash` | string | Conditional | BAL hash from block header (0x-prefixed). Required if `bal.enabled=true` |
| `bal.accounts_count` | int64 | Conditional | Unique accounts in BAL (reads + writes) |
| `bal.storage_slots_count` | int64 | Conditional | Total storage slots in BAL (reads + writes) |
| `bal.code_count` | int64 | Conditional | Unique contracts with code in BAL |
| `bal.size_bytes` | int64 | Conditional | RLP-encoded BAL size |

---

### 5.2 `execution.tx.execute`

Individual transaction execution.

**Parent:** `execution.block`

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `tx.index` | int64 | Yes | Transaction index in block |
| `tx.hash` | string | Yes | Transaction hash (0x-prefixed) |
| `tx.gas_used` | int64 | Yes | Gas consumed |

---

### 5.3 `execution.stateroot`

State root calculation. Maps to `timing.state_hash_ms` in cross-client metrics.

**Parent:** `execution.block`

**Cross-Client Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `accounts_updated` | int64 | Yes | Accounts with changes |
| `storage_slots_updated` | int64 | Yes | Storage slots modified |

**BAL Extension Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `bal.parallel` | bool | Conditional | Whether trie updates were parallelized. Required if `bal.enabled=true` on parent |

---

### 5.4 `execution.bal.prefetch`

Batch state prefetching before execution.

**Parent:** `execution.block`

**Required:** Only when `bal.enabled=true` on parent span

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `accounts_count` | int64 | Yes | Accounts prefetched |
| `storage_slots_count` | int64 | Yes | Storage slots prefetched |
| `code_count` | int64 | Yes | Bytecodes prefetched |
| `code_bytes` | int64 | Yes | Total bytes of code prefetched |
| `cache_hits` | int64 | Yes | Items already in cache |
| `cache_misses` | int64 | Yes | Items loaded from DB |

---

### 5.5 `execution.bal.prefetch.account` *(optional)*

Per-account prefetch timing. High cardinality - use only with sampling.

**Parent:** `execution.bal.prefetch`

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `address` | string | Yes | Account address (0x-prefixed) |
| `cache_hit` | bool | Yes | Whether already cached |

---

### 5.6 `execution.bal.prefetch.slot` *(optional)*

Per-slot prefetch timing. High cardinality - use only with sampling.

**Parent:** `execution.bal.prefetch`

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `address` | string | Yes | Contract address (0x-prefixed) |
| `key` | string | Yes | Storage slot key (0x-prefixed) |
| `cache_hit` | bool | Yes | Whether already cached |

---

## 6. Metrics Specification

### 6.1 Naming Conventions

- Cross-client metrics: `execution.*`
- BAL-specific metrics: `execution.bal.*`
- Units follow OTel conventions: `s` (seconds), `By` (bytes)

### 6.2 Counter Metrics

**Cross-Client:**

| Metric | Unit | Description |
|--------|------|-------------|
| `execution.blocks.total` | `{block}` | Blocks processed |
| `execution.tx.total` | `{tx}` | Transactions processed |

**BAL-Specific:**

| Metric | Unit | Description |
|--------|------|-------------|
| `execution.bal.blocks.total` | `{block}` | BAL-enabled blocks |
| `execution.bal.prefetch.accounts` | `{account}` | Accounts prefetched |
| `execution.bal.prefetch.slots` | `{slot}` | Storage slots prefetched |
| `execution.bal.prefetch.cache_hits` | `{item}` | Prefetch cache hits |
| `execution.bal.prefetch.cache_misses` | `{item}` | Prefetch cache misses |

### 6.3 Histogram Metrics

**Cross-Client:**

| Metric | Unit | Description |
|--------|------|-------------|
| `execution.block.duration` | `s` | Block processing time |
| `execution.tx.duration` | `s` | Per-transaction time |
| `execution.stateroot.duration` | `s` | State root time |
| `execution.throughput.mgas_per_sec` | `{mgas}/s` | Gas throughput |

**BAL-Specific:**

| Metric | Unit | Description |
|--------|------|-------------|
| `execution.bal.prefetch.duration` | `s` | Prefetch phase time |
| `execution.bal.size` | `By` | BAL size in bytes |

---

## 7. Cross-Client Mapping

This specification maps to the [Cross-Client Execution Metrics](https://hackmd.io/dg7rizTyTXuCf2LSa2LsyQ):

| Cross-Client JSON | OTel Span | Notes |
|-------------------|-----------|-------|
| `block.*` | `execution.block` | Block-level attributes |
| `timing.execution_ms` | `execution.tx.execute` | Aggregate of all tx spans |
| `timing.state_hash_ms` | `execution.stateroot` | State root calculation |

---

## 8. BAL-Specific Configuration

Clients SHOULD support these additional options (beyond the base tracing configuration in [general-traces.md](./general-traces.md#63-configuration)):

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.bal` | `true` | Enable BAL-specific spans (when tracing enabled) |
| `--tracing.bal.detailed` | `false` | Enable high-cardinality per-account/slot spans |

---

## 9. Validation

### 9.1 Compliance Checklist

Implementations can be validated against this checklist:

- [ ] `execution.block` span emitted for every processed block
- [ ] All required attributes present on `execution.block`
- [ ] `execution.tx.execute` span emitted for each transaction
- [ ] `execution.stateroot` span emitted per block
- [ ] When BAL enabled: `execution.bal.prefetch` span present
- [ ] When BAL enabled: `bal.*` attributes on `execution.block`
- [ ] Span hierarchy matches specification (correct parent relationships)
- [ ] All 0x-prefixed strings are lowercase hex

---

## 10. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-29 | Initial specification |

---

## 11. References

1. [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
2. [Cross-Client Execution Metrics Spec](https://hackmd.io/dg7rizTyTXuCf2LSa2LsyQ)
3. [Cross-Client Metrics Discussion](https://ethresear.ch/t/a-small-step-towards-data-driven-protocol-decisions-unified-slowblock-metrics-across-clients/23907)
4. [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
5. [Standardizing Ethereum Client Tracing](./general-traces.md)


---

## Appendix A: Example Trace (JSON)

```json
{
  "resourceSpans": [{
    "resource": {
      "attributes": [
        {"key": "service.name", "value": {"stringValue": "geth"}},
        {"key": "service.version", "value": {"stringValue": "1.14.0"}},
        {"key": "deployment.environment", "value": {"stringValue": "mainnet"}},
        {"key": "ethereum.chain.id", "value": {"intValue": "1"}}
      ]
    },
    "scopeSpans": [{
      "spans": [
        {
          "traceId": "abc123...",
          "spanId": "span001",
          "name": "execution.block",
          "kind": 1,
          "startTimeUnixNano": "1706500000000000000",
          "endTimeUnixNano": "1706500000500000000",
          "attributes": [
            {"key": "block.number", "value": {"intValue": "19000000"}},
            {"key": "block.hash", "value": {"stringValue": "0xabc..."}},
            {"key": "block.gas_used", "value": {"intValue": "15000000"}},
            {"key": "block.tx_count", "value": {"intValue": "150"}},
            {"key": "bal.enabled", "value": {"boolValue": true}},
            {"key": "bal.hash", "value": {"stringValue": "0xdef..."}},
            {"key": "bal.accounts_count", "value": {"intValue": "500"}},
            {"key": "bal.storage_slots_count", "value": {"intValue": "2000"}},
            {"key": "bal.code_count", "value": {"intValue": "50"}},
            {"key": "bal.size_bytes", "value": {"intValue": "65536"}}
          ]
        },
        {
          "traceId": "abc123...",
          "spanId": "span002",
          "parentSpanId": "span001",
          "name": "execution.bal.prefetch",
          "kind": 1,
          "startTimeUnixNano": "1706500000000000000",
          "endTimeUnixNano": "1706500000050000000",
          "attributes": [
            {"key": "accounts_count", "value": {"intValue": "500"}},
            {"key": "storage_slots_count", "value": {"intValue": "2000"}},
            {"key": "code_count", "value": {"intValue": "50"}},
            {"key": "code_bytes", "value": {"intValue": "500000"}},
            {"key": "cache_hits", "value": {"intValue": "1800"}},
            {"key": "cache_misses", "value": {"intValue": "750"}}
          ]
        }
      ]
    }]
  }]
}
```

---