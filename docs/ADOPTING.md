# Add Customs to your agent repository

Customs checks pull requests for content that could steer an agent against the person using it: hidden instructions, commands that send data out, and settings that remove approval prompts. It also flags changes to review controls for a Code Owner. The scanner uses local rules and is licensed under MIT. The GitHub job fetches the pinned code and the contribution before scanning.

This guide takes about ten minutes. Start with an optional **report-only** rollout. Customs publishes a GitHub check and, where applicable, source annotations. A check can be red during the rollout. GitHub enforces the repository's existing merge rules and required checks.

## Step 1: add one file

Create `.github/workflows/customs.yml` in your repository. Copy the current version of this file from the **"Add Customs to a SAAF repository"** section of the [Customs README](https://github.com/SAAF-Project/customs#readme), so you get the latest pinned versions. At the time of writing it looks like this:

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
```

Keep both pins as full commit hashes so the workflow and scanner use reviewed revisions. Customs loads its settings and exceptions from the pull request's base revision. Keep changes to the caller workflow under repository review.

Open this as an ordinary pull request. If your repository already has a Customs job, compare its coverage and pins before adding another.

This first pull request changes only a workflow file, which Customs does not inspect. Expect a red check with the result NOT ASSESSED and a review note (CUS-G1) about the workflow change. That is the expected result, and it does not stop the merge unless Customs is already a required check.

## Step 2: read the result

When the workflow runs on a pull request, a completed scan reports one of these results:

| Result | Meaning |
|---|---|
| CLEARED | It inspected the files and found nothing that blocks. |
| BLOCKED | A finding reached the blocking threshold, which defaults to High. The check explains what and where. |
| NOT ASSESSED | It could not inspect what it should have. This is never shown as a pass. |
| NOTHING INSPECTED | The contribution had no added or modified content to inspect, or `allow-empty` allowed a scan with no selected files. The check can succeed with zero coverage. |

Findings below the blocking threshold remain visible for review. Check failures before the scan starts may have a workflow error instead of a scan result.

### Changes to workflows and other review controls

Customs adds a review annotation when a pull request changes its own code, settings or exceptions, or a GitHub Actions workflow. The repository's GitHub rules determine whether Code Owner approval is required.

A pull request that adds or modifies only a workflow can report **NOT ASSESSED** with the default settings when the scan selects zero files. The check output reports the inspected file count separately from the review annotation.

## If your code holds no prompts

By default, a pull request that adds or modifies only out-of-scope code reports NOT ASSESSED and shows a red check. If your repository keeps its prompts, skills and agent settings in files matched by its scan patterns, such as Markdown, `.prompt` files or `agent.yaml`, and its code holds no prompts, add this to the `with:` block:

```yaml
      allow-empty: true
```

Name the check for what it covers, for example "Customs (manifests and docs)", so a green check is not read as covering the code. If any code in your repository builds or holds a prompt, leave `allow-empty` off and add those files to `extra_include` in `customs.toml`.

## If your repository has an agent.yaml

Customs adds a review note for changes to `agent.yaml`, which can contain your Living Map mandate. The note appears in check output. GitHub's code-owner review settings determine whether a maintainer must approve the change.

## When a finding is legitimate

Keep the blocking threshold. Submit the exception for review in `.customs-allowlist.toml` with a justification, an approver and an expiry date. Customs reads exceptions from the base revision. The report keeps the finding and justification visible, and expired exceptions no longer apply.

## Run it on your own machine

Use Python 3.11 or later and the same pinned scanner revision as CI. From your repository, point to the scanner in its separate checkout and use the pull request's actual base commit:

```
python3 -I /path/to/customs-checkout/customs/customs.py --changed-since BASE_SHA
```

This selects files from the merge base to committed `HEAD`. GitHub checks the pull request's merge commit. Use that same commit to reproduce the CI scan locally. Add `--allow-empty` only if the caller sets `allow-empty: true`, so the local scan uses the same policy for an empty selection. To inspect uncommitted files, run a working-tree scan without `--changed-since`.

## Later: making it required

Once the results look right for your repository, you can make Customs a required check in branch protection and add code owners for the control files. The README's "Protecting the guard" section explains how. Whether to require it across SAAF is a separate decision for the maintainers.

## Help

Questions about adopting Customs: ask the maintainers, Anja Nell and Tony Barratt. A hidden instruction that Customs fails to catch is a security bug: report it through the [SAAF security policy](https://github.com/SAAF-Project/.github/blob/main/SECURITY.md), not a public issue.
