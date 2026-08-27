# Reading the codebase

A study guide to graphify's own source, written by verifying every claim against
the code rather than repeating the docs.

Each section is unlocked by the one before it. Read in order the first time.

Numbers below were measured on commit `43d54ac` (v0.9.50), Python 3.11.15,
networkx 3.6.1, with `uv sync --extra all`. Where a figure came from running
something, the command is shown so you can re-run it.

**Phase I — the bet.** What the tool is for, what a node is, what a confidence
tag actually promises.
**Phase II — building the graph.** Dispatch, resolution, clustering, querying,
ranking.
**Phase III — shipping it.** How one tool reaches twenty-four host names, and
what that costs.

---

## Phase I — The bet

### 1. The problem, and when you don't have it

An agent answering "how does auth reach the database here?" has two bad options.
It can grep, which finds the string but not the path, and costs a tool call per
guess. Or it can read files, which costs the whole file to learn one edge.

graphify's bet is that the *relationships* are small even when the files are
large, so you should extract them once and query the relationships instead.
Running it on its own `graphify/extractors/` package:

```
$ graphify extract . --code-only --timing
found 30 code, 0 docs, 0 papers, 0 images
wrote graph.json: 520 nodes, 930 edges, 53 communities
total: 18.2s
```

Zero tokens. The report says so explicitly — `Token cost: 0 input · 0 output`.
30 files, 26,000 words, reduced to 930 relationships in 18 seconds on one core.

The bet fails in three cases, and it is worth knowing them before you invest:

- **The corpus is small enough to read.** Below roughly a few dozen files, the
  agent can just read them. `graphify benchmark` on the 30-file run above reports
  a 5.7× token reduction — real, but the baseline it compares against is reading
  the *entire* corpus for every question, which no competent agent does.
- **The question is about behavior, not structure.** A graph of calls tells you
  `A` calls `B`. It cannot tell you `A` calls `B` only when the feature flag is
  off. Control flow is not in the model.
- **The code is dynamic.** Reflection, dependency injection by string,
  monkey-patching, and `eval` are invisible to a parser. graphify has a
  `csharp_dispatch` module and an `indirect_call` relation precisely because this
  hurts, and those are partial mitigations, not a solution.

A graph is a bet that structure predicts relevance. On a large, statically-wired
codebase that bet pays. Knowing which of your questions it cannot answer is worth
more than knowing which it can.

### 2. What a node and an edge actually are

Concretely, from the run above:

```json
{"id": "extractors_models_languageconfig", "label": "LanguageConfig",
 "file_type": "code", "source_file": "extractors/models.py", "source_location": "L14",
 "community": 2, "_callable": true, "_origin": "ast"}
```

```json
{"source": "extractors_bash_bash_assignment_base", "target": "extractors_bash_py_path",
 "relation": "calls", "confidence": "EXTRACTED", "confidence_score": 1.0,
 "source_file": "extractors/bash.py", "source_location": "L101", "_origin": "ast"}
```

Three things are worth noticing.

**Every node carries its provenance.** `source_file` plus `source_location` means
any claim the graph makes can be checked against a line of code. This is the
feature that makes the graph auditable rather than merely convenient, and it is
cheap — two extra fields.

**Node ids are derived from the path, so the path had better be right.** The id
above starts `extractors_` because that is where the file sat relative to the
extraction root. `ARCHITECTURE.md` warns about this in unusually direct language:

> Always pass `root`. Node ids and `source_file` values are derived relative to
> it; when it is omitted, `extract()` infers one from the paths you passed.

A single-file call therefore anchors ids to that file's own directory, and ids
end up carrying path segments from the machine that produced them. The repo cares
enough about this to enforce it in a test that reads the doc — see §13.

**The node population is not what you would guess.** Of 520 nodes, 309 are code
and **211 are `rationale`** — the `# NOTE:` / `# WHY:` comments and docstrings,
promoted to first-class nodes. Forty-one percent of this graph is prose about the
code rather than the code.

