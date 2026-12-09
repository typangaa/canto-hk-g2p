# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- `pyo3` is now an optional dependency behind the `python` cargo feature (enabled by default; maturin builds enable it). Pure-Rust consumers can depend on the crate with `default-features = false` and use `canto_g2p::Pipeline` without Python.

## [2.6.1] — 2026-08-02

### Fixed — PyPI wheels silently missing two data sidecars since v2.5.0

`[tool.maturin]`'s `include` list in `pyproject.toml` enumerates every
bundled `.bin` file explicitly (no glob) — `data/romanized_slang.bin` (added
in v2.5.0, for the `on9` → 戇鳩 alias) and `data/classifier_words.bin` (added
in v2.6.0, for reduplicated-classifier "every X" sandhi) were both built
correctly in CI but never added to this list, so every wheel built for
those two releases — including what actually shipped to PyPI — silently
dropped both sidecars. Both features then simply never fired for anyone who
`pip install`ed the package (their optional-sidecar design, meant for
graceful degradation on older/custom data dirs, meant this failed silently
instead of erroring).

**Not affected**: AA哋 sandhi, "X sir" address sandhi, and 離合詞
(瞓緊覺) overrides are either purely structural (no sidecar) or use
`separable.bin`, which was already in the include list since v2.4.0 — none
of these regressed.

**Root cause of the miss**: local verification throughout v2.5.0/v2.6.0
development used `maturin develop` (editable install), which resolves data
files from the working tree directly and never exercises the
`pyproject.toml` include list — the exact code path a real `pip install`
from a built wheel depends on. Caught by installing `canto-hk-g2p==2.6.0`
from PyPI into a clean environment and reproducing the silent no-op.

**Fix**: add both paths to the include list (commit `6938a6b`). Verified by
building a release wheel locally and `pip install`-ing it into a clean
environment (not `maturin develop`) — `on9` → `ngong6 gau1`, `個個` →
`go3 go2`, `日日` → `jat6 jat2` all now resolve correctly from the actual
packaged wheel.

No source code, dictionary data, or public API changed — this is a
packaging-only fix. `pip install canto-hk-g2p` already resolves to this
version; only environments pinned to `==2.5.0` or `==2.6.0` are still
affected.

## [2.6.0] — 2026-07-30

Follow-up research pass (agy-gemini) on 變調 (tone sandhi) beyond the v2.5.0
"X sir" address case, cross-checked word-by-word against the actual pipeline
output before shipping anything — several proposed cases turned out to
already resolve correctly via rime-cantonese (親屬稱謂疊字 kinship
reduplication: 爸爸/婆婆/爺爺/嫲嫲 etc. were already correct; no action) or
were rejected as too high-risk for a productive/open pattern with no clean
exclude-list (仔 diminutive-suffix trigger — deferred; 便 locative-suffix
sandhi — deferred). Two genuinely open gaps were confirmed and fixed below.

### Added — AA哋 ("rather X") tone sandhi

A reduplicated single-character adjective immediately followed by 哋
(`X X 哋`, e.g. 黃黃哋 "rather yellow") previously kept every syllable's
citation tone — `wong4 wong4 dei6` — missing a real, independently
documented Cantonese construction (Matthews & Yip, *Cantonese: A
Comprehensive Grammar*): the second copy of the adjective (if its citation
tone is 3/4/5/6) and 哋 itself both brighten to 陰上 (tone 2).

