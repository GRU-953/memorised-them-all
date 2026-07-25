# Comprehensive Audit & Improvement Plan for Memorised-Them-All (MTA)

**Based on deep codebase analysis of v3.3.0 on `develop` branch (5 accumulated Theme-Z bricks, not yet released since v3.2.0)**

---

## Executive Summary

MTA is a **mature, production-hardened** local-first knowledge-graph memory system for AI assistants. Current state:
- **v3.2.0 released** on all channels (PyPI, GitHub Release, Homebrew, GHCR, `.mcpb`)
- **v3.3.0 accumulating on `develop`** — 5 additive Theme-Z bricks (WP-120 typed relations, WP-123 salience/confidence, WP-123b provenance spans, WP-121 entity sub-types, WP-134 recall provenance) — all CI-green, 360 tests pass
- **Inflection point**: 5 additive bricks shippable as **v3.3.0 minor** NOW; remaining Theme-Z bricks (WP-122 community-algo pin → recall/render v2 + export v2 → schema v3 → full [C5] migration) trigger **v4.0.0 major**

**Critical Decision** (owner-only): **Ship v3.3.0 now** (additive bricks) → then start breaking set, OR accumulate straight into v4.0.0 major.

---

## 1. Deep-Dive Audit Findings (Multi-Perspective Analysis)

### 1.1 Architecture & Design (Software Architect Lens)
| Strength | Risk / Gap |
|----------|------------|
| ✅ Clean separation: transport (MCP stdio/HTTP/REST) ↔ engine (digest/recall/render) ↔ storage (graph/vectors/BM25) | ⚠️ **Schema version drift risk**: `store.SCHEMA_VERSION=2` but `digest.py` stamps version; ROADMAP_V3 [C5] requires migration machinery not yet built |
| ✅ Deterministic, model-free, token-free by design (byte-caps, BM25, hash embeddings) | ⚠️ **Community algorithm non-determinism** [C1]: Leiden (igraph+leidenalg) vs NetworkX Louvain vs greedy produce different partitions → different `graph.json` byte output |
| ✅ Cross-process SWMR locking (`fcntl`/`msvcrt`) with lockfiles outside project dir | ⚠️ **Windows reader concurrency limited** (msvcrt = exclusive only) — acceptable but documented gap |
| ✅ Single shared crash-safe writer (`_io.atomic_write_text`) across all modules [C2] | ⚠️ **Convert path**: verify ALL `.md` writes use atomic writer (test `test_convert_md_write_is_atomic` greps for `atomic_write_text(out` but not `write_text` calls on converted output) |
| ✅ Incremental digest via content-hash manifest (machine-local, portable memory) | ⚠️ **Manifest not in export bundle** (by design) → imported memory has no manifest → next digest re-converts everything |

### 1.2 Core Engine Correctness (Systems Engineer Lens)
| Module | Verdict | Key Findings |
|--------|---------|--------------|
| **store.py** | ✅ Strong | Migration registry `_MIGRATIONS`, backup-before-overwrite, forward-migrate in-memory, newer-store read-recallable |
| **digest.py** | ✅ Strong | Per-file timeout isolation (spawn+kill), inline fast-path for text/data, content-hash dedup, recursive archive expansion with bomb guards |
| **recall.py** | ✅ Strong | BM25 with pre-tokenised cache (R-13), byte-cap clipping (token-free), provenance spans (WP-134), federated multi-project, lexical overlap guard |
| **extract.py** | ✅ Strong | Deterministic entity/relation/fact extraction, Bengali support, salience+confidence (WP-123), sub-types (WP-121), PII suppression |
| **graph.py** | ⚠️ **Critical** | Community detection non-deterministic across optional deps [C1]; typed relations (WP-120) additive but direction canonicalization must be audited |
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
| **Glama / Claude marketplace / PyPI** | ✅ Synced at v3.2.0; v3.3.0 will need refresh |
| **Commands (`commands/`)** | ✅ `/memorise`, `/memory-status` slash commands for Claude |
| **Skills (`skills/`)** | ✅ `memorise` skill |

---

## 2. Essential Upgradations & Optimizations (Prioritized)