```
$ python -c "…Counter(n['file_type'] for n in graph['nodes'])"
{'code': 309, 'rationale': 211}
```

That is a design decision with a real consequence: on a heavily-commented
codebase, roughly half your graph and half your degree counts are comments. It is
also the most transferable idea in the project. The reason a *why* is hard to
recover from source is that it was never in the source — it was in a comment
nobody indexed. Indexing it is nearly free.

### 3. Confidence is two vocabularies wearing one name

Every edge carries `EXTRACTED`, `INFERRED`, or `AMBIGUOUS`. The README presents
this as one audit trail. It is actually two, produced by different machinery with
very different epistemics, and telling them apart changes how much you should
trust a tag.

The AST path emits exactly two values. On the self-extraction:

| Confidence | Edges | Relations |
|---|---:|---|
| `EXTRACTED` | 718 | `contains` 241, `rationale_for` 212, `calls` 184, `references` 72, `method` 9 |
| `INFERRED` | 212 | `calls` 182, `indirect_call` 28, `uses` 2 |
| `AMBIGUOUS` | 0 | — |

`AMBIGUOUS` never appears, and not because this corpus was easy. Grep the source:
no extractor writes it. The only place it is produced is the LLM prompt in
`graphify/llm.py`, which instructs the model to "mark uncertain ones AMBIGUOUS
instead of omitting". Everywhere else in the codebase — `analyze.py`,
`report.py`, `export.py`, `wiki.py`, `validate.py` — the value is only consumed.

So:

- **On code, the tag is a measurement.** `EXTRACTED` means a parser saw a call
  node; `INFERRED` means the resolution pass matched a name to a definition. Both
  are checkable, and `_origin: "ast"` records which machinery produced them.
- **On docs and media, the tag is a model grading its own homework.** A
  self-reported confidence is a claim about a claim. It is useful as a sort key
  and worthless as a guarantee.

Note the split inside `calls`: **184 EXTRACTED against 182 INFERRED**. Half of
every call edge in this graph was not read from the source — it was resolved. The
next section is about what that resolution costs.

The general lesson: when a system labels its own output, find out how many
different producers write that label. A vocabulary shared by a parser and a
language model is two vocabularies with one spelling.

---

## Phase II — Building the graph

### 4. From suffix to parser: the dispatch funnel

"Which languages does it support?" has three defensible answers in this repo, and
the docs give three different numbers:

| Source | Claim |
|---|---|
| `README.md` line 110 | "resolved across **~40 languages** via tree-sitter AST" |
| `README.md` line 339 | "Code (**37 tree-sitter grammars**)" |
| `docs/how-it-works.md` line 8 | "**25 languages** supported" |

None of them matches what the code registers. Measured:

```
$ python -c "from graphify.extract import _DISPATCH; …"
_DISPATCH entries:            101   file suffixes routed
distinct extractor fns:        48   functions behind them
tree-sitter grammar modules:   31   (union of ts_module= and import tree_sitter_*)
```

The funnel is 101 → 48 → 31, and the counts differ for good reasons: `.cc`,
`.cxx`, `.cu`, `.metal` all reuse the C++ grammar; `.mts`/`.cts` reuse
TypeScript. Sharing grammars is correct. Publishing a single number for a
three-level funnel is what drifts.

The more consequential gap is that **"tree-sitter" is a label on the table, not a
property of every row in it.** Of the 81 extensions listed under the heading
"Code (37 tree-sitter grammars)", **15 route to an extractor with no tree-sitter
in it at all**:

```
.cshtml .csproj .dart .dfm .dmf .dmi .dmm .fsproj .lfm .lpk .razor .sln .slnx .vbproj .xaml
```

`extract_dart`'s own docstring is candid — "using regex". Fourteen of the 48
extractors are regex or XML parsers. That is a perfectly reasonable engineering
choice: there is no `tree-sitter-dart` on PyPI in this dependency set, and a
regex extractor that finds 80% of Dart classes beats no Dart support. The
problem is only that the table's heading promises AST quality for rows that
deliver heuristic quality, and a user picking a tool for a Dart codebase reads
the heading.