**Fix.** New `src/tone_util.rs` (shared `brighten_to_tone2` primitive — 3/4/
5/6 → 2, a broader sibling of `address_sandhi`'s own tone-4/6-only helper,
kept separate so neither rule's behavior shifts under the other) and new
`src/aa_dei_sandhi.rs` (purely structural post-resolution pass: no whitelist
needed, since "single CJK char, repeated, then 哋" is unproductive outside
this construction). A handful of common AA哋 words (肥肥哋, 傻傻哋, 矮矮哋)
were already lexicalized as their own word-dict entry and unaffected by this
gap — this pass only fires for combinations rime-cantonese doesn't list as a
standalone word.

**Result**: `黃黃哋` → `wong4 wong2 dei2` (was `wong4 wong4 dei6`); `悶悶哋`
→ `mun6 mun2 dei2`; `辣辣哋` → `laat6 laat2 dei2` (陽入, still digit 6, no
special-casing needed); an adjective already at tone 1/2 (`黑黑哋`) keeps its
own tone and only 哋 brightens; unrelated `哋` usage (我哋/你哋/佢哋/人哋
plural suffix, no reduplication) is unaffected.

### Added — reduplicated-classifier "every X" tone sandhi

A whitelisted classifier/distributive noun, immediately reduplicated (`XX`),
expresses "every X" and previously kept its citation tone throughout — 個個
→ `go3 go3`, 日日 → `jat6 jat6` — missing the same well-documented brightening
(second copy → tone 2) as the AA哋 case above.

**Fix.** New `data/classifier_words.tsv` — a deliberately small, evidence-
based pilot whitelist (個/條/隻/件/樣/日/次/度/人; reduplication alone isn't
enough signal, since 剛剛/常常 reduplicate *without* this shift) and new
`src/classifier_reduplication.rs` (post-resolution pass sharing
`tone_util::brighten_to_tone2`, gated on the whitelist via a new optional
`classifier_words.bin` sidecar — absent in older/custom data dirs, the pass
then simply never fires).

**Result**: `個個` → `go3 go2` (was `go3 go3`); `日日` → `jat6 jat2`; `人人`
→ `jan4 jan2`; `剛剛`/`常常` (reduplicated but not in the whitelist) stay
unchanged.

### Fixed — 鋪頭 (`pou1 tau2`) changed tone

`鋪頭` ("shop", colloquial) previously read `頭` as its citation `tau4`
(`pou1 tau4`) instead of the lexicalized noun-suffix reading `tau2` — the
same pattern already correctly resolved for 碼頭/罐頭/事頭 via
rime-cantonese. New entry in `data/tone_sandhi_words.tsv` (Batch 3,
native-speaker verified this session). Other 頭-suffix candidates surveyed
in the same research pass (碼頭, 枕頭, 諗頭, etc. — several already correct,
a few still wrong) were deferred pending the same per-word verification this
project already requires (see the v2.4.2 unverified-override incident,
commit `e810d51`).

### Verified — 隨便/順便 already correct (not a bug)

The research pass initially flagged `隨便`/`順便` resolving to `bin2` as a
possible tie-break bug (expecting `bin6` like `方便`, based on an early
sandhi-source table). Checked against rime-cantonese's raw source data
(`jyut6ping3.words.dict.yaml`), which lists both `bin2` and `bin6` as
attested ties for these two words, and confirmed with a native speaker that
`bin2` is in fact the common colloquial reading (`bin6` being the literary
一讀). No change made — current behavior was already correct.

## [2.5.0] — 2026-07-30

### Added — "on9" romanized-slang alias (戇鳩)

`on9` is common HK forum/social-media leetspeak for 戇鳩 (`ngong6 gau1`,
vulgar slang for "stupid/idiotic") — "on" approximates 戇 (ng- onset
dropped, as is common in casual romanization) and "9" (`gau2`) substitutes
for 鳩's sound. Previously this passed through as literal English "on" plus
the digit "9" read as the cardinal number nine (`on gau2`, from the numeral
default reading) — wrong on both counts.

**Fix.** New `data/romanized_slang.tsv` — a small table of ASCII/numeral
leetspeak spellings mapped to their canonical CJK spelling, matched
case-insensitively as a whole ASCII-alnum run (word-boundary gated: "on99"
and "onon9" don't match) and substituted with the canonical CJK text
*before* number normalization ever sees the trailing digit. New
`src/romanized_slang.rs` (stateless substitution pass, new optional
`romanized_slang.bin` sidecar — absent in older/custom data dirs, the pass
then simply never fires) wired into `Pipeline::tokens_for()` ahead of
punctuation/number normalization.

**Result**: `on9` → `ngong6 gau1` (was `on gau2`); `ON9`/`On9` also match
(case-insensitive); `on99`/`onon9`/other unrelated ASCII+digit tokens
(`hello123`) are unaffected.

### Added — 姓氏稱呼變調 (surname address tone sandhi) before "sir"

Follow-up to the v2.4.2 polyphone fixes: checking `黃sir`/`陳sir` found the
segmentation and readings themselves were already correct (`wong4 sir`,
`can4 sir`), but a real Cantonese phenomenon was missing — addressing
someone by surname + "sir" (as HK students/subordinates address a
teacher/officer) brightens the surname's citation tone: a 陽 tone (Jyutping
digit 4 陽平, or 6 — covering both 陽去 and 陽入, which share digit 6 in
Jyutping's numbering) becomes 陰上 (tone 2). Verified against two
independent sources — [信報教育](https://edu.hkej.com/php/article.detail.php?aid=60291)
and a fuller reference table (廣東話文化研究社) covering 14 surnames across
all three affected tone categories, including 陽入 (`陸`/`莫`), confirming
the digit-only rule needs no special-casing for entering tone: 陳(`can4`)→
`can2`, 黃(`wong4`)→`wong2`, 鄭(`zeng6`)→`zeng2`, 林(`lam4`)→`lam2`,
胡(`wu4`)→`wu2`, 徐(`ceoi4`)→`ceoi2`, 余(`jyu4`)→`jyu2`, 馮(`fung4`)→`fung2`,
盧(`lou4`)→`lou2`, 何(`ho4`)→`ho2`, 廖(`liu6`)→`liu2`, 陸(`luk6`)→`luk2`,
莫(`mok6`)→`mok2`, 黎(`lai4`)→`lai2`.

This is a tone-sandhi phenomenon, not a polyphone-selection bug, and
CLAUDE.md's locked v1 scope explicitly defers tone sandhi to a future
feature. This is one narrow, well-evidenced exception carved out of that
deferral — not a reversal of it — scoped tightly to a single, unambiguous,
closed-class trigger ("sir" immediately following a single CJK-character
token) rather than the general (and much messier) tone-sandhi problem. The
same phenomenon also covers 阿X/老X/X伯 forms, but those are out of scope
here — 阿/老 prefix far too many unrelated common words (老師/老鼠/阿媽) to
safely gate without a name-detection layer this project doesn't have.

**Implementation**: new `src/address_sandhi.rs` — a stateless phonological
rule (no lookup table/data file needed, unlike `separable.rs`'s 離合詞
whitelist), applied as a post-resolution override pass in `Pipeline`. Fires
whenever a single-CJK-char token's resolved reading ends in tone 4 or 6 and
is immediately followed by a token matching "sir" (case-insensitively) —
`source` reports `"address_sandhi"` for the overridden token. Also correctly
generalizes to nickname-before-"sir" forms (`肥sir` → `fei2 sir`, not just
surnames), matching the construction rather than a specific word list.

**Result**: `黃sir` → `wong2 sir` (was `wong4 sir`); `李sir` stays `lei5 sir`
(already tone 5 — no evidence that tone brightens the same way, left
untouched); `黃生`/`黃色`/bare `黃` unaffected (citation tone `wong4`
preserved outside the "sir" address construction).

## [2.4.2] — 2026-07-24

### Fixed — 唔/滴 mis-tagged tone entries inherited from rime-cantonese

Found via canto-tts S22 test-set spot check: `唔` (negation particle, always
`m4`) resolved to `ng5` inside several multi-char words, and `滴` resolved to
the wrong homograph tone (`dik1` instead of `dik6`) in several others.

**Root cause.** `唔` has no legitimate `ng-` reading in Cantonese — it's a
data-entry typo scattered across 7 of the ~230 rime-cantonese word entries
containing `唔` (唔見/唔爽/唔應該/唔小心/唔想去/開唔開心/唔食人間菸火), plus 4
more tagged `m3` instead of `m4` (受唔起/玩唔起/唔知米價/畫公仔唔使畫出腸/畫公仔
唔駛畫出腸). Separately, 6 of rime-cantonese's `滴`-containing words
(滴水/血滴/饞涎欲滴/滴里嘟嚕/水滴石穿/倒吊冇滴墨水) use the wrong `滴` homograph
reading (`dik1`, the "coquettish/drip-drip" reading as in 嬌滴滴) where the
"a drop of liquid" sense (`dik6`) is correct.

**Fix.** Cross-verified every affected word against ToJyutping (CanCLID,
independent source) and added 18 `oral_hk.tsv` overrides for the confirmed
errors. Two lookalike cases were investigated and found to be **already
correct** and left untouched: `差唔耐` ("almost/nearly") genuinely uses `ng4`
as an idiom-specific reading (both rime-cantonese and ToJyutping agree), and
`嬌滴滴`/`血滴子` genuinely use `滴`'s `dik1` homograph. Two other reported
cases (`由得` → `jau2 dak1`, standalone `返` → `faan2`) were also
cross-checked and found to already be correct — no change needed.

**Result**: `唔見` → `m4 gin3` (was `ng5 gin3`), `滴水` → `dik6 seoi2` (was
`dik1 seoi2`), and 16 other affected words corrected; siblings using the
genuinely-correct alternate readings are unaffected.

### Fixed — bare 返 char-fallback default (書面 faan2 → 口語 faan1)

Also found via the S22 spot check: bare `返` with no word-dict match (after
negation `佢未返`, a time question `幾時返`, an aspect marker `佢返未`/`佢已經
返咗`, or a time adverb `我遲啲返`) resolved to the formal-register `faan2`
("返回" sense) instead of the colloquial `faan1` ("翻去/翻嚟" sense) that
dominates spoken HK Cantonese in this bare-verb position.

**Root cause.** Unlike the 唔/滴 bugs above, this is not a source-data
contradiction — rime-cantonese and ToJyutping both consistently rank `faan2`
ahead of `faan1` for solo `返`, and our char-fallback policy uses the
rank-0 candidate. The ranking itself is simply a mismatch for this project's
target register (spoken HK Cantonese) in the common bare-verb-no-object
construction. **Not corpus-verified** (no local HKCanCor access this
session) — a judgment call from common sentence patterns, documented as such
in `data/oral_hk.tsv`.

**Fix.** Added `返 → faan1` as a char-level `oral_hk.tsv` override. Discovered
mid-fix that this silently broke formal-register `返`-compounds that had
never had their own word-dict entries — none of rime-cantonese, ToJyutping,
or our own dict had ever listed them as words, so they were silently relying
on the very same char-level default this fix flips. Initially over-protected
14 candidate compounds using ToJyutping's `get_jyutping_list()` output as a
"cross-check" — but since **none** of these 14 words existed in ToJyutping's
own dictionary/trie either (`trie.txt` has no entry for any of them),
ToJyutping's answer for each was *also* just its own char-level default
composition, not independent verification. This circularity was caught by
follow-up manual review: `返城`/`返場`/`返潮`(later also removed)/`返本`/`返鄉`
were re-examined and rejected as genuinely colloquial (`返鄉` is really
"返鄉下" in HK usage; `返場`/`返本` are casual showbiz/investment slang;
`返修` isn't standard vocabulary; `返城` is rare in HK Cantonese) — they now
correctly fall through to the `faan1` bare default instead. Only 9 compounds
with real independent confidence as formal/written vocabulary are protected
at `faan2`: `返回`/`返還`/`返程`/`返聘`/`返潮`/`返祖`/`返魂`/`返樸歸真`/`返本歸元`.
`返港`/`返臺`/`返老還童`/`返璞歸真`/`迴光返照` already had their own
rime-cantonese entries and needed no changes.

**Result**: 6 colloquial bare-返 patterns now correctly read `faan1`; 9
formal compounds explicitly protected at `faan2`; 5 rejected candidates
(`返城`/`返場`/`返本`/`返鄉`/`返修`) correctly fall through to the bare `faan1`
default; `返學`/`返工`/`返屋企`/`返港`/`返臺` (already word-dict entries either
way) unaffected. `cargo test` (173, unchanged) and `pytest` (357, +4 from
this fix, +6 total this release) pass.

## [2.4.1] — 2026-07-24

### Fixed — postfix currency counters (蚊/圓/元/毫/仙) misread as years

`p.convert("1280蚊")` ("1280 dollars") resolved the number as `jat1 ji6 baat3
ling4` (逐位 "one-two-eight-zero") instead of the correct cardinal
`jat1 cin1 ji6 baak3 baat3 sap6` ("一千二百八十", one thousand two hundred
eighty).

**Root cause.** `normalizer::expand_digits()`'s context-suffix table (which
forces cardinal reading for date/time/floor/ordinal suffixes like 月/日/樓/名)
never listed the postfix currency counters 蚊/圓/元/毫/仙. A bare 4-digit
number with no recognised suffix falls into the standalone-year heuristic
(1000–2999 → digit-by-digit, since bare numbers in that range are usually
years) — so `1280蚊` fell straight past the currency case into the year
heuristic and was misread as a year fragment.

**Fix.** Added `蚊`/`圓`/`元`/`毫`/`仙` to the context-suffix table, checked
before the year heuristic — matching the existing precedent for HK$/$-prefixed
amounts, which already read as cardinal. Scoped to exactly this bug: bare
4-digit numbers with **no** currency suffix are unaffected (`2723` still reads
digit-by-digit as a likely year, `4567` still reads cardinal as a likely
quantity) — this asymmetry for context-free bare numbers is a pre-existing,
deliberate heuristic trade-off (documented inline in
`normalizer.rs::expand_digits`), not something this fix changes.

**Result**: `1280蚊` → `一千二百八十蚊`, `1500圓` → `一千五百圓`, `3毫`/`5仙`
unaffected (too short to hit the year heuristic anyway, already correct).
`cargo test` (173, +5) and `pytest` (351, +4) pass.

## [2.4.0] — 2026-07-23

### Fixed — separable verb-object compounds split by aspect markers (離合詞)

Closes the known follow-on limitation from v2.3.0: `p.convert("佢瞓緊覺")`
("she is sleeping") resolved `覺` as `gok3` ("to feel") instead of the
correct `gaau3` ("[瞓覺] to sleep").

**Root cause — different bug class from v2.3.0.** `緊` is a Cantonese aspect
marker (≈ "-ing") that sits *between* the two syllables of the separable
verb-object compound `瞓覺` (離合詞, cf. Mandarin 睡覺→睡了覺). "瞓覺" is
therefore never a *contiguous* substring in `佢瞓緊覺` for any dict-based
longest-match segmenter to find — v2.3.0's shadowing fix (removing entries
that block a contiguous match) cannot help here, since there's no contiguous
match to unblock in the first place.

**Research.** Surveyed via agy-gemini before implementing: Mandarin NLP
handles 离合词 splitting via joint segmentation/dependency parsing;
discontinuous-match approaches for CJK include pattern/FSA-with-gap,
grid-tagging (borrowed from discontinuous NER), and BERT contextual
disambiguation (used by g2pW-Cantonese). No existing Cantonese G2P tool
(ToJyutping, PyCantonese) handles this class at all. g2pW-Cantonese's
BERT approach was ruled out — already excluded from canto-g2p for license
reasons (trained on words.hk/CantoDict) and because it would require an ML
runtime, contradicting this project's zero-dependency, mmap+binary-search
architecture.

**Fix — whitelist-driven pattern matching, `src/separable.rs` +
`data/separable_words.tsv`.** After segmentation, a new pass scans the token
sequence for `[verb, aspect_marker, noun]` triples — three immediately-
adjacent single-character tokens with a known aspect marker (`緊`/`咗`/`過`/
`開`, a fixed closed grammatical class) in the middle. If `verb+noun` is a
whitelisted separable compound (currently just `瞓覺` — a deliberately small
pilot list, easy to extend via `data/separable_words.tsv`), each syllable's
reading is forced to the compound's own bundled reading (read straight from
`word.bin` at build time, so it can never drift out of sync). Punctuation
tokens naturally break the required adjacency, so cross-clause coincidences
(e.g. "...瞓,緊張...") don't false-positive. New optional `separable.bin`
sidecar — `None`/absent data dirs behave exactly as before (fully
backward-compatible).

**Result**: `佢瞓緊覺`/`佢瞓咗覺` (the two natural, common everyday forms) now
resolve `覺` as `gaau3`. `瞓過覺`/`瞓開覺` are also handled correctly by the same
general mechanism — `過`/`開` remain in the aspect-marker closed class for
future whitelist entries — but native-speaker judgment marks those two
specific combinations as uncommon/marked for this verb-object pair (sleep
isn't the kind of one-off "experience" `過` usually frames, and `開` usually
wants a specifying complement like `瞓開呢張床`), so they aren't asserted as
naturalistic gold sentences in the test suite. `resolve_token`'s `source`
field reports `"separable_compound"` for overridden tokens via
`convert_detailed()`/`convert_candidates()`. Unrelated usages of `緊`/`覺`
(e.g. `我覺得`, `我而家好緊張`) are unaffected — the override only fires for the
specific whitelisted verb+noun pair. `cargo test` (168, +9) and `pytest`
(347, +2) pass.

## [2.3.0] — 2026-07-21

### Fixed — segmentation-shadow pruning (structural fix for a whole bug class)

While reviewing the v2.2.0 HKCanCor 變調 work, a real production sentence
surfaced a G2P bug not caused by any changed-tone entry: `p.convert("我瞓覺先")`
produced `ngo5 fan3 gok3 sin1` — `覺` resolved to `gok3` ("to feel") instead
of the correct `gaau3` ("[瞓覺] to sleep"). 9/9 diagnostic sentences showed
the same pattern (`要瞓覺喇`, `仲未瞓覺`, `今日好早瞓覺`, `快啲瞓覺`, `你瞓覺未`, …).

**Root cause.** `segment.rs`'s segmenter is a pure greedy leftmost-longest-
match over the bundled word dict, with no lookahead. rime-cantonese's
`jyut6ping3.words.dict.yaml` is an IME phrase-completion list, not a pure
lexicon: entries like `我瞓` ("ngo5 fan3"), `早瞓`, `未瞓`, `要瞓`, `快啲瞓` are
literally *purely compositional* — their reading is exactly the char-by-char
concatenation of each character's own solo reading, i.e. they carry **zero**
G2P information beyond what per-character fallback already gives. Kept in
the segmentation dict, they still resolve correctly on their own, but their
mere presence greedily consumes a prefix of the string (e.g. `我`+`瞓` in
`我瞓覺先`), so the real compound `瞓覺` starting at the swallowed `瞓` never
gets a chance to match — `覺` is orphaned and falls into ambiguous
`"ranked"`-confidence char fallback (`gok3`/`gaau3`/`gaau1`/`gaau4`, rank-0
default `gok3`) instead. This also explains why the v2.2.0 T28-style tied-
confidence audit never caught it: the orphaned token's confidence is
`"ranked"`, not `"tied"` — a confidence tier that audit didn't scan.

**Scope.** A scan of the full bundled dictionary found this is not a one-off:
**73.4% of all multi-char `word_entries` (81,944 / 111,596)** are purely
compositional by this definition — inert at best, actively shadow real
compounds at worst.

**Fix — `scripts/build_dict.py::prune_compositional_word_entries()`.** A new
build step removes purely-compositional word entries from the segmentation
dict, but *only* when doing so is proven — not assumed — to be safe:

1. An entry `W` (len ≥ 2) is a *prune candidate* if its reading equals the
   char-by-char concatenation of each character's own solo reading (via
   `char_entries`), it isn't an `oral_hk.tsv` / `variant_words.tsv` /
   `tone_sandhi_words.tsv` entry (those are final, hand-curated decisions,
   always protected), and it carries no genuine word-level candidate
   ambiguity (rime's own tied readings, or ToJyutping's ranked candidates —
   e.g. `正經` "zing3 ging1"/"zing1 ging1" and `處理` are protected even
   though their rank-0 reading happens to be compositional, so their
   word-specific tie keeps surfacing via the Candidates API instead of
   collapsing into an unrelated per-character ambiguity).
