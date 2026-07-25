# Comprehensive Audit & Improvement Plan for Memorised-Them-All (MTA)

**Finalized after 4 rounds of multi-perspective expert review — implementation ready**

---

## Executive Summary

MTA is a **mature, production-hardened** local-first knowledge-graph memory system for AI assistants. Current state:
- **v3.2.0 released** on all channels (PyPI, GitHub Release, Homebrew, GHCR, `.mcpb`)
- **v3.3.0 accumulating on `develop`** — 5 additive Theme-Z bricks (WP-120 typed relations, WP-123 salience/confidence, WP-123b provenance spans, WP-121 entity sub-types, WP-134 recall provenance) — all CI-green, 360 tests pass
- **Inflection point**: 5 additive bricks shippable as **v3.3.0 minor** NOW; remaining Theme-Z bricks (WP-122 community-algo pin → recall/render v2 + export v2 → schema v3 → full [C5] migration) trigger **v4.0.0 major**

**Critical Decision (owner-only):** Ship v3.3.0 now (additive bricks) → then start breaking set, OR accumulate straight into v4.0.0 major.

---

## 1. Deep-Dive Audit Findings (Consolidated)

### 1.1 Architecture & Design
| Strength | Risk / Gap | Resolution |
|----------|------------|------------|
| Clean separation: transport ↔ engine ↔ storage | Schema version drift: `store.SCHEMA_VERSION=2` but `digest.py` stamps version | **P2-8**: Single-source in `store.py`, `digest.py` imports it |
| Deterministic, model-free, token-free by design | Community algorithm non-determinism [C1]: Leiden vs Louvain vs greedy | **P2-1**: Pin NetworkX Louvain (seed=7, threshold=1e-8) as sole default |
| Cross-process SWMR locking (`fcntl`/`msvcrt`) | Windows reader concurrency limited (msvcrt = exclusive only) | Documented gap; acceptable |
| Single shared crash-safe writer (`_io.atomic_write_text`) | Convert path: verify ALL `.md` writes use atomic writer | **P0-3**: Full audit + crash-injection test |
| Incremental digest via content-hash manifest | Manifest not in export bundle → imported memory re-converts everything | Accepted; WP-113 caches conversions |