One more measured gap, this one the code already knows about. `detect.py` and
`extract.py` keep **separate** extension registries, and they disagree:

```
CODE_EXTENSIONS:                  100
of those, no entry in _DISPATCH:    3   ['.ejs', '.ets', '.r']
```

A `.r` file is counted as code by `detect()`, contributes to `total_files`, and
then produces zero nodes. The repo handles this honestly — `extract.py` has an
explicit pass (tagged `#1689`) that groups such files by extension and prints a
warning naming them. That is the right response to a two-registry design you
have decided to keep.

Two registries for one concept will disagree; the question is only whether the
disagreement is loud. Here it is. Hold that thought — §11 is the same shape with
the opposite outcome.

### 5. Parsing is the easy half

tree-sitter gives you a syntax tree per file. It cannot tell you that
`import { foo } from './bar'` in `src/a.ts` refers to `src/bar/index.ts` — that
requires implementing the host ecosystem's module resolution.

That is where the code actually lives:

```
graphify/extractors/engine.py         6,101 lines   generic AST walking
graphify/extractors/resolution.py     3,135 lines   cross-file resolution (77 functions)
graphify/symbol_resolution.py           556 lines
```

`resolution.py` carries caches named `_TSCONFIG_ALIAS_CACHE`,
`_TSCONFIG_BASEURL_CACHE`, `_WORKSPACE_MANIFEST_NAMES`
(`pnpm-workspace.yaml`, `package.json`), `_JS_RESOLVE_EXTS` and `_JS_INDEX_FILES`
— it reimplements TypeScript path aliases, `baseUrl`, pnpm workspace linking,
index-file resolution and extension precedence, because that is what it takes to
turn a string into an edge.

This is why §3's split matters. Those 182 INFERRED `calls` edges are the output
of this machinery, and they are the half of the call graph that a naive
"parse every file" implementation simply does not have.

The size distribution tells the same story from a different angle. The median
Python file in the package is 13,540 bytes. `extract.py` is 333,851 and
`engine.py` is 318,923 — roughly 25× the median, and 24× the ratio the skill's
own inventory heuristic flags as "came from somewhere else". Here the explanation
is in the repo: `extractors/MIGRATION.md` and the verbatim-move docstrings
(`"""resolution — moved verbatim from graphify/extract.py."""`) document an
in-progress extraction of a monolith. The outliers are a migration in flight,
not an accident.

If you are costing out a code-graph project, budget by ecosystem, not by
language. Adding Go means one grammar. Adding TypeScript means a grammar plus
tsconfig, plus workspaces, plus index resolution, plus five extension orders.

### 6. Clustering, determinism, and a downgrade nobody announces

`cluster()` runs Leiden via graspologic, splits any community larger than 25% of
the graph, and returns `{community_id: [node_ids]}`. Two things in it are worth
studying.

**The determinism work is exemplary.** Before partitioning, `_partition()`
rebuilds the graph from scratch with nodes and edges in sorted order:

```python
stable = nx.Graph()
stable.add_nodes_from(sorted(G.nodes(), key=str))
edge_rows = sorted(G.edges(data=True), key=lambda row: (str(row[0]), str(row[1]), json.dumps(row[2], sort_keys=True, …)))
```

then pins `random_seed=42` and `trials=1`. The git hooks in `hooks.py` additionally
`export PYTHONHASHSEED=0`, and the test suite verifies hash-seed stability
*out of process* — a detail worth stealing verbatim:

> pytest fixes the seed per process, so run out-of-process with shuffled input.
> — `tests/test_dedup.py`

Three tests do this sweep (`test_dedup.py`, `test_path_cli.py`,
`test_cli_export.py`). Reproducible output is treated as a feature with tests,
not an aspiration.

One caveat, stated because I checked rather than assumed: I could not reproduce
hash-seed-dependent output from `nx.community.louvain_communities` on networkx
3.6.1, across four seeds on both a random graph and a tie-heavy ring of cliques.
The `PYTHONHASHSEED=0` pin may be defending against a version that has since been
fixed. It costs nothing and it is not wrong — but note that clustering is the one
determinism-sensitive stage with *no* seed-sweep test, so if the pin stopped being
necessary, nothing here would say so.