2. **Safety is verified per entry, not assumed**: after removing *all*
   prune candidates from the dict at once, each candidate's own string is
   re-segmented and re-resolved against the reduced dict. If the
   reconstructed reading no longer matches the original, that entry is kept
   back. This re-checks to a fixed point (converges in 1-2 passes over the
   full bundled dictionary) — no entry is pruned unless its own output is
   provably unchanged.

**Result**: `word.bin` shrank from 141,835 to 62,225 entries (79,610 pruned,
~44% the size). All 9 `瞓覺`-family sentences now resolve correctly. `cargo
test` (159) and `pytest` (now 345, +11) pass with zero output regressions —
`Pipeline.convert()` is byte-identical for every pruned entry, by
construction of the safety check above.

**Known follow-on limitation (not fixed by this release, tracked
separately)**: `佢瞓緊覺` ("she is sleeping") still resolves `覺` as `gok3`.
This is a *different* bug class — the aspect marker `緊` sits contiguously
between `瞓` and `覺`, so `瞓覺` is never a contiguous substring for any
dict-based segmenter to match. Fixing this needs a grammar-aware (aspect-
marker-skipping) segmentation feature, out of scope here. See
`tests/test_segmentation_shadow.py::test_aspect_marker_insertion_is_a_known_separate_limitation`.

