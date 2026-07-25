# Comprehensive Audit & Improvement Plan for Memorised-Them-All (MTA)

**Based on deep codebase analysis of v3.3.0 (RELEASED) — Theme-Z additive bricks complete, now starting Theme-Z breaking set for v4.0.0**

---

## Executive Summary

MTA is a **mature, production-hardened** local-first knowledge-graph memory system for AI assistants. Current state:
- **v3.3.0 RELEASED** on all channels (PyPI, GitHub Release, Homebrew, GHCR, `.mcpb`) — commit `a3bf645`, PR #110/#111
- **5 additive Theme-Z bricks shipped**: WP-120 typed relations, WP-123 salience/confidence, WP-123b provenance spans, WP-121 entity sub-types (schema half), WP-134 recall provenance
- **360 tests pass / 2 skip** on `develop` (now merged to `main`)
- **Inflection point passed**: additive bricks delivered as v3.3.0 minor

**Next milestone: v4.0.0 major** — Theme-Z breaking set:
1. **WP-122** Community-algo determinism pin (NetworkX Louvain default, Leiden opt-in) — changes partitions
2. **WP-123/134** Fact salience/confidence + provenance spans → recall/render v2 + export-format v2
3. **WP-121** Entity sub-types (per-script `_SCRIPT_BLOCKS` normalization, 4 proofs/script)
4. **WP-131** Opt-in hybrid retrieval (safetensors-only, hash-pinned, BM25 re-rank only)
5. **WP-132** Layout/table-aware chunk boundaries (consume WP-111a table model)
6. **WP-133** Token frugality: `MTA_RECALL_BUDGET` default 16KB hard cap
7. **Full [C5] Migration Machinery** (NEW — physical migration, sentinel, abort-on-backup-fail)
8. **Schema v3 bump** (`store.SCHEMA_VERSION=3`) + full re-digest migration path

All invariants held: token-free, deterministic, model-free, local, atomic, no-egress.

---

## 1. Deep-Dive Audit Findings (Multi-Perspective Analysis)

### 1.1 Architecture & Design (Software Architect Lens)
| Strength | Risk / Gap |
|----------|------------|
| ✅ Clean separation: transport (MCP stdio/HTTP/REST) ↔ engine (digest/recall/render) ↔ storage (graph/vectors/BM25) | ⚠️ **Schema version single-source violation**: `store.SCHEMA_VERSION=2` but `digest.py` stamps version; ROADMAP_V3 [C5] requires single source |
| ✅ Deterministic, model-free, token-free by design (byte-caps, BM25, hash embeddings) | ⚠️ **Community algorithm non-determinism** [C1]: Leiden vs NetworkX Louvain vs greedy produce different partitions → different `graph.json` bytes |
| ✅ Cross-process SWMR locking (`fcntl`/`msvcrt`), lockfiles outside project dir | ⚠️ **Windows reader concurrency limited** (msvcrt = exclusive only) — documented, acceptable |
| ✅ Single shared crash-safe writer (`_io.atomic_write_text`) across modules [C2] | ⚠️ **Convert path**: need full audit of ALL `.md` writes use atomic writer (test `test_convert_md_write_is_atomic` only greps pattern) |
| ✅ Incremental digest via content-hash manifest (machine-local, portable memory) | ⚠️ **Manifest not in export bundle** (by design) → imported memory re-converts everything |