**The downgrade is the real finding.** The Leiden implementation is optional:

```toml
leiden = ["graspologic; python_version < '3.13'"]
```

graspologic 3.4.4 declares `requires_python = "<3.13,>=3.9"`. The README supports
Python 3.10+. So on Python 3.13 or newer, `graphifyy[all]` installs *without*
Leiden, and `_partition()` does this:

```python
try:
    from graspologic.partition import leiden
    …
except ImportError:
    pass
# Fallback: networkx louvain
```

Silently. Nothing in `report.py` or `cli.py` records which algorithm ran, so
`GRAPH_REPORT.md` looks identical either way.

This matters more than a normal fallback because of what Leiden's contribution
actually *is*. From Traag, Waltman & van Eck (2019) — the paper
`docs/how-it-works.md` itself links to:

> Louvain "may yield arbitrarily badly connected communities. In the worst case,
> communities may even be disconnected." Empirically, "up to 25% of the
> communities are badly connected and up to 16% are disconnected." The Leiden
> algorithm yields communities "that are guaranteed to be connected."

The entire point of the dependency is a connectivity guarantee. On Python 3.13+
you lose it and are told nothing — while the README's capability table still says
"Communities | The graph split into subsystems (Leiden)". A "community" in your
report could be a set of nodes with no path between them.

Worth fixing, and cheaply: print one line when the fallback fires, and record the
algorithm in the report header. There is also a dependency answer —
`leidenalg`, from the Leiden authors, declares `requires_python = ">=3.7"` with
no upper bound and publishes `cp38-abi3` wheels, so it installs where graspologic
does not. That would need a different call signature and python-igraph, so it is
a real change, not a one-liner; the one-line logging fix is the part worth doing
today either way.

When you make an algorithm optional, make the *degradation* visible in the
output, not just in the install log. Nobody reads the install log six months
later, and the report is what gets quoted.

### 7. Querying is lexical seeds and bounded traversal

The README is precise about what this is not — "Not a vector index. No
embeddings, no vector store" — so it is worth being equally precise about what it
is, because the mechanism predicts the failure mode.

`graphify query` does three things:

1. `_query_terms()` tokenizes, segments Chinese with jieba, lowercases, and drops
   `_QUERY_STOPWORDS` (falling back to the unfiltered terms if the question is
   *all* stopwords, so "how does it work" still seeds on something).
2. Nodes are scored against the surviving terms with fixed bonuses:
   exact `1000.0`, prefix `100.0`, substring `1.0`, source-file match `0.5`.
3. The top scorers seed a BFS to depth 2, and the subgraph prints as NODE/EDGE
   lines for an agent to read.

Real output, asking about bash extraction:

```
Graph: graphify-out/graph.json (520 nodes) | Traversal: BFS depth=2
Start: ['bash.py', 'Bash extractor. Moved verbatim from …',
        'The scan root of the extraction in flight, or None outside extract().…']
19 nodes found
```

Look at the third seed. It is a docstring from `markdown.py`, pulled in because
it contains the word "extraction". Lexical seeding has no notion of topic, so a
common word in a docstring drags an unrelated community into the result. This is
the cost of not having embeddings, and it is exactly the cost you would predict
from the mechanism.

The trade is defensible: no vector store, no embedding model, no index to
rebuild, deterministic and inspectable results, and a scoring table you can read
in four lines. But a reader should know that "query" here means "keyword match,
then walk two hops", so they know to phrase questions with identifiers rather
than concepts.

`path` is the sharper tool, and it defaults to directed with a good error:

```
$ graphify path "LanguageConfig" "extract_zig"
No directed path found. Re-run with --undirected to search ignoring edge direction.
```

Naming the mechanism beats naming the feature. "Semantic search" and "keyword
match plus two hops" produce very different questions from a user.