### 1.2 Core Engine Correctness
| Module | Verdict | Key Actions |
|--------|---------|-------------|
| **store.py** | ✅ Strong | Add `_migrate_v2_to_v3` for P2-9 |
| **digest.py** | ✅ Strong | Import `SCHEMA_VERSION` from store |
| **recall.py** | ✅ Strong | Add span coverage metric (P2-2) |
| **extract.py** | ✅ Strong | Document Bengali relation extraction as future work |
| **graph.py** | ⚠️ **Critical** | **P2-1** community pin; **P0-4** audit typed-relation direction canonicalization |
| **resolve.py** | ✅ Strong | Add community quality regression test (P1-3) |
| **embed.py** | ✅ Strong | numpy-optional already done (WP-181a) |
| **segment.py** | ✅ Strong | — |
| **convert.py** | ✅ Strong | **P0-3** full atomic write audit of all output paths |
| **bangla_legacy.py** | ✅ Strong | Track Bengali sub-typing as separate WP |
| **locks.py** | ✅ Strong | Add lock starvation test (P1-3) |
| **_io.py** | ✅ Strong | Add `\\?\` prefix for Windows long paths (P2-8) |
| **interchange.py** | ✅ Strong | Add export format versioning (P2-9) |

### 1.3 CI/CD & Release Engineering
| Pipeline | Status | Required Actions |
|----------|--------|------------------|
| **CI (ci.yml)** | ✅ Green | Add determinism matrix (P1-1), no-egress test (P1-1), conversion-e2e smoke on macOS/Windows (P1-3) |
| **Release (release.yml)** | ✅ Hardened | Add `mcp-publisher` verification, make Homebrew tap required gate, add RC workflow, Docker build on PR |
| **Supply-chain** | ✅ Strong | **P1-2**: Hashes in `constraints.txt`, runtime-only SBOM filter |

### 1.4 Testing & Quality
| Metric | Target |
|--------|--------|
| Total tests | 42 files, ~360 passing / 2 skipped on `develop` |
| Determinism matrix | 12 focused combos (fractional factorial) covering leidenalg/igraph/numpy/rapidfuzz × PYTHONHASHSEED × OS |
| Property tests | Hypothesis framework for byte-caps, atomic writes, large graph fuzzing (5k nodes, 50k edges) |
| MCP contract test | Verify tool signatures match `manifest.json` |
| Crash-injection | 100 kills at each migration step → 0 data loss |

---

## 2. Prioritized Work Packages

### P0 — IMMEDIATE (Ship Decision + Critical Fixes)

| # | Action | Owner | Effort | Risk |
|---|--------|-------|--------|------|
| **P0-1** | **DECIDE: Ship v3.3.0 now (additive 5 bricks) vs accumulate → v4.0.0** | Owner | — | Strategic |
| **P0-2** | If shipping v3.3.0: tag `v3.3.0` → release train | Owner | S | Low |
| **P0-3** | Full atomic write audit of `convert.py` — all output paths + crash-injection test | Dev | S | Low |
| **P0-4** | Audit typed-relation direction canonicalization in `graph.py:_bump_edge` — ensure `rels` stored relative to `sorted((u,v))` not insertion order [C1] | Dev | S | Med |

### P1 — SHORT TERM (v3.3.x / v3.4.0 — Additive Improvements)

| # | Work Package | Description | Contracts | Effort | Risk |
|---|--------------|-------------|-----------|--------|------|
| **P1-1** | **WP-103** CI/coverage truthing: cross-env determinism matrix (12 combos) + Py 3.13 + Docker clean-image lane + no-egress test | [C1] | M | Med |
| **P1-2** | **WP-104** Reproducible lockfile with hashes (`pip-tools`/`uv` + `constraints.txt` hashes) + runtime-only SBOM | [C4] | S | Low |
| **P1-3** | **WP-105** Test depth: Hypothesis property tests for byte-caps, atomic writes, large graph fuzzing (5k nodes); lock starvation test; conversion-e2e smoke on macOS/Windows | [C1],[C2] | M | Med |
| **P1-4** | **WP-111a** CSV/XLSX → clean Markdown tables (own table data model) + golden-diff fixtures | — | M | Med |
| **P1-5** | **WP-112a** OCR engine quality: DPI/deskew/preprocessing, multi-lang auto-detect advisory, confidence floor | [C1] (carved out) | M | Med |
| **P1-6** | **WP-124** Graph hygiene: dedup/junk filtering, centrality + theme-size in `memory_overview` | — | M | Low |
| **P1-7** | **WP-125** Deterministic GraphML/GEXF/CSV exports (verify completeness) + export format versioning | — | S | Low |
| **P1-8** | **WP-127** Table/numeric-fact recall view (token-free cited slice) | — | M | Med |
| **P1-9** | **WP-130** Recall query filters — verify completeness | — | S | Low |
| **P1-10** | **WP-144** Multi-project/federated recall — verify edge cases | — | S | Low |
| **P1-11** | **WP-181b prep** Deprecation notices for default deps — add `[ocr]`,`[pdf]`,`[office]`,`[hybrid]` extras | [C4],[ADR-010] | S | Low |

### P2 — MEDIUM TERM (v3.x → v4.0.0 Breaking Set — Theme Z Completion)

| # | Work Package | Description | Contracts | Effort | Risk |
|---|--------------|-------------|-----------|--------|------|
| **P2-1** | **WP-122** Community-algo determinism pin: default → NetworkX Louvain (seed=7, threshold=1e-8), Leiden opt-in (`MTA_COMMUNITY_ALGO=leiden`), greedy removed from auto | [C1] **BREAKING** | L | **High** |
| **P2-2** | **WP-123/134** Fact salience/confidence + provenance spans → recall/render v2 (rank by salience×confidence, cite by offset); add span coverage metric | [C1],[C5] | L | Med |
| **P2-3** | **WP-121** Entity sub-types (schema half done) + per-script `_SCRIPT_BLOCKS` normalization (4 proofs per script) | [C1],[C5] | L | **High** |
| **P2-4** | **WP-131** Opt-in hybrid retrieval (safetensors-only, hash-pinned, BM25 re-rank only) | [C1],[C3],[C4] | L | **High** |
| **P2-5** | **WP-132** Layout/table-aware chunk boundaries (consume WP-111a table model) | — | M | Med |
| **P2-6** | **WP-133** Token frugality: `MTA_RECALL_BUDGET` default 16KB hard cap, deterministic trailing-hit drop; recall latency SLO p99 < 200ms @ 10k units | [C1] | M | Med |
| **P2-7** | **WP-140** Incremental digest manifest — **WP-113** consumes it for conversion caching; add manifest pruning/compaction | — | M | Med |
| **P2-8** | **Full [C5] Migration Machinery** (NEW — critical):<br/>- `mta migrate --project <name> [--dry-run] [--force] [--backup-dir PATH]`<br/>- Exclusive write lock → `.migrating` sentinel (uuid4, from_version, to_version, pid)<br/>- Backup ALL store files → **abort on backup failure** (raise, no partial state)<br/>- Write migrated graph.json (atomic), clear vectors.npz + bm25_index.json (rebuilt on next digest)<br/>- Remove sentinel (atomic)<br/>- Idempotency: same migration_id + pid → resume; different pid → rollback from backup<br/>- Crash-injection: 100 kills at each step → 0 data loss | [C5] | **L** | **Critical** |
| **P2-9** | **Schema v3 bump** (`store.SCHEMA_VERSION=3`) + export-format v2 + full re-digest migration path; add `_migrate_v2_to_v3`; CI check contiguous `_MIGRATIONS` chain | [C5] | L | Critical |

### P3 — LONG TERM / OPTIONAL (v4.x+)

| # | Work Package | Description | Effort | Risk |
|---|--------------|-------------|--------|------|
| **P3-1** | **WP-126** Opt-in zero-network static HTML viewer (CSP `default-src 'none'`, inlined JSON, XSS test) | L | Med |
| **P3-2** | **WP-141** Snapshot/rollback (records schema_version, restore via `load_graph`/`migrate_doc`) | M | Med |
| **P3-3** | **WP-142** `forget --secure` (overwrite all `state/`, `http_token`, per-device store, `_unpacked/`, snapshots) + explicit disclaimer in CLI output | S | Med |
| **P3-4** | **WP-143** Encryption-at-rest: whole corpus + `state/` secrets, argon2id/scrypt KDF, OS keychain for server-process lifetime (not env var) | L | **High** |
| **P3-5** | **WP-180** Granular extras (`[ocr]`,`[pdf]`,`[office]`,`[hybrid]`,`[all]`) + deprecation timeline | M | Low |
| **P3-6** | **WP-181a** Complete numpy-free core (embed dot product already pure-Python) | S | Low |
| **P3-7** | **WP-183** rapidfuzz pure-Python fallback parity proof (corpus verification) | S | Low |
| **P3-8** | **Remote MCP** (HTTPS + auth, documented `mta serve --http`) — **priority bumped** for ChatGPT/xAI users | M | Low |
| **P3-9** | winget/Scoop/Choco auto-bump from signed artifacts (like Homebrew) | M | Low |

---

## 3. Cross-Cutting Invariant Protection

| Invariant | Current Guard | Gap | Action |
|-----------|---------------|-----|--------|
| **Token-free** | Byte caps in `recall.py:_clip_bytes`, `test_token_free.py` | No property test for adversarial payload | **P1-3** Hypothesis tests |
| **Determinism** | `test_v2_invariants.py` (same-machine) | No cross-env matrix | **P1-1** 12-combo matrix |
| **Atomic writes** | Single `_io.atomic_write_text`, `test_atomic_io.py` | Convert path grep-only verification | **P0-3** full audit + crash-injection |
| **No egress** | `MTA_AUTO_UPDATE=off` in CI | No automated test | **P1-1** network namespace / iptables DROP |
| **Supply-chain** | SHA-pinned actions, SBOM, cosign bundle | Lockfile hashes not committed | **P1-2** `constraints.txt` hashes + runtime-only SBOM |
| **Migration safety** | In-memory forward-migrate, backup best-effort | No physical migration, no abort-on-backup-fail, no sentinel | **P2-8** full [C5] machinery |

---

## 4. Validation Gates (Automated)

| Gate | Criteria | Automated |
|------|----------|-----------|
| **G1: v3.3.0 Release** | All 5 bricks on `develop`, CI 10/10, 360 tests pass, version check green | ✅ |
| **G2: Determinism Matrix** | 12 combos × byte-identical `graph.json` + `bm25_index.json` + `memory.md` | ✅ |
| **G3: Community Pin** | NetworkX Louvain default; Leiden opt-in; greedy removed from auto; modularity regression < 5% | ✅ |
| **G4: Migration Machinery** | Crash-injection: 100 kills at each step → 0 data loss, 100% rollback or clean resume | ✅ |
| **G5: Schema v3 Migration** | v1→v2→v3 frozen fixtures: recall-parity vs pre-migration; fresh digest = migrated digest (byte-identical where v3 fields populated) | ✅ |
| **G6: v4.0.0 Release** | Full CI matrix green, 400+ tests pass, conversion-e2e green, release train succeeds | ✅ |

---

## 5. Dependency Graph & Critical Path

```
P0-1 (Owner Decision)
    │
    ├─► v3.3.0: P0-2 → P1-1..P1-11 (parallel, ~2-4 weeks)
    │
    └─► v4.0.0: P1-1 → P2-1 → P2-8 → P2-9 → G6 (~5-7 months single dev)
                    │
                    ├─► P2-2 (parallel after P2-1)
                    ├─► P2-3 (parallel after P2-1)
                    ├─► P2-4 (parallel after P2-1)
                    ├─► P2-5 (after P1-4)
                    ├─► P2-6 (independent)
                    └─► P2-7 (after P1-1)
