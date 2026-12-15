# Code walkthrough — what to open when the examiner asks

Keep this open beside the architecture diagram during the examination. Every
box in the diagram maps to one file and usually one function.

**Repo size:** 14,891 lines of Python — 10,737 in `src/`, `app/` and
`scripts/`, the rest tests. 293 tests.

---

## The five files that carry the system

If you only know five things cold, know these.

### 1 · `src/store/claim_table.py` line 167 — `comparison_key`

**The single most important property in the project.** Nine lines, and it is
the whole of requirement E:

```python
return (
    self.company,
    _metric_key(self.metric),
    self.fiscal_year,
    self.scope,
    self.method,
    self.basis,
    self.entity_level,
)
```

**What to say:** "Everything that can legitimately change a figure's value is
in this key. Two claims sharing the key and differing in value is a genuine
contradiction. Two claims differing *anywhere* in the key are not comparable
at all — that's a difference of period, entity, scope or terminology, and the
system reports it as such with the dimension that explains it."

**Concrete example to show:** BP's 2024 Scope 1 is 31.4 MtCO2e on an
operational control basis and 30.7 on an equity share basis. Same company,
metric, year, unit. Different `basis`, so the key differs, so it is reported
as an apparent contradiction explained by reporting boundary — not a conflict.
The corpus has 39 of these and 0 genuine contradiction candidates.

### 2 · `src/retrieve/bm25.py` line 325 — `score_all`

**The "from scratch" requirement.** 437 lines total; the formula is here:

```python
for term in query_tokens:
    idf = self._idf_cache.get(term, 0.0)
    for doc_index, tf in postings:
        length_norm = 1.0 - self.b + self.b * (self._doc_lengths[doc_index] / avgdl)
        accumulator[doc_index] += idf * (tf * (self.k1 + 1.0) / (tf + self.k1 * length_norm))
```

**What to point out, in order:**
- `_postings` is an inverted index: term → [(doc, term frequency)]. For a
  three-word query you touch three posting lists, not 1,379 documents.
- `idf` — rare terms count more. Live numbers: `the` = 0.242, `methane` = 2.703.
- `k1 = 1.5` — term-frequency saturation; the 20th occurrence adds far less
  than the 2nd.
- `b = 0.75` — length normalisation. **Measured: b = 0 is better here**
  (recall 0.6413 vs 0.6232), because keeping tables atomic means the
  evidence-dense chunks are the long ones.
- `_rebuild_idf` is lazy, because `add_documents` changes N and n(t) and
  eager rebuilds would make ingestion quadratic. That's what makes the live
  upload tab work.
- `explain()` at line 370 returns per-term contributions — you can point at
  any result and say why it ranked there.

**If asked "how do you know it's right?"** → `tests/test_bm25.py`. It is
validated against `rank_bm25`, which is in `requirements.txt` marked
**TEST-ONLY, must never be imported from `src/`**. The first validation
*failed*: the reference uses Robertson IDF with an epsilon floor, mine used
the Lucene guard. Both variants are now implemented and `idf_variant` selects
between them.

### 3 · `src/verify/verifier.py` line 319 — `_signal_claim_table`

**The answer to "isn't this just an LLM checking itself?"**

Three signals: `_signal_nli` (298), `_signal_claim_table` (319),
`_signal_entities` (444). Signal 1 is an exact lookup — does a figure with
this metric, unit and year exist? **It never consults a language model.**

**The number to quote** (from §6.2 of the technical report):

| Configuration | Recall | F1 |
|---|---|---|
| All signals | 1.000 | 0.991 |
| **Without the claim table** | **0.286** | **0.444** |

Removing the non-neural signal collapses recall to 0.286. That is direct
evidence the mechanism is not self-assessment.

### 4 · `src/app/service.py` line 159 — `investigate`

**The orchestrator. It reads like the diagram, top to bottom.** If the
examiner wants to see the flow, open this one function:

```
multihop = self.executor.answer(question)   # decompose → route → retrieve → fuse → hop
  → supported facts      (from multihop.evidence)
  → conflicting evidence (self._conflicts — the alignment gate)
  → inferences           (multihop.derived — computed, in no document)
  → missing information
  → relevance gate       (_unsupported_subjects)
  → coverage gate        (_coverage_gap)
  → verification         (only supported facts are checked)
```

**The detail worth volunteering:** only `supported_facts` go to the verifier,
never the inferences. An inference is derived by the system, so by
construction it appears in no document; verifying one guarantees failure. That
bug suppressed correct multi-hop answers until it was found.

### 5 · `src/reason/multihop.py` — `prove_dependency`

**Requirement D says *demonstrate*, not *claim*.** Leave-one-out:

- **Sufficiency** — restrict retrieval to only the cited chunks; the answer
  still appears.