### 8. Degree centrality answers a different question than you asked

`GRAPH_REPORT.md` has a section headed **"God Nodes (most connected — your core
abstractions)"**. Here is what it produced on graphify's own extractor package:

```
1. `_read_text()`   - 81 edges
2. `_make_id()`     - 54 edges
3. `_file_stem()`   - 35 edges
4. `_collect_js_symbol_resolution_facts()` - 29 edges
5. `_extract_generic()` - 20 edges
```

The top three are I/O and string helpers. They are, accurately, the most
connected nodes. They are not the core abstractions — `_extract_generic` at
number five is, and `LanguageConfig`, the dataclass the whole engine is built
around, has degree 3.

`analyze.py` already fights this: `god_nodes()` filters out file nodes, concept
nodes, JSON-key nodes and a `_BUILTIN_NOISE_LABELS` set. It is not enough,
because the confound is not noise. Utility functions genuinely have the highest
degree in every codebase. Degree centrality measures *reuse*, and reuse is
anti-correlated with architectural significance — the more specific and important
an abstraction is, the fewer things call it.

There is a flag that looks like the fix. The README documents:

```
/graphify . --cluster-only --exclude-hubs 99   # suppress utility super-hubs from god-node rankings
```

**It does not affect god-node rankings.** Verified three ways:

- *Empirically.* Re-running with `--exclude-hubs 90` changed the partition
  (53 → 111 communities) and left the god-node list byte-identical.
- *By signature.* `god_nodes(G: nx.Graph, top_n: int = 10)` accepts no exclusion
  parameter. `exclude_hubs_percentile` is a parameter of `cluster()`.
- *By call site.* All six call sites (`cli.py` ×3, `watch.py`, `serve.py`,
  `analyze.py`) pass only the graph and `top_n`.