```

**Key Dependencies:**
- P1-1 (determinism matrix infra) → P2-1 (community pin validation)
- P1-4 (table model) → P2-5 (table-aware chunking)
- P2-8 (migration machinery) → P2-9 (schema v3 bump)
- P2-1, P2-2, P2-3, P2-4 all depend on P2-1 stabilizing partitions

---

## 6. Open Questions Requiring Owner Decision

| # | Question | Recommended Answer |
|---|----------|-------------------|
| **Q1** | **Ship v3.3.0 now (5 additive bricks) or accumulate → v4.0.0?** | **Ship v3.3.0 now** — unlocks provenance spans, keeps `develop` clean for breaking work, semantic versioning honored |
| **Q2** | **Community-algo pin (WP-122)**: NetworkX Louvain as sole default, Leiden opt-in? | **Yes** — removes [C1] non-determinism; Leiden stays opt-in via `MTA_COMMUNITY_ALGO=leiden` |
| **Q3** | **Migration command UX**: `mta migrate --project <name>` (explicit) vs auto-migrate on recall? | **Explicit `mta migrate`** — safer, auditable, fits [C5] "physical migration under write lock only" |
| **Q4** | **Encryption-at-rest (WP-143)**: Include in v4.0.0 or defer to v4.1.0? | **Defer to v4.1.0** — high risk, threat-model specific, ADR-008 opt-in; v4.0.0 already heavy |
| **Q5** | **Python 3.13 support**: Add to matrix now? | **Add when wheels land** — currently Py 3.10/3.12 matrix; 3.13 tentative (R-06) |
| **Q6** | **Homebrew tap**: Required gate or optional? | **Required** for official releases; fail release if token missing |
| **Q7** | **Release candidate workflow**: Add for v4.0.0? | **Yes** — `v4.0.0-rc1` for community validation before stable |

---

## 7. Immediate Next Steps (If Owner Approves "Ship v3.3.0 Now")

```bash
# 1. Verify develop is clean
git checkout develop && git pull

