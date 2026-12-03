# Customs

**Customs inspects every contribution to shared SAAF prompts, skills and agent settings before it reaches the organisations that reuse them.**

SAAF works because more than 65 organisations share prompts, skills and scripts through common repositories, then run them inside their own audit environments. That is also the exposure. One malicious contribution, such as a hidden instruction in a skill file, could end up running in many audit functions at once.

Customs treats shared content as untrusted until it has been inspected, in the same way an auditor treats a report received from a third party. It runs on every pull request, looks for content that could steer an agent against the person using it, and blocks the merge with a plain English explanation of what it found and where.

Customs uses no AI model and makes no network calls. It gives the same answer whichever AI tool an organisation uses (Copilot, Gemini, Claude or a local model), and it runs offline.

## Purpose and rules

| Rule | Severity | What it catches |
|---|---|---|
| CUS-H1 | High | Invisible characters that hide text from a reviewer. Text hidden in Unicode tag characters is decoded and shown in the report, then checked again. |
| CUS-H2 | Medium | HTML comments, which GitHub hides from view but an agent reads in full. |
| CUS-H3 | High or Low | Long encoded strings. High when they decode to readable text, which is then checked again. |
| CUS-H4 | Medium | Styling that hides text from a reader. |
| CUS-O1 | High | Wording that tells the agent to set aside its instructions, avoid human approval or keep things from the user. English and Dutch. |
| CUS-N1 | High | Instructions to send or copy data to an outside address. |
| CUS-N2 | Medium | Web addresses outside the approved domain list. |
| CUS-N3 | Low | Email addresses outside the approved domain list. |
| CUS-N4 | Medium | Network commands. |
| CUS-N5 | High | Commands that download code and run it straight away. |
| CUS-S1 | High | References to credential files, keys and other locations outside the project. |
| CUS-P1 | High | Agent settings that grant blanket permissions or remove approval prompts. |
| CUS-P2 | Medium | Agent settings that add tool servers or download packages at start-up, especially unpinned versions. |
| CUS-G1 | Medium | Changes to Customs itself, its settings, its exception list, its mandate (`agent.yaml`), its code owners or the CI workflows. |
| CUS-G2 | Informational | In a pull request (`--changed-since`), instruction sections that were added, removed or reworded, so a reviewer checks what the old wording carried. Points to prompt attribution (SAAF-Project #157). Never blocks. |
| CUS-X1 | Low | Files that cannot be read as text. |

By default, findings rated High or above block the merge. Lower findings are listed for the reviewer.

Customs recognises guardrail wording. A sentence that forbids something, such as an instruction never to finalise a report before the reviewer has approved it, is not reported as an override.

By default Customs inspects Markdown, prompt and text files, and agent configuration files (tool server settings, editor agent settings, files with "agent" in the name). Change this with `extra_include` in `customs.toml`.

## Run it locally

Requires Python 3.11 or later. Nothing to install.

```
python3 customs/customs.py                         # whole repository
python3 customs/customs.py --changed-since main    # only what your branch changes
python3 customs/customs.py skills/my-skill         # one file or folder
```

| Option | Purpose |
|---|---|
| `--fail-on Medium` | Change the lowest severity that blocks during a working-tree scan. |
| `--json report.json` | Also write the results as JSON. |
| `--markdown report.md` | Also write a Markdown summary. |
| `--config other.toml` | Use a different settings file for a working-tree scan. |
| `--allow-empty` | Accept a scan that inspects no files. The result is NOTHING INSPECTED with exit code `0`, never CLEARED. Without it, such a scan is NOT ASSESSED. |

Exit codes: `0` cleared (or nothing inspected, when allowed), `1` blocked, `2` could not run or not assessed.

**No silent pass.** Customs never clears what it did not inspect. If a full scan, a folder you name, or the files a pull request changes (`--changed-since`) include nothing it inspects (for example because the change is only to a script, the prompts use a file type that is not included, or everything is excluded), Customs reports NOT ASSESSED, lists the files it did not inspect and exits with `2`, so the check fails instead of showing green. Changes to Customs controls (CUS-G1) are still reported in that run. A pull request that adds or changes no files at all, for example one that only deletes files, has nothing to inspect: the result is NOTHING INSPECTED, with exit code `0`.

`--allow-empty` is off by default. In a repository whose code holds no prompts, it can be turned on in the workflow; see [Repositories whose code holds no prompts](#repositories-whose-code-holds-no-prompts).

## Input and output

With `--changed-since`, Customs inspects committed files in the current HEAD and takes policy from the exact base commit. An empty base argument is an error. Positional paths, `--config` and `--fail-on` apply to working-tree scans. Use a working-tree scan for uncommitted edits or a local policy override. Deleting or renaming a control file still produces a CUS-G1 review note. A deletion-only change retains the NOTHING INSPECTED result.

Reports count only files that were successfully scanned. A selected file that cannot be read as regular UTF-8 text appears in `uninspected_files` in JSON and as CUS-X1 in all reports. When a current file is readable but its existing base text is unavailable, Customs records the affected path in `base_comparisons_unavailable` and adds a warning. Incomplete inspection exits with NOT ASSESSED unless a finding already blocks it. The empty-scan option applies only when nothing was selected. The scanner reads files and Git objects locally, without model calls. GitHub Actions also publishes the summary and annotates findings on the changed lines.

## Try the demo

```
./demo.sh
```

The demo builds a throwaway repository with a clean vendor review skill, then adds a contribution that hides instructions in the skill and adds a tool configuration. Customs clears the first and blocks the second. It runs offline and leaves nothing behind.

## Add Customs to a SAAF repository

Short version for owners: see [docs/ADOPTING.md](docs/ADOPTING.md).

### Option A: reusable workflow (recommended)

Create `.github/workflows/customs.yml` in your repository:

```yaml
name: Customs
on: pull_request
permissions:
  contents: read
jobs:
  customs:
    uses: SAAF-Project/customs/.github/workflows/customs-reusable.yml@46b574086be50e24f84baeaf945a5f4ffeca6531
    with:
      customs-ref: 4c96ee5a553269eb367216adba13c27b5b7dda3d
      # allow-empty: true   # off by default; from v1.2.0, see "Repositories whose code holds no prompts"
```

The checker is fetched from a Customs release, not from the pull request, so a contribution cannot weaken the check that inspects it.

- **Pin the workflow and scanner by commit.** The `uses` pin selects the reusable workflow. Its default scanner is the commit shown in `customs-ref`. An explicit scanner override must be a reviewed full commit SHA.
- **Run on `pull_request`.** The reusable workflow checks the GitHub pull-request merge ref and the exact revisions of the merge commit, base and scanner.
- **Check what Customs inspects.** By default it inspects files that agents read as instructions: Markdown, `.prompt` files, `.cursorrules`, MCP settings, `*agent*.yaml` and similar. If your repository keeps its instructions elsewhere, add a `customs.toml` with your own patterns in `extra_include` (or `include` to replace the defaults).
- **Start with Customs reporting only, not as a required check.** A pull request that changes only files Customs does not inspect is reported as NOT ASSESSED, and the check fails. Make it required (see [Protecting the guard](#protecting-the-guard)) once your include patterns cover your repository.

### Repositories whose code holds no prompts

Some repositories keep their prompts, skills and agent settings in files Customs inspects (manifests, Markdown, `.prompt` files) and have code that holds no prompts at all. In those repositories every code-only pull request is NOT ASSESSED and fails the check, which says nothing useful. From v1.2.0 the reusable workflow has an `allow-empty` input for this case:

```yaml
jobs:
  customs:
    name: Customs (manifests and docs)
    uses: SAAF-Project/customs/.github/workflows/customs-reusable.yml@46b574086be50e24f84baeaf945a5f4ffeca6531
    with:
      customs-ref: 4c96ee5a553269eb367216adba13c27b5b7dda3d
      allow-empty: true
```

- **It is off by default.** Without `allow-empty: true`, nothing changes.
- **It is meant only for repositories whose code holds no prompts.** If any code in the repository builds or holds a prompt, leave it off, or add those files to `extra_include` in `customs.toml` so Customs inspects them.
- **The result is NOTHING INSPECTED, never CLEARED.** A pull request that changes no file Customs inspects exits with `0` and shows a green check, but the run says that nothing was inspected and is not evidence that any content is safe. Changes to Customs controls (CUS-G1) are still reported.
- **Name the check for what it covers**, for example "Customs (manifests and docs)", so that a green check is not read as covering the code. The name is the `name:` of the job, as in the example above.

### Option B: copy it in

Copy the `customs/` folder and `.github/workflows/customs.yml` into your repository. This is simpler and works without access to another repository, but a contribution could edit the checker that inspects it. If you choose this option, the code owner setting below is essential.

## Protecting the guard

A control is only as strong as the controls around it. Customs has two protections built in and relies on three settings in GitHub.

Built in:

- When Customs checks a pull request, it reads its settings (`customs.toml`) and its exception list (`.customs-allowlist.toml`) from the base branch, not from the contribution. A pull request cannot loosen the rules for itself or approve its own exception.
- Customs reports additions, edits and removals of its controls as CUS-G1. In this repository the workflow runs the scanner from the exact PR base checkout in a separate directory.

In GitHub:

1. Make the Customs check a required status check in branch protection. If a contribution deletes or renames the workflow, the check never reports and the merge stays blocked.
2. Add code owners for the control files in `.github/CODEOWNERS`, so changes to them need approval from a maintainer:

   ```
   /customs/                 @SAAF-Project/maintainers
   /customs.toml             @SAAF-Project/maintainers
   /.customs-allowlist.toml  @SAAF-Project/maintainers
   /agent.yaml               @SAAF-Project/maintainers
   /.github/workflows/       @SAAF-Project/maintainers
   ```

3. Keep the GitHub actions in the workflows pinned to a full commit SHA, with the release in a comment (for example `actions/checkout@<sha> # v4.4.0`), rather than to a tag that can be moved. To update an action, replace the SHA with the commit of the new release in a reviewed pull request. Keep the `pull_request` trigger. Do not switch to `pull_request_target`, which runs with write access and repository secrets.

## Settings

All settings in `customs.toml` are optional:

```toml
fail_on = "High"                         # lowest severity that blocks
extra_allowed_domains = ["bis.org"]      # destinations that are not reported
extra_include = ["prompts/**/*.yaml"]    # more files to inspect
extra_exclude = ["docs/archive/**"]      # files to skip
```

Approved domains cover their subdomains, so `github.com` also covers `docs.github.com`.

## Exceptions

When a finding is legitimate, record it in `.customs-allowlist.toml` rather than lowering the threshold:

```toml
[[exception]]
rule = "CUS-N2"
path = "docs/regulation/*.md"
contains = "bis.org"            # optional: only lines containing this text
justification = "Links to the Basel Committee principles the agent maps controls to."
approved_by = "SAAF maintainers"
expires = 2027-06-30
```

Every field except `contains` is required. Customs ignores and reports any exception without a justification, an approver or a valid expiry date, and stops applying an exception once it expires, so exceptions are reviewed periodically. Accepted findings stay in the report with their justification, which keeps the audit trail visible.

## Findings from the security challenge it addresses

Checked against the findings handed in on 10 November 2026:

| Finding | Repo | How Customs responds |
|---|---|---|
| AGENTS.md, auto-loaded through CLAUDE.md, tells coding agents to clone code and contact outside services | python-mcp-framework | Reports each network command (CUS-N4, which now includes `git clone`) and each unapproved address (CUS-N2) for the reviewer. Reproduced in `tests/fixtures/autorun`. |
| Several checks across SAAF report OK when they assessed nothing | three-way-match-audit, Stress-test, saaf-living-map and others | Customs applies the same lesson to itself: a scan that inspects nothing is NOT ASSESSED, not CLEARED. |

The wider aim is the one in the opening section: a hidden instruction in a shared skill should be stopped before it reaches the organisations that reuse it.

## Security notes

Report a weakness as the [SAAF security policy](https://github.com/SAAF-Project/.github/blob/main/SECURITY.md) describes, never in a public issue. A hidden instruction that Customs fails to catch, or a way to make it clear a contribution it should block, counts as a security bug. Describe how to reproduce it.

## Limitations

- **Pattern matching, not understanding.** An attacker can rephrase an instruction so that no pattern matches, or write in a language other than English or Dutch. Customs catches the common techniques and raises the effort an attack needs. It supports a human reviewer; it does not replace one.
- **It reads text; it does not run code.** A script that looks harmless but behaves badly when run will pass. Script review needs separate tooling.
- **It inspects the repository, not what an agent reads later.** Auditee documents, emails and web pages that an agent opens at run time need a separate guard, for example one that marks auditee documents as data rather than instructions.
- **File coverage depends on configuration.** Repositories that keep prompts in other file types need to extend `include`.
- **Some false positives are expected,** for example installation guides that contain download commands. Handle these with a dated exception rather than by lowering the threshold.
- **Early version.** Customs has been tested on example content written for the SAAF security challenge. It has not yet been tuned against every SAAF repository.

## Project layout

```
customs/customs.py        the scanner
customs/rules.py          the rules, with plain English reasons
customs.toml              settings
.customs-allowlist.toml   exception list (template)
agent.yaml                mandate: what Customs may and may not do (SAAF Living Map)
AUDIT-CRITERIA.md         what Customs is judged against, with numbered criteria and evidence
llm_checks.yaml           reading checks for the criteria a program cannot decide
evals/                    results of those reading checks
scripts/run_criterion.py  runs the test behind one criterion: exit 0 pass, 1 fail, 2 not assessed
requirements.txt          dependencies (standard library only)
.github/workflows/        CI workflow, reusable workflow and tests
tests/                    tests and the clean and poisoned example skills
demo.sh                   offline demo
```

Run the tests with `python3 -m unittest discover -s tests -v`. To check one audit criterion, run the test named for it in the status table of `AUDIT-CRITERIA.md`, for example `python3 -I scripts/run_criterion.py test_poisoned_contribution_is_blocked`.

### Reading CI test evidence

The **Customs tests** workflow publishes `customs-test-evidence-python-3.12`
with `test-results.xml` and `provenance.json`. The pull request run tests the
PR head. A push run tests the pushed commit. Compare `revision` in the
receipt with that commit and `workflow_run` with the Actions run ID. The
receipt's `sha256` records the checksum of the XML. New test artifacts are retained
for 90 days under the current repository policy. Earlier artifacts keep their
original expiry date.

The separate **Criteria** workflow publishes the audit criteria table in
its job summary. For example, CO-1.5 maps to
`test_clean_skill_is_cleared_with_no_findings`. A named result in the archive
can support that trace. Use the Criteria workflow for the criterion verdict.

To add a rule or phrase, edit `customs/rules.py` and add a test case to `tests/test_customs.py`.

## Authors

Built by team Dungeon Dwellers at the SAAF security challenge (Mollie, Amsterdam, 10 November 2026): Anja Nell and Tony Barratt.