`cluster()`'s own docstring propagates the same idea — "Useful for staging/utility
super-hubs that inflate god-node rankings (#919)" — while the code it documents
excludes hubs from *partitioning* and then reattaches them by majority-vote
neighbour community. The flag does something real and useful. It does not do the
thing its help text names.

Worth fixing and small: either thread the exclusion set into `god_nodes()`, or
reword the flag help and the docstring to say "keeps utility hubs from pulling
unrelated subsystems into one community" — which is what it actually does.

Before you ship a ranking, check what it ranks highest on your own repo. If the
answer is `_read_text()`, the metric is measuring something you did not ask about,
and no amount of noise-filtering will fix a metric that is working correctly.

---

## Phase III — Shipping one tool to twenty-four host names

### 9. Generate the 97% that is shared

graphify ships as a Markdown skill file that an AI assistant reads. Every host
wants it in a different place, with a different subagent-dispatch idiom, and some
want PowerShell instead of POSIX. The naive solution is one hand-maintained file
per host. The repo's solution is `tools/skillgen/` — a 62KB generator, 33
fragments, and a `platforms.toml` manifest.

The numbers justify it precisely:

| | |
|---|---:|
| Platforms in `platforms.toml` | 16 (14 split, 2 monolith) |
| Generated artifacts | 134 |
| Fragment source | 227 KB |
| Generated skill bodies | 696 KB |
| Generated reference files | 606 KB (112 files) |
| **Distinct contents among those 112 files** | **12** |

And the divergence between hosts, measured against `skill.md` (713 lines):

| Bundle | Differing lines |
|---|---:|
| `skill-amp.md` | 19 |
| `skill-opencode.md` | 24 |
| `skill-codex.md` | 27 |
| `skill-windows.md` | 300 |
| `skill-aider.md` (monolith) | 1,016 |

Fourteen split bundles are ~97% identical. That is the entire argument for code
generation, stated as a ratio: the shared fraction is enormous, the varying
fraction is load-bearing (dispatch idiom, shell, always-on mechanism), and
fourteen copies of a 713-line file *will* drift.

CI enforces it. `.github/workflows/ci.yml` runs five guards —
`--check`, `--audit-coverage`, `--schema-singleton`, `--monolith-roundtrip`,
`--always-on-roundtrip` — with `fetch-depth: 0`, because some validators read
blobs from `origin/v8`. Locally:

```
$ python -m tools.skillgen --check
check OK: 134 artifact(s) match committed output and expected/.
```

(`--audit-coverage` fails in a shallow clone with
`could not read <sha>:graphify/skill-amp.md`. That is the shallow checkout, not
the repo; CI fetches full history for exactly this reason.)

Generate when the shared fraction is high *and* the varying fraction is
load-bearing. If either half fails, you have either duplication that does not
matter or a template that fights you.

### 10. Four registries for one idea

"Which platforms are supported?" is answered in four places, three of them
hand-maintained lists, and each answers a slightly different question:

| Registry | Location | Count | Answers |
|---|---|---:|---|
| `platforms.toml` | `tools/skillgen/` | 16 | which bundles get *generated* |
| `_CLI_INSTALL_COMMANDS` | `install.py` | 22 named | which words the CLI accepts |
| `_PLATFORM_CONFIG` | `install.py` | 21 | where each install *writes*, and which bundle it copies |
| `package-data` | `pyproject.toml` | 17 filenames | which files ship in the wheel |

Union across `install.py`: **24 distinct platform names**. The generator knows
16 of them. The other 8 — `antigravity`, `antigravity-windows`, `codebuddy`,
`cursor`, `gemini`, `hermes`, `kimi`, `trae-cn` — either ride another host's
bundle (`hermes` reuses `claw`'s; `codebuddy` and `antigravity` ride `claude`'s;
`trae-cn` reuses `trae`'s) or are rules-only installs with no skill file at all
(`cursor` writes `.cursor/rules/graphify.mdc`, `gemini` writes `GEMINI.md` plus a
hook).

That aliasing is good design, not sprawl. 15 distinct skill bodies serve 21
install targets; `skill.md` alone serves four. And the string references resolve —
I cross-checked every `skill_file` and `skill_refs` value in `_PLATFORM_CONFIG`
against the shipped tree and found **zero dangling references**.

But notice the shape: a platform's support is defined by agreement between four
lists that nothing forces to agree. Adding a host means editing all four, and
three of them will not complain if you forget.

Which is precisely why the repo built guards. And the guards are good — which
makes the one place they do not reach the most instructive thing in the codebase.

### 11. A guard that reads the table cannot see what is off the table

`tests/test_wheel_packaging.py` is a genuinely strong test. It builds a real
wheel with `python -m build` and asserts every shipped skill artifact is inside
it. Its docstring states the exact reasoning:

> the 5 skillgen guards check the *repo tree*, not the *built wheel*. A host whose
> references bundle or always-on block fails to match the `package-data` globs
> would pass `--check`/`--audit-coverage` yet make `graphify install` hard-exit
> with "not found in package" for real users.

That is the right test. Here is the gap:

```python
def _skill_bodies() -> list[Path]:
    from graphify.__main__ import _PLATFORM_CONFIG
    names = {cfg["skill_file"] for cfg in _PLATFORM_CONFIG.values()}
```

It derives the list of files to check **from `_PLATFORM_CONFIG`**. And one
platform does not go through `_PLATFORM_CONFIG`:

```
skill bodies the packaging test checks: 15
skill bodies committed in graphify/:    16
not covered:                            ['skill-vscode.md']
```

`vscode` is dispatched by a hand-written `vscode_install()` in `install.py`
rather than by the table. Everything else in the chain covers it —
`platforms.toml` generates it, `--check` drift-checks it, `package-data` names it
explicitly, `vscode_install()` installs it. Only the wheel test cannot see it,
because the wheel test asks the table what exists, and the table has never heard
of vscode.

Today nothing is broken; the file is in `package-data` and does ship. What makes
this worth a section is the second half:

```python
skill_src = Path(__file__).parent / "skill-vscode.md"
refs_bundle = "vscode"
if not skill_src.exists():
    skill_src = Path(__file__).parent / "skill-copilot.md"
    refs_bundle = "copilot"
```

`vscode_install()` **falls back to the Copilot bundle** if its own body is
missing. For every other platform, a body missing from the wheel hard-exits with
"not found in package" — loud, immediate, reported. For vscode it succeeds and
installs the wrong host's skill.

So the single platform with no packaging test is also the single platform with a
silent fallback. Coverage and loudness are inversely aligned exactly where you
would least want them, and the mechanism that produced that alignment is one
decision: reaching a platform through a bespoke function instead of the shared
table.

The fix is one line — derive `_skill_bodies()` from the committed
`graphify/skill*.md` glob (or union it with `platforms.toml`) rather than from
`_PLATFORM_CONFIG`. Worth doing; it closes the gap permanently and cannot drift
again.

**The transferable lesson, which is the whole point of this section:** a test
that derives its subject list from a registry inherits that registry's blind
spots. Its coverage is not "everything" — it is "everything the registry knows
about", and those differ by exactly the things someone special-cased. When you
write a guard, enumerate from the *filesystem* or the *build output*, never from
the same table the code reads. The table is the thing you are trying to check.

### 12. What the benchmarks show, and what they would need to show more

`BENCHMARKS.md` is unusually honest for a project README's benchmark page, and
that is worth naming before the criticism.

It publishes results where graphify loses: supermemory scores 49.7% QA accuracy
on LOCOMO against graphify's 45.3%, and the README's summary table repeats it
rather than quietly dropping the column. It bolds `recall@10` (where graphify
leads 0.497 to 0.149) and does not bold QA accuracy. It documents judge
validation — 90.6% inter-judge agreement, Cohen's κ 0.81 — which, as it notes,
most memory benchmarks skip entirely. It states its fairness rules: one model for
every LLM role, one shared embedder, identical token budgets, a spend ledger per
run.

Two limits a reader should hold alongside those numbers.

**The harness is not in this repository.** The reproduction commands point at
`memory/runner.py` and `crosstool/run.py`; neither `memory/` nor `crosstool/`
exists here, and neither does the LOCOMO dataset. The numbers are therefore
attributable but not reproducible from this repo. `graphify/benchmark.py` is a
different tool — a token-reduction estimator using `_CHARS_PER_TOKEN = 4`.

**The comparison class is retrieval systems, not the alternative you have.** The
baselines are BM25, dense RAG, hybrid RRF, mem0, supermemory. The thing an agent
would otherwise do — grep, then read three files — is not among them. The code
suite (`crosstool/`) is closer, and it is the result the README summarizes least.

None of this makes the numbers wrong. It bounds what they support: they are
evidence that graph retrieval is competitive with dense retrieval on
conversational memory at a fraction of the ingest cost, and they are not yet
evidence about your codebase.

A benchmark's honesty is visible in what it reports losing. This one reports its
losses; it just cannot yet be re-run from here.

---

## 13. Build your own: what to steal

Ranked by how much they would improve an average repo, not by how clever they
are.

**Test your documentation by parsing it.** `tests/test_architecture_doc.py` reads
the module table out of `ARCHITECTURE.md`, extracts every `` `symbol` `` in it,
and asserts each one imports. 38 tests, all passing, generated from the prose:

```python
@pytest.mark.parametrize("module,func", _documented_symbols())
def test_architecture_table_symbols_exist(module, func):
    assert hasattr(importlib.import_module(module), func)
```

It also guards its own regex (`assert len(pairs) >= 10, "regex likely broken"`),
which is the detail that separates this from a test that silently passes on zero
rows. Its docstring names the six functions the table had drifted to document
before the test existed. This is the single highest-leverage idea here: **prose
that can be parsed can be tested, and doc drift is a solved problem for the parts
you choose to parse.**

Note where its coverage ends, though — the same lesson as §11. It checks
`ARCHITECTURE.md`'s table. It does not check the README, which is where the three
conflicting language counts (§4) and the `--exclude-hubs` claim (§8) live.

**Fingerprint the prompt into the cache key.** `cache.py` keys semantic
extraction on `sha256(file_content + salt)` *and* a fingerprint of the extraction
prompt, normalized for line endings first:

> the same spec file checked out with CRLF on Windows must not fingerprint
> differently from the LF checkout that wrote the cache, or every Windows run
> would look like a prompt change and re-bill extraction.

Without the prompt in the key, upgrading your prompt silently replays results
from the old one forever. With it, an upgrade re-extracts. Any LLM pipeline with
a cache needs this and most do not have it.

**Capture the timestamp before the read, not after.**

```python
# Captured BEFORE the read so the stamp can never post-date content that
# changed while we were reading it.
observed_at_ns = time.time_ns()
raw = p.read_bytes()
```

Four lines that close a race a stat-based cache would otherwise hit under any
concurrent write.

**Test determinism out of process.** Three test files spawn subprocesses across
`PYTHONHASHSEED` 0–3 with shuffled inputs, because pytest fixes the seed per
process and an in-process test would be vacuous. If your output is supposed to be
reproducible, this is how you find out that it is not.

**Index the comments.** 41% of the nodes in graphify's self-graph are `# NOTE:` /
`# WHY:` rationale. The reasons are already written down in most codebases; they
are just not indexed.

**Write the issue number in the test.** 524 distinct `#NNNN` references across
232 test files, 4,254 `def test_` functions, 80,434 lines of tests against
63,770 lines of source. Nearly every non-obvious branch in this codebase carries
a comment naming the issue that produced it — `#1689`, `#2879`, `#1547`. The
comments explain *why the weird thing is correct*, which is the only kind of
comment that survives.

The suite runs, and fast:

```
$ pytest tests/ -q
1 failed, 4473 passed, 12 skipped in 323.65s (0:05:23)
```

The one failure is `test_skillgen.py::test_audit_coverage_passes`, and it is an
artifact of this checkout, not a defect:

```
SystemExit: could not read 47042beb…:graphify/skill.md:
fatal: path exists on disk, but not in '47042beb…'
```

That validator reads blobs from an immutable baseline commit, which a 50-commit
shallow clone does not contain. CI checks out with `fetch-depth: 0` for exactly
this job, with a comment saying so. Worth reporting as a caveat rather than a
finding — and worth noting that the repo anticipated the failure mode and
documented it in the workflow.

---

## Sources

Verified against the repository at commit `43d54ac` (v0.9.50) on 2026-08-27, with
`uv sync --extra all` on Python 3.11.15 / networkx 3.6.1. Every count in this
document was produced by running the command shown next to it, not by reading
prose. The full suite was run once (`4473 passed, 1 failed, 12 skipped`; the
failure is the shallow-clone artifact described in §13). External figures reflect
the sources as of writing.

- Traag, V.A., Waltman, L. & van Eck, N.J., *From Louvain to Leiden: guaranteeing
  well-connected communities*, Scientific Reports 9, 5233 (2019) —
  [arxiv.org/abs/1810.08473](https://arxiv.org/abs/1810.08473) — source for the
  25% / 16% figures and the connectivity guarantee in §6.
- graspologic package metadata, [PyPI](https://pypi.org/pypi/graspologic/json) —
  version 3.4.4, `requires_python = "<3.13,>=3.9"`.
- leidenalg package metadata, [PyPI](https://pypi.org/pypi/leidenalg/json) —
  version 0.12.0, `requires_python = ">=3.7"`, `cp38-abi3` wheels.
- Agent Skills open standard, [agentskills.io](https://agentskills.io), and the
  Claude Code skills reference,
  [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) —
  standard frontmatter is `name`, `description`, `license`, `compatibility`,
  `metadata`, `allowed-tools`. graphify's generated bundles use only `name` and
  `description`, so they are standard-conformant.
- In-repo: `ARCHITECTURE.md`, `BENCHMARKS.md`, `README.md`,
  `docs/how-it-works.md`, `tools/skillgen/platforms.toml`,
  `tests/test_architecture_doc.py`, `tests/test_wheel_packaging.py`,
  `tests/test_dedup.py`.
