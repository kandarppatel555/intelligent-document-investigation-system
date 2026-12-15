# DisclosureLens

An intelligent multi-document investigation system over corporate climate and
ESG disclosures. Built for the NLP examination (WS2026).

**Domain:** corporate sustainability / climate disclosure, English-language.
**Core question class:** what did a company report, when, under which scope and
boundary — and where do its own documents disagree with each other?

---

## Why this domain

The examination requires a system that separates genuine contradictions from
differences in *reporting period, entity, scope or terminology*. ESG reporting
is the one domain where all four distinctions exist natively in the source
text and are often labelled by the publisher:

| Distinction | How it appears in this corpus |
|---|---|
| Period | A figure for FY2022 is restated in the FY2023 report |
| Entity | Group vs. named subsidiary vs. joint venture at 50% |
| Scope | Scope 1 / 2 / 3, and within Scope 2 market- vs. location-based |
| Terminology | "carbon neutral" / "net zero" / "climate neutral" |

Restatements are not rare edge cases. Deloitte found nearly half of FTSE 100
companies restated sustainability disclosures in a single year, predominantly
greenhouse-gas metrics — 44% from methodology changes and 29% from errors in
the original disclosure. CDP publishes a technical note enumerating
restatement cases (acquisition and divestment boundary changes), which is used
here as the basis for the `conflict_type` taxonomy rather than inventing one.

---

## Contents

