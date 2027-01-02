# Finland, the administrative courts (hallinto-oikeudet): case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Decisions of the administrative courts (hallinto-oikeudet) (Finland) in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The decisions of the administrative courts (hallinto-oikeudet) (Finland) as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of Finland, the administrative courts (hallinto-oikeudet), which global-law reads at `finland/national/hallinto-oikeudet/caselaw/`.

**What is in it now:** 4,258 decisions of 2 courts or court divisions, from 12 March 1981 to 4 November 2026.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`decisions`](decisions) | Hallinto-oikeudet | 4,257 |
| [`decisions/undated`](decisions/undated) | Undated | 1 |

Each file has front matter with the court, the date, the number and the source, then the decision: `decisions/2000/2000/Kouvolan-HAO-11.10.2000-688.md` is one of them.

The text is in Finnish. No translation is made.

## About this collection

_This section was written when the collection was first built, and is kept as it was. Where a count or a last day in it differs from the table above, the table is right: it is counted from the repository as it stands._

Every decision of the administrative courts (hallinto-oikeudet) published on finlex.fi, as a git history: one file per decision, one commit per decision,
dated the day it was given. 4,255 decisions from 1981-03-12 to 2026-11-07.

### Source and licence

Source: Finlex (www.finlex.fi), Ministry of Justice of Finland; Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/; retrieved 2026-11-07.

The decisions are published by Finlex, the Ministry of Justice of Finland's public legal information service, under the
Creative Commons Attribution 4.0 International licence (https://creativecommons.org/licenses/by/4.0/). Changes made here:
each decision page converted to Markdown (Finnish text, and the Swedish text where published), dated by its decision day;
links to the law added in `judgments/`. The material may not be used in ways that infringe or endanger the protection of
personal data (Finlex's own condition).

### Commands made for this repository

| Question | Command |
|---|---|
| A decision | `cat decisions/<kind>/<year>/<identifier>.md` |
| By identifier, ECLI or diary number | `grep -i 'KKO:2023:8' decision-index.tsv` |
| Decisions given in a window | `git log --since=2024-03-01 --until=2024-03-31 --format='%ad %an' --date=short` |
| Decisions applying TSL 7 luku 3 § | `cat judgments/finland/national/acts/tyosopimuslaki/luku-07-pykala-003.jsonl` |
| Who wrote a line? | `git blame decisions/...`: each line is credited to the decision (court and identifier) |

### Dates and authors
The commit date is the day the decision was given, at noon Helsinki (`In-force:` and `Decided:`). The author is the court
and the decision's identifier, at an address that cannot exist. These are court rulings, not laws: every commit is
`Kind: court`.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:decisions/2000/2000/Kouvolan-HAO-11.10.2000-688.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- decisions/2000/2000/Kouvolan-HAO-11.10.2000-688.md` |
| Every decision of 2000 | `git log --grep="^In-force: 2000" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "määrätä" -- decisions/2000/2000` |
| Everything held from one court | `git ls-files decisions` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add finland/national/hallinto-oikeudet/caselaw
python3 tools/law.py show 2026-12-31 finland/national/hallinto-oikeudet/caselaw/decisions/2000/2000/Kouvolan-HAO-11.10.2000-688.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `In-force:` trailer.

- No decision here is older than 1970, the first year git can store.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”; each file names its own in its front matter.

## Licence

See [`LICENSE`](LICENSE). 

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