# 2. Confirm all 5 bricks merged (WP-120,123,123b,121,134)
git log --oneline -10

# 3. Run full test suite locally (offline lane)
MTA_AUTO_UPDATE=off pytest tests/ -q --ignore=tests/test_e2e_cli.py --ignore=tests/test_conversion_e2e.py

# 4. Run conversion-e2e if Tesseract available
# sudo apt-get install tesseract-ocr && MTA_AUTO_UPDATE=off pytest tests/test_conversion_e2e.py -q

# 5. Version check
python scripts/check_versions.py

# 6. Build artifacts
python -m build && twine check dist/*

# 7. Tag & push (owner only — sandbox blocks tag push)
git tag -a v3.3.0 -m "v3.3.0: Theme-Z additive bricks (typed relations, salience/confidence, provenance spans, entity sub-types, recall provenance pointers)"
git push origin v3.3.0

# 8. Post-release: mcp-publisher publish (owner)
mcp-publisher login github && mcp-publisher publish
```

---

## 8. Risk Register (Post-Audit)

| ID | Risk | Likelihood | Impact | Mitigation | Status |
|----|------|------------|--------|------------|--------|
| **R-20** | Community algorithm non-determinism breaks [C1] byte-identity | **High** | **High** | P2-1 pin NetworkX Louvain as sole default | **Open** |
| **R-21** | Migration machinery absent → v1 stores silently corrupted on downgrade | Med | High | P2-8 full [C5] machinery | **Open** |
| **R-22** | Convert `.md` write not atomic (missed path) | Low | Med | P0-3 audit + crash-injection test | **Open** |
| **R-23** | Typed-relation direction non-canonical → [C1] drift | Low | Med | P0-4 audit `graph.py:_bump_edge` rels orientation | **Open** |
| **R-24** | Manifest not portable → imported memory re-converts everything | Low | Low | Documented; WP-113 caches conversions | **Accepted** |
| **R-25** | Lock starvation on Windows (msvcrt exclusive-only) | Med | Low | Documented; P1-3 lock starvation test | **Open** |
| **R-26** | BM25 cache stale after migration | Med | Med | P2-8 invalidates/clears bm25_index.json on migration | **Open** |

---

## 9. Summary Recommendation

**Ship v3.3.0 immediately** (5 additive Theme-Z bricks, zero breaking changes, 360 tests green). This delivers provenance pointers in recall (WP-134) — a tangible user-facing improvement — while keeping `develop` clean for the breaking v4.0.0 work.

**Then execute P2 breaking set in sequence:** 
1. **P1-1** Determinism matrix infrastructure
2. **P2-1** Community-algo pin (NetworkX Louvain, seed=7, threshold=1e-8)
3. **P2-2** Recall/render v2 (salience/confidence ranking + provenance)
4. **P2-3** Entity sub-types + per-script normalization (4 proofs/script)
5. **P2-4** Opt-in hybrid retrieval (safetensors-only)
6. **P2-8** Full [C5] Migration Machinery (crash-safe, idempotent, abort-on-backup-fail)
7. **P2-9** Schema v3 bump + export-format v2
8. **G6** v4.0.0 release

All invariants (token-free, deterministic, model-free, local, atomic, no-egress) held throughout.