### 1.2 Core Engine Correctness (Systems Engineer Lens)
| Module | Verdict | Key Findings |
|--------|---------|--------------|
| **store.py** | ✅ Strong | Migration registry `_MIGRATIONS`, backup-before-overwrite, forward-migrate in-memory, newer-store read-recallable |
| **digest.py** | ✅ Strong | Per-file timeout isolation (spawn+kill), inline fast-path for text/data, content-hash dedup, recursive archive expansion with bomb guards |
| **recall.py** | ✅ Strong | BM25 with pre-tokenised cache (R-13), byte-cap clipping (token-free), provenance spans (WP-134), federated multi-project, lexical overlap guard |
| **extract.py** | ✅ Strong | Deterministic entity/relation/fact extraction, Bengali support, salience+confidence (WP-123), sub-types (WP-121), PII suppression |
| **graph.py** | ⚠️ **Critical** | Community detection non-deterministic across optional deps [C1]; typed relations (WP-120) additive but direction canonicalization needs audit |
| **resolve.py** | ✅ Strong | Brahmic-range normalization (WP-101/R-16), length-aware threshold (WP-102/R-17), blocking keys (R-14), pure-Python fuzzy fallback (WP-183) |
| **embed.py** | ✅ Strong | Hash embeddings, numpy-optional (WP-181a), pure-Python dot product parity |
| **segment.py** | ✅ Strong | Heading-aware chunking, sentence-boundary packing, provenance tracking |
| **convert.py** | ✅ Strong | MarkItDown + Tesseract + LibreOffice legacy Office, Bengali delegacifier, broken-font detection, decompression bomb guards |
| **bangla_legacy.py** | ✅ Strong | Mukti-ported Bijoy→Unicode, font-aware OOXML delegacifier, vetted reorder repair (রম্ন→রু) |
| **locks.py** | ✅ Strong | Cross-process SWMR, lockfiles in `state/locks/`, auto-release on death |
| **_io.py** | ✅ Strong | Single atomic writer, `newline=""` for cross-OS byte identity, Windows retry |
| **interchange.py** | ✅ Strong | Diff/import/merge with content-hash dedup, portable exports (GraphML/CSV) |

### 1.3 CI/CD & Release Engineering (DevOps / Supply-Chain Lens)
| Pipeline | Status | Gaps |
|----------|--------|------|
| **CI (ci.yml)** | ✅ Green | 3 OSes × 2 Python versions; offline matrix + conversion-e2e lane + version-check + build + `.mcpb` smoke |
| **Release (release.yml)** | ✅ Hardened | OIDC PyPI, single-build, SBOM (CycloneDX), cosign keyless single-file `*.sigstore.json` bundle, Homebrew tap auto-bump (continue-on-error), halt-on-partial |
| **Docker (docker.yml)** | ✅ Multi-arch | GHCR push, but **Docker not installed locally** (R-01) — clean-image matrix runs only in CI |
| **Supply-chain** | ✅ Strong | SHA-pinned actions, `constraints.txt` (CI-09 deferred), pip-audit + pip-licenses (informational) |
| **Version gate** | ✅ Enforced | `scripts/check_versions.py` asserts 7 surfaces agree (pyproject, manifest, server.json, glama, plugin, marketplace, CITATION) |

### 1.4 Testing & Quality (QA Engineer Lens)
| Metric | Value |
|--------|-------|
| **Total tests** | 42 test files, ~360 passing / 2 skipped on `develop` |
| **Coverage lanes** | Offline core (all 3 OSes), conversion-e2e (Ubuntu + Tesseract), MCP stdio tool registration |
| **Critical gates** | Determinism (byte-identical graph/json/memory), token-free (byte caps), migration, concurrency, security (bomb caps), Bengali fidelity |
| **Missing** | ✅ Property tests for byte-caps, atomic writes, large/degenerate graph fuzzing (ROADMAP WP-105) |
| **Missing** | ✅ Cross-env determinism matrix (Leiden/igraph/numpy/rapidfuzz presence × PYTHONHASHSEED × OS) — ROADMAP WP-103 |

### 1.5 Documentation & UX (Technical Writer / DX Lens)
| Surface | Status |
|---------|--------|
| **README.md** | ✅ Reframed cross-AI (v2.6.2), living-memory narrative, install matrix |
| **CHANGELOG.md** | ✅ Detailed, every release |
| **SECURITY.md** | ✅ Threat model, supply-chain, bomb caps, no-egress |
| **CITATION.cff** | ✅ Current |
| **Glama / Claude marketplace / PyPI** | ✅ Synced at v3.3.0 |
| **Commands (`commands/`)** | ✅ `/memorise`, `/memory-status` slash commands for Claude |
| **Skills (`skills/`)** | ✅ `memorise` skill |

---

## 2. Essential Upgradations & Optimizations (Prioritized for v4.0.0)

### P0 — IMMEDIATE (v4.0.0 Blockers)

