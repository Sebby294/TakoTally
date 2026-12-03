# Laboratory Worksheet 10 Evidence

> Repository status checked on 2026-12-03. LW10 is outdated; this is a factual repository snapshot, not release sign-off for the Working Software Package.

## Minimum requirements checklist

| Requirement | Status | Evidence / notes |
|---|---|---|
| README with project summary, setup, run instructions, and structure | Present; release details pending | `README.md` documents the project and setup. Additional version, test, team, and final-release details are currently uncommitted. |
| Appropriate project tooling | Present | Static HTML, CSS, and JavaScript with Supabase SQL migrations and a TypeScript Edge Function; no frontend build step or package manager. |
| Meaningful commit history | Present | Git history is retained. Per-member contribution attribution has not been verified. |
| Feature branches and pull requests | Present | PR #1 and PR #2 are merged; PR #3 (`lw10-documentation`) is open as a draft. |
| Team Style Guide | Present; review pending | `STYLE_GUIDE.md` is included in PR #3. No independent review is recorded. |
| Peer review | Incomplete | The PR #1 checklist was a self-review by its author, not an independent peer review. PR #3 has no submitted reviews. |
| Function documentation | Partial | PR #3 adds JSDoc to seven functions in `js/script.js`; this is not complete function/class documentation. |
| Exclusion of prohibited files | Incomplete | `.gitignore` adds an ignore pattern, but that does not remove a file already tracked on `main`. The prohibited file is not deleted by PR #3. |

## Team roster

| Team member | Role | GitHub username |
|---|---|---|
| Patigayon, Shobe P. | Project Leader | Not confirmed |
| Segalle, Sandee Chel G. | System Designer | Not confirmed |
| Cagay, Maria Abigail P. | System Designer | Not confirmed |
| Sebastian, Lance Anthony | System Developer | `Sebby294` |

Individual commit counts and contribution summaries are not included because the available Git history does not reliably attribute every contribution to these four members. Confirm them with the team rather than infer them.

## Pull request log

| PR | Branch | Status |
|---|---|---|
| [#1](https://github.com/Sebby294/TakoTally/pull/1) — Update README with project details and setup instructions | `updated-readme` | Merged |
| [#2](https://github.com/Sebby294/TakoTally/pull/2) — Create CONTRIBUTING.md with contribution guidelines | `Sebby294-patch-1` | Merged |
| [#3](https://github.com/Sebby294/TakoTally/pull/3) — Review the LW11-tested software and documentation changes | `lw10-documentation` | Open draft; review and merge pending |

## Outstanding items

- Obtain an independent teammate review; the existing PR #1 self-review does not satisfy this.
- Confirm each member's GitHub username, commit count, and contribution summary before completing attribution.
- Remove the prohibited tracked file from the release tree. An ignore rule alone is insufficient.
- Reassess which LW10 artifacts are still required; LW10 is outdated and this evidence is not the final software package.