**API impact — read before upgrading if you depend on `convert_detailed()` /
`convert_candidates()` token boundaries.** `Pipeline.convert()` output is
unaffected for every existing input (proven, not just tested). But for
words that were purely-compositional rime/ToJyutping entries — the large
majority of common everyday vocabulary, e.g. `香港`, `教訓`, `旅遊`, `冷氣`,
`飛機` — `convert_detailed()`/`convert_candidates()` now report **one token
per character** (source `"tojyutping"`/`"rime"`/`"unihan"` per char) instead
of a single word-level token (source `"rime"`/`"tojyutping"`). This is a
side effect of the fix, not a bug: it makes per-character ambiguity that was
previously hidden behind an accidentally-"certain" word-level tag visible
again, which is arguably more informative for confidence-based filtering —
but it is a real behavioral change to `convert_detailed()`/`convert_candidates()`
tokenization for a very large fraction of the dictionary.

## [2.2.0] — 2026-07-20

### Added — HKCanCor-verified 變調 (changed-tone) word corrections

Investigated whether canto-hk-g2p should handle Cantonese changed tone
(變調 — a lexically/morphologically conditioned tone shift, e.g. noun/verb
pairs like 袋(verb daai6)/袋(noun doi2)-style alternations, unlike Mandarin's
phonologically regular sandhi). No comprehensive permissively-licensed
changed-tone lexicon exists (the two most complete resources, words.hk and
CC-Canto, are both license-excluded per this project's data policy), so a
corpus-diff mining approach was used instead: HKCanCor (CC-BY, ~170k words of
real spoken-transcript jyutping, via `pycantonese.hkcancor()`) was diffed
against canto-hk-g2p's citation-tone output to surface characters whose
actual spoken tone differs from the citation form. Each candidate was then
cross-checked against the raw rime-cantonese/ToJyutping data and, critically,
tested against realistic sentences to rule out standalone verb/noun or
polysemy collisions before being confirmed by a native speaker.

- **`data/tone_sandhi_words.tsv`** (new, Apache-2.0, hand-curated):
  word-level-only overrides — never propagated to `char_entries`, since the
  underlying characters remain highly polysemous in other compounds (e.g.
  年/籌/聞/類/相/計/友 all keep their citation reading elsewhere). 13 entries
  across two batches:
  - Multi-char: `今年→gam1 nin2`, `紅籌→hung4 cau2`, `藍籌→laam4 cau2`,
    `新聞→san1 man2` (a rime-cantonese tie ToJyutping's tie-break had
    resolved to the wrong side), `無喇喇→mou4 laa1 laa1`,
    `之類→zi1 leoi2` (also a mis-resolved tie).
  - Single-char: `碟→dip2`, `相→soeng2`, `隊→deoi2`, `份→fan2`, `友→jau2`,
    `計→gai2`, `雀→zoek2` — kept only where the bare standalone character has
    no common competing verb/dominant-meaning reading. Rejected candidates
    (with sentence-level evidence) include 帶/袋 (a common standalone VERB
    sense — "你帶咗遮未"/"袋定啲錢" — at least as frequent as the noun sense
    HKCanCor flagged), 橋 (bare 橋 overwhelmingly means "bridge"; the "idea"
    slang sense only occurs in compounds like 度橋), and similarly 魚/人/房/
    排/晾/啄/散, each of which has a common bare-word meaning that already
    matches the citation tone.
- **`data/oral_hk.tsv`**: three existing-entry tone fixes discovered during
  the same mining pass — `麻雀→maa4 zoek2` (mahjong; both rime-cantonese's
  tie and ToJyutping's own ranking independently resolved to the wrong,
  citation "sparrow" reading), `老豆→lou5 dau2` ("dad" slang; both upstream
  sources only had the citation reading), `雀仔→zoek2 zai2` (same class as
  麻雀 — rime-cantonese's only entry was the citation reading).
- New source tag: **`"hkcancor_verified"`** — additive to the `source` field
  from #13, marking a changed-tone word-level override found via this
  corpus-diff methodology.
- 17 new tests covering both batches, including explicit regression guards
  proving the rejected candidates (帶/袋/橋/etc.) are unaffected and that
  existing multi-char compounds (光碟/影相/排隊/朋友/計劃/麻雀/孔雀 etc.)
  keep winning over the new single-char fallback entries via longest-match
  segmentation.

**Not pursued**: two marginal candidates surfaced during review — `靚仔`/
`靚妹→leng1` (likely reflects 𡃁仔, a distinct colloquial word/character
conflated in the source transcription, not genuine 變調 of 靚) and
`紐西蘭→nau5` (unconfirmed, may be a transcription quirk) — were excluded
after native-speaker review. The three highest-count deviations in the full
307-candidate review queue — 返 (faan2→faan1), 邊 (bin1→bin6), and 上
(soeng6→soeng5) — were also left unaddressed: each spans a large family of
distinct compounds/grammatical functions that a simple word-level TSV entry
can't safely resolve; a future feature would need per-compound or
part-of-speech-aware handling.

## [2.1.0] — 2026-07-19

### Added — 借音字 (phonetic-loan) alias layer

Investigation triggered by a user report that `訓覺` (a common miswriting of
`瞓覺`, "to sleep") resolved to `fan3 gok3` instead of `fan3 gaau3`. Root
cause: `訓` genuinely reads `fan3` on its own (教訓, 訓練) — nothing wrong
there — but when the *specific word* `訓覺` borrows `瞓`'s sound, char-level
fallback has no way to know that and returns `訓`'s own native reading
instead. This is a distinct linguistic category from 多音字 (a character with
several legitimate readings, resolved via word-level segmentation, ~85%
coverage) and from 異體字 (true orthographic variants, e.g. 裡/裏, which share
the same reading and therefore carry no risk at all).

A systematic sample of 31 words across all three categories (多音字/借音字/
異體字) confirmed the 借音字 pattern was structural, not a one-off: 4/6
sampled 借音字 words produced a wrong reading via char fallback, while every
多音字 and 異體字 sample the tool got right (several initial "failures" in
that sample turned out to be the reporter's own mistaken expected values,
corrected after verification — e.g. 重複 is genuinely `cung4 fuk1`, not
`fuk6`).

- **`data/variant_words.tsv`** (new, Apache-2.0, hand-curated): maps a
  borrowed-sound miswriting to its correctly-spelled canonical word
  (`variant_spelling<TAB>canonical_spelling`). `build_dict.py` resolves each
  alias at build time by copying the canonical word's already-resolved
  reading verbatim — the alias can never drift out of sync with upstream
  data, since it's not a separately hand-typed jyutping string.
  - Seed entries: `訓覺→瞓覺`, `岩岩→啱啱`, `果度→嗰度`, `緊係→梗係` (the last
    three independently corroborated by public sources documenting these as
    common convenience miswritings on HK forums, e.g. LIHKG).
  - `黎`/`嚟` (a very common substitution, e.g. `過黎` for `過嚟`) was
    deliberately **not** added: research showed `嚟` itself has two attested
    standard readings (`lai4` and `lei4`), so there is no single unambiguous
    canonical reading to alias to. Documented in `CONTRIBUTING.md` as the
    bar for adding a case — the canonical word's own reading must be
    unambiguous in real usage.
- New source tag: **`"variant_alias"`** — additive to the `source` field
  from #13, not a breaking change (no existing tuple shape changes; it's a
  new possible string value). Distinguishes "this reading was corrected from
  a known miswriting" from `"oral_hk"` ("this is a genuine hand-curated
  colloquial particle").
- Deliberately **not** built as a general character-level substitution rule
  (`訓`→`瞓` everywhere): that would corrupt `訓` in `教訓`/`訓練`, where it
  has its own genuine, unrelated reading. The alias table only ever matches
  at the exact word boundary the segmenter already uses.
- Considered scraping words.hk (粵典) for a comprehensive list — rejected:
  its license is restricted-redistribution (excluded per project policy).
  Seed list is hand-compiled from public linguistic knowledge instead, same
  practice as the existing `oral_hk.tsv`. A systematic sweep against
  HKCanCor (CC-BY, human-annotated jyutping corpus, already an approved
  future data source) was proposed as the path to comprehensive coverage
  but deferred — not yet implemented.
- Also surfaced, out of scope for this release: `有D` (Latin letter `D`
  standing in for `啲`) — a different substitution category (Latin letter
  for a Cantonese word, not a Chinese-character variant) that the current
  English-passthrough design doesn't address.

**Follow-up expansion search #1** (manual, single-model): cross-checked ~20
further candidate substitutions against public sources and the pipeline
directly. Only one more confirmed, unambiguous case survived: `緊係→梗係`
("of course"; currently misread as `gan2 hai6` instead of `gang2 hai6`).
Rejected candidates and why:
- `响度`/`响處` (借 響 for 喺): `响度` already has a legitimate, arguably more
  common meaning ("loudness", acoustics term, `hoeng2 dou6`) — aliasing it
  to `喺度` would corrupt that real word. Genuine polysemy, not a clean
  substitution.
- `既` for `嘅`: same problem as `黎`/`嚟` — `既` is the *original* borrowed
  character `嘅` was created from (adding the mouth radical); which form is
  "correct" is itself an open community debate, not a resolved fact.
- `加左`/`睇左`/`求奇`/`使乜`: already produce the correct reading today,
  either via an existing word-level dict entry or because the ambiguous
  character's rank-0 candidate already happens to be the right one — no
  fix needed.

**Follow-up expansion search #2** (multi-agent, via `weir chat agy-gemini` ×4
in parallel — general web research, academic/dictionary sources, HK forum
discussion threads, and a targeted list of colloquial particles). Combined
output claimed ~75 candidates across the 4 agents; most were unreliable on
inspection (one agent's own table mapped `既→嘅` and `既→㗎` in adjacent rows,
contradicting itself; several claimed pairs — `貢`/`噉`, `茅`/`冇`, `挽`/`玩`,
`巧`/`好` — are phonetically too distant to be plausible sound-borrows and
read as fabricated). Every surviving candidate was independently checked
against the pipeline for a real reading divergence, checked against
`word_entries` for **segmentation collisions** (a longer real word sharing
the same prefix), and cross-checked with `WebSearch` where corroboration was
thin. **13 new confirmed entries** survived this filter:
`係度→喺度`, `念住→諗住`, `林住→諗住`, `禁掣→撳掣`, `㩒掣→撳掣`, `令女→靚女`,
`亂嗡→亂噏`, `晒氣→嘥氣`, `甘樣→噉樣`, `甘多→咁多`, `吾該→唔該`, `吾知→唔知`,
`吾好→唔好`. (`制掣→撳掣` was swapped for `㩒掣→撳掣` after further review: `㩒`
turned out to already resolve correctly on its own via rime-cantonese — `㩒`
and `撳` are true 異體字 for the same `gam6` reading, not a divergent-reading
pair, so this row is a source-tag reclassification rather than a correctness
fix. `制掣`, by contrast, genuinely mis-resolves — `zai3 zai3` instead of
`gam6 zai3` — but was dropped in favor of `㩒掣` per this same review.)