| Section | What is in it |
|---|---|
| [Architecture](#architecture) | The diagram, and how the pieces fit |
| [Setup](#setup) / [Running it](#running-it) | Getting it on screen |
| [Requirement coverage](#requirement-coverage) | A–G and §5, with status |
| [What this system does not do](#what-this-system-does-not-do) | Read before quoting any number |
| [The claim table](#the-claim-table-phase-2) | The design decision the rest rests on |
| [Verification](#verification-phase-7-requirements-e-and-f) | Three signals, independently evaluated |
| [Benchmarks](#resource-constrained-optimisation-phase-8-requirement-g) | Sweeps, baselines, the ablation |

---

## Architecture

![DisclosureLens architecture](docs/architecture.svg)

Four stages. Ingestion runs offline and is rebuilt by `python -m
scripts.build_corpus`; everything below it runs per question.

**The claim table is the keystone.** Figures are pulled out of the documents
once, into a table of `(company, metric, fiscal year, scope, basis, method,
unit, value)` rows with provenance back to the page. That single structure
then does three separate jobs:

1. **Structured retrieval** — a query filtered by metric and year, rather
   than hoped for from a similarity score.
2. **Contradiction detection** — two figures are only ever compared when
   metric, year, scope, basis, method and unit all match. That alignment gate
   is what separates a genuine contradiction from the same number reported on
   a different boundary.
3. **Non-neural verification** — signal 1 of the verifier asks the table
   whether a figure exists at all. The brief states that LLM self-assessment
   is insufficient; this signal never consults a language model, so the
   system is not grading its own homework.

**Two gates sit before verification**, because support and relevance are
different properties. A claim can be perfectly supported and still answer a
question nobody asked:

- *Relevance gate* — a subject named in the question that appears nowhere in
  the corpus forces abstention. Without it, "What is Siemens Energy's Scope 2
  in 2024?" returned **BP's** figure at 100% support, because the claim was
  true. It simply answered a different question.
- *Coverage gate* — a year outside what the documents report abstains with
  the range that is covered. Where only some requested years are missing, the
  answer is given and the gap is declared, never silently dropped.

**Answers are composed, not generated.** The composer assembles sentences
from matched claim rows. There is no model free-writing prose that then has
to be fact-checked — which is why the verifier's job is tractable.

---

## What this system does not do

Stated plainly here rather than buried, because every one of these is a
question an examiner can ask, and a known limit is a better answer than a
surprised one.

**The corpus cannot demonstrate a cross-document restatement.** Measured, not
assumed: there are zero cross-document reporting-basis pairs, and only five
cross-vintage pairs spanning two documents. BP's 2024 narrative report does
contain genuine restatement language — previously reported 2019–2023 figures
restated under an updated methodology, and a 2030 aim weakened from 15–20% to
8–10% — but it sits in **prose**, where the claim table cannot see it. Adding
`bp-esg-datasheet-2023` would unlock restatements, cross-document multi-hop
and the multi-hop quota in one file. That was a deliberate scope decision, not
an oversight.

**Retrieval quality splits in two, and the aggregate hides it.** Per-query-type
recall: contradiction 1.000, temporal 0.950, exact terminology 0.800 — against
relational 0.229 and semantic 0.133. The weak types are precisely those the
router sends to dense retrieval. Any aggregate figure is two different systems
averaged together.

**The evaluation set is machine-checked, not human-verified.** Items carry
status `machine_checked`, and `metrics_gate` refuses them unless
`allow_machine_checked=True`, which attaches a description of that basis to
the output. §5 asks for independently verified reference answers; marking them
verified without a human having done so would be a false claim in a submitted
file.

**Chunk size has no measured effect.** Page recall 0.688 / 0.681 / 0.688
across a 3.6× range. Reporting a tuned chunk size would be overfitting to
noise, so none is claimed.

**BM25 length normalisation makes things worse here** (b=0 beats b=0.75 on
both recall and MRR). That follows from keeping tables atomic: the chunks
holding the densest evidence are the long ones. It would not generalise to a
corpus of uniform prose.

**The NER and NLI fine-tunes are prepared, not run.** `src/nlu/train/finetune.py`
targets a Colab T4; the intent baselines are measured (rule 0.848, TF-IDF 0.111
under a template split — and 1.000 under a random split, which is an invalid
experiment and is reported as such).

---

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest                           # 289 tests, should be all green
```

## Running it

```bash
python -m scripts.build_corpus   # builds data/processed/{corpus,claims}.sqlite
streamlit run app/streamlit_app.py
```

`build_corpus` rebuilds the index from `data/raw/` in about 100 seconds and
ends with an **attribution audit** that fails the build if a document's
attributed company is not the one its text is about. That check exists
because one document in this corpus was initially attributed to the wrong
company; `--audit` re-runs it alone against an existing index.

The application has five tabs:

| Tab | What it is for |
|---|---|
| Investigate | Ask unseen questions; inspect every piece of evidence to the page |
| Compare strategies | Each retriever alone, side by side with the routed run |
| Upload | Add a document to the live index and see the incremental timing |
| Corpus | What is indexed, and the apparent/genuine contradiction split |
| Benchmarks | The requirement-G sweep results |

The sidebar states plainly when dense retrieval is unavailable, so weak
semantic results are not mistaken for a weak method.

---

## Layout

```
src/
  ingest/    format adapters (PDF / XLSX / HTML), chunking, dedup
  store/     SQLite chunk + metadata store, FAISS index, claim table
  retrieve/  bm25.py (from scratch), dense, structured, graph, fusion, router
  nlu/       NER, intent classification, NLI + fine-tuning scripts
  reason/    query decomposition, multi-hop execution, contradiction engine
  verify/    claim splitting, three-signal verifier, abstention policy
  generate/  answer generation, response schema
  bench/     benchmark harness for the requirement-G sweeps
  app/       service.py — the integration layer the application calls
eval/        evaluation queries, ground truth, router training set (separate!)
app/         Streamlit application (five tabs)
docs/        architecture diagram (SVG + PNG)
scripts/     build_corpus.py — rebuilds the index, with an attribution audit
reports/     technical report, AI usage declaration
data/        raw documents, processed artefacts, provenance manifest
```

---

## Requirement coverage

| Req | Component | Status |
|---|---|---|
| A — document processing | `src/ingest`, `src/store` | **done** — validated on the real 9-document corpus |
| B — adaptive retrieval | `src/retrieve` | **done** — 3 retrievers, RRF fusion, intent-driven router |
| C — transformer tasks | `src/nlu` | datasets + baselines done; NER/NLI fine-tunes ready to run on Colab |
| D — multi-step retrieval | `src/reason` | **done** — 5 decomposition patterns + measured dependency proof |
| E — contradiction intelligence | `src/store/claim_table.py`, `src/generate/response.py` | **done** — alignment gate + five-bucket contract |
| F — self-evaluating generation | `src/verify`, `src/app/service.py` | **done** — 3 signals, F1 0.903, independently evaluated, plus relevance and coverage gates |
| G — resource optimisation | `src/bench`, `reports/benchmark_results.csv` | **done** — 23 configurations measured |
| §5 — evaluation | `src/eval`, `eval/queries.jsonl` | 52 usable, **machine-checked**; human verification outstanding |
| Application | `app/streamlit_app.py` | **done** — investigate, side-by-side strategy comparison, live incremental upload, corpus, benchmarks |

---

## The corpus

Nine documents, 616 pages, all PDF. Five companies, four source types:

| Source type | Documents |
|---|---|
| Sustainability / integrated report | BP 2023, BP 2024, SGS 2025, Metro 23/24, Anglo American 2025 |
| ESG datasheet / databook | BP 2024, DS Smith 2024 |
| Basis of reporting (methodology) | SGS 2025 |
| Climate lobbying report | BP 2025 |

Requirement A asks for three document formats **or** source types. The corpus
satisfies it on the source-type axis with four, and the system satisfies it on
the format axis too: PDF, HTML and CSV/XLSX adapters are all implemented and
tested, the corpus simply happens to be PDF-only.

BP appears in two vintages (2023 and 2024), which is what makes genuine
restatement detection possible at all.

Measured ingestion: 1,393 chunks, 108 table chunks, mean 231 tokens per chunk,
94 seconds end to end.

## The claim table (phase 2)

3,824 claims extracted from the nine documents, 674 distinct metrics, five
companies, 2019-2025.

Parsed from **text rows against a detected year header**, not with a table
finder — see `src/ingest/claims.py` for the measurements behind that choice.
One text line often holds rows from two side-by-side tables, which a forward
scan over maximal value runs separates without needing coordinates.

Measured result: **261 apparent contradictions on reporting basis**, e.g. BP's
Exploration, production and LNG emissions for FY2021 at 17.7 MtCO2e on equity
share against 15.5 on operational control. Same company, metric and year,
different value, and not a contradiction — exactly the distinction
requirement E is examined on.

**Zero genuine contradictions, and the reason is the corpus, not the code.**
BP's narrative reports are prose: they yield 60 and 65 claims against the
datasheet's 1,719, and the two vintages share no comparable (metric, year)
pair. A restatement needs the same figure published twice at different times,
so it needs two *datasheet* vintages. Only the 2024 datasheet is in the
corpus. Adding `bp-esg-datasheet-2023.xlsx` would close this.

Uncertainty is handled by exclusion rather than by guessing. A claim whose
reporting basis cannot be resolved from the text layer, or whose column is a
target year rather than a reporting year, is stored and retrievable but
carries a confidence below the threshold `contradiction_candidates` requires.
Uncertainty costs coverage, never correctness.

## The three NLU tasks (phase 3)

| Task | Consumer | Training data | Baseline |
|---|---|---|---|
| Intent classification | the retrieval router (B) | 490 template queries | rule-based **0.848** macro-F1 |
| Domain NER | claim table, metric identity | 1,307 weakly-labelled examples | off-the-shelf NER, structurally 0 on 8 of 9 types |
| NLI | contradiction (E), verification (F) | 1,200 pairs, 39 *hard* neutrals | zero-shot MNLI |

Each task has a caller. A task nothing downstream uses would be decoration.

**Training data is weakly labelled from the claim table, not hand-annotated.**
Every claim records the verbatim line it came from together with its metric,
unit, value, year, scope, method and basis — those are labelled spans that
only need locating. Mean field coverage 94%. The report must state this is
weak labelling, hand-corrected on a sample, not full manual annotation.

**The intent split is by template, and this matters more than the model.**

| | random split | split by template |
|---|---|---|
| Rule baseline | — | **0.848** macro-F1 |
| TF-IDF + linear SVM | **1.000** | **0.111** macro-F1 |

Under a random split TF-IDF looks perfect. Under a template split it scores
*below* the 1/7 chance line, because it had memorised template vocabulary
rather than learning intent. The random-split number is not a strong result,
it is an invalid experiment — and the same leak would have inflated every
downstream router metric. Splitting by document and by template is enforced
in code (`split_by_document`, `split_by_template`), not by discipline.

**Why NER is the fine-tuned task.** An off-the-shelf NER model has no label
for SCOPE, METHOD, BASIS, METRIC, UNIT, FISCAL_YEAR or TARGET_YEAR. It can
score above zero on exactly one of nine entity types. The baseline is not
badly tuned — it is structurally unable to do the task, which is the honest
argument for domain adaptation.

Intent is deliberately *not* fine-tuned: the rule baseline already reaches
0.848 on unseen phrasings, and a template-generated training set is too
artificial to justify a transformer. Revisit once the 50-query evaluation set
supplies real phrasings.

Fine-tuning runs on a free Colab T4 via `src/nlu/train/finetune.py`; inference
runs on CPU.

## Retrieval and multi-hop (phases 4-5)

Three retrievers behind one interface — BM25 from scratch, dense bi-encoder,
and SQL over the claim table — fused by reciprocal rank fusion and selected
by an intent-driven router. Each strategy carries a written rationale, and
every strategy keeps a non-zero weight on at least two retrievers so
misrouting degrades rather than breaks. `enabled=False` gives the router-off
ablation baseline.

Two measured fixes worth keeping in the report:

**Query-side stopwords broke exact-terminology retrieval.** The query
`find the exact phrase "location-based"` returned three chunks containing
none of those words. "location-based" occurs in 4 of 1,379 chunks and
carries the highest IDF in the query, but "find", "exact" and "phrase" are
themselves uncommon in ESG prose and together outweighed one occurrence in a
long, length-normalised chunk. Query stopwords are now removed, and a quoted
phrase is treated as a hard filter rather than a ranking hint.

**Sub-queries need to declare their own intent.** The decomposer emits
keyword-shaped steps like `BP Scope 1 operational_control`, which the intent
classifier labels "semantic" — a strategy that weights the claim table at
zero. A boundary comparison therefore returned no figures at all while 27
operational-control and 12 equity-share Scope 1 claims sat in the table.

### The dependency proof (requirement D)

The brief says *demonstrate* that the answer depends on combined evidence, so
it is measured, not asserted. Two tests per question:

- **Sufficiency** — could any one cited passage have produced the whole
  answer alone? If yes, the question was never multi-hop.
- **Necessity** — remove each cited passage in turn; a passage whose removal
  changes nothing was decoration.

Answers are compared by their derived *fact set*, not their wording, so the
measurement is deterministic and survives swapping the generator in
requirement G.

Measured on the real corpus:

| Question | Pattern | Verdict |
|---|---|---|
| Scope 1 by operational control vs equity share | boundary_compare | GENUINE, 3 docs |
| Scope 1 change 2019 -> 2024 | cross_year_change | GENUINE, 2/4 load-bearing, 2 docs |
| Highest Scope 1 in 2024 | cross_company_rank | GENUINE, 4 docs |
| What was BP Scope 1 in 2022 | single_step | correctly NOT multi-hop |

A derived conclusion appears in no retrieved passage, e.g. *"start_value
(46.8) is 15.4 higher than end_value (31.4), a 49.0% difference"*.

An earlier version of the sufficiency test merely *excluded* the other cited
chunks, which let the retriever backfill with fresh passages, so every
question looked single-passage-answerable. It now restricts the pool.

**Dense retrieval is implemented but unmeasured here** — the sandbox this was
built in cannot reach the model hub. It will run on your machine; the router
records any skipped retriever so a run without dense is never mistaken for a
run where dense did not help.

## The evaluation set (phase 6)

57 queries against the 50 minimum, stratified, with required evidence
attached and separation from training data asserted in code.

| Type | n | Answer kind |
|---|---|---|
| exact_terminology | 10 | numeric, checkable by construction |
| temporal | 10 | numeric, checkable by construction |
| contradiction | 8 | boolean, from the alignment gate |
| multi_hop | 5 | numeric + explanatory |
| semantic | 10 | explanatory **stub** |
| relational | 8 | explanatory **stub** |
| unanswerable | 6 | abstain |

**Generated answers and stub answers are kept apart, deliberately.** A
numeric question built FROM a claim has an answer that is the claim's own
value and evidence that is the claim's own chunk — correct by construction,
and a human confirms the figure against the page. "How does SGS describe its
reporting boundary?" has no value in any table, so an auto-written answer
would be a fabrication wearing a citation. Those 23 items are emitted with
`reference_answer` empty and status `needs_reference`.

### Verification status — read this before quoting any score

**52 usable, 5 rejected, 0 human-verified.**

Every answer has been checked, but by machine, and the two are not the same
thing. `machine_checked` is a separate status from `verified` precisely so
the distinction cannot quietly disappear:

| What was done | To which items |
|---|---|
| Figure re-extracted from the source PDF by a second code path that does not use the claim pipeline; both agreed | 20 numeric |
| Both claims re-checked against the claim table: same company, metric and year, differing only in the stated dimension | 8 contradiction |
| Corpus confirmed silent (no matching claim, company or metric) | 6 unanswerable |
| Answer written by reading the cited source text | 18 explanatory |
| Rejected as ill-posed | 5 multi-hop |

That is real evidence. It is **not** the independent verification
requirement 5 asks for: the same system produced and checked these answers,
so a shared blind spot passes twice.

`metrics_gate` enforces the distinction. It refuses by default, naming the
opt-in without taking it. Admitting machine-checked items requires
`allow_machine_checked=True`, and any score produced that way must carry the
sentence `describe_basis()` generates, which is written beside the gate so
it cannot drift from the file's real counts.

**What human verification still requires:** open
`eval/verification_worksheet.md`, re-check a stratified sample, and change
those items' status to `verified`. A sample of 15 with a second annotator
would let you report inter-annotator agreement and legitimately describe the
set as independently verified.

### Five rejected questions

q029-q033 were near-identical cross-company comparisons differing only by
year, sharing the same two evidence chunks, asking which company reported
"the highest figure measured in tonnes" — where the matched evidence mixed
water volumes in m3 with a `GJ per tonnes` intensity ratio. The comparison
is not well defined and has no single correct answer. Rejecting an ill-posed
question is a verification outcome, not a failure.

**A metadata error caught during verification.** The climate lobbying
report was attributed to BP throughout. It is Shell's — 63 mentions of
Shell, zero of BP; I had inferred the publisher from the filename. The
corpus holds six companies, not five. The claim table was unaffected (that
document yielded no claims), but two evaluation questions had been asking
about BP while citing Shell's pages. This is exactly the class of error that
only surfaces when somebody reads the evidence.

**Two corpus limits measured here, not assumed:**

- **multi_hop caps at 5.** There are *zero* cross-document reporting-basis
  pairs — BP prints both operational control and equity share inside the
  single 2024 datasheet — and only 5 cross-vintage pairs span two documents.
- BP's figures are 1,695 claims in the datasheet against 35 and 54 in the
  two narrative reports, so the reports cannot supply comparable figures.

Both resolve with the same file: `bp-esg-datasheet-2023`.

## Verification (phase 7, requirements E and F)

The five buckets the brief names — supported facts, conflicting evidence,
inferences, missing information, uncertainty — are literal keys in
`InvestigationResponse`, not paragraphs that mention those words.
`validate()` enforces two invariants: nothing in `supported_facts` or
`conflicting_evidence` without a source, nothing in `inferences` without a
derivation. An unsourced fact is the failure the project exists to prevent,
so emitting one is made impossible rather than discouraged.

**Three signals, only one of them neural:**

| Signal | Kind | Catches |
|---|---|---|
| NLI entailment | neural | paraphrase, hedging |
| **Claim-table lookup** | **deterministic SQL** | **fabricated figures** |
| Entity grounding | lexical | invented subsidiaries, swapped names |

**Independently evaluated**, as the brief requires separately — on a
205-example set built by controlled perturbation, so every label is certain
by construction. This evaluation does not depend on the human-verified query
set, so it can be reported now.

| | |
|---|---|
| Precision | **0.978** |
| Recall | **0.838** |
| F1 | **0.903** |
| False-abstention rate | **0.02** |

Recall by perturbation, because one number hides the shape of the blindness:

| Perturbation | Recall |
|---|---|
| company swap | 1.00 |
| invented entity | 1.00 |
| digit transposition | 0.87 |
| unit swap | 0.80 |
| value shift 1.5x | 0.73 |
| value shift 3% | 0.73 |
| year swap | 0.73 |

**The signal ablation is the central result:**

| Configuration | Precision | Recall | F1 |
|---|---|---|---|
| all signals | 0.978 | 0.838 | **0.903** |
| without entity grounding | 0.973 | 0.798 | 0.877 |
| without NLI | 0.978 | 0.838 | 0.903 |
| **without the claim table** | 1.000 | 0.286 | **0.444** |

Removing the non-neural claim-table check halves the F1. Removing NLI costs
nothing measurable. The deterministic lookup is carrying the verifier — which
is the design claim, now measured rather than argued, and the direct answer
to "what stops this being a language model marking its own homework".

Caveat stated plainly: no NLI model could be loaded in the build
environment, so the NLI column is unmeasured, not zero. `degraded` is
recorded on every result and in the scores.

### Four bugs found while measuring, each one measured

1. **The lookup was unconstrained.** Asking "does 73.8 exist anywhere" against
   3,824 claims almost always finds something. Constraining on metric, unit
   and year took recall from **0.295 to 0.848**.
2. **Metric labels contain digits.** "Asia Pacific > 41-45" made the verifier
   demand a claim with value 41. 36 of 100 correct statements were flagged;
   precision 0.712, false abstention 0.33.
3. **The unit contains a digit.** "MtCO2e" made every correct emissions claim
   also assert the figure 2, which exists nowhere. Masking it took precision
   to **0.978** and false abstention to **0.02**.
4. **The sentence splitter broke on the decimal point** — `32.8` became two
   claims, "32" and "8". This silently corrupted every decimal figure the
   verifier checked, which is the one thing it exists to get right.

## Resource-constrained optimisation (phase 8, requirement G)

23 configurations in `reports/benchmark_results.csv`. The harness takes a
config and appends a row, so every experiment is a loop and results
accumulate instead of being scrambled for at the end.

### Baselines and the required ablation

Scored over 52 machine-checked queries (see the verification note above).

| Configuration | Recall | Complete evidence | MRR | p95 ms |
|---|---|---|---|---|
| routed (lexical + structured) | 0.623 | 0.587 | 0.580 | 7.4 |
| BM25 only | 0.591 | 0.565 | 0.542 | 6.5 |
| structured only | 0.533 | 0.522 | 0.511 | 0.4 |
| hybrid, **router off** | 0.623 | 0.587 | 0.585 | 7.2 |

**The router does not earn its keep on this evaluation set, and that is the
honest finding.** Recall is identical with it off, and MRR is marginally
*better*. The reason is visible rather than mysterious: with dense retrieval
unavailable only two retrievers remain, and the per-intent strategies
collapse to near-identical weightings. The router should be re-measured once
dense retrieval runs; reporting it as a win now would be false.

### Per-query-type recall — what the aggregate hides

| Type | Recall | Complete | MRR |
|---|---|---|---|
| contradiction | **1.000** | 1.000 | 1.000 |
| temporal | 0.950 | 0.900 | 0.900 |
| exact_terminology | 0.800 | 0.800 | 0.750 |
| relational | **0.229** | 0.125 | 0.146 |
| semantic | **0.133** | 0.100 | 0.100 |

The 0.623 average is two different systems averaged together. Structured and
numeric query types work very well; the prose types fail badly — and they
fail for a nameable reason. `semantic` and `relational` are precisely the
classes the semantic strategy routes to dense retrieval, which weights
`dense` at 1.0 and `structured` at 0.0. With no embedding model loadable,
only lexical runs, at weight 0.4. **This quantifies the cost of the missing
component rather than hiding it.**

### Sweeps

| Variable | Values | Finding |
|---|---|---|
| retrieval depth | 5 / 10 / 20 / 50 | Flat to k=20, then 0.623 -> **0.645** at k=50 |
| BM25 `k1` | 0.6 / 1.2 / 1.5 / 2.0 | No effect on recall; MRR best at **0.6** (0.611 vs 0.580) |
| BM25 `b` | 0.0 / 0.4 / 0.75 / 1.0 | **b=0 wins**: recall 0.641 vs 0.623, MRR 0.616 vs 0.580 |
| IDF variant | lucene / robertson | Recall identical; MRR marginally better with robertson |
| chunk size | 250 / 500 / 900 tokens | **No effect** — page recall 0.688 / 0.681 / 0.688 |
| chunk overlap | 0 / 0.15 / 0.30 | 15% best (0.681); both 0% and 30% give 0.659 |

Two results worth explaining rather than just tabulating.

**Length normalisation hurts here (`b=0` beats `b=0.75`).** The default
penalises long chunks, but this corpus keeps tables atomic, so the chunks
holding the densest evidence are exactly the long ones. Normalising by
length pushes the best evidence down. This is a direct consequence of the
atomic-table decision in the ingestion layer, and it would not generalise to
a corpus of uniform prose.

**Chunk size does not matter, which is itself the finding.** Across a
3.6x range the page-level recall moves by 0.007. At this corpus size BM25
finds the right page however the page is divided. Reporting a tuned chunk
size here would be overfitting to noise.

The chunk sweep is scored on **page-level** recall, because changing the
chunk size changes every chunk ID and the evaluation set's required chunks
stop existing — chunk-level recall would collapse to zero for reasons
unrelated to retrieval quality.

### Variables deliberately not swept

Embedding model, generation model size, context length and quantisation all
require downloading model weights, which the build environment cannot reach.
`unmeasured_reason` is a column in the results CSV so the gap is visible as
a gap rather than as an absence.

## Hard rules for this repo

1. **`rank_bm25` is a test-only dependency.** It exists to validate
   `src/retrieve/bm25.py` and must never be imported from `src/`. The
   examination requires one retrieval algorithm implemented from scratch;
   importing the library into production code forfeits that.
2. **`eval/queries.jsonl` never touches training or tuning.** Router training
   data lives in `eval/router_train.jsonl`, verifier evaluation in
   `eval/verifier_eval.jsonl`. The examination requires this separation
   explicitly; keeping the files apart makes it provable.
3. **`reports/ai_usage_log.md` is written as you go**, not reconstructed at
   the end.
4. **`data/manifest.csv` is appended at download time**, not reconstructed
   from filenames later.

---

## Design decisions worth defending

**Tables are atomic chunks.** ESG facts live in tables. Fixed-size chunking
splits a table across chunk boundaries and destroys the row-to-header
association, so a retrieved fragment can no longer say which year or scope a
number belongs to. Chunking follows the heading hierarchy and keeps each table
whole, storing both a linearised rendering and the original rows.

**Near-duplicate detection runs at chunk level, not just document level.**
Consecutive report years repeat boilerplate verbatim. Documents are all kept,
but duplicated chunk pairs are marked so retrieval does not return the same
governance paragraph three times and present it as three independent sources.

**Deduplication has a numeric guard, because text similarity alone gets this
backwards.** Measured on a controlled pair:

| pair | Jaccard |
|---|---|
| restated figure (1.20 vs 1.35 Mt) | 0.933 |
| identical boilerplate | 1.000 |
| boilerplate, one phrase edited | 0.946 |

A restated figure is *less* textually similar than lightly edited boilerplate,
so the two classes are inverted on similarity and **no threshold separates
them**. Any threshold low enough to catch edited boilerplate also collapses
restated figures — destroying the contradiction signal the system exists to
find. The guard compares numeric content directly: two chunks differing in any
figure are never duplicates, whatever their text similarity. Blocked pairs are
retained and reported, since they are precisely the restatement candidates the
contradiction engine should examine.

**The guard compares only measurement-like figures, and the threshold is 0.70
— both set by measurement on the real corpus, and both wrong at first.**

Comparing *every* number blocked 100% of candidates: at thresholds from 0.85
down to 0.50, not one chunk pair survived the guard, because real report text
is full of incidental numbers (page references, footnote markers, dates). The
fingerprint now excludes integers below 100 and 4-digit years, keeping
decimals, thousands-separated values and integers of 100 or more.

The 0.85 threshold was tuned against a synthetic fixture in which boilerplate
repeated verbatim and scored 1.0. Real publishers edit boilerplate each year:
the most similar genuine cross-vintage pair in this corpus (BP 2023 vs BP
2024) scores **0.849**, just under the cut, so the detector found nothing
across two report years. At 0.70 it finds 14 duplicates including 3
cross-vintage, with 9 pairs withheld by the guard.

**Known gap, carried into phase 2.** Generic PDF table extraction does not
work on ESG datasheets. pdfplumber's line-based finder returns the navigation
sidebar; its text-based mode merges a two-column page into one scrambled grid.
A quality gate now rejects those false positives — important, because an
accepted table is cropped out of the prose stream, so a false positive
silently *deletes* content. The consequence is that datasheets contribute 0
table chunks and their figures live in prose chunks instead. That is adequate
for retrieval but not for the claim table, which needs values bound to metric,
scope and year. `extract_text()` preserves the rows cleanly and in column
order, so the claim table will be built by a row parser over text, not by a
generic table finder.

**Chunk granularity bounds what deduplication can see.** Repeated boilerplate
is only detectable if it lands in a chunk of its own; merged with
year-specific figures, the combined chunk is genuinely unique and the numeric
guard correctly refuses it. The measured duplicate rate therefore *falls* as
chunk size grows. That is a property of the chunker, not the corpus, and the
requirement-G sweep over chunk size must be read with it in mind. Pinned by
`test_chunk_granularity_bounds_what_dedup_can_see`.

**Heading detection is content-aware, and heading text is kept as content.**
Size alone is not a reliable heading signal. On BP's ESG datasheet the data
rows are typeset larger than the surrounding footnotes, so a size-only rule
classified rows like `46-50 % 9 5 8 10 10 12` as headings — and because a
heading only set the section path and contributed no text, every misclassified
row was *deleted*. Sixteen pages of figures came through as 10 chunks of
footnotes. Two independent defences now apply: a line dominated by digits is
refused as a heading, and heading text is emitted into the chunk stream, so a
future misclassification costs a wrong label rather than the content. After
the fix the same document yields 63 chunks and 7,328 tokens, up from 10 and
2,410.

**Oversized blocks are split on sentences before windowing.** Windowing can
only break *between* paragraphs, so a page extracting as one continuous run —
assurance reports and financial statements both do — produced a single
1,964-token chunk against a 500-token target.

**Undersized fragments merge in two passes.** Pass one merges backward within
a section; pass two merges across section boundaries. The second pass exists
because 502 fragments survived the first: a fragment bracketed by two spurious
headings has a section path shared with nothing, so the same-section test
never passed.

**PDF blocks are merged in reading order, not by extractor.** Tables and text
come from two independent pdfplumber APIs and are interleaved by vertical
position. Appending a page's tables before its text — the obvious
implementation — gives every table an empty heading stack, filing it under
section path "(root)" and losing the attribution that makes a retrieved figure
interpretable.

**BM25 uses the Lucene-style guarded IDF by default.** The classic Robertson
form goes negative for terms appearing in more than half the corpus — which in
a single-domain ESG collection means "emissions", "scope" and "sustainability"
— and the conventional epsilon floor then maps them all to one constant,
discarding the fact that some are rarer than others. Both variants are
implemented (`idf_variant=`) and the difference is measured rather than
asserted; see the module docstring and `tests/test_bm25.py`.

**The claim table is the architectural keystone.** Every numeric disclosure is
normalised to a structured row (company, entity level, metric, scope, method,
fiscal year, value, unit, source). This single structure provides the
structured retriever, the alignment gate that distinguishes real
contradictions from apparent ones, and — critically — a *non-neural*
verification signal, since whether a generated figure exists in the corpus is
a SQL query rather than a language model's opinion.