| # | Action | Contracts Touched | Effort | Risk |
|---|--------|-------------------|--------|------|
| **P0-1** | **Full atomic write audit** — verify ALL `convert.py` output paths use `atomic_write_text` (not just grep pattern) | [C2] | S | Low |
| **P0-2** | **Audit typed-relation direction canonicalization** in `graph.py:_bump_edge` (WP-120) — ensure `rels` stored relative to `sorted((u,v))` not insertion order [C1] | [C1] | S | Med |
| **P0-3** | **Schema version single-source**: move version to `store.SCHEMA_VERSION` only; `digest.py` imports it; add CI gate | [C5] | S | Low |

### P1 — v4.0.0 BREAKING SET (Theme-Z Completion — Sequential Dependencies)

| # | Work Package | Description | Contracts Touched | Effort | Risk |
|---|--------------|-------------|-------------------|--------|------|
| **P1-1** | **WP-122** Community-algo determinism pin | Default → NetworkX Louvain (seed=7, threshold=1e-8, canonical node ordering); Leiden opt-in (`MTA_COMMUNITY_ALGO=leiden`); greedy removed from auto | [C1] **BREAKING** | L | **High** |
| **P1-2** | **WP-123/134** Fact salience/confidence + provenance spans → recall/render v2 | Rank by salience, cite by offset; export-format v2 with spans | [C1],[C5] | L | Med |
| **P1-3** | **WP-121** Entity sub-types (per-script `_SCRIPT_BLOCKS`) | 4 proofs/script: (1) `_norm` preserves marks, (2) no-skeleton test, (3) minimal-pair gate, (4) blocking parity re-proven | [C1],[C5] | L | **High** |
| **P1-4** | **WP-131** Opt-in hybrid retrieval | Safetensors-only, hash-pinned, BM25 re-rank only, carved out of [C1] | [C1],[C3],[C4] | L | **High** |
| **P1-5** | **WP-132** Layout/table-aware chunk boundaries | Consume WP-111a table model; never re-segment mid-row | — | M | Med |
| **P1-6** | **WP-133** Token frugality | `MTA_RECALL_BUDGET` default 16KB hard cap; deterministic trailing-hit drop | [C1] | M | Med |
| **P1-7** | **WP-113** Conversion caching | Consume WP-140 manifest; cache key = content-hash ⊕ converter-fingerprint | — | M | Med |
| **P1-8** | **Full [C5] Migration Machinery** (NEW — not in ROADMAP_V3 table but REQUIRED):<br/>- Physical in-place migration under write lock via `mta migrate --project <name>`<br/>- Atomic multi-file commit (`.migrating` sentinel → stage `graph.json`+`vectors.*`+`bm25_index.json` → swap → clear)<br/>- Backup-before-write that **ABORTS on failure** (not best-effort)<br/>- Schema-version single-source (`digest.py` stamps `store.SCHEMA_VERSION`)<br/>- Contiguous `_MIGRATIONS` chain CI check<br/>- Lossy-forward semantics documented (`mode=migrated-v1`), recall-parity gate vs pre-migration v1<br/>- Crash-injection tests (kill after sentinel / mid-swap) | [C5] | **L** | **Critical** |
| **P1-9** | **Schema v3 bump** (`store.SCHEMA_VERSION=3`) + export-format v2 + full re-digest migration path | [C5] | L | Critical |

### P2 — ADDITIVE IMPROVEMENTS (v3.3.x / v3.4.0 — Parallelizable)