- **Necessity** — remove any one cited chunk; it doesn't.

**Volunteer the bug:** the first version was invalid. Excluding a chunk let
the retriever backfill with an equivalent one, so necessity always appeared to
hold. It now restricts retrieval to an explicit chunk set, and a plan counts
as multi-hop only with ≥2 retrieval steps *and* evidence spanning ≥2
documents.

---

## Box-by-box map

| Diagram box | File | Entry point |
|---|---|---|
| Format adapters | `src/ingest/adapters.py` (631) | `adapter_for`, `sniff_extension` |
| Structure-aware chunker | `src/ingest/chunker.py` (443) | `Chunker.chunk`, `ChunkerConfig` |
| Near-duplicate gate | `src/ingest/dedup.py` (389) | `Deduplicator`, `numeric_fingerprint` |
| Text normalisation | `src/ingest/base.py` (255) | `strip_private_use`, `Block.__post_init__` |
| corpus.sqlite | `src/store/sqlite_store.py` (399) | schema at the top |
| Claim extractor | `src/ingest/claims.py` (581) | `ClaimExtractor.extract_text_block` |
| **claims.sqlite** | `src/store/claim_table.py` (438) | **`comparison_key` (167)** |
| Decomposer | `src/reason/decompose.py` (438) | `Decomposer`, 5 patterns |
| Adaptive router | `src/retrieve/router.py` (228) | `STRATEGIES`, `route` (156) |
| **Lexical BM25** | `src/retrieve/bm25.py` (437) | **`score_all` (325)** |
| Dense / Structured | `src/retrieve/engines.py` (467) | `DenseRetriever`, `StructuredRetriever` |
| RRF fusion | `src/retrieve/base.py` | `reciprocal_rank_fusion` (74) |
| Multi-hop executor | `src/reason/multihop.py` (348) | `MultiHopExecutor.answer`, `prove_dependency` |
| Relevance + coverage gates | `src/app/service.py` | `_unsupported_subjects`, `_coverage_gap` (433) |
| **Verifier** | `src/verify/verifier.py` (548) | **`_signal_claim_table` (319)** |
| Response contract | `src/generate/response.py` (243) | `InvestigationResponse.validate` |
| Benchmarks | `src/bench/harness.py` (174) | `sweep`, `run_configuration` |
| Application | `app/streamlit_app.py` (372) | five tabs |
| Build | `scripts/build_corpus.py` (203) | `main`, `audit_attribution` |

---

## Questions to expect, and where the answer lives

**"Which retrieval approach did you implement from scratch, and why that one?"**
BM25. Dense from scratch would mean training a transformer — months of compute
that demonstrates GPU access, not understanding. Structured retrieval is a SQL
filter with no algorithm to reimplement. BM25 has real closed-form mathematics,
small enough to write and **verifiable against a reference**, which is what
makes the claim checkable.

**"How do you distinguish a contradiction from a scope difference?"**
→ `comparison_key`. Show the BP operational-control vs equity-share example.

**"How do you know your verification isn't circular?"**
→ the ablation table. 0.991 → 0.444 without the non-neural signal.

**"Show me multi-hop working."**
→ Investigate tab, *"how did BP Scope 1 emissions change between 2019 and
2024"*. Open the decomposition plan expander: three steps, two retrievals
binding `?value_2019` and `?value_2024`, then a compare step. The subtraction
is plain Python — 46.8 − 31.4 = 15.4 — not a model being asked what the
change was.

**"Upload this document and query it."**
→ Upload tab. It indexes incrementally and reports timing. Then ask a question
in Investigate. If the document is about a company not in the corpus, expect
the relevance gate to abstain — that is correct behaviour, and say so before
they think it's a failure.

**"What doesn't work?"**
→ §7 and §9 of the technical report. Lead with these, because they land far
better volunteered than extracted:
- Semantic recall is 0.133 because dense retrieval was unavailable when the
  benchmarks ran — not a weak method, a missing component.
- The multi-hop evaluation quota is unmet; five items were rejected as
  ill-posed rather than kept to hit a number.
- Ground truth is machine-checked, not human-verified, and `metrics_gate`
  refuses to emit metrics from it without flagging that.

---

## Three things not to do

**Don't claim the evaluation set is human-verified.** It is
`machine_checked`. The gate in `src/eval/verify.py` exists precisely so that
no figure can be quoted as verified when it isn't.

**Don't quote 0.6232 as "the system's recall"** without the per-type split.
It is two different systems averaged — contradiction 1.000 and temporal 0.950
against semantic 0.133.

**Don't be surprised by an abstention.** If the examiner asks about a company
or a year the corpus doesn't cover, the system abstains and says which years
it does cover. That is the designed behaviour and one of the stronger things
to demonstrate.
