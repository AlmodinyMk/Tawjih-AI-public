# Tawjih AI · توجيه الذكي
[![M8ven Score](https://m8ven.ai/badge/mcp/almodinymk/tawjih-ai)](https://m8ven.ai/mcp/almodinymk/tawjih-ai?s=readme)

**Tawjih AI 0.04.0 and Agent Zero Lite in one folder, with Tawjih 0.20.0 kept beside them as released:** all of Tawjih, with an
AI assistant for **managing the project's files**, **editing books**,
**writing in human language**, and tasks, reports, search, reviews and
references, setting up, and research advice on this computer and, when the
project's policy allows it, on the web and through MCP servers.

What the assistant can do beyond Tawjih 0.20.0:

- **Study a paper** (`study`): analyze it, take its laws out, order them by
  dependency, turn them into Tawjih files, check its examples against them,
  and reason through them (`study solve`).
- **Answer in the style you choose** (`styles`): structured, note, prose,
  research paper, report, steps, table, lesson, worksheet, brief, or your
  own. Its sources and what changed are written by Tawjih, not the model.
- **Know where a request sits** (`sci`): its stage (framing, grounding,
  doing), the disciplines and branches it touches among 498 with fixed
  numbers, their links, and the style that fits; you correct it.
- **Control and development** (`track`): a layer apart from the stages:
  status, indicators, gates, approved changes, proposed improvements;
  its report written by Tawjih, not the model.
- **Concept cards** (`card`): definition, laws and equations, limits,
  prerequisites and worked cases; every claim's evidence raised only by
  rules (computed from worked cases; empirical and proven only from you,
  with a source). Drafts of cards from any text (`card draft`), staged for
  you; training pairs only from checked claims (`dataset --source cards`).
- **Keep answers** (`saved`) with their own id and topic, export them
  (Word and PDF with Pandoc), and bring them into a file's face or into the
  tree.
- **Search by words and meaning** (`search --hybrid`, `query`), with Arabic
  read evenly; a **results list** for web research (`research items`,
  `deep`, `bring`, `drop`); **web search across engines** (Wikipedia,
  SearXNG, Brave, Tavily, Exa) in a chain you choose, each result
  unverified.
- **Standing rules** it may only propose (`rules`), a memory it keeps
  clean, and knowledge of its own documentation (`about`).

Everything runs on Python's standard library; optional libraries (Docling,
SymPy, spaCy, CAMeL Tools, Sentence Transformers, Pydantic, XGrammar ...)
are used when you install them.

[العربية](readme_ar.md) · [All commands](COMMANDS.md) · [Benchmarks](BENCHMARKS.md) · [Who made what](NOTICE.md) · [Tawjih](https://github.com/AlmodinyMk/LLM-tawjih-Model-building) · [Agent Zero Lite](https://github.com/agent0ai/a0lite)

## Contents

[Who made it](#who-made-it) · [Start](#start) · [Two Tawjih versions](#two-tawjih-versions-each-in-its-own-folder) · [Which assistant](#which-assistant-where) · [What it may do](#what-the-assistant-may-do) · [Agent Zero Lite +](#agent-zero-lite-) · [One window](#one-window-tawjih-desk) · [Studying a paper](#studying-a-paper-tawjih-study) · [Answer styles](#answer-styles-tawjih-styles) · [Research list](#the-results-list-of-external-research) · [Web search](#web-search-across-engines) · [Saved answers](#saved-answers-tawjih-saved) · [Where a request sits](#where-a-request-sits-tawjih-sci) · [Control](#control-and-development-tawjih-track) · [Concept cards](#concept-cards-tawjih-card) · [Reading, search, reasoning](#reading-writing-search-and-reasoning) · [Outside this computer](#outside-this-computer-and-commands-side-by-side) · [Updating](#updating) · [Tested](#what-was-tested) · [License](#license)

## Who made it

- **Tawjih (توجيه)**, 0.04.0 in `tawjih-ai-0.04.0/` (with the assistant) and 0.20.0 in `tawjih-0.20.0/` (as released, unchanged): by **Mohammed Khalid Almodiny**.
  Trees of three-sided knowledge files, paths
  across trees, evaluation, providers, model servers and more.
- **Agent Zero Lite**, in `a0lite/`: by **Agent Zero, s.r.o.**, the makers
  of the Agent Zero framework ([agent-zero.ai](https://agent-zero.ai)). A
  small terminal agent on Python's standard library alone, MIT licensed.
  Copied unchanged, and upgraded from its authors' releases.

How much of the code is whose, in lines of Python (21 December 2026;
Tawjih 0.20.0, the reference, and the card and rule drafts in `scripts/`,
which are data, are not counted):

| | Agent Zero Lite | Tawjih |
|---|---|---|
| The whole repository | 9% (6,951 lines) | 91% (68,942 lines) |
| The program alone (`a0lite/` against `tawjihlib/`) | 13% | 87% |
| The assistant with Agent Zero Lite (the default) | 69% (the agent loop, terminal, tools, session) | 31% (the plugin, the limits, computing, the gate, phrasing) |
| Tawjih's built-in assistant (`--builtin`) | 0% | 100% |

About a third of Tawjih's assistant code ("Agent Zero Lite +", `plus.py`)
and the desk's layout take their ideas from Agent Zero 2.16, written anew:
the idea is Agent Zero's, the code is Tawjih's, and no Agent Zero code is
copied. Lines measure size, not worth.

## Start

No installation: Python 3.12 or newer (3.11 for Tawjih alone), nothing else.

```
git clone https://github.com/AlmodinyMk/tawjih-ai
cd my-books
python /path/to/tawjih-ai/tawjih-ai.py init           # a Tawjih project, once
python /path/to/tawjih-ai/tawjih-ai.py                # talk to the assistant
python /path/to/tawjih-ai/tawjih-ai.py "rewrite the opening of 1.2 more simply"
python /path/to/tawjih-ai/tawjih-ai.py tree           # any tawjih command
python /path/to/tawjih-ai/tawjih-ai.py stage --apply 1.2   # you apply what it staged
python /path/to/tawjih-ai/tawjih-ai.py styles         # the answer styles
```

`tawjih-ai` (Linux, macOS) and `tawjih-ai.cmd` (Windows) do the same.

**The model.** The assistant needs a language model. With Agent Zero Lite,
the first run asks which provider (Ollama, LM Studio, llama.cpp on your
computer, or OpenAI, OpenRouter and others with a key). The built-in
assistant uses the project's Tawjih provider: `tawjih-ai.py provider add`.
No model is shipped in this folder. A good start on your own computer,
Arabic and English, with Ollama:

```
ollama pull qwen3:8b && ollama pull bge-m3
python tawjih-ai.py provider add local --kind ollama --model qwen3:8b
python tawjih-ai.py provider default local
python tawjih-ai.py index --model bge-m3      # search by meaning (optional)
```

## Two Tawjih versions, each in its own folder

Tawjih AI 0.04.0 is numbered in the repository only: it is not on PyPI
(there 0.04.0 would read as 0.4.0, older than 0.20.0, and `pip install -U`
would take you back to 0.20.0). Use it from this folder.

| Folder | Version | What it is |
|---|---|---|
| `tawjih-ai-0.04.0/` | 0.04.0, current | Tawjih with the assistant, tasks, research and MCP servers; what `tawjih-ai.py` runs |
| `tawjih-0.20.0/` | 0.20.0, kept: the reference | the release of 14 December 2026, unchanged; no assistant. Tawjih AI develops the AI skills apart from it, stage by stage, and each stage is compared with it ([Benchmarks](BENCHMARKS.md)) |

```
python tawjih-ai.py tree                    # 0.04.0
python tawjih-ai.py --tawjih 0.20.0 tree    # 0.20.0, as released
python tawjih-0.20.0/tawjih.py tree         # the same, directly
```

The two share a project's files: a project made with one opens with the
other. What 0.04.0 adds (tasks.json, tawjih.mcp.json, tawjih.assist.json,
saved/, study/, index/, history/research/, history/assistant/,
history/rules.jsonl, the policy keys allow_web and allow_mcp) is new files
and keys; 0.20.0 does not read them, and refuses a policy file that has
the new keys, so leave those out of a project you still open with 0.20.0.
`update.py tawjih TAG` adds a newer release in a folder of its own and
never removes one.

## Which assistant, where

| | Linux, macOS (Python 3.12+) | Windows |
|---|---|---|
| The assistant | Agent Zero Lite with Tawjih's plugin | Tawjih's own, built in |
| Its tool | one: `tawjih`, a command Tawjih checks | the same |
| Its model | A0 Lite's providers | the project's Tawjih provider |
| Upgrades | `python update.py a0lite` (its authors' releases) | with Tawjih |

`--builtin` uses Tawjih's own assistant on any system. Agent Zero Lite does
not run on Windows itself (it uses Unix terminals and sockets); under WSL it
does, as on Linux.

## What the assistant may do

Its only tool runs a tawjih command that Tawjih checks first: reading
(`tree`, `show` of the human and science faces, `read`, `search`, `query`,
`about`, `log`, `library`, reports), managing files (`new`, `rename`,
`move`, `copy`, `import`), books (`deposit`, `ingest`, `filter`), studying
papers (`study`), web research and its results list (`research`, when the
policy allows), saved answers (`saved list|show|bring|link`), proposing a
standing rule (`rules propose`), and writing a human or reading side, which
is **staged** for you (`stage --show`, `stage --apply`). It never sees the
machine side or code, never runs a path, never gives `--yes` or `--apply`,
never changes the policy, providers or hardware, never accepts its own
rule, never removes a saved answer, and never opens your browser. A
snapshot is taken before each change it makes. What it may do depends on
its profile (`reader`, `editor`, `researcher`, `full`).
With Agent Zero Lite, its terminal and other tools are taken away while
Tawjih AI runs it; started on its own, A0 Lite is untouched.
Details: [tawjih-ai-0.04.0/README.md](tawjih-ai-0.04.0/README.md#the-assistant-that-comes-with-tawjih-assist).

## Agent Zero Lite +

What Agent Zero 2.16 has and Agent Zero Lite 0.12.0 has not, rebuilt for
Tawjih with Python's standard library, for both the built-in assistant and
A0 Lite with Tawjih's plugin. Ideas from Agent Zero (MIT, Agent Zero,
s.r.o.); none of its code is copied. Where Tawjih already had a part, that
part is used, not made twice.

| Addition | From Agent Zero 2.16 | In Tawjih |
|---|---|---|
| **Memory** | `_memory` (with `memory_quality`, `memory_consolidation`) | `tawjih memory save\|find\|list\|forget\|consolidate` (ذاكرة), in `assistant/memory.json`, found with BM25; key values are masked before saving. A memory about now (a temporary path, "for now", «مؤقت») is not kept without `--force`; one that says nearly the same as an older one updates it; `consolidate --apply` merges near copies (a person's) |
| **Self-knowledge** | `knowledge/`, the DOX (`AGENTS.md`) | `tawjih about QUESTION` (عن): the sections of Tawjih's own documentation (the READMEs, SPEC, docs, COMMANDS.md and the AGENTS.md files) that answer a question about Tawjih, with where they are; the assistant looks there before answering how Tawjih works. Agents that change the repository read `AGENTS.md` (Claude Code through `CLAUDE.md`) |
| **Compaction** | `_chat_compaction` | the built-in assistant's long conversation (over `TAWJIH_ASSIST_COMPACT`, 24000 characters) has its older part summarized by the model; the last turns stay. A0 Lite has its own |
| **Profiles, per action** | `_tool_access` | `assist --profile reader\|editor\|researcher\|full` or your own in `tawjih.assist.json` (`allow`, `deny`, `cmd.action`); `assist profiles` |
| **Time travel** | `_time_travel` | a snapshot (Tawjih's own `release`, `assist-…`) before each change the assistant makes, skipped when nothing changed; the newest 30 within 30 days are kept. The assistant may `release list\|diff`; `release rollback NAME --yes` is yours |
| **Injection check** | `_infection_check` | output of `research`, `mcpc`, `read`, `query`, books … is framed as data, and text that reads like instructions to an AI (English or Arabic) is flagged |
| **Sub-assistants** | `call_subordinate` | `delegate --profile P TASK`: a sub-assistant with a profile no wider than its parent's, one level deep |
| **Repaired calls** | `_context_doctor` | a broken JSON call (fences, trailing commas, single quotes, unclosed brackets) is repaired, not asked again |
| **Masked secrets** | secrets masking | values of `*KEY*`, `*TOKEN*`, `*SECRET*`, `*PASSWORD*` variables and known key shapes are masked in what the model and the records see |
| **Document query** | `_document_query` | `tawjih query QUESTION [--book B] [--answer]` (استعلام): passages of deposited books and reading sides with their place; `--answer` answers from them only, citing them |
| **Standing rules** | `_behavior_adjustment`, `_promptinclude` | `rules add\|rm\|list` (or `assist rules ...`): your rules, in both assistants. The assistant only **proposes** one (`rules propose`); it waits for you (`rules pending`, `accept`, `reject`). A rule can be for one command or face (`--scope study`, `--scope science`), and then comes only with that command's result. Each rule is checked (instructions from outside are refused; one that reads as widening what the assistant may do needs your `--force`, and still allows nothing), capped (30 rules, 400 characters each, 3000 for the ones sent every time), and recorded in `history/rules.jsonl` |
| **Catch-up** | scheduler catch-up | when the assistant starts: late tasks and due schedules |
| **Cleanup report** | `_a0_cleaner` | `assist cleanup`, and once a week at start: snapshots, conversations, research records, old staged changes, memories; it removes nothing |
| **One window** | the web UI's layout: conversations in a side bar, settings, memory, scheduler, files and attachments | `tawjih desk`: the same pages in a Tkinter window, the same on Linux, Windows and macOS, with Tawjih's three faces and command bar; no web server |
| **Partial edits** | `_text_editor` | `propose REF --side human --replace OLD --with NEW`, staged |

Not taken, because they go against "human language only" or need Docker:
the browser, the Linux desktop, code execution, Office, speech, Telegram,
WhatsApp and e-mail, the orchestrator of coding agents, and the web UI as
a web server (its layout is in `tawjih desk`).
Already in A0 Lite or Tawjih, so not made twice: goals (`/goal`), wait,
chat names, MCP (`mcpc`), scheduling (`schedule`), tasks.

## One window: `tawjih desk`

`tawjih desk` (Arabic `مكتب`) opens Tawjih AI in one window, the same on
Linux, Windows and macOS. It is drawn with Tkinter, which comes with
Python: no browser, no server, no network of its own. Its look follows
Agent Zero's (a dark window, a side bar of conversations and pages, a wide
main pane and a line to write in at the bottom), written anew; a light
theme too. It replaces the four Linux windows and the separate board.

| Page | What it holds |
|---|---|
| Chat (المحادثة) | The assistant, with the list of earlier conversations in the side bar (one is taken up where it stopped); files attached to a message are deposited in the library first and named in it |
| Files (الملفات) | The trees, and a file's **three faces** in tabs: human; machine (instructions and code, with a syntax check); science (the reading side). The file's management with its inputs: title, new (at the root or under the chosen file), rename, move to a parent, tag, remove. AI actions (translate, correct; write, fix or explain code) only propose: nothing is saved until you apply it and press Save |
| Library (المكتبة) | Books and papers: deposit, search, filter into the trees, accept, read |
| Memory (الذاكرة) | What the assistant remembers: save with tags, forget |
| Tasks and schedules (المهام والجدولة) | The project's tasks (add, start, block, done, drop, reopen) and the schedules of its paths |
| Board (اللوحة) | The board of `tawjih top`, inside the window; `tawjih dashboard` opens the desk on it |
| Settings (الإعدادات) | Language, theme, provider and model, answer style, the deterministic gate, the context budget |

Under every page is the **command bar**: one line in the statement
language (DSL: `أنشئ "الهندسة" تحت 1`, `CREATE "Notes" UNDER 1`, `PATH ...`
for the path language) or a tawjih command line (CLI: `tree`, `calc run
...`); `auto` tells them apart by the first word, and `DSL` or `CLI`
forces one. It runs as you, never as the assistant; `DELETE`, `GC` and
`MERGE` are only shown, as `do` does without `--yes`; commands that hold a
screen of their own (`top`, `assist`, `serve` ...) are left to a terminal.
`↑` and `↓` recall earlier lines.

```
tawjih desk                         # Arabic, dark (or the saved settings)
tawjih desk --lang en --theme light
tawjih desk --page files
tawjih desk --windows chat files board   # each in a window of its own, at once
```

**Windows of their own, at the same time.** `--windows PAGE ...` opens
each page in a window and a process of its own, all at once; the button
⧉ in a page's header (or a right click on a page in the side bar) does the
same from inside the window. Each window holds its page with its own
command bar; closing one, or waiting on a model in one, leaves the others
as they are. They read the same project from disk, and a face saved in
one is never silently overwritten by another: Save refuses when the face
changed elsewhere since it was loaded.

- **Arabic on Linux.** Tk on X11 neither joins Arabic letters nor lays
  them right to left. The desk shapes labels, lists and the conversation
  itself; under each editor of Arabic text (the human face, the
  instructions, the reading side, the message) a view shows what you type
  joined and right to left. On Windows and macOS Tk does this itself.
- **Tkinter.** Part of Python, but some Linux systems ship it apart:
  `sudo apt install python3-tk` or `sudo dnf install python3-tkinter`.
- Every change goes through Tawjih's own commands, so the window can do
  nothing the command line cannot.

## Studying a paper: `tawjih study`

The assistant's skills for a file's human and science faces. A person (or
the assistant) can write: «حلل هذا البحث» (`study analyze 1.2`), «استخرج
منه القوانين» (`study laws`), «رتبها حسب اعتماد كل قانون على الآخر»
(`study order`), «حوّلها إلى ملفات / جدول / JSON» (`study convert --to
files|table|json`), «قابل أمثلة البحث» (`study examples --verify`), or the
sentence itself with `study say "..."`. Laws become Tawjih files with
their human and science faces staged and `depends-on` links; examples are
checked by putting their numbers into each law's formula. Machine-face
drafts (`--to machine`) are for a person only.

It runs with the standard library alone, and uses Docling, spaCy, Stanza,
CAMeL Tools, NLTK, Sentence Transformers, NetworkX, Pydantic,
Transformers, XGrammar and a TranX server when you have installed them
(Tawjih bundles none). See
[tawjih-ai-0.04.0/docs/study.md](tawjih-ai-0.04.0/docs/study.md).

## Answer styles: `tawjih styles`

The assistant answers in the style the person chooses: **structured**
(the default: summary, details, evidence and sources, what changed, not
settled, next step), **note**, **prose**, **research** (title, abstract,
introduction, method, findings, discussion, conclusion, references),
**report**, **steps**, **table**, **lesson**, **worksheet** (objectives,
instructions, activities and questions, practice, self-check), **brief**,
or the project's own (in `tawjih.assist.json` under `"styles"`).

- In the message itself: «… على شكل ملاحظة», "… as a research paper".
- For a conversation: `tawjih assist --style research`, or `/style NAME`
  in a chat. For the project: `tawjih styles default NAME`.
- `--format md` or `json` prints a styled answer as Markdown or JSON.

The model writes only the style's own parts, as JSON held to the style's
schema. **The sources and what changed are written by Tawjih** from the
calls really made, so an answer cannot cite what it did not read or claim
a change that did not happen. A0 Lite is told the styles in words (it shows
the model's text as it is); the built-in assistant holds the model to them.

### The results list of external research

`research web` and `research papers` put what they find into one numbered
list. Each item has its **title**, the **topic** it was found for, its
**link** and a **note** (the search's snippet, or your own). The tools on
an item:

| Tool | Command |
|---|---|
| Show the list (all, or one topic) | `research items [TOPIC]` |
| Open (in your browser; yours only) | `research open N` |
| Deeper: the page written up in a style | `research deep N --style note` |
| Bring: the page into the library, or a reading side | `research bring N [--save REF]` |
| Remove from the list | `research drop N` |
| Your note on it | `research note N TEXT` |

### Web search across engines

`research web` can use more than one engine, and says which answered:

| | Command |
|---|---|
| Exa (with `EXA_API_KEY`), besides Wikipedia, SearXNG, Brave and Tavily | `research web "..." --engine exa` |
| A chain, tried in order | `research web "..." --chain searxng,brave,exa` |
| On a failure: stop (the default), the next engine (said in the result and the record), or this computer's files only | `--on-fail stop\|next\|local` |
| Ask every engine of the chain; an address two engines found is shown once, with both named | `--merge` |
| Each result's page too, fetched by Tawjih itself | `--full` |
| ... through r.jina.ai instead (a third party: only when asked, and recorded) | `--extract jina` |
| The engines the project allows, and what a failure does (the policy can only restrict) | `policy set --search-chain searxng,brave` and `policy set --search-on-fail stop` |

Every engine is a company the query goes to, so none is tried that the
chain does not name, and a person's own SearXNG may be on this computer
(the address in `SEARXNG_URL`), which is the most private choice. Each
result is **unverified**: a snippet or a page is not evidence until you
raise it with a source (`card evidence`). Permission (`allow_web`), the
check for private text, and the record hold for every engine.

### Saved answers: `tawjih saved`

An answer can be kept with **its own id** (such as `e1d13b`) and its
**topic**, apart from the three-faced files: `assist --keep`, `/keep
[TOPIC]` in a chat, or `research deep N --keep`. Later:

| | Command |
|---|---|
| The saved answers | `saved` |
| One, in its style | `saved show e1d13b` |
| A file: .md .html .json, and with Pandoc .docx .odt .pdf (right to left for Arabic) | `saved export e1d13b answer.docx` |
| Into a file's human or science face (staged) | `saved bring e1d13b --to 1.2 --side science` |
| Into the tree: a file with a number and **the same id** (1.1.7 with e1d13b) | `saved link e1d13b --parent 1.1` |
| Remove (yours only) | `saved rm e1d13b` |

The references in an answer name what was really read: a Tawjih file by
number and title, a page or paper by title and address. The research and
lesson styles may hold a diagram (Mermaid). `--rtl` lays Arabic out for a
terminal that does not (python-bidi and arabic-reshaper, if installed).

### Where a request sits: `tawjih sci`

Before the model sees a request, Tawjih places it. It shows where in one
line above the answer:

    Where: stage 2 (research and grounding) · 06.01 Electric Circuits (Electrical Engineering) · style: Lesson (for the stage)  [r-3f9a1c]

- **The stage**, from the request's form: **1** framing and systems
  engineering ("design…", "I want to build…", "define the requirements…"),
  **2** research and grounding ("what…", "how…", "explain…", "calculate…"),
  **3** managing the work ("a plan…", "tasks…", "a schedule…"). A request
  may have more than one stage. A project goes on to 2 and 3.
- **The parts** of the registry (`sci_registry.json`): 9 sections, 56
  disciplines and 498 branches, each with a fixed number such as `07.09`,
  and under some branches sub-branches (`01.01.02` Linear Algebra, under
  Algebra), with the rules a person gave for them: formula, conditions,
  uses (`sci_rules.json`; `tawjih sci rules 01.01.02`; shown, never
  trusted). A rule may name the rules it uses (`math_refs`, `physics_refs`, as the
  rules of 02 to 17 do), and `sci rules` shows it both ways:
  `uses vec_cross_product` under Lorentz's force, and `used in
  em_lorentz_force` under the cross product. It is matched by whole words, with Arabic forms evened, never
  by letters. Up to three disciplines are given, a branch when one stands
  out, and a sub-branch when one stands out in it. Outside the registry,
  it says so and guesses nothing. A domain spec of yours (a Python dict of
  subdomains and rules) comes in with `python scripts/import_domain.py
  SPEC.py --into 01.01` (a file of several domains, each with its rules:
  `--into 02`, each to the branch of its name), which lists the words it leaves out because they
  name more than one thing.
- **The links** between parts: `requires`, `applied_in`, and `shared` for
  a branch that appears under two disciplines.
- **The style**: your choice comes first (in the message, the
  conversation, or the project's default). Otherwise the style that fits
  the stage, among the ten: structured for 1, lesson for 2 (research
  when you ask for research), steps for 3.

It is a suggestion. You correct it, and the correction counts for later
requests like it:

| | Command |
|---|---|
| Where a request sits | `sci locate "What is Ohm's law?"` (`--json`) |
| The requests and saved answers of a part | `sci parts 06` (`--linked` adds the parts linked to it) |
| Correct a request (yours only) | `sci fix r-3f9a1c --part 06.06 --stage 2` |
| The registry, one part, a check (and its rules' links: rules with none, see_also names that are not a rule) | `sci registry`, `sci registry 07.09`, `sci registry --check` |
| What each discipline lacks: branches with no rule, rules with no link, mathematics a formula uses and does not name | `calc audit`, `calc audit 38`, `calc audit --math` |
| A branch's knowledge card: name, branch, topic, rules, concepts, definitions, properties, variables, relations, dependencies, laws, procedures, sources | `sci card 02.09`, `sci card 02.09 --en` |
| A term's Arabic and English names (from Wikidata, CC0) and its parts | `sci terms entropy`, `sci terms انتروبيا --part 02` |
| The model's limits as Tawjih knows them (context, Arabic, what no model is trusted with) | `limits`, `limits claude-opus-5-5`, `limits --provider local` |
| Programming languages: what Tawjih knows of each, its tools here, a check that runs nothing | `lang list`, `lang show go`, `lang detect`, `lang check main.c` |

Each request's place is recorded in `sci/requests.jsonl` (with secrets
masked), and a saved answer keeps it. Placing runs on this computer and
reaches no network. It gives the assistant no new command, and it can be
turned off (`"sci": {"off": true}` in `tawjih.assist.json`). Measured on
hand-labeled requests: 99 of 100 placed right in the set used to tune the
registry's words, and 30 of 40 in a set not used for tuning, which is the
honest estimate (`tests/data/`). The labels are a first draft for review.
This is in the built-in assistant; A0 Lite does not place requests yet.
The model is not used for placing.

**The request's elements.** For a request inside the registry, the model
also lists the request's elements. Each element has a kind (concept,
fundamental, requirement, clause, rule · مفهوم، أساس، متطلب، بند، قاعدة), a
need (mandatory, optional, alternative · ضروري، غير ضروري، بديل, with what it
replaces), a stage, a part of the registry, and the elements it requires.
Tawjih checks each field against these sets and the registry, numbers the
elements E1, E2 and so on, leaves out what does not hold with a note, and
marks every element **unverified**: what the model writes is never
evidence. They follow the answer as a table, except in the brief style.
Then comes what the stage needs and they do not name. Stage 1 needs a
mandatory requirement, stage 2 a concept or fundamental, stage 3 an item
or rule, for example "Not covered: mandatory requirements". The record and
a saved answer keep them.

### Control and development: `tawjih track`

A layer apart from the three stages that works on them. For a placed
request (its id, such as `r-3f9a1c`) and its elements it keeps:

| | What | Command |
|---|---|---|
| Status | each element: planned, active, done, blocked, dropped | `track r-3f9a1c --status E2=done` |
| Indicators | target, actual, unit; **Tawjih works out the deviation** | `track r-3f9a1c --indicator "charging time" --target 4 --actual 5 --unit h` |
| Gates | a criterion guarding a stage: **while it has not passed, no element of a later stage may become active or done** | `track r-3f9a1c --gate "design review" --criterion "requirements approved" --stage 1 --result pass` |
| Changes | to an element, with why; applied only when you approve, as a new version (the old one stays in its history) | `track r-3f9a1c --change E3 --what "..." --why "..."`, then `--decide C1 approve` |
| Development | improvements Tawjih proposes by fixed rules: a gate that failed, a deviation over 10%, a blocked element (or its alternative), what the stage needs and is missing. One you accept becomes a new request linked to this one | `track r-3f9a1c --improve accept D1a29` |

`tawjih track r-3f9a1c` shows the report (`--lang en`, `--format md`,
`--json`). **The report is written by Tawjih from the records, not by the
model**, so no model can make up progress or a gate's result. Nothing
measured is said as such. When a message names a request ("what is the
state of r-3f9a1c?"), the built-in assistant shows its report first and
comments on it in your chosen style. Only you change this layer; the
assistant reads it.

### Concept cards: `tawjih card`

A card is the project's own record of a concept, in Arabic and English. It
cannot lack six fields: its id, its domain and discipline (from the
registry part it sits in), its parent concept, its definition and its
version. The rest grows: laws (with an equation), assumptions, limitations
(`Ts <= 130` can be checked), alternatives, applications, references,
prerequisites (other cards) and worked cases. Every change raises its
version.

**Every claim has an evidence level, raised only by rules:**

| Level | How it is reached |
|---|---|
| unverified (غير موثق) | the default; anything a model wrote |
| estimate, hypothesis (تقدير، فرضية) | your label |
| **computed** (محسوب) | `card check`: every worked case of the law agrees with its equation (Tawjih works it with the safe evaluator; no code runs). A case that disagrees takes it back down |
| **empirical** (تجريبي) | your label, **with the measurement as its source** |
| **proven** (مثبت) | your label, **with the reference as its source** |

A worked case gives inputs and what must come out: a number (with a
tolerance), or `violates` when the case must break a limitation, so a case
built to fail is checked as such.

| | Command |
|---|---|
| A card | `card new "قانون أوم" --en "Ohm's law" --part 06.01 --def "..."` |
| A law, a limitation, a prerequisite | `card add ID law "V = I R" --equation "V = I*R"`, `card add ID limitation "I <= 10"`, `card add ID prerequisite OTHER` |
| A worked case, and checking | `card case ID --law L1 --inputs I=2,R=5 --expect 10`, then `card check ID` |
| A level | `card evidence ID L1 proven --source "..."` |
| What it lacks; what to understand first | `card gaps ID`, `card order ID` |
| From a request's element | `card from r-3f9a1c E2` |
| Show, list | `card show ID`, `card list --part 06` |
| Drafts of cards from any text: a file's face, a book, a document, a saved answer, or text given | `card draft --book B` (or `--file 1.2`, `--doc PATH`, `--saved ID`, `--text "..."`) |
| ... read by a model, window by window | `card draft --book B --ai --window 2400 --overlap 300` |
| The drafts; accept one into a new card or a law into a card; reject one | `card drafts`, `card accept D1a2b --part 02.01` (or `--into ID`), `card reject D1a2b` |
| Training pairs from checked claims only | `dataset --source cards -o data.jsonl [--min-level computed\|empirical\|proven]` |

**Drafts** are proposals: staged in `stage/cards/drafts.json`, unverified,
each with the source it came from and the part it seems to sit in. By rules
(the study skills) the text's definitions and laws are taken out; with
`--ai` a model reads it in windows and the same draft found twice is kept
once. Nothing becomes a card until you accept it, and an accepted card is
still unverified.

**Training data from the cards** (`dataset --source cards`) takes only
claims at least as checked as `--min-level`: definitions, laws with their
equations, and the worked cases that pass, as questions and answers.
Unverified claims, estimates and hypotheses are never taught; the count of
what was left out is said, and the manifest names each card and its
version. The training itself stays with `plugins/neural_bridge.py`.

When a message names a card, the built-in assistant is given that card
with its levels. **The card writes the parts of the chosen style it can**:
a lesson's idea from the definition, its explanation from the laws, its
example from the worked cases, and its summary from the assumptions and
limits. A research paper takes its introduction, findings and discussion
from the card, a table takes its rows, and so on for the ten styles. The
model writes the other parts, and anything it adds to a card's part is
marked as its own and unverified. Under the answer a line says which
parts came from the card, which from the model, and which are not
written. Only you change cards; the assistant reads them.

### The envelope's weighted input and output system: `tawjih weights`

(نظام الإدخال والإخراج في التغليف بالأوزان.) The envelope (where a request
sits, and its content) also has **weights**: a model Tawjih trains from
labeled examples, in Python's standard library (multinomial Naive Bayes).
On the input side it learns a request's stage, discipline and branch, and
an element's kind and need; on the output side, the answer's style, from
the styles you chose yourself. The weights are a JSON file of
counts (`sci/weights.json`), readable by anyone, and ready to go to Hugging
Face with a model card.

Its examples: the registry's names and keywords, labeled files (`--data`),
the requests you placed or corrected (`sci fix`), the styles you chose,
and your concept cards (a
definition is a concept, a law a rule, an assumption a fundamental, a
limitation a clause). **What a model wrote is never an example.**

The weights **suggest**: `sci locate` shows their guess beside the rules'
place, and the place an answer uses stays the rules' or yours. Training and
exporting are yours; the assistant cannot call them.

| | Command |
|---|---|
| Train, and measure on other requests | `weights train --data tests/data/sci_requests.json --eval tests/data/sci_requests_unseen.json` |
| Measure: the rules, the weights, both | `weights eval --data FILE` |
| A request, an element | `weights locate "TEXT"`, `weights element "TEXT"` |
| For Hugging Face | `weights export DIR` (weights.json and README.md) |

Measured on 40 requests and 16 elements not used in training (registry
1.1: 56 disciplines, 498 branches and 79 sub-branches, 2026-12-21):

| | top1 | top3 | stage |
|---|---|---|---|
| rules | 88% | 88% | 100% |
| weights | 78% | 82% | 98% |
| both (the rules, else the weights) | 88% | 88% | 100% |

On these 40 the rules gained five requests over registry 1.0 (from the
new rules and their words) and the weights one; "both" now adds nothing
to the rules. Where the two disagree the rules are right five times and
the weights once, not a significant difference on 40 (McNemar p = 0.22).
In five-fold cross-validation over all 140 labeled requests the weights
alone reach 83% top1 (116 of 140), the rules 96% (but they were tuned on
100 of them), and both 96%. The discipline and branch heads count every
class as equally likely before the words, and the floor is a multiple of
an even share, so it keeps its meaning as disciplines are added. The
labeled requests predate disciplines 41 to 56, so a guess there counts as
wrong. The weights stay a suggestion. Reproduce with
`python bench/weights_cv.py`; the method and the references are in the
paper, `tawjih-ai-0.04.0/docs/weights-paper.md` (Arabic:
`weights-paper_ar.md`).

Element kind: 62% (always the commonest kind: 31%). Element need: 75%,
below always answering "mandatory" (81%): too few examples yet. The
weights grow with your corrections and cards.

### The rules at work: `tawjih calc`

The rules of the registry (`tawjih sci rules`) are not only shown. For a
request, Tawjih finds the rules of the parts it sits in, and of the same
disciplines when the request names them by their words (a word such as
«تطبيع», kept out of the registry for its other meanings, means scaling
inside data science); it orders them as the work goes (in data science:
collect, clean, prepare, analyze, test, mine, show, store, move, scale);
and the assistant reads them as data: formula, conditions, the person's
guide, pitfalls and alternatives, each unverified. Where Tawjih has the
code for a rule, the numbers come from that code, never from a model:

    tawjih calc list                       the rules Tawjih computes (10)
    tawjih calc show ds_iqr_outlier_detection
    tawjih calc plan "عندي ارقام غريبة اريد تنظيفها ثم تطبيعها"
    tawjih calc run ds_iqr_outlier_detection values=10,12,13,14,15,16,18,95 --then ds_scaling_minmax_zscore
    tawjih calc run ds_sample_size_cochran z=1.96 p=0.5 e=0.05 n_pop=1000
    tawjih calc plan "توقفات في خط الانتاج وخوف من نفاد المخزون" --with ind_oee availability=0.78 performance=0.92 quality=0.96 --with ind_reorder_point avg_daily_demand=120 lead_time_days=4 safety_stock=100

A request finds its rules by evidence of each rule's own: its name or a
phrase said, or its words in a hybrid search (BM25 on the rule's words,
character trigrams for typos and word order, fused by their ranks), behind
a gate chosen on labeled requests; the place a request sits in is not
enough by itself («انكسار القلب» is not Snell's law). Measured in
`BENCHMARKS.md` (section 6) on 116 requests written by hand, Arabic and
English, half naming no rule though they use a registry word:

| | held out: the rule first | wrong on requests with no rule |
|---|---|---|
| by place and phrases (before) | 18/28 | 5/28 |
| hybrid with the gate | 27/28 | 0/28 |

A rule's single words (جودة, quality) count only inside the request's
discipline, so «جودة الطعام» finds no rule while «مؤشر مقدرة العملية cpk
للجودة» finds Cpk. A condition is checked on any of the rule's names,
long ones too (`theta1 < 1.57`, `MTBF > 0`). Finding takes about 0.07 s a
message. The held-out half was looked at during the work, so its numbers
lean optimistic, and 58 requests each way are few; a set from your own
questions would measure it best. Known misses: a short request below the
gate (`اشرح معادلة نيرنست`; its fuller name finds it) and spellings far
from the rule's (بيرنولي).

`--then` passes the values a step leaves (here, without the outlier 95)
to the next. `plan --with` gives the plan and computes each rule given
its inputs in the same call; one that fails says why and the others go
on. The eleven: Cochran's sample size, Tukey's fences (IQR), support,
confidence and lift, min-max and z-score, Pearson's r, Welch's t with its
degrees of freedom (no p-value: the t distribution is not computed), OEE
and its weakest factor, Cp and Cpk and where Cpk stands, the economic
order quantity and the reorder point, the memory of a transformer's KV
cache, and the internal rate of return (bisection, with NPV at 10% and
the payback year). They are written anew in the standard library from the
author's data science spec and hybrid engine; that engine's `ind_oee` and
`ind_reorder_point` are the registry's `ctrl_industrial_oee` and
`ind_eoq_model`, and the order it gives its rules ("stage") leads the
plan. A result is arithmetic, not evidence that the rule fits
your data. The assistant computes such a rule itself, by calling `tawjih
calc run` (every profile may: it reads and computes, writes nothing), and
is told to give no number of it that Tawjih did not compute.

Beyond those eleven, a rule with a plain formula is computed from the
formula itself (348 of the 815): Tawjih reads it with study's reader,
leaves out what is not algebra (derivatives, integrals, sums, vectors and
matrices, plus-minus, a name that comes apart in the reading), takes each
equation as written or solves it numerically for its one missing name,
and checks the rule's conditions that are plain comparisons before it
computes (a failed one is refused; a sentence stays for you to read). A
temperature may carry its unit (`T_H=227C`) in a rule that asks for
kelvin, and 0 K or below is refused there. In other rules `e` is a name
you give, not Euler's number, unless the formula raises it to a power.

With SymPy installed, an equation is solved by symbols and the answer
shows the formula rearranged (`T = P*V/(R*n)`), every real root with it;
with Pint, a value may carry any unit (`v=7.2km/h L=5cm`) and is turned
into SI, unless the rule names units of its own (km/h in a road's rule),
where it is refused. Without them the numbers are the same, solved
numerically, and units other than a temperature are asked for in SI.
Equations SymPy can hang on (fractional powers, long ones) are solved
numerically. `TAWJIH_STUDY_OFF=sympy,pint` turns them off.

    tawjih calc run em_ohm_kirchhoff I=2 R=5                      V: 10
    tawjih calc run thermo_carnot_efficiency T_C=27C T_H=227C     eta_max: 0.3999
    tawjih calc run opt_snells_law n1=1 n2=1.5 theta1=0.5236 --for theta2
    tawjih calc list --all

**The request's own numbers.** The assistant does not wait for a model to
call `calc`: when a request inside the registry gives the numbers of a
rule Tawjih computes, Tawjih computes it before the model writes. It reads
`NAME = number` and a list of numbers itself (`values 10, 12, 13 and 95`,
`x = 1,2,3`); for the rest it asks the model one short question, to copy
each value from the request without computing (a value with its unit as
text, `27 °C`, `200 GPa`, read by Tawjih). A value the request does not
state (as written, as a percent, with an SI prefix, or in kelvin) is
dropped, and a rule that cannot be computed from what is left is not
guessed. The result goes to the model as Tawjih's arithmetic, to show and
not to redo, and under the answer Tawjih writes the line itself:
`Computed by Tawjih: RULE (PART): inputs → results`, so the numbers are
there even when the model leaves them out. A request that gives two
numbers or more and asks a question takes the style **Worked problem**
(حل مسألة): given, law, substitution and working, result, what it means
(`tawjih styles show solve`). And the model is told the request's
language, so an English question is answered in English even though many
rules' notes are in Arabic. This came from the first run of
`bench/judge_questions_rules.json` with a 4B model on a CPU: the rule was
found and placed, but the number was not given (`r01`, `e01`).

Then Tawjih adds the rules the person linked to these (`calc.related`):
from `related_refs` (their cross references, read both ways) and every
other `*_refs` field (what a rule uses): the first one by default (what
the rule itself names as related, then what it uses, then what names it,
then what uses it, the nearer to the request's words first; `--top` and
`--hops` show more). They
reach the model as data, and under the answer Tawjih writes
`Related rules (unverified): RULE (PART) NAME <- FROM` itself. A linked
rule whose inputs are all among what was given and computed is computed
too; a request that names no rule gets none. With them comes Tawjih's
order of work (`calc.related_plan`): the first rule and its place, the
disciplines the request reaches, what Tawjih computed, what a linked rule
still needs to be computed, and one answer that keeps every rule's
conditions and pitfalls. A rule's notes reach the model in the request's
language (`pitfalls_en` for English, where the person gave it).
`tawjih calc related RULE|"TEXT"` lists them with the plan, and
`bench/related_match.py` measures them (BENCHMARKS.md, section 8).

`tawjih calc audit` reads each discipline for what it lacks: branches with
no rule (and those whose rule sits in a part a shared link joins to it:
a request placed there finds that rule), rules with no link, the
disciplines its rules link to, and, with `--math`, the formulas that use
mathematics they do not name (a logarithm, a root, a derivative: a hint
for the person to accept). What the registry lacked was drafted by
Claude in `scripts/rule_drafts/` (the internal rate of return, the
iterative and incremental methods and stage gates, technical feasibility
and innovation evaluation, and core laws `bench/core_laws.py` did not
find), each with its links to the rules already there; such a rule says
who wrote it (`source`) and stays unverified until the person checks it.

A branch can have a knowledge card (`sci_cards.json`) in thirteen levels:
name, branch, topic, rules, concepts, definitions, properties, variables,
relations, dependencies, laws, procedures and sources. The rules, laws
and variables come from the branch's rules (each rule names its
variables with meaning and unit, and its concepts); the rest is the
card's. `tawjih sci card 02.09` shows one (`--en` in English), the
registry check reads every card, and the assistant gives the model the
definitions of the concepts its rules use. Cards are drafted by Claude
discipline by discipline (`scripts/card_drafts/`, imported with
`scripts/import_cards.py`) for the person to review; sources are
well-known books and standards only, each marked unverified. Discipline
01 to 56 are all done: 498 cards with 1290 concepts (253 of them added
to the management, economics, supply-chain, manufacturing, energy, data
and cloud disciplines, which Wikidata knows little of); all 815 rules
name their concepts, and 630 their variables (in mathematics only the
rules whose symbols name quantities). A concept's name in a request
points to its branch as a keyword does, after the registry's own words
(it never uses them up).

Software engineering (14) has five more branches, each with its card
and rules: 14.11 programming language engineering (inline caches, JIT
break-even, garbage-collection throughput), 14.12 code construction
(Halstead volume, churn, duplication), 14.13 systems programming (page
table size, context-switch overhead, struct alignment), 14.14 software
systems engineering (fan-out tail, retries) and 14.15 build systems and
developer tools (build cache, parallel build bound). And 14.16
programming languages in practice holds the languages themselves, one
sub-branch each (Python, C, C++, Go, Rust, Java, JavaScript, TypeScript,
C#, Kotlin, Swift, SQL, shell, PHP, Ruby, Dart, R, Julia, Racket), each with how Tawjih learns
it and how Tawjih builds and tests a project in it (see `tawjih lang`
below), beside a rule for choosing a language by weighted
criteria. C++, C#, .NET and R (before language, programming, script,
package) are read as words of their own. Prompt engineering, writing
instructions for language models, is 16.08.01 under large language
models (a prompt's structure, the context-window budget, few-shot
examples). All drafted by Claude for the person to review.

The registry also knows the names of terms in both languages
(`sci_terms.json`): 3259 items of Wikidata, whose data is CC0, each with
its Arabic and English label, tied to the parts whose name, keyword or
card concept carries that English label, or under whose field Wikidata
files the item (studied by, part of, subclass of): words Tawjih did not
have. `tawjih sci terms entropy` (or
`انتروبيا`, `--part 02.04` to keep one part's) shows them. A term's name
in a request is a weaker hint than the registry's own words (two words
of a term can place a request, one only helps), and an English term in
an Arabic answer is marked with its Arabic name unless the answer uses
it. `scripts/import_terms.py` writes the file from what Wikidata answers
(`--fetch --fields`, one query a minute); a term is a name, never a rule or a
fact.

### Programming languages, as Tawjih uses them: `tawjih lang`

Tawjih learns a language for itself, not as a course for the person.
What it knows of each of the 19 languages of 14.16 is data
(`tawjihlib/lang_profiles.json`): its extensions, the tools it looks
for, a check that runs no program of the file (`python -m py_compile`,
`gcc -fsyntax-only`, `node --check`, `bash -n`, `php -l`, `ruby -c` ...;
SQL in an in-memory SQLite database thrown away after), how it is run,
built, tested, formatted and linted, a project skeleton, its idioms and
pitfalls, and its tools' messages with what each means in Arabic and
English. A command is used only when its tool is on this computer:
Tawjih bundles and installs none.

    tawjih lang list | show LANG | detect [LANG ...]
    tawjih lang check FILE|REF [--lang LANG]   checked, never run
    tawjih lang run FILE [--lang LANG]          the person's
    tawjih lang new LANG NAME [--to DIR]        the person's
    tawjih lang build|test DIR --lang LANG      the person's

The assistant may list, show and detect (the person allowed it,
2026-12-21); checking, running, building, testing and writing a
skeleton touch the person's code, so they stay the person's.

Tawjih learns each language from a Tawjih project of three-faced files,
`curricula/languages`, written by `scripts/make_curriculum.py` from
`scripts/curriculum_drafts/lessons.py`: a file per language (its human
face the idioms and pitfalls, its machine face how Tawjih checks and
builds code in it) and eight lessons under it (output and variables,
functions and control flow, collections, errors, strings, records,
files, recursion and binary search), the same tasks in every language. A lesson's human face explains it in Arabic and
English, its machine face holds the task and the program (fenced; the
code face stays the Python a path runs) and two training pairs, and its
science face the language's documentation. `tawjih -p
curricula/languages dataset --source examples -o pairs.jsonl` gives the
304 pairs. `make_curriculum.py --verify` runs every lesson where its
tools are: 128 of 152 ran here and printed what they must (16 languages);
Dart, Julia and Swift had no tools here and stay unverified. All
drafted by Claude for the person to review.

### The model's limits, as Tawjih knows them: `tawjih limits`

When Tawjih builds a card from a text with a model (`card draft --ai`)
or asks the assistant's model, it holds the model to what the model can
do. `tawjih limits [MODEL]` shows them: the context its makers state for
its name (`tawjihlib/model_limits.json`: declared, not measured; an
unknown name gets the lowest limits; a local Ollama holds only its
`num_ctx`; `tawjih.assist.json` "model_limits" is the person's override)
and how well it reads Arabic (declared; `tawjih judge` measures it), and
what no model is trusted with: its arithmetic (Tawjih computes), what it
says a text says (matched against the text), what it knows past its
training or the text given, what lies past its context, and the sources
it names. So a draft's windows are no larger than the model reads, a
law whose sentence is not in the text is refused, each draft records the
limits it was made under, and the assistant's prompt and record carry
them.

The knowledge cards are an information model too. A relation between
two concepts has a type (is a, part of, has part, requires, uses,
affects, measures, is computed from, gives, the same as, contrasts with,
related to), and a concept that is a quantity has its attribute: symbol,
unit, and the scale its unit allows (ratio, interval). Both were given by
rules (`scripts/derive_card_fields.py`: the words of a relation's text;
the variables of the registry's rules, of the card's discipline or one it
depends on): 335 of 893 relations typed, 301 concepts with an attribute,
each marked `by: rules` and unverified; a person's type or attribute is
never overwritten. `sci registry --check` checks the types and scales and
shows a cycle along is-a, part-of or requires.

### Phrasing checked in code: `tawjih phrasing`

After the model writes and after the style is chosen (by the stage, the
weights or you), Tawjih checks the answer's wording in code and marks
what it finds under the answer as its own line (and in the record as
`phrasing`); it never rewrites. It counts the limits the styles' guides
already state (a structured summary in one to three sentences, a note in
three to five points, a brief answer in one or two sentences ...); it
marks words of certainty ("definitely", "بلا شك") when Tawjih computed
nothing behind them, and vague filler; and it keeps each language apart
(an English run inside an Arabic answer, or the other way). Hedging is
not refused: a claim keeps its evidence level. It adds no way of sorting
requests of its own.

    tawjih phrasing check "TEXT"|FILE [--style NAME] [--computed] [--json]
    tawjih phrasing rules                   the templates and the limits
    tawjih phrasing render RULE k=v ...     a template filled

The templates (definition, verified claim, unverified claim with its
level, comparison, refusal) are whole in each language. A verified claim
is refused unless its source is a rule of `sci_rules.json` or Tawjih's
own arithmetic, and even then it says the rule is unverified; 0 is a
value, not a missing slot.

### Before the model: the gate, the budget and the fingerprint

Three checks in code run on the envelope before any model call:

- **The deterministic gate.** A request that gives numbers and asks for
  one computed, whose rule Tawjih can compute but lacks a value the
  request does not state, is not sent to the model: Tawjih answers with
  the refusal template, naming the rule, what was given and what is
  missing (each name with its meaning and unit from the rule's
  variables). On a computer that runs its model on the CPU this saves a
  whole call, and the model cannot invent the missing number. A request
  where Tawjih read no value at all is left to the model, which may read
  what Tawjih could not. `tawjih assist --no-gate` lets the model answer.
- **The budget.** The request's droppable blocks (the person's linked
  rules, the concepts' definitions, the order of work, the place's rules,
  the cards) may take `TAWJIH_ASSIST_BUDGET` characters (or
  `tawjih.assist.json` `"budget"`; 6000 by default; 0 never drops); past
  it the least needed go first, in that order, and the record says which
  (`dropped`). Tawjih's computed numbers, the style, the language, the
  elements and the control reports are never dropped.
- **The fingerprint.** The record keeps the sha256 of what the model was
  given (`input_sha256`): two runs with the same mark had the same input.

### A measured judge, testing Tawjih AI: `tawjih judge`

A model can grade answers fast, but it has known faults: it favors the
first of two answers, longer answers, and its own. So Tawjih **measures the
judge before you lean on it**, and keeps every verdict unverified (never a
label for the weights, evidence on a card, or a dataset row).

| | Command |
|---|---|
| Tawjih's assistant answers, the judge grades | `judge run bench/judge_questions.json --tawjih --judge MODEL` |
| Grade answers you have, or compare two | `judge run FILE --judge MODEL` |
| Your own verdicts on a sample | `judge label NAME q01=pass q02=fail` |
| The report: text, Arabic, Markdown, one page | `judge show NAME [--arabic] [--html report.html]` |

While it runs, a line per question shows its number, the time, and how
long the answer and the grading took; the run is kept after each one. A
busy judge leaves that question without a verdict and the run goes on;
the same command with `--resume` tries those again, without asking
Tawjih to answer twice. The
report gives the judge's agreement with your labels (with a 95%
interval and Cohen's kappa), how often it changed its mind when two answers
were swapped, whether it passes failed long answers more than short ones,
and its agreement on its own model's answers apart. It says the judge may be
used to sort items like these only at kappa 0.6 or more on 30 labels or
more; otherwise "trust not established".

## Reading, writing, search and reasoning

- **Replies in the expected shape.** When Tawjih asks a model for JSON (the
  built-in assistant's calls, `study --ai`), it asks the provider to hold
  the reply to that shape: Ollama's `format`, and with
  `provider set NAME --structured on` an OpenAI-style server's
  `response_format` (vLLM and SGLang hold it with XGrammar). The answer is
  still checked when it comes back. A local Qwen3 through Ollama is the
  intended pair: `provider add qwen --kind ollama --model qwen3:8b`.
- **Search by words and meaning.** `index --model bge-m3` (through
  Ollama) now indexes the deposited books too; `search --hybrid` and
  `query` fuse BM25 with the embeddings by rank. BM25 itself now reads
  Arabic evenly (no diacritics or tatweel, one alef, the article off).
- **Reading PDF and Word.** `deposit` reads them with Docling, formulas as
  LaTeX, when it is installed.
- **Reasoning.** `study solve --for X --given a=1 b=2` goes from the
  given values through the paper's laws to X, step by step; with SymPy a
  law is solved for whichever symbol is missing, laws that say the same
  are found, and an example's missing value is worked out.
- **Private stays here.** `index` leaves out files tagged private when the
  embedder is not on this computer, and the policy's `allow_network`
  applies to embedders as it does to models.
- **Memory and long conversations**: see the table above.

## Outside this computer, and commands side by side

- **Research** (`tawjih-ai.py research web|papers|fetch|cite`) and **MCP
  servers** (`tawjih-ai.py mcpc list|tools|call`) work only after a person
  allows them in the project's policy:
  `tawjih-ai.py policy set --allow-web true --yes` and
  `tawjih-ai.py policy set --allow-mcp true --yes`. Every lookup is
  recorded with its sources in `history/research/`, and a query carrying
  text of a file tagged `private` is refused before it is sent. The
  assistant uses them through its one tool, so MCP reaches A0 Lite through
  Tawjih's name.
- **Tasks:** `tawjih-ai.py task add|list|done ...`.
- **Commands.** Inside A0 Lite, Tawjih's commands are `/tree`, `/task`,
  `/research` ..., and `/tawjih ANY` (`/t`); A0 Lite's own are
  `tawjih-ai.py a0 goal ...`, `a0 model`, `a0 transcript`. Names both have
  (`init`, `provider`, `pause`, `resume`, `compact`, `new`) are kept
  apart, not merged: `/t-init` is Tawjih's inside A0 Lite, `a0 init` is A0
  Lite's in Tawjih.

## Updating

```
python update.py check            # both parts, and whether they fit
python update.py a0lite           # the newest Agent Zero Lite from PyPI
python update.py a0lite 0.13.0    # ... or one version
python update.py tawjih v0.22.0   # a newer Tawjih, in a folder of its own
```

Each replaces only its own folder, and keeps the old one if the new one does
not fit (for example, if A0 Lite changes the plugin interface Tawjih uses).
`VERSIONS.json` says what is here.

## What was tested

CI runs on Linux, macOS and Windows. Tawjih's own tests run on Linux and
Windows, where Tawjih is supported; on macOS only the assistant's tests
(and the A0 Lite end-to-end test) run, because several of Tawjih's tests
read Linux system files or wait on local servers that macOS runners do
not serve in time. Tawjih itself is not verified on macOS.


A second CI job installs the optional libraries (SymPy, NetworkX,
Pydantic, NLTK) and runs the tests again, so the paths that use them are
tested too, and checks the code with pyflakes.

Tawjih AI's own tests (783: the study skills, answer styles, saved
answers, the research list and web search across engines, standing rules,
privacy of the index, the DOX, where a request sits and its elements, the
control layer, concept cards, their drafts and the training pairs made
from them); Tawjih 0.20.0's own tests; `update.py check`; `COMMANDS.md` against
the programs; Agent Zero Lite 0.12.0 from this folder against a stand-in
model server (`tests/smoke_a0lite.py`): its only tool was `tawjih`, `tree`
ran, `run` was refused. Not yet tested with a real model, nor Docling,
spaCy, Stanza, CAMeL Tools, Transformers, XGrammar or TranX themselves:
their parts are tested with stand-ins. [Benchmarks](BENCHMARKS.md) has the
numbers, and a harness for a real model.

## License

Tawjih and the joining files: CC BY-NC-SA 4.0 ([LICENSE](LICENSE)). Agent
Zero Lite: MIT ([a0lite/LICENSE](a0lite/LICENSE)). See [NOTICE.md](NOTICE.md).