Notable rejections from this pass:
- **`個度→嗰度`**: initially added, then caught by a segmentation-collision
  check and removed — `個度` (2 chars) shadows the real word `度數` inside
  `個度數` ("this reading/number"), turning it into `個度`+`數` instead of
  `個`+`度數`. This is a new failure mode distinct from the "disputed
  canonical reading" rejections seen so far, and is now documented as a
  required check in `CONTRIBUTING.md` and `data/variant_words.tsv`'s header.
- **`個個→嗰個`**: rejected — `個個` already has its own common, correct,
  unrelated meaning ("everyone", `go3 go3`); aliasing would corrupt it.
- **`親你→襯你`** (借 親 for 襯, e.g. "呢件衫好親你" for "...好襯你"):
  linguistically well-motivated (親 only grammatically follows a verb, e.g.
  嚇親/撞親; 襯 means "to match/suit") and a real divergence (`can1` vs
  `can3`), but rejected on an **architecture mismatch**: `襯你` doesn't
  independently exist as a word_entries key (it's two separately-resolved
  single characters, not a fixed lexicalized compound), so there is no
  canonical target for the alias mechanism to copy from without inventing
  a fake dictionary word. A single-character `親→襯` alias was also
  rejected — `親` has its own genuine `can1` reading in `親人`/`父親`/`親愛`
  that a blanket alias would corrupt.
- **`吾`→`唔` as a single-character alias** (rather than the three specific
  compounds actually added) was considered — all three research passes
  flagged this substitution heavily as a well-known "5P字" — but rejected
  in favor of the narrower, already-established policy of word-boundary-only
  aliases (see the `訓`/`訓覺` precedent in the `variant_alias` design
  above): a blanket single-char rule carries meaningfully higher blast
  radius per row than enumerating specific compounds, for one row saved.
- **`尼度→呢度`**: only one research pass flagged this, and a targeted
  follow-up `WebSearch` found no independent corroboration — left out for
  insufficient evidence, same bar applied to `黎`/`嚟` and `响度`.

