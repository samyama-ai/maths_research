# Maths Research — Open & Hard Problems

![Topics](https://img.shields.io/badge/topics-10-green) ![Schema](https://img.shields.io/badge/schema-10%20sections-blue) ![Audit](https://img.shields.io/badge/audit-tools%2Faudit.py-lightgrey) ![License](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)

A structured, research-grade catalog of open and hard problems across the mathematics space — from number theory and algebra to topology, analysis, mathematical physics, and theoretical computer science. Each problem is documented with its formal statement, mathematical foundations, historical context, partial results, and active research directions.

This repository serves as a **knowledge map of mathematical frontiers** — designed for graduate students selecting research topics, mathematicians looking for adjacent connections, and anyone interested in the exact boundaries of what is known and unknown in mathematics.

---

> ⚠️ **Read the [provenance & honesty note](#-provenance--honesty-note) before citing anything.** This is a synthesized study aid, not a primary source.

---

<!-- AUTOGEN:BEGIN -->
## At a glance

| | |
|---|---|
| **Problems** | 1,162 across 10 of 10 topics |
| **Every problem documents** | statement · mathematical foundations · history & SOTA · partial results · principal obstacles · the gap · current research (2026) · future work · references · worked example |
| **Key references** | 15,904 cited across the catalog |
| **Worked examples** | 1,162 — every page carries a concrete instance |
| **Content** | ~2.59M words |

**Status mix across the 1,162 problems:**

| Status | Count | Meaning |
|---|---:|---|
| 🔴 `open` | 578 | No known solution; the question is genuinely unresolved |
| 🟡 `partially-solved` | 333 | Proven for restricted cases or under assumptions; general case open |
| 🟢 `solved-recently` | 229 | Settled in recent history; included for the technique and the gap it closed |
| 🟠 `empirically-supported` | 22 | Strong numerical or heuristic evidence, no proof |

**Problems per topic:**

| Slug | Topic | Problems |
|---|---|---:|
| `01-number-theory` | Number Theory | 134 |
| `02-algebra-group-theory` | Algebra & Group Theory | 108 |
| `03-geometry` | Algebraic & Differential Geometry | 113 |
| `04-topology` | Topology & Knot Theory | 112 |
| `05-analysis` | Real & Complex Analysis | 114 |
| `06-pdes` | Partial Differential Equations | 120 |
| `07-combinatorics` | Combinatorics & Graph Theory | 114 |
| `08-logic-set-theory` | Mathematical Logic & Set Theory | 115 |
| `09-probability` | Probability & Stochastic Processes | 115 |
| `10-theoretical-cs` | Theoretical Computer Science | 117 |
<!-- AUTOGEN:END -->

---

## Start here

- 🗺️ **[`TAXONOMY.md`](./TAXONOMY.md)** — the 10-topic map with scope descriptions.
- 📇 **[`INDEX.md`](./INDEX.md)** — flat, clickable list of every problem, grouped by topic.
- 📐 **[`TEMPLATE.md`](./TEMPLATE.md)** — the 10-section schema every problem page follows.
- 🔄 **[`iterations/2026-12.md`](./iterations/2026-12.md)** — problem-centric OpenAlex V4 citation verification, 4,516-Topic ontology grounding, and `2024–2026` co-citation frontier report ([`data/openalex_v4_summary.json`](./data/openalex_v4_summary.json)).

## How each problem page is structured

Every page is a standalone Markdown file with YAML frontmatter carrying a stable
`id` (equal to its path), `status`, and review dates, followed by ten fixed sections:

| # | Section | What it answers |
|---|---|---|
| 1 | Problem Statement / Conjecture | What exactly is claimed, and what would settle it |
| 2 | Mathematical Foundations | The structures and theorems it rests on, in LaTeX |
| 3 | History & State of the Art | Who posed it, and where the frontier sits now |
| 4 | Partial Results / Verified Cases | The dimensions, ranges and classes already proven |
| 5 | Principal Obstacles | Why current techniques do not generalise |
| 6 | The Gap | The precise distance between section 4 and section 1 |
| 7 | Current Research (2026) | Active directions, groups, recent preprints |
| 8 | Future Work | Strategies leading mathematicians have articulated |
| 9 | Key References | Foundational, recent and survey literature |
| 10 | Worked Example | A concrete instance, calculated |

`python3 tools/audit.py` enforces this: frontmatter completeness, section order,
`id` matching the file path, INDEX.md freshness, unescaped `#` inside math (which
breaks KaTeX rendering), and a scan for anything internal in a public repo.

## ⚠️ Provenance & honesty note

This catalog is **synthesized from established mathematical knowledge**, generated
programmatically and then checked by `tools/audit.py`. Read that as a limit on how
far it should be trusted:

- **Foundational results** (Riemann, Hilbert, Grothendieck, Serre, Wiles, Perelman,
  Tao, Zhang, …) are reliable — these are canonical statements with settled histories.
- **References are bridged and audited against OpenAlex (`2026-12` Iteration).** Across 15,904 Section-9 references, 10,897 foundational citations + 1,343 newly added `2024–2026` multi-anchor co-citing works carry verified OpenAlex/DOI/arXiv links (including 6,192 newly back-filled publisher DOIs, 103 arXiv links, and 16 corrected transposed arXiv IDs); **1,157 of 1,162 problems (99.6%)** are anchored in OpenAlex's 4,516-Topic hierarchy and **1,148 (98.8%)** link to `2024–2026` co-citing literature (see [`iterations/2026-12.md`](./iterations/2026-12.md)). Remaining unlinked older monographs and classical foreign-language citations should still be checked directly against MathSciNet/zbMATH.
- **2025–2026 frontier claims** are made to the best of current knowledge and may lag
  the true frontier; they are flagged inline with *(frontier — verify)*.
- **Status labels are judgements**, not certificates. A problem marked `open` may have
  been settled in a preprint the catalog has not seen.

**Do not cite this repository as a primary source.** Use it to orient yourself, then
read — and cite — the underlying literature.

## Regenerating

```bash
./gen_index.sh                    # rebuild INDEX.md from the files on disk
python3 tools/audit.py            # structure, frontmatter, index sync, safety
python3 tools/update_readme.py    # refresh the counts in this file
tools/run_catalog.sh 1000         # generate to a target (CATALOG_BACKEND=claude|agy)
```

## License

Content released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [`LICENSE`](./LICENSE)) — share and adapt with attribution.