| # | Work Package | Description | Contracts Touched | Effort | Risk |
|---|--------------|-------------|-------------------|--------|------|
| **P2-1** | **WP-103** CI/coverage truthing | Cross-env determinism matrix (fractional factorial: 12 combos of leidenalg/igraph/numpy/rapidfuzz × PYTHONHASHSEED × OS) + Py 3.13 + Docker clean-image lane | [C1] | M | Med |
| **P2-2** | **WP-104** Reproducible lockfile with hashes | `pip-tools`/`uv` + `constraints.txt` hashes | [C4] | S | Low |
| **P2-3** | **WP-105** Test depth | Property tests (Hypothesis) for byte-caps, atomic writes, large/degenerate graph fuzzing | [C1],[C2] | M | Med |
| **P2-4** | **WP-111a** CSV/XLSX → clean Markdown tables | Own table data model + golden-diff fixtures | — | M | Med |
| **P2-5** | **WP-112a** OCR engine quality | DPI/deskew/preprocessing; multi-lang auto-detect advisory; confidence floor | [C1] (carved out) | M | Med |
| **P2-6** | **WP-124** Graph hygiene | Dedup/junk filtering, centrality + theme-size in `memory_overview` | — | M | Low |
| **P2-7** | **WP-125** Deterministic GraphML/GEXF/CSV exports | Verify completeness (already in `render.py`) | — | S | Low |
| **P2-8** | **WP-127** Table/numeric-fact recall view | Token-free cited slice | — | M | Med |
| **P2-9** | **WP-130** Recall query filters | Doc/entity-type/theme (already in v3.1, verify completeness) | — | S | Low |
| **P2-10** | **WP-144** Multi-project/federated recall | Already in v3.1, verify edge cases | — | S | Low |
| **P2-11** | **WP-181b prep** Deprecation notices for default deps | Add `[ocr]`,`[pdf]`,`[office]`,`[hybrid]` extras, emit notice on default install | [C4],[ADR-010] | S | Low |

### P3 — LONG TERM / OPTIONAL (v4.x+)

| # | Work Package | Description | Effort | Risk |
|---|--------------|-------------|--------|------|
| **P3-1** | **WP-126** Opt-in zero-network static HTML viewer | CSP `default-src 'none'`, inlined JSON, XSS test | L | Med |
| **P3-2** | **WP-141** Snapshot/rollback | Records schema_version, restore via `load_graph`/`migrate_doc` | M | Med |
| **P3-3** | **WP-142** `forget --secure` | Overwrite all `state/`, `http_token`, per-device store, `_unpacked/`, snapshots | S | Med |
| **P3-4** | **WP-143** Encryption-at-rest | Whole corpus + `state/` secrets, argon2id/scrypt KDF, non-interactive key source (`MTA_PASSPHRASE` env / OS keychain) | L | **High** |
| **P3-5** | **WP-180** Granular extras | `[ocr]`,`[pdf]`,`[office]`,`[hybrid]`,`[all]` + deprecation timeline | M | Low |
| **P3-6** | **WP-181a** Complete numpy-free core | Embed dot product already pure-Python | S | Low |
| **P3-7** | **WP-183** rapidfuzz pure-Python fallback parity proof | Already implemented, need corpus proof | S | Low |
| **P3-8** | **Remote MCP recipe polish** | HTTPS + auth, documented `mta serve --http` | M | Low |
| **P3-9** | **winget/Scoop/Choco auto-bump** | From signed artifacts (like Homebrew) | M | Low |

---

## 3. Cross-Cutting Concerns & Invariant Protection

| Invariant | Current Guard | Gap | Action |
|-----------|---------------|-----|--------|
| **Token-free** | Byte caps in `recall.py:_clip_bytes`, `test_token_free.py` | No property test for adversarial payload injection | **WP-105** property tests |
| **Determinism** | `test_v2_invariants.py` (same-machine run-to-run) | No cross-env matrix (Leiden/igraph/numpy/rapidfuzz × PYTHONHASHSEED × OS) | **WP-103** |
| **Atomic writes** | Single `_io.atomic_write_text`, `test_atomic_io.py` | Convert path grep-only verification | **P0-1** full audit |
| **No egress** | `MTA_AUTO_UPDATE=off` in CI, `SECURITY.md` | No automated no-egress test | **WP-103** add CI no-egress test |
| **Supply-chain** | SHA-pinned actions, SBOM, cosign bundle, `constraints.txt` | Lockfile hashes not committed (CI-09 deferred) | **WP-104** |
| **Migration safety** | In-memory forward-migrate, backup best-effort | No physical migration, no abort-on-backup-fail, no sentinel | **P1-8** full [C5] |

---

## 4. Validation & Rollout Plan for v4.0.0