### P0 — IMMEDIATE (Ship Decision + Critical Fixes)

| # | Action | Owner | Effort | Risk |
|---|--------|-------|--------|------|
| **P0-1** | **DECIDE: Ship v3.3.0 now (additive 5 bricks) vs accumulate → v4.0.0** | Owner | — | Strategic |
| **P0-2** | If shipping v3.3.0: cut `wp-134-provenance` branch → PR → merge `develop` → tag `v3.3.0` → release train | Owner | S | Low |
| **P0-3** | Verify `test_convert_md_write_is_atomic` actually catches all converted `.md` writes (grep `write_text` in `convert.py` output paths) | Dev | S | Low |
| **P0-4** | Audit typed-relation direction canonicalization in `graph.py:_bump_edge` (WP-120) — ensure `rels` stored relative to `sorted((u,v))` not insertion order [C1] | Dev | S | Med |

### P1 — SHORT TERM (v3.3.x / v3.4.0 — Additive Improvements)

| # | Work Package | Description | Contracts Touched | Effort | Risk |
|---|--------------|-------------|-------------------|--------|------|
| **P1-1** | **WP-103** CI/coverage truthing: cross-env determinism matrix (leidenalg/igraph/numpy/rapidfuzz presence × PYTHONHASHSEED × OS) + Py 3.13 + Docker clean-image lane | [C1] | M | Med |
| **P1-2** | **WP-104** Reproducible lockfile with hashes (`pip-tools`/`uv` + `constraints.txt` hashes) | [C4] | S | Low |
| **P1-3** | **WP-105** Test depth: property tests for byte-caps, atomic writes, large/degenerate graph fuzzing | [C1],[C2] | M | Med |
| **P1-4** | **WP-111a** CSV/XLSX → clean Markdown tables (own table data model) + golden-diff fixtures | — | M | Med |
| **P1-5** | **WP-112a** OCR engine quality: DPI/deskew/preprocessing, multi-lang auto-detect advisory, confidence floor | [C1] (carved out) | M | Med |
| **P1-6** | **WP-124** Graph hygiene: dedup/junk filtering, centrality + theme-size in `memory_overview` | — | M | Low |
| **P1-7** | **WP-125** Deterministic GraphML/GEXF/CSV exports (already in `render.py`, verify completeness) | — | S | Low |
| **P1-8** | **WP-127** Table/numeric-fact recall view (token-free cited slice) | — | M | Med |
| **P1-9** | **WP-130** Recall query filters (doc/entity-type/theme) — already in v3.1, verify completeness | — | S | Low |
| **P1-10** | **WP-144** Multi-project/federated recall — already in v3.1, verify edge cases | — | S | Low |
| **P1-11** | **WP-181b prep** Deprecation notices for default deps (OCR/PDF/Office/numpy) — add `[ocr]`,`[pdf]`,`[office]`,`[hybrid]` extras, emit notice on default install | [C4],[ADR-010] | S | Low |

### P2 — MEDIUM TERM (v3.x → v4.0.0 Breaking Set — Theme Z Completion)