This reinforces the CHANGELOG's earlier point: comprehensive coverage needs
the proposed HKCanCor corpus-driven sweep, not further one-by-one guessing —
and multi-agent research fan-out finds more raw candidates faster, but does
not reduce the need for the same per-candidate verification rigor (pipeline
divergence check + collision check + corroboration bar).

### Internal

- `word_source.bin` entry count: 141,818 → 141,835 (+17 `variant_alias`
  entries total; no new `.bin` file, no `pyproject.toml` packaging change
  needed).
- Rust: 159 tests (unchanged, no new Rust logic — resolution is build-time
  Python). Python: 318 tests (+17 over v2.0.0's 301: 3 from the first
  expansion pass, 14 from the multi-agent expansion — 13 parametrized cases
  + 1 segmentation-collision regression guard for `個度數`).

## [2.0.0] — 2026-07-19

### Breaking changes — Migration guide

`convert_detailed()`, `convert_candidates()`, and `convert_candidates_batch()`
each gained two new trailing tuple fields — `confidence` and `source` (see
below). Any code that unpacks their tuples by exact arity needs updating:

```python
# Before (v1.x)
for token, jyutping, lang in p.convert_detailed(text):
    ...
for token, candidates, lang in p.convert_candidates(text):
    ...

# After (v2.0.0)
for token, jyutping, lang, confidence, source in p.convert_detailed(text):
    ...
for token, candidates, lang, confidence, source in p.convert_candidates(text):
    ...

# Or, if you don't need the new fields, unpack with a starred catch-all:
for token, jyutping, lang, *_ in p.convert_detailed(text):
    ...
```

`convert()` and `convert_batch()` (plain-string output) are **unchanged**.
`Pipeline.convert_candidates_scored()` / `convert_candidates_scored_batch()`
— added and removed within the same unreleased development cycle (never
published to PyPI) — no longer exist; their confidence tag is now always
present directly on `convert_candidates()`.

### Added