| Phase | Gate | Validation |
|-------|------|------------|
| **P1-1** (Community pin) | CI determinism matrix passes (WP-103) | Byte-identical `graph.json` across all env combos |
| **P1-8** (Migration) | Crash-injection tests | 100 kills at each step → 0 data loss, 100% rollback or clean resume |
| **P1-9** (Schema v3) | Frozen fixtures | v1→v2→v3 recall-parity vs pre-migration; fresh digest = migrated digest (byte-identical where v3 fields populated) |
| **All P1** | Full CI matrix green | Ubuntu/macOS/Windows × 3.10/3.12/3.13; `pytest tests/` 400+ pass, conversion-e2e green |

---

## 5. Dependency Graph & Critical Path

```
P2-1 (WP-103: Determinism matrix infra) 
    │
    ├─► P1-1 (WP-122: Community pin) ──► P1-2 (WP-123/134: Recall v2)
    │                                      │
    │                                      ▼
    │                                 P1-3 (WP-121: Sub-types + per-script norm)
    │                                      │
    │                                      ▼
    │                                 P1-4 (WP-131: Hybrid retrieval)
    │                                      │
    │                                      ▼
    │                                 P1-8 (Migration Machinery [C5]) ◄── P1-9 (Schema v3)
    │
    ├─► P2-4 (WP-111a: Table model) ──► P1-5 (WP-132: Chunk boundaries)
    │
    ├─► P1-6 (WP-133: Token budget)
    │
    └─► P2-7 (WP-113: Conversion caching)
```

**Critical Path Length**: ~20-30 developer-weeks (single dev: 5-7 months)
- P1-1 through P1-9 are largely sequential due to data dependencies
- P2 items can run in parallel with P1 after P2-1 infra is ready

---

## 6. Immediate Next Steps

```bash
# 1. Verify current state (already done)
git checkout develop && git pull
# Both main and develop at v3.3.0 (commit d09904a)

# 2. Run full test suite locally (offline lane)
MTA_AUTO_UPDATE=off pytest tests/ -q --ignore=tests/test_e2e_cli.py --ignore=tests/test_conversion_e2e.py

# 3. Run conversion-e2e if Tesseract available
# sudo apt-get install tesseract-ocr && MTA_AUTO_UPDATE=off pytest tests/test_conversion_e2e.py -q

# 4. Version check
python scripts/check_versions.py

# 5. Build artifacts
python -m build && twine check dist/*

# 6. Start P0-1: Full atomic write audit
grep -rn "write_text\|open.*'w'" mta/core/convert.py
# Verify every output path uses atomic_write_text
```

**First implementation branch**: `wp-122-community-algo-pin` (P1-1) — requires P2-1 (determinism matrix) to validate.

---

## 7. Risk Register Updates (Post-Audit)

| ID | Risk | Likelihood | Impact | Mitigation | Status |
|----|------|------------|--------|------------|--------|
| **R-20** | Community algorithm non-determinism breaks [C1] byte-identity | **High** | **High** | WP-122 pin NetworkX Louvain as sole default | **Open** |
| **R-21** | Migration machinery absent → v1 stores silently corrupted on downgrade | Med | High | WP-100 backup helps; full [C5] in P1-8 | **Open** |
| **R-22** | Convert `.md` write not atomic (missed path) | Low | Med | P0-1 audit + test hardening | **Open** |
| **R-23** | Typed-relation direction non-canonical → [C1] drift | Low | Med | P0-2 audit `graph.py:_bump_edge` rels orientation | **Open** |
| **R-24** | Manifest not portable → imported memory re-converts everything | Low | Low | Documented; WP-113 caches conversions | **Accepted** |
| **R-25** | Schema version dual-source (`store.py` + `digest.py`) | Med | Med | P0-3 single-source fix | **Open** |

---

## 8. Summary Recommendation

**v3.3.0 is shipped.** The additive Theme-Z bricks are delivered.

**Execute P1 breaking set sequentially**: WP-122 (community pin) → WP-123/134 (recall/render v2) → WP-121 (sub-types + per-script norm) → WP-131 (hybrid opt-in) → WP-132/133 (chunking + budget) → **[C5] Migration Machinery** → Schema v3 bump → **v4.0.0 tag**.

**Run P2 additive improvements in parallel** once determinism matrix infra (P2-1) is ready.

All invariants (token-free, deterministic, model-free, local, atomic, no-egress) held throughout.