| # | Work Package | Description | Contracts Touched | Effort | Risk |
|---|--------------|-------------|-------------------|--------|------|
| **P2-1** | **WP-122** Community-algo determinism pin: default → NetworkX Louvain (fixed seed + canonical node ordering), Leiden opt-in (`MTA_COMMUNITY_ALGO=leiden`), greedy removed from gate | [C1] **BREAKING** | L | **High** |
| **P2-2** | **WP-123/134** Fact salience/confidence + provenance spans → recall/render v2 (rank by salience, cite by offset) | [C1],[C5] | L | Med |
| **P2-3** | **WP-121** Entity sub-types (schema half done) + per-script `_SCRIPT_BLOCKS` normalization (4 proofs per script) | [C1],[C5] | L | **High** |
| **P2-4** | **WP-131** Opt-in hybrid retrieval (safetensors-only, hash-pinned, BM25 re-rank only) | [C1],[C3],[C4] | L | **High** |
| **P2-5** | **WP-132** Layout/table-aware chunk boundaries (consume WP-111a table model) | — | M | Med |
| **P2-6** | **WP-133** Token frugality: `MTA_RECALL_BUDGET` default 16KB hard cap, deterministic trailing-hit drop | [C1] | M | Med |
| **P2-7** | **WP-140** Incremental digest manifest (already in v3.0) — **WP-113** consumes it for conversion caching | — | M | Med |
| **P2-8** | **Full [C5] Migration Machinery** (NEW — not in ROADMAP_V3 table but required):<br/>- Physical in-place migration under write lock via `mta migrate`<br/>- Atomic multi-file commit (`.migrating` sentinel → stage → swap → clear)<br/>- Backup-before-write that **aborts on failure** (not best-effort)<br/>- Schema-version single-source (`digest.py` stamps `store.SCHEMA_VERSION`)<br/>- Contiguous `_MIGRATIONS` chain CI check<br/>- Lossy-forward semantics documented (`mode=migrated-v1`), recall-parity gate vs pre-migration v1 | [C5] | **L** | **Critical** |
| **P2-9** | **Schema v3 bump** (`store.SCHEMA_VERSION=3`) + export-format v2 + full re-digest migration path | [C5] | L | Critical |

### P3 — LONG TERM / OPTIONAL (v2.10 / v4.x+)

| # | Work Package | Description | Effort | Risk |
|---|--------------|-------------|--------|------|
| **P3-1** | **WP-126** Opt-in zero-network static HTML viewer (CSP `default-src 'none'`, inlined JSON, XSS test) | L | Med |
| **P3-2** | **WP-141** Snapshot/rollback (records schema_version, restore via `load_graph`/`migrate_doc`) | M | Med |
| **P3-3** | **WP-142** `forget --secure` (overwrite all `state/`, `http_token`, per-device store, `_unpacked/`, snapshots) | S | Med |
| **P3-4** | **WP-143** Encryption-at-rest (ADR-008): whole corpus + `state/` secrets, argon2id/scrypt KDF, non-interactive key source (`MTA_PASSPHRASE` env / OS keychain) | L | **High** |
| **P3-5** | **WP-180** Granular extras (`[ocr]`,`[pdf]`,`[office]`,`[hybrid]`,`[all]`) + deprecation timeline | M | Low |
| **P3-6** | **WP-181a** Complete numpy-free core (embed dot product already pure-Python) | S | Low |
| **P3-7** | **WP-183** rapidfuzz pure-Python fallback parity proof (already implemented, need corpus proof) | S | Low |
| **P3-8** | Remote MCP recipe polish (HTTPS + auth, documented `mta serve --http`) | M | Low |
| **P3-9** | winget/Scoop/Choco auto-bump from signed artifacts (like Homebrew) | M | Low |

---

## 3. Cross-Cutting Concerns & Invariant Protection

| Invariant | Current Guard | Gap | Action |
|-----------|---------------|-----|--------|
| **Token-free** | Byte caps in `recall.py:_clip_bytes`, `test_token_free.py` | No property test for adversarial payload injection | **WP-105** property tests |
| **Determinism** | `test_v2_invariants.py` (same-machine run-to-run) | No cross-env matrix (Leiden/igraph/numpy/rapidfuzz × PYTHONHASHSEED × OS) | **WP-103** |
| **Atomic writes** | Single `_io.atomic_write_text`, `test_atomic_io.py` | Convert path grep-only verification | **P0-3** full audit |
| **No egress** | `MTA_AUTO_UPDATE=off` in CI, `SECURITY.md` | No automated no-egress test | **WP-103** add CI no-egress test |
| **Supply-chain** | SHA-pinned actions, SBOM, cosign bundle, `constraints.txt` | Lockfile hashes not committed (CI-09 deferred) | **WP-104** |
| **Migration safety** | In-memory forward-migrate, backup best-effort | No physical migration, no abort-on-backup-fail, no sentinel | **P2-8** full [C5] |

---

## 4. Validation & Rollout Plan

