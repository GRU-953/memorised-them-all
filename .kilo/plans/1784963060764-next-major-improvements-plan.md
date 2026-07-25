# Next Major Improvements & Optimisations Plan

**Project:** Memorised them All (mta) — `GRU-953`
**Current state:** v3.3.0 shipped on all channels (main = release-3.3.0). Theme-Z additive bricks accumulated on `develop`. Next Theme-Z brick is **WP-122** (community-algo determinism pin) — the first BREAKING change in the schema-v3 major.
**YAGNI principle:** Every item below passes the "would a user notice its absence?" test. No speculative features.

---

## 1. GRU953 Branding Consistency (Immediate, ~30 min)

**Why:** The GRU953 brand kit (v5.0.0, "Simple technology. For everyone.") is the authoritative identity system. The mta project by GRU-953 should reflect it.

### 1.1 Fix stale README badge
- **File:** `README.md` line 20
- **Change:** `v3.2` → `v3.3` (badge line at bottom)
- **Rationale:** v3.3.0 shipped; stale badge is misleading

### 1.2 Add GRU953 tagline to README
- **File:** `README.md` — add after the masthead `<h3>` tagline
- **Change:** Add `**Simple technology. For everyone.**` as a visible subtitle
- **Rationale:** This is the GRU953 brand tagline; it belongs on every project surface

### 1.3 Add `__license__` and `(GRU-953)` to `mta/__init__.py`
- **File:** `mta/__init__.py`
- **Changes:**
  - `__author__ = "Aninda Sundar Howlader (GRU-953)"`
  - `__license__ = "PolyForm Noncommercial License 1.0.0"`
- **Rationale:** GRU953 brand kit requires explicit attribution; license metadata absent

### 1.4 Add tagline to `pyproject.toml` description
- **File:** `pyproject.toml`
- **Change:** Prepend "Simple technology. For everyone. — " to the description field
- **Rationale:** Consistent cross-surface branding

---

## 2. YAGNI Cleanup — Dead Code Removal (Immediate, ~1 hr)

**Why:** The GRU953 brand value is "Simple technology. For everyone." — simplicity means removing what's unnecessary.

### 2.1 Remove `_lexical()` from `mta/core/recall.py`
- **Lines:** 331–356 (function definition + docstring)
- **Impact:** Zero production impact — `_lexical()` is only called from `tests/test_review_fixes.py` (review fix test for the H3 finding). The production `recall()` → `_recall_locked()`/`_recall_federated()` paths never reach it.
- **Action:** Delete the function. Migrate the 2 test-only calls in `test_review_fixes.py` to use `_bm25_rank` for the same relevance contract verification, then delete the dead test block.
- **Rationale:** Dead code violates YAGNI. The "retained for back-compat" docstring is misleading — there is no back-compat consumer in any released version.

### 2.2 Keep `_bm25_rank()` — it IS a public API
- `_bm25_rank()` is called directly from `test_recall_offline.py` and `test_bm25_cache.py`
- `_bm25_rank_cached()` delegates to it when the cache is cold — the indirection is intentional for caching
- **No YAGNI violation here**

---

## 3. Theme-Z WP-122 — Community-Algo Determinism Pin (High Priority)

**Why:** WP-122 is the next Theme-Z brick (BREAKING → triggers the 4.0.0 major per PROGRESS.md). The community algorithm currently defaults to `auto` which picks between Leiden (if leidenalg+igraph installed) vs NetworkX Louvain vs greedy — this produces different partitions depending on environment, violating the [C1] determinism contract.

### 3.1 Implement the deterministic pin
- **Change:** NetworkX Louvain becomes the single deterministic default regardless of `leidenalg` presence
- **Mechanism:** `graph.build_graph` uses `networkx.algorithms.community.louvain_communities` with `seed=0` (deterministic)
- **Leiden becomes opt-in:** `MTA_COMMUNITY_ALGO=leiden` env var; any other value raises `ConfigError`
- **Breaking:** Community partitions change for users who had `leidenalg` installed
- **Migration:** Document `mode` change; v2 stores work without re-digest (additive)
- **Tests:** `test_determinism_community_algo.py` — asserts byte-identical graph across runs with different `leidenalg` presence/absence

### 3.2 Update `config.py` and `platform.py`
- Add `community_algo` field to `Config` with `MTA_COMMUNITY_ALGO` env support
- `memory_status` reports configured community algorithm

