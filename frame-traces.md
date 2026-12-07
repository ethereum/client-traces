# EIP-8141 Frame Transactions & PQ Verification: OpenTelemetry Tracing Specification

**Version:** 1.0.0-draft
**Status:** Draft
**Last Updated:** 2026-12-07

This specification follows the conventions defined in [Standardizing Ethereum Client Tracing](./general-traces.md) and extends the execution-layer span hierarchy established in [bal-traces.md](./bal-traces.md).

---

## 1. Overview

### 1.1 Purpose

This specification defines standardized OpenTelemetry traces for [EIP-8141] (`type 0x06`) frame transactions, post-quantum (`PROOF` frame) signature verification, [EIP-8037] dual-dimensional gas accounting, and optional [EIP-8288] block-level STARK proof aggregation in Ethereum execution clients.

It is designed to pair directly with the fleet-wide OTLP metrics contract in `pq-measurement-spec` ([ethDreamer/pq-measurement-spec#1](https://github.com/ethDreamer/pq-measurement-spec/pull/1)): low-overhead cumulative OTLP histograms cover 100% of blocks in Xatu/ClickHouse, while these spans provide per-block, per-transaction, and per-frame waterfall inspection in Tempo, Jaeger, or compatible trace backends.

### 1.2 What Frame Transactions Introduce

An EIP-8141 transaction replaces monolithic transaction execution with an ordered sequence of frames (`DEFAULT`, `VERIFY`, `SENDER`, `PROOF`, and optionally `ASSERT` / `DEP_VERIFY`):

- **Pure proof verification (`PROOF`):** Protocol verifiers (`0x81a1` secp256k1, `0x81a2` P-256, `0x81a3` `leanSPHINCS`) or pure contract verifiers execute without touching state or EIP-7928 BAL entries.
- **Validation prefix (`VERIFY`):** Account validation frames inspect verified claims (`HASCLAIM`) and call `APPROVE` within `MAX_VERIFY_GAS`.
- **Execution body (`SENDER` / `DEFAULT`):** One or more execution frames, including atomic batches where a reverting frame rolls back earlier batch frames and skips remaining frames in the batch.
- **Block-level aggregation (EIP-8288):** Optional STARK aggregation strips individual `leanSPHINCS` signatures from `PROOF` frames and attaches a single block-level aggregate proof.

### 1.3 What We Need to Measure

1. **Cryptographic verification cost:** Native verifier vs contract verifier vs verification cache vs EIP-8288 STARK proof verification and proving time.
2. **Frame-level execution breakdown:** Per-frame wall time, execution gas, and EIP-8037 state gas across `proof`, `verify`, and `sender` frames.
3. **Rollback and skip accounting:** Identifying atomic-batch rollbacks, skipped frames, and reverted bodies without double-counting net state gas.
4. **Path isolation:** Separating canonical block validation (`block_exec`) from payload building (`block_build`), RPC simulation (`rpc_simulate`), and mempool admission (`mempool_ingress`).

---

## 2. Terminology

| Term | Definition |
|------|------------|
| **Frame transaction** | EIP-8141 (`type 0x06`) transaction containing an ordered list of execution frames |
| **Validation prefix** | Leading `PROOF` and `VERIFY` frames up to payer approval |
| **Protocol verifier** | Native EIP-8141 verifier precompile (`0x81a1`, `0x81a2`, `0x81a3`) |
| **Span** | A unit of work in a trace with start time, duration, and attributes |
| **Attribute** | Key-value metadata attached to a span |

---

## 3. Namespace

Frame transaction traces use the `execution.frame` sub-namespace under the `execution` namespace, reusing `execution.block` and `execution.tx.execute` from [bal-traces.md](./bal-traces.md):

| Namespace | Scope |
|-----------|-------|
| `execution` | Execution layer operations (`execution.block`, `execution.tx.execute`, `execution.stateroot`) |
| `execution.frame` | EIP-8141 frame execution, proof verification, and EIP-8288 aggregation operations |

Client-specific extensions use the client name prefix:

```
geth.execution.frame.prefix_cache
reth.execution.frame.native_verifier
nethermind.execution.frame.leanpq_prove
ethrex.execution.frame.leanvm_verify
erigon.execution.frame.pool_revalidate
```

---

## 4. Span Specification

### 4.1 Span Hierarchy

```
execution.block (root)
│   Attributes: block.number, block.hash, block.gas_used, block.tx_count
│   Frame Attributes: frame.path, frame.tx_count, frame.agg_enabled,
│                     frame.agg_proof_bytes
│
├── execution.frame.aggregate_verify (conditional, when frame.agg_enabled=true)
│       Attributes: verify.scheme, verify.claims_count, verify.proof_bytes,
│                   verify.outcome
│
├── execution.tx.execute (per transaction)
│   │   Attributes: tx.index, tx.hash, tx.gas_used, tx.type
│   │   Frame Attributes (when tx.type="frame_0x06"):
│   │       frame.count, frame.outcome, frame.validation_prefix_gas,
│   │       frame.exec_gas_used, frame.state_gas_used
│   │
│   └── execution.frame.execute (per frame in frame_0x06 tx)
│       │   Attributes: frame.index, frame.mode, frame.role, frame.eval_path,
│       │               frame.status, frame.exec_gas_used, frame.state_gas_used
│       │
│       └── execution.frame.verify (optional, detailed mode for PROOF frames)
│               Attributes: verify.scheme, verify.source, verify.outcome
│
└── execution.stateroot
        Attributes: accounts_updated, storage_slots_updated
```

When EIP-7928 BAL tracing is also enabled, `execution.bal.prefetch` appears as a sibling under `execution.block` alongside `execution.frame.aggregate_verify` and `execution.tx.execute`.

### 4.2 Processing Flow

```
┌─────────────────────────────────────────────────────────────┐
│ execution.block                                             │
│                                                             │
│  ┌──────────────────────────────┐                           │
│  │ frame.aggregate_verify       │  Optional EIP-8288 STARK  │
│  └──────────────┬───────────────┘                           │
│                 ▼                                           │
│  ┌──────────────────────────────┐                           │
│  │ tx.execute (x N)             │                           │
│  │   └── frame.execute (x M)    │  proof -> verify -> body  │
│  │         └── frame.verify     │  Optional detailed crypto │
│  └──────────────┬───────────────┘                           │
│                 ▼                                           │
│  ┌──────────────────────────────┐                           │
│  │ stateroot                    │  Compute state root       │
│  └──────────────────────────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Span Definitions

### 5.1 `execution.block`

Root span for block processing (shared with [bal-traces.md](./bal-traces.md#51-executionblock)).

**Parent:** None (root span)

**Cross-Client Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `block.number` | int64 | Yes | Block height |
| `block.hash` | string | Yes | Block hash (`0x`-prefixed lowercase hex) |
| `block.gas_used` | int64 | Yes | Total gas consumed |
| `block.tx_count` | int64 | Yes | Total transaction count |

**Frame Extension Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame.path` | string | Yes | Execution path: `block_exec`, `block_sync`, `block_build`, or `rpc_simulate` |
| `frame.tx_count` | int64 | Yes | Number of EIP-8141 (`type 0x06`) transactions in the block |
| `frame.agg_enabled` | bool | Yes | Whether the block carries an EIP-8288 aggregate proof |
| `frame.agg_proof_bytes` | int64 | Conditional | Byte length of the block aggregate proof. Required if `frame.agg_enabled=true` |

---

### 5.2 `execution.frame.aggregate_verify` *(conditional)*

Verifies the block-level EIP-8288 STARK aggregate proof covering stripped `PROOF` frames.

**Parent:** `execution.block`

**Required:** Only when `frame.agg_enabled=true` on parent span.

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `verify.scheme` | string | Yes | Verification scheme: `stark_verify` (or `stark_prove` during `block_build`) |
| `verify.claims_count` | int64 | Yes | Number of stripped proof claims covered by the aggregate proof |
| `verify.proof_bytes` | int64 | Yes | Aggregate proof byte length |
| `verify.outcome` | string | Yes | Result: `valid` or `invalid` |

---

### 5.3 `execution.tx.execute`

Individual transaction execution (shared with [bal-traces.md](./bal-traces.md#52-executiontxexecute)).

**Parent:** `execution.block`

**Cross-Client Attributes:**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `tx.index` | int64 | Yes | Transaction index in block |
| `tx.hash` | string | Yes | Canonical transaction hash (`0x`-prefixed lowercase hex; for `type 0x06`, the EIP-8141 canonical hash) |
| `tx.gas_used` | int64 | Yes | Total gas consumed by the transaction |
| `tx.type` | string | Yes | `frame_0x06` for EIP-8141 frame transactions, `baseline` for legacy/1559/2930/4844/7702 transactions |

**Frame Extension Attributes (required when `tx.type="frame_0x06"`):**

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame.count` | int64 | Yes | Number of frames in the transaction |
| `frame.outcome` | string | Yes | Transaction outcome: `valid`, `valid_reverted_body`, `invalid`, `rejected`, or `error` |
| `frame.validation_prefix_gas` | int64 | Conditional | Execution gas consumed by the validation prefix; omit if prefix validation was never reached |
| `frame.exec_gas_used` | int64 | Yes | Total execution gas across all frames |
| `frame.state_gas_used` | int64 | Yes | Net EIP-8037 state gas across all frames (`0` if rolled back) |

---

### 5.4 `execution.frame.execute`

Per-frame execution inside an EIP-8141 transaction. Clients SHOULD emit this span only for executed frames (or record skipped frames via `frame.skipped_count` / span events rather than fabricating synthetic durations).

**Parent:** `execution.tx.execute`

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `frame.index` | int64 | Yes | Zero-based frame index within the transaction |
| `frame.mode` | string | Yes | Frame mode: `default`, `verify`, `sender`, `proof`, `assert`, `dep_verify`, or `other` |
| `frame.role` | string | Recommended | Frame role: `proof`, `expiry_verify`, `self_verify`, `only_verify`, `pay`, `deploy`, `user_op`, `post_op`, `assert`, `dep_verify`, or `other` |
| `frame.eval_path` | string | Yes | Execution path: `evm`, `native_verifier`, `default_code`, `stripped_aggregated`, or `not_executed` |
| `frame.status` | string | Yes | Frame status: `success`, `reverted`, `exceptional_halt`, `batch_rolled_back`, `assert_rolled_back`, `skipped`, `not_reached`, or `not_simulated` |
| `frame.exec_gas_used` | int64 | Yes | Execution gas consumed by this frame |
| `frame.state_gas_used` | int64 | Yes | Net EIP-8037 state gas attributed to this frame (`0` if reverted or rolled back) |

---

### 5.5 `execution.frame.verify` *(optional)*

Fine-grained cryptographic signature or proof verification span inside a `PROOF` frame. High cardinality; use only when detailed frame tracing is enabled or sampled.

**Parent:** `execution.frame.execute`

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `verify.scheme` | string | Yes | Scheme: `secp256k1`, `p256`, `leansphincs`, `contract_pure`, `stark_verify`, `stark_prove`, or `other` |
| `verify.source` | string | Yes | Source: `computed` or `cache` |
| `verify.outcome` | string | Yes | Result: `valid` or `invalid` |

---

## 6. Metrics Specification & Alignment with `pq-measurement-spec`

Fleet-wide, low-overhead OTLP metrics for EIP-8141 frame transactions and PQ verification are specified in [ethDreamer/pq-measurement-spec#1](https://github.com/ethDreamer/pq-measurement-spec/pull/1) (ingested by Xatu Sentry via [ethpandaops/xatu#1075](https://github.com/ethpandaops/xatu/pull/1075)):

| Metric (`pq-measurement-spec`) | Instrument | Unit | Span Counterpart |
|--------------------------------|------------|------|------------------|
| `eth.el.frame.duration` | Histogram (`DURATION_BOUNDS_S`) | `s` | `execution.frame.execute` |
| `eth.el.verify.duration` | Histogram (`DURATION_BOUNDS_S`) | `s` | `execution.frame.verify` / `execution.frame.aggregate_verify` |
| `eth.el.tx.duration` | Histogram (`DURATION_BOUNDS_S`) | `s` | `execution.tx.execute` |
| `eth.el.validation_prefix.gas` | Histogram (`PREFIX_GAS_BOUNDS`) | `{gas}` | `execution.tx.execute` (`frame.validation_prefix_gas`) |
| `eth.el.gas.processed` | Counter (monotonic `Float64` Sum) | `{gas}` | `execution.frame.execute` (`frame.exec_gas_used`, `frame.state_gas_used`) |

### Open Alignment Question (Draft Review)

[bal-traces.md](./bal-traces.md#6-metrics-specification) defines derived EL metrics under the `execution.*` prefix (for example `execution.tx.duration`), whereas `pq-measurement-spec` uses `eth.el.*` to mirror `eth.cl.*` for Xatu's `otlp.metricNamePrefixes` allowlist. Reviewers should confirm whether:

1. Fleet-wide OTLP metrics stay under `eth.el.*` (matching `eth.cl.*` in `pq-measurement-spec`) while standardized OTel trace spans live under `execution.*` in this repository, **or**
2. Metric prefixes are unified under one namespace across both specs.

All attribute enums (`frame.mode`, `frame.role`, `frame.eval_path`, `frame.status`, `verify.scheme`, `verify.source`, `verify.outcome`, `tx.type`) are intentionally identical across both specifications so clients maintain a single instrumentation model.

---

## 7. Path Isolation Rules

To keep canonical block validation measurements strictly 1:1 with on-chain blocks:

- Canonical block import MUST set `frame.path="block_exec"` (or `"block_sync"` during historical sync).
- Iterative payload-building jobs MUST set `frame.path="block_build"`.
- Historical replay (`debug_traceBlock*`, `trace_*`, `eth_call`) MUST set `frame.path="rpc_simulate"`.
- Under parallel EIP-7928 BAL execution, clients MUST emit `execution.tx.execute` and `execution.frame.execute` once per canonical transaction without duplicating spans on commit.

---

## 8. Frame-Specific Configuration

Clients SHOULD support these options alongside the base tracing configuration in [general-traces.md](./general-traces.md):

| Option | Default | Description |
|--------|---------|-------------|
| `--tracing.frames` | `true` | Enable `execution.frame.*` spans when OTLP tracing is enabled |
| `--tracing.frames.detailed` | `false` | Enable high-cardinality `execution.frame.verify` child spans |

For metrics-only Xatu ingestion without exporting per-block OTLP traces, clients use the `pq-measurement-spec` selector `--telemetry-events=el_frames` (and optionally `el_frames_mempool`).

---

## 9. Validation

### 9.1 Compliance Checklist

- [ ] `execution.block` carries `frame.path`, `frame.tx_count`, and `frame.agg_enabled`
- [ ] `execution.tx.execute` carries `tx.type` and (for `frame_0x06`) `frame.count`, `frame.outcome`, `frame.exec_gas_used`, `frame.state_gas_used`
- [ ] `execution.frame.execute` emitted for each executed frame with correct parent `execution.tx.execute`
- [ ] Skipped or unreached frames do not emit fabricated zero durations
- [ ] Net `frame.state_gas_used` is `0` on reverted and batch-rolled-back frames
- [ ] When `frame.agg_enabled=true`, `execution.frame.aggregate_verify` is emitted under `execution.block`
- [ ] Resource attributes follow `general-traces.md` (`service.name`, `service.version`, `ethereum.network`, `ethereum.chain.id`)
- [ ] All `0x`-prefixed hashes are lowercase hex

---

## 10. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0-draft | 2026-12-07 | Initial draft aligned with EIP-8141 (`PROOF=3`, `HASCLAIM`), EIP-8037, EIP-8288, and `pq-measurement-spec#1` |

---

## 11. References

1. [EIP-8141: Frame Transactions](https://eips.ethereum.org/EIPS/eip-8141)
2. [EIP-8037: State Creation Gas Cost Increase (2D Gas)](https://eips.ethereum.org/EIPS/eip-8037)
3. [EIP-8288: Block-Level Proof Aggregation](https://eips.ethereum.org/EIPS/eip-8288)
4. [pq-measurement-spec EL Metrics PR #1](https://github.com/ethDreamer/pq-measurement-spec/pull/1)
5. [Xatu Sentry OTLP Prefix Ingestion PR #1075](https://github.com/ethpandaops/xatu/pull/1075)
6. [Standardizing Ethereum Client Tracing](./general-traces.md)
7. [EIP-7928 BAL Traces](./bal-traces.md)

---

## Appendix A: Example Trace (JSON)

Example captured from a live `bogota-devnet-3` block (`#35`, `601.2 us` total) containing three EIP-8141 transactions: a `leanSPHINCS` 3-frame transaction (`303.3 us`, native verifier `192.4 us`), a 4-frame atomic batch where `frame[2]` reverts and `frame[3]` is skipped (`74.3 us`), and a 2-frame transaction with a reverted body (`81.0 us`):

```json
{
  "resourceSpans": [{
    "resource": {
      "attributes": [
        {"key": "service.name", "value": {"stringValue": "reth"}},
        {"key": "service.version", "value": {"stringValue": "1.10.0-bogota3"}},
        {"key": "ethereum.network", "value": {"stringValue": "bogota-devnet-3"}},
        {"key": "ethereum.chain.id", "value": {"intValue": "3151908"}},
        {"key": "ethereum.fork", "value": {"stringValue": "bogota"}}
      ]
    },
    "scopeSpans": [{
      "scope": {
        "name": "execution_engine"
      },
      "spans": [
        {
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "0000000000000001",
          "name": "execution.block",
          "kind": 1,
          "startTimeUnixNano": "1796515200000000000",
          "endTimeUnixNano": "1796515200000601200",
          "attributes": [
            {"key": "block.number", "value": {"intValue": "35"}},
            {"key": "block.hash", "value": {"stringValue": "0xc3ec896b00000000000000000000000000000000000000000000000000000000"}},
            {"key": "block.gas_used", "value": {"intValue": "650000"}},
            {"key": "block.tx_count", "value": {"intValue": "3"}},
            {"key": "frame.path", "value": {"stringValue": "block_exec"}},
            {"key": "frame.tx_count", "value": {"intValue": "3"}},
            {"key": "frame.agg_enabled", "value": {"boolValue": false}}
          ]
        },
        {
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "0000000000000010",
          "parentSpanId": "0000000000000001",
          "name": "execution.tx.execute",
          "kind": 1,
          "startTimeUnixNano": "1796515200000010000",
          "endTimeUnixNano": "1796515200000313300",
          "attributes": [
            {"key": "tx.index", "value": {"intValue": "0"}},
            {"key": "tx.hash", "value": {"stringValue": "0xad86aab400000000000000000000000000000000000000000000000000000000"}},
            {"key": "tx.gas_used", "value": {"intValue": "618993"}},
            {"key": "tx.type", "value": {"stringValue": "frame_0x06"}},
            {"key": "frame.count", "value": {"intValue": "3"}},
            {"key": "frame.outcome", "value": {"stringValue": "valid"}},
            {"key": "frame.validation_prefix_gas", "value": {"intValue": "25122"}},
            {"key": "frame.exec_gas_used", "value": {"intValue": "40230"}},
            {"key": "frame.state_gas_used", "value": {"intValue": "97920"}}
          ]
        },
        {
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "0000000000000011",
          "parentSpanId": "0000000000000010",
          "name": "execution.frame.execute",
          "kind": 1,
          "startTimeUnixNano": "1796515200000015000",
          "endTimeUnixNano": "1796515200000207400",
          "attributes": [
            {"key": "frame.index", "value": {"intValue": "0"}},
            {"key": "frame.mode", "value": {"stringValue": "proof"}},
            {"key": "frame.role", "value": {"stringValue": "proof"}},
            {"key": "frame.eval_path", "value": {"stringValue": "native_verifier"}},
            {"key": "frame.status", "value": {"stringValue": "success"}},
            {"key": "frame.exec_gas_used", "value": {"intValue": "25000"}},
            {"key": "frame.state_gas_used", "value": {"intValue": "0"}},
            {"key": "verify.scheme", "value": {"stringValue": "leansphincs"}},
            {"key": "verify.source", "value": {"stringValue": "computed"}}
          ]
        },
        {
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "0000000000000012",
          "parentSpanId": "0000000000000010",
          "name": "execution.frame.execute",
          "kind": 1,
          "startTimeUnixNano": "1796515200000210000",
          "endTimeUnixNano": "1796515200000227300",
          "attributes": [
            {"key": "frame.index", "value": {"intValue": "1"}},
            {"key": "frame.mode", "value": {"stringValue": "verify"}},
            {"key": "frame.role", "value": {"stringValue": "self_verify"}},
            {"key": "frame.eval_path", "value": {"stringValue": "evm"}},
            {"key": "frame.status", "value": {"stringValue": "success"}},
            {"key": "frame.exec_gas_used", "value": {"intValue": "122"}},
            {"key": "frame.state_gas_used", "value": {"intValue": "0"}}
          ]
        },
        {
          "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
          "spanId": "0000000000000013",
          "parentSpanId": "0000000000000010",
          "name": "execution.frame.execute",
          "kind": 1,
          "startTimeUnixNano": "1796515200000230000",
          "endTimeUnixNano": "1796515200000258700",
          "attributes": [
            {"key": "frame.index", "value": {"intValue": "2"}},
            {"key": "frame.mode", "value": {"stringValue": "sender"}},
            {"key": "frame.role", "value": {"stringValue": "user_op"}},
            {"key": "frame.eval_path", "value": {"stringValue": "evm"}},
            {"key": "frame.status", "value": {"stringValue": "success"}},
            {"key": "frame.exec_gas_used", "value": {"intValue": "15108"}},
            {"key": "frame.state_gas_used", "value": {"intValue": "97920"}}
          ]
        }
      ]
    }]
  }]
}
```