**`confidence` field** (closes
[#12](https://github.com/typangaa/canto-hk-g2p/issues/12)): lets a caller
distinguish a genuine near-tie polyphone from a strong lean when
thresholding a human-QA review queue, since candidate-list length alone
can only signal "2+ known readings," treating every ambiguity the same
regardless of how confident the underlying data actually is. One of:

- `"certain"` — a single known reading; no ambiguity to report.
- `"ranked"` — 2+ candidates, ordered by ToJyutping's own context-aware
  ranking — a real preference signal.
- `"tied"` — 2+ candidates, but the order is rime-cantonese's raw arbitrary
  tie-break — no real preference signal. Also the default when an
  ambiguous token has no entry in the bundled confidence data.

**No numeric probability is exposed, by design.** The obvious API shape
would be a float score per candidate (e.g. `0.82`/`0.18`). Before
implementing, we researched how comparable tools represent this:

- **g2pW** (SOTA neural Mandarin polyphone disambiguator) computes softmax
  probabilities internally, but its own public reference API
  (`GitYCC/g2pW`) exposes only a single committed phoneme per character —
  no ranked list, no probability.
- **pypinyin** (`heteronym=True`) and **ToJyutping** — the same class of
  rule/dictionary tool this library is built on — return a rank-ordered
  list with no numeric score at all.
- **WenetSpeech-Yue**, a large Cantonese speech corpus with a real
  `jyutping_confidence` field, derives it from ROVER voting agreement
  across 3 independent ASR systems transcribing real audio — an empirical
  signal we have no equivalent of (no audio, no ASR ensemble; our ordering
  comes from either ToJyutping's static ranking or rime's arbitrary
  tie-break).

No comparable text-only, rule/dictionary-based G2P tool exposes a numeric
confidence, and the one real-world example that does derives it from a
fundamentally different (audio-grounded) process. A fabricated float would
overclaim precision the underlying data doesn't have — the categorical tag
is the honest representation.

**`source` field** (closes
[#13](https://github.com/typangaa/canto-hk-g2p/issues/13)): names which
data layer produced the rank-0 (committed) reading — useful for building a
project-specific `user_dict` for domain proper nouns by distinguishing
"this reading came from the generic Unihan char fallback" (likely wrong for
a multi-character proper noun) from a real dictionary hit, or for debugging
whether a wrong reading traces back to a hand-curated override vs. a gap in
the bundled dictionaries. One of `"rime"`, `"tojyutping"` (exact trie hit),
`"tojyutping_tiebreak"` (rime tie resolved via ToJyutping's context
segmentation, v1.7.1), `"oral_hk"` (hand-curated override), `"unihan"`
(char-only fallback), `"user_dict"` (caller override), `"passthrough"`
(non-CJK), `"char_fallback"` (OOV multi-char token — architecturally
unreachable via real segmenter output), `"unresolved"` (truly unknown
char), or `"unknown"` (source sidecar missing/no entry).

```python
p.convert_candidates("正經")
# → [("正經", ["zing3 ging1", "zing1 ging1"], "yue", "tied", "tojyutping_tiebreak")]

p.convert_candidates("行")
# → [("行", ["haang4", "hang4", ...], "yue", "ranked", "tojyutping")]

p.convert_candidates("香港")
# → [("香港", ["hoeng1 gong2"], "yue", "certain", "rime")]

p.convert_detailed("香港 hello")
# → [("香港", "hoeng1 gong2", "yue", "certain", "rime"),
#     ("hello", "hello", "en", "certain", "passthrough")]
```

**`Pipeline.convert_detailed_batch(texts)`** — new Rayon-parallel batch
sibling of `convert_detailed()`, completing batch-parity across every
structured method (`convert_detailed_batch()` / `convert_candidates_batch()`).

### Changed (data layer)

- `scripts/build_dict.py`'s `build_candidates()` now also returns a
  confidence dict (`"ranked"` for entries sourced from ToJyutping's own
  candidate ranking, `"tied"` for rime-cantonese's raw tie-break fallback),
  written to two new sparse sidecars — `word_candidates_confidence.bin` /
  `char_candidates_confidence.bin` — with 1:1 key coverage against
  `word_candidates.bin` / `char_candidates.bin`.
- New **full-coverage** sidecars `word_source.bin` (141,818 entries) /
  `char_source.bin` (32,376 entries) — every `word.bin`/`char.bin` key
  tagged with its winning upstream layer, mirroring `word_entries`'/
  `char_entries`' own merge-priority chain exactly (verified 1:1 coverage
  via a build-time assertion). Real corpus breakdown: word source is
  93,012 rime / 47,457 tojyutping / 1,290 tojyutping_tiebreak / 59 oral_hk;
  char source is 30,149 tojyutping / 2,154 unihan / 57 oral_hk / 16 rime.
  This is a genuine data-size increase (total bundled data: 6.2 MiB →
  10.4 MiB) since, unlike the sparse confidence/candidates sidecars, source
  provenance is tracked for every dictionary entry, not just ambiguous ones.
- `pyproject.toml`'s `[tool.maturin] include` list updated with all four new
  sidecars (gitignored generated files that must be explicitly whitelisted
  for the wheel — a gap in v1.11.0's local-only development caught before
  release).

### Internal

New Rust `g2p::resolve_token()` (returns a `Resolution { candidates,
confidence, source }` struct) replaces the separate
`token_to_jyutping_candidates()` / `token_to_jyutping_candidates_scored()`
functions, unifying the shared lookup-order logic behind both
`Pipeline::convert_detailed()` and `Pipeline::convert_candidates()`.
159 Rust unit tests + 301 Python integration tests, all passing.

[2.0.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.9.0...v2.0.0

## [1.10.0] — 2026-07-19

### Added

**`Pipeline.convert_candidates_batch(texts)`** — Rayon-parallel batch sibling of
`convert_candidates()` (v1.9.0), closing the throughput gap with the rest of
the batch-capable API (`convert_batch()`, and `convert_detailed()` via a plain
loop). Same per-text output shape as `convert_candidates()`, one
`list[(token, candidate_readings, lang)]` per input text:

```python
p.convert_candidates_batch(["正經", "香港銀行"])
# → [
#      [("正經", ["zing3 ging1", "zing1 ging1"], "yue")],
#      [("香港", ["hoeng1 gong2"], "yue"), ("銀行", ["ngan4 hong4"], "yue")],
#    ]
```

Motivated by [#11](https://github.com/typangaa/canto-hk-g2p/issues/11):
`canto-hk-speech-pipeline` uses `convert_candidates()` to flag ambiguous
polyphone segments for priority human QA review over a multi-hundred-
thousand-row corpus — a Python-level loop over `convert_candidates()`
forfeited the parallelism `convert_batch()` already provides for the plain
conversion path.

New Rust method `Pipeline::convert_candidates_batch()` (`src/pipeline.rs`,
`texts.par_iter().map(...).collect()`, identical pattern to `convert_batch()`)
+ pyo3 binding (`src/lib.rs`). 2 new Rust unit tests + 4 new Python tests
(`tests/test_candidates.py`).

[1.10.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.9.0...v1.10.0

## [1.9.0] — 2026-07-18

### Added

**Candidates API — `Pipeline.convert_candidates(text)`** (Phase 7b-2)
- New method: `p.convert_candidates(text)` → `list[(token, candidate_readings, lang)]`,
  the text-level sibling of `convert_detailed()`. `candidate_readings` is a
  rank-ordered list (most-likely first); it has more than one entry only
  where the bundled data has 2+ known readings for that exact token (or, for
  an out-of-vocabulary single character, that character) — e.g.
  `p.convert_candidates("正經")` → `[("正經", ["zing3 ging1", "zing1 ging1"], "yue")]`
- Everything else — unambiguous words, English tokens, punctuation, and
  out-of-vocabulary multi-char tokens resolved via the per-character fallback
  loop — reports a single-item list, identical to what `convert_detailed()`
  already produces for that token (documented known limitation: ambiguity is
  not surfaced across a multi-char OOV fallback token's individual
  characters — this is architecturally unreachable in practice anyway, since
  the segmenter only ever emits a multi-char token when it's an exact
  `word_dict`/`user_dict` hit)
- A `user_dict` override (v1.8.0) always collapses to a single candidate — an
  override is a final decision, not ambiguity to report
- **No new binary format**: reuses the existing CJYP v1 `Dict` (mmap +
  binary search) format as-is — a candidate cell's value is simply
  `"reading1|reading2|..."`. Two new sparse sidecar files are bundled in the
  wheel, `word_candidates.bin` (11,030 entries, 326 KiB) and
  `char_candidates.bin` (9,661 entries, 261 KiB) — only keys with 2+ distinct
  known readings get a row (most of ~141k word / ~32k char entries have
  exactly one reading and need no row)
- `scripts/build_dict.py`: `load_tojyutping()` now keeps ToJyutping's full
  rank-ordered candidate list per trie node (previously only rank-0 survived
  past the build step); `load_rime_cantonese()` now also returns the actual
  competing readings for tied words (previously only *which* words were tied
  was tracked, the losing reading's text was discarded); new
  `build_candidates()` merges the two sources — ToJyutping's own ranking wins
  outright when present (more trustworthy — it reflects that package's
  context modelling), otherwise falls back to rime's tied readings with the
  already-resolved winner moved to rank 0. `oral_hk.tsv` overrides are
  excluded from candidates entirely (a hand-curated decision isn't ambiguity)
- Sidecars are loaded as `Option<Dict>` and are optional at runtime — a data
  directory without them (e.g. an older cached build) still loads fine;
  `convert_candidates()` simply reports no known ambiguity anywhere
- New Rust function `g2p::token_to_jyutping_candidates()` (mirrors
  `token_to_jyutping()`'s lookup order) + `Pipeline::convert_candidates()`
  (mirrors `convert_detailed()`)
- 8 new Rust unit tests (`g2p.rs`) + 5 new Rust unit tests (`pipeline.rs`,
  including a missing-sidecar graceful-fallback case) + 14 new Python tests
  (`tests/test_candidates.py`)

This completes the deferred Candidates API work split out in v1.8.0
(Phase 7b): 7b-1 was the runtime `user_dict` override, 7b-2 is this
text-level candidates surface.

[1.9.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.8.0...v1.9.0

## [1.8.0] — 2026-07-18

### Added

**Runtime override dictionary — `Pipeline(user_dict=...)`** (Phase 7b-1)
- New constructor parameter: `Pipeline(user_dict={"行": "hong4", "老世": "lou5 sai3"})`
  — maps a word or character to a space-separated Jyutping reading, layered on
  top of every bundled dictionary (rime-cantonese, ToJyutping, `oral_hk.tsv`)
  at the **highest** priority
- The override also participates in segmentation (not just lookup): a
  `user_dict` entry wins ties against an equal-length `word_dict` match, and a
  multi-char entry that doesn't exist in any bundled dict (e.g. `老世`) is not
  silently split apart by the longest-match segmenter before it ever reaches
  lookup
- Validated at construction time, not at `convert()` time: each value's
  space-separated syllable count must equal its key's character count, and
  every syllable must be well-formed Jyutping (checked via the existing
  `segment()` phonology API) — a malformed entry raises `ValueError`
  immediately instead of silently producing wrong output later
- **Known limitation**: an override only competes with `word_dict` at its own
  starting position in the segmenter's greedy longest-match scan. If a
  *longer* dictionary word starts one character earlier and happens to
  contain the override's key as a substring, that longer word wins and the
  override is shadowed (e.g. overriding `正經` has no effect inside `好正經`,
  because `好正經` is itself a 3-char rime-cantonese entry) — documented and
  covered by a regression test in `tests/test_user_dict.py`
- New Rust module `src/user_dict.rs` (`UserDict`) — plain `HashMap`-backed,
  mirrors `dict::Dict::longest_prefix_match`'s semantics so the two can be
  compared directly during segmentation; no `.bin` format change, no wheel
  size change
- 14 new Python tests (`tests/test_user_dict.py`) + 18 new Rust unit tests
  across `user_dict.rs`, `segment.rs`, and `g2p.rs`

This is the first half of the deferred "Candidates API" work (Phase 7b);
splitting it out because override is directly useful on its own (e.g. locking
a register-specific pronunciation for TTS training) and needs no `.bin`
format change, unlike the text-level `convert_candidates()` API still planned
for a future release.

[1.8.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.7.1...v1.8.0

## [1.7.1] — 2026-07-18

### Fixed

**Residual polyphone tie-break gap in `word.bin`**
- v1.7.0's `load_tojyutping()` only overrode a rime-cantonese tie when the word
  existed as an exact multi-char node in ToJyutping's trie — of the 1,428
  rime words with a genuine weight-tie (2+ equally-weighted, most often
  unweighted, candidate readings), only 692 had such a node; the remaining
  736 kept falling back to "first occurrence in file wins", which is not a
  real disambiguation signal (e.g. `正經` had both `zing1 ging1` and
  `zing3 ging1` at equal weight, and the wrong one was being picked)
- Added `scripts/build_dict.py::resolve_tied_readings()`, which calls
  ToJyutping's `get_jyutping_text()` — its own context-aware segmentation
  across the whole word, not a single exact-match lookup — for every tied
  rime word. Resolved 1,293 of 1,428 (the rest skipped on a syllable/char
  count sanity-check mismatch and keep their previous reading)
- `load_rime_cantonese()` now also returns the tied-word set so this can run;
  new merge priority: `oral_hk.tsv` > tied_overrides > ToJyutping trie >
  rime-cantonese (was: `oral_hk.tsv` > ToJyutping trie > rime-cantonese)
- Fixes e.g.: `一本正經` (`zing1`→`zing3`), `沉重` (`zung6`→`cung5`),
  `處理`/`處境` (`cyu2`→`cyu5`), `請問`/`請客` (`cing2`→`ceng2`),
  `廚師` (`ceoi4`→`cyu4`)
- 5 new gold-sentence regression tests added to `tests/test_polyphone_regression.py`

[1.7.1]: https://github.com/typangaa/canto-hk-g2p/compare/v1.7.0...v1.7.1

## [1.7.0] — 2026-07-18

### Fixed

**Polyphone (多音字) / 文白異讀 tie-breaking**
- Added [ToJyutping](https://github.com/CanCLID/ToJyutping) (CanCLID, BSD-2-Clause) as a
  **build-time-only** data source (not bundled in the wheel, not a runtime dependency) —
  used by `scripts/build_dict.py` to rank-order candidate readings and break ties that
  rime-cantonese leaves ambiguous (e.g. `行` had 6 equal-weight readings; `平`/`重`/`坐`/
  `識`/`近`/`聽`/`命`/`正` etc. all had un-ranked alternates)
- New merge priority: `word.bin` = rime-cantonese → ToJyutping → `oral_hk.tsv` (highest);
  `char.bin` = Unihan → rime-cantonese → ToJyutping → `oral_hk.tsv` (highest)
- Fixes previously-wrong output for common sentences, e.g.:
  - `行為不檢` : `haang4 wai4 ...` → `hang4 wai4 ...`
  - `呢件衫好平` : `... ping4` → `... peng4`
  - `個袋好重` : `... cung4` → `... cung5`
  - `自由行` : `... haang4` → `... hang4`
- Excludes 2 ToJyutping word entries (`二六`, `四六`) that carry tone-sandhi'd colloquial
  readings colliding with this library's own digit-by-digit number/year expansion, which
  requires citation tones only (see CLAUDE.md's locked "v1 skips tone sandhi" decision)
- 48 new gold-sentence regression tests in `tests/test_polyphone_regression.py`,
  cross-validated against ToJyutping's own output

### Removed
- `jyut6ping3.phrase.dict.yaml` dropped from the rime-cantonese fetch — the file lacks the
  `...` YAML front-matter separator our parser requires, so it was silently contributing
  0 entries in every build since v1.0.0 (no behavior change; just stopped downloading
  ~4.7 MB of unused data)

[1.7.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.6.0...v1.7.0

## [1.6.0] — 2026-07-13

### Added

**Jyutping phonological inventory + syllable segmentation API**
- `canto_hk_g2p.inventory()` — returns the authoritative LSHK Jyutping `Inventory` singleton:
  - `.onsets` — 19 onsets as a tuple, sorted longest-first (`ng`, `gw`, `kw` before single-char onsets)
  - `.rimes` — 61 rimes as a `frozenset`
  - `.tones` — `("1","2","3","4","5","6")`
  - `.syllabic` — `frozenset({"m","ng"})` — nasals that form a complete syllable on their own
- `canto_hk_g2p.segment(syllable)` — decomposes a Jyutping syllable string into a `Syllable(onset, rime, tone)` named tuple; returns `None` for invalid input
- `canto_hk_g2p.Syllable` / `canto_hk_g2p.Inventory` — public dataclass types (frozen, hashable)
- Pure Python implementation in `canto_hk_g2p.phonology` — no Rust changes, no new dependencies
- 45 new tests in `tests/test_phonology.py`

This makes `canto-hk-g2p` the single source of truth for the Jyutping phoneme inventory,
removing the need for downstream consumers (e.g. `canto-hk-tts`) to maintain their own copy.

[1.6.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.5.0...v1.6.0

## [1.5.0] — 2026-06-14

### Added

**IPA (International Phonetic Alphabet) output**
- `Pipeline.convert_ipa(text, tone="diacritic"|"number")` — converts Cantonese text to IPA
  - Cantonese tokens: Jyutping→IPA via complete LSHK phoneme mapping
  - English tokens: CMU Pronouncing Dictionary (BSD-2-Clause) → ARPAbet→IPA
  - Tone format: `"diacritic"` (default) uses IPA suprasegmentals ˥˧˥˧˨˩˩˧˨; `"number"` keeps digit suffix
- `canto_hk_g2p.ipa.jyutping_to_ipa(jyutping, tone)` — standalone utility for converting existing Jyutping strings to IPA
- `canto_hk_g2p.ipa.syllable_to_ipa(syllable, tone)` — single Jyutping syllable converter
- CMU Pronouncing Dictionary bundled in wheel (BSD-2-Clause, Carnegie Mellon University)
- Attribution added to NOTICE

[1.5.0]: https://github.com/typangaa/canto-hk-g2p/compare/v1.0.0...v1.5.0

## [1.0.0] — 2026-06-14

First public release. PyPI: `pip install canto-hk-g2p`.

### Added

**Core G2P**
- Rust core with PyO3/maturin Python bindings — zero runtime Python dependencies
- Word-level dictionary lookup with longest-match + word-frequency DP segmentation
- Per-character fallback using most-frequent reading for out-of-vocabulary characters
- English/Latin passthrough — mixed HK code-switching handled cleanly
  (`佢 send 咗 email 俾我` → `keoi5 send zo2 email bei2 ngo5`)
- Rayon parallel batch processing via `convert_batch()`
- Structured token-level output via `convert_detailed()` with language tags (`yue` / `en` / `punct`)

**Text normalizer** (Arabic digits → Cantonese spoken form)
- Year: `2026年` → `ji6 ling4 ji6 luk6 nin4`
- Date: `6月13日` → `luk6 jyut6 sap6 saam1 jat6`
- Percentage (integer + decimal): `50%` / `50.5%`
- Currency symbols: `HK$`, `¥`, `€`, `£`, `₩`, `￥`
- Currency codes: USD EUR GBP JPY CNY RMB AUD CAD KRW TWD SGD MYR THB
- Measurement units: `km/h` `m/s` `mph` `km` `cm` `mm` `mg` `kg` `mL` `°C` `°F` and more
- Fractions: `1/2` → 二分之一; `3/4` → 四分之三
- Scores: `3:1` → 三比一; `10:0` → 十比零
- Ordinal / floor / episode: `第3名` → 第三名; `3樓` → 三樓; `第3集` → 第三集
- Time and phone numbers

**Punctuation normalisation** (`punc_norm=True`, default on)
- `「」『』【】《》〈〉〔〕""''` → removed
- `…` / `……` / `...` → `。`
- `——` / `—` / `–` / `--` → `，`
- `·` `・` `•` → space; `～` `〜` → space; `、` → `，`
- Decorative symbols (★ ☆ □ ■ …) → removed

**Data sources** (permissive licenses only, bundled in wheel)
- rime-cantonese `jyut6ping3.dict/.chars/.words/.phrase` — CC-BY-4.0
- Unihan `kCantonese` — Unicode License v3
- Hand-curated HK colloquial characters (`data/oral_hk.tsv`) — Apache-2.0

**Distribution**
- Pre-built abi3 wheels (Python 3.8+) for Linux x86\_64 + aarch64, macOS x86\_64 + Apple Silicon, Windows x86\_64
- Apache-2.0 library license; data attribution in `NOTICE`
- 228 tests (115 Rust unit tests + 113 Python integration tests)

[1.0.0]: https://github.com/typangaa/canto-hk-g2p/compare/v0.0.0...v1.0.0