### For v3.3.0 (If Owner Chooses "Ship Additive Now")
1. **Pre-merge**: All 5 Theme-Z bricks on `develop`, CI 10/10 green, 360 pass / 2 skip
2. **Release**: `mcp-publisher publish` (owner-only) → tag `v3.3.0` → release.yml fires
3. **Post-publish smoke**: Fresh `pip install memorised-them-all==3.3.0` → `mta digest` → `mta recall` → `mta export` → verify byte-identical re-digest
4. **Metadata refresh**: PyPI description, Glama, Claude marketplace, GitHub repo About (owner action)

### For v4.0.0 (Breaking Set)
| Phase | Gate | Validation |
|-------|------|------------|
| **P2-1** (community pin) | CI determinism matrix passes (WP-103) | Byte-identical `graph.json` across all env combos |
| **P2-8** (migration) | Crash-injection tests (kill after sentinel / mid-swap) | v1 store survives, migrated store recall-parity vs pre-migration |
| **P2-9** (schema v3) | Fresh digest = migrated digest (byte-identical where fields populated) | `test_migration.py` frozen v1→v2 fixtures + idempotence |
| **All P2** | Full CI matrix green (Ubuntu/macOS/Windows × 3.10/3.12/3.13) | `pytest tests/` 360+ pass, conversion-e2e green |

---

## 5. Open Questions Requiring Owner Decision

| # | Question | Recommended Answer |
|---|----------|-------------------|
| **Q1** | **Ship v3.3.0 now (5 additive bricks) or accumulate → v4.0.0?** | **Ship v3.3.0 now** — unlocks provenance spans for users, keeps `develop` clean for breaking work, semantic versioning honored |
| **Q2** | **Community-algo pin (WP-122)**: NetworkX Louvain as sole default, Leiden-based default? | **Yes** — removes [C1] non-determinism; Leiden stays opt-in via `MTA_COMMUNITY_ALGO=leiden` |
| **Q3** | **Migration command UX**: `mta migrate --project <name>` (explicit) vs auto-migrate on recall? | **Explicit `mta migrate`** — safer, auditable, fits [C5] "physical migration under write lock only" |
| **Q4** | **Encryption-at-rest (WP-143)**: Include in v4.0.0 or defer to v4.1.0? | **Defer to v4.1.0** — high risk, threat-model specific, ADR-008 opt-in; v4.0.0 already heavy |
| **Q5** | **Python 3.13 support**: Add to matrix now (wheels may not exist for all deps)? | **Add when wheels land** — currently Py 3.10/3.12 matrix; 3.13 tentative (R-06) |

---

## 6. Immediate Next Steps (If Owner Approves "Ship v3.3.0 Now")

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

## 7. Risk Register Updates (Post-Audit)

| ID | Risk | Likelihood | Impact | Mitigation | Status |
|----|------|------------|--------|------------|--------|
| **R-20** | Community algorithm non-determinism breaks [C1] byte-identity | **High** | **High** | WP-122 pin NetworkX Louvain as sole default | **Open** |
| **R-21** | Migration machinery absent → v1 stores silently corrupted on downgrade | Med | High | WP-100 backup helps; full [C5] in P2-8 | **Open** |
| **R-22** | Convert `.md` write not atomic (missed path) | Low | Med | P0-3 audit + test hardening | **Open** |
| **R-23** | Typed-relation direction non-canonical → [C1] drift | Low | Med | P0-4 audit `graph.py:_bump_edge` rels orientation | **Open** |
| **R-24** | Manifest not portable → imported memory re-converts everything | Low | Low | Documented; WP-113 caches conversions | **Accepted** |

---

## 8. Summary Recommendation

**Ship v3.3.0 immediately** (5 additive Theme-Z bricks, zero breaking changes, 360 tests green). This delivers provenance pointers in recall (WP-134) — a tangible user-facing improvement — while keeping `develop` clean for the breaking v4.0.0 work.

**Then execute P2 breaking set in sequence**: WP-122 (community pin) → WP-123/134 (recall/render v2) → WP-121 (sub-types + per-script norm) → WP-131 (hybrid opt-in) → **[C5] Migration Machinery (NEW)** → Schema v3 bump → v4.0.0 tag.

All invariants (token-free, deterministic, model-free, local, atomic, no-egress) held throughout.