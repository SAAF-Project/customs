# Add Customs to your agent repository

Customs checks every pull request to your repository for content that could steer an agent against the person using it: hidden instructions, commands that send data out, settings that remove approval prompts, and changes to the controls themselves. It uses no AI model, makes no network calls, and is free to use (MIT licence).

This guide takes about ten minutes. You start with Customs **reporting only**: it comments on pull requests, and nothing is blocked until you decide to make it a required check.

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

Keep both pins as full commit hashes. Do not change them to a tag or `main`: the pin is what stops a contribution from weakening the check that inspects it.

Open this as an ordinary pull request. It is the only change you need.

## Step 2: read the result

Customs runs on every pull request and shows one of four results:

| Result | Meaning |
|---|---|
| CLEARED | It inspected the files and found nothing that blocks. |
| BLOCKED | It found something rated High and explains what and where, in plain English. |
| NOT ASSESSED | It could not inspect what it should have. This is never shown as a pass. |
| NOTHING INSPECTED | The pull request changed no file Customs inspects (only appears when `allow-empty` is on). It is not evidence that anything is safe. |

Findings below High are listed for the reviewer and do not block. Findings are also annotated on the changed lines in the pull request.

## If your code holds no prompts

By default, a pull request that changes only code Customs does not inspect shows NOT ASSESSED and a red check. If your repository keeps its prompts, skills and agent settings in Markdown, `.prompt` files or manifests, and its code holds no prompts at all, add this to the `with:` block:

```yaml
      allow-empty: true
```

Name the check for what it covers, for example "Customs (manifests and docs)", so a green check is not read as covering the code. If any code in your repository builds or holds a prompt, leave `allow-empty` off and add those files to `extra_include` in `customs.toml`.

## If your repository has an agent.yaml

Customs reports any change to `agent.yaml` (your mandate for the Living Map) to the code owner, so a mandate cannot change without a person seeing it. This is a review note, not a block.

## When a finding is legitimate

Do not lower the threshold. Record the exception in `.customs-allowlist.toml` with a justification, an approver and an expiry date. Customs keeps the finding in the report with that justification, and stops applying the exception once it expires.

## Run it on your own machine

Needs Python 3.11 or later. Nothing to install. Copy the `customs/` folder from the Customs repository, then:

```
python3 customs/customs.py --changed-since main
```

## Later: making it required

Once the results look right for your repository, you can make Customs a required check in branch protection and add code owners for the control files. The README's "Protecting the guard" section explains how. Whether to require it across SAAF is a separate decision for the maintainers.

## Help

Questions about adopting Customs: ask the maintainers, Anja Nell and Tony Barratt. A hidden instruction that Customs fails to catch is a security bug: report it through the [SAAF security policy](https://github.com/SAAF-Project/.github/blob/main/SECURITY.md), not a public issue.