### 3.3 Breaking-change migration path
- WP-122 **changes community partitions** — users with `leidenalg` previously got Leiden partitions; now all get Louvain (deterministic seed=0)
- **Migration**: no code migration needed (community assignments are not stored persistently in graph.json — they're computed fresh each digest)
- **What changes**: the same seed + canonical ordering + `_from_sets` numbering produces identical partitions on re-digest, guaranteeing [C1] determinism for `graph.json` byte-identity
- **User impact**: only affects users who compare community numbers across digests — now they'll be stable instead of varying by installed packages
- **Documentation**: update README's `MTA_COMMUNITY_ALGO` environment table entry; add note that Leiden is opt-in only
- **Tests**: `test_determinism_community_algo.py` asserting byte-identical graph across 2 runs with different package presence/absence

### 3.4 Verify [C1] determinism contract
- Add or extend `test_v2_invariants.py` to include a community-algo determinism assertion
- CI gate: digest the same corpus twice, assert `graph.json` byte-identical

---

## 5. Verification & Testing Strategy

Every item above needs test coverage before merge:
- **Branding fixes**: visual inspection + `check_versions.py` (already a gate)
- **`_lexical()` removal**: the 2 calls in `test_review_fixes.py` must be migrated or removed; run `test_review_fixes.py` with the updated code
- **WP-122**: new `test_determinism_community_algo.py` (on all 3 OSes + both Py versions); existing `test_v2_invariants.py` extended
- **Code quality**: existing tests cover the changed code paths; no new tests needed for import movement or `dataclasses.replace` removal

---

## 6. Deferred Items (Backlog — Not Now)

| Item | Reason deferred |
|------|----------------|
| Bengali reorder rules (3 rejected by panel) | Need a dictionary/reposition logic; attempting a blanket replace risks corrupting correct words |
| Full graph+vectors write-transaction | Torn store is already safe via load guard; durability nicety not blocking |
| `.coverage` untrack from git | Hygiene, not blocking |
| mcp-publisher registry refresh | Owner-only action; one-time |
| GHCR public pull setup | Owner UI action; one-time |
| HOMEBREW_TAP_TOKEN rotation | Owner action, not code |
| WP-123b provenance spans (already merged) | Already in v3.3.0 |
| WP-134 provenance pointers (already merged) | Already in v3.3.0 |

---

## 4. Code Quality Improvements

### 4.1 Move `Path` import to module level in `recall.py`
- **Line 137:** `from pathlib import Path` inside `_unit_matches()`
- **Change:** Move to top-level imports
- **Rationale:** Minor perf improvement; consistent style with rest of the file

### 4.2 Remove `dataclasses.replace(cfg)` redundancy in `_recall_federated`
- **Lines 200, 211, 218:** `dataclasses.replace(cfg).with_project(...)` called twice in a row
- **Change:** Use `.with_project()` directly on `cfg` (which returns a new `Config` already)
- **Rationale:** `with_project()` already returns a new instance; wrapping in `dataclasses.replace` is redundant

---

## 5. Documentation & Metadata Updates

### 5.1 Update `glama.json` description
- Currently: `"8 MCP tools"` (per S29 audit, it was "8 MCP tools" → 11 in S29/S30)
- **Change:** Update to `"11 MCP tools"` or dynamic count

### 5.2 Verify all 7 version surfaces agree on 3.3.0
- Already verified by `check_versions.py` — no action needed

### 5.3 Add GRU953 attribution to `SECURITY.md`
- Add footer: "— GRU953 · Aninda Sundar Howlader · Simple technology. For everyone."

---

## 6. Deferred Items (Backlog — Not Now)

These items are deferred because they don't pass the YAGNI test right now — they address future needs or are nice-to-haves:

| Item | Reason deferred |
|------|----------------|
| Bengali reorder rules (3 rejected by panel) | Need a dictionary/reposition logic; attempting a blanket replace risks corrupting correct words |
| Full graph+vectors write-transaction | Torn store is already safe via load guard; durability nicety not blocking |
| `.coverage` untrack from git | Hygiene, not blocking |
| mcp-publisher registry refresh | Owner-only action; one-time |
| GHCR public pull setup | Owner UI action; one-time |
| HOMEBREW_TAP_TOKEN rotation | Owner action, not code |

---

## Implementation Order

1. **GRU953 Branding Fixes** — quickest wins, high visibility
2. **YAGNI Cleanup** — dead code removal, reduces maintenance burden
3. **WP-122 Determinism Pin** — the next development brick, breaks nothing for new users, changes partitions for Leiden users
4. **Code Quality** — minor but accumulates
5. **Documentation** — final polish

Each item should be on its own `wp-<id>-<slug>` branch → PR into `develop` (or `main` if a release).
