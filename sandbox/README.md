# Sandbox (in progress, needs clarification, or blocked)

This folder holds **ProteomeXchange (or related) accessions that should not be used as
finished annotations yet**. That is more than work in progress:

| Situation | Examples | `reason` codes |
|---|---|---|
| **Work in progress** | a draft or empty placeholder, a file that fails `parse_sdrf validate-sdrf`, a draft waiting for review | `validation-error`, `review-pending`, `failed-review` |
| **Needs clarification** | no source says which sample a run or label channel belongs to, a required value has no source, sources contradict each other, a source could not be read | `no-sample-map`, `no-channel-map`, `replicates-unknown`, `metadata-missing`, `contradicting-evidence`, `source-inaccessible` |
| **Problem with the deposit or the format** | data files are missing, the study is annotated under another accession, the deposit is not MS proteomics, SDRF cannot express the design | `files-missing`, `duplicate`, `not-ms-proteomics`, `spec-limitation` |

Passing `parse_sdrf validate-sdrf` is necessary for `datasets/`, but not sufficient: the
validator checks the format, not whether the values are true. A file that validates but
rests on guesses belongs here until the open question is settled.

## Rules

- **`datasets/`** — Only SDRF files that pass CI validation and have no open blocker.
- **`sandbox/`** — Everything in the table above. Fix the SDRF or settle the question
  here, validate locally, then **promote** the accession folder into `datasets/` in a
  dedicated pull request.
- **From `datasets/` back to `sandbox/`** — When a published annotation turns out to have
  such a problem, move the folder here and add `blockers`. Correct single wrong values in
  place instead; do not move a dataset for them.
- **A value that is only unknown is no blocker.** Write `not available` and keep the file
  in `datasets/`, unless the value is needed to tell the samples or runs apart.
- **Only part of the runs is affected?** If the rest is complete on its own, split the
  SDRF along a real boundary (material, organism, sub-experiment). The supported part
  stays in `datasets/`, the rest goes here. Do not separate controls or blanks from the
  runs they belong to.
- **Some folders stay for good.** An entry such as `not-ms-proteomics` or `duplicate`
  (`unblock_by: nobody`) records the decision, so that nobody annotates the deposit again.

## Layout

Use the same folder pattern as `datasets/`:

`sandbox/{ACCESSION}/{ACCESSION}.sdrf.tsv` (and additional `.sdrf.tsv` files in that
folder if needed).

## Why a dataset is here

The reasons are in `blockers` in the evidence manifest, `<stem>.evidence.json` (`{ACCESSION}.evidence.json`
when there is no SDRF yet). Each entry has a fixed `reason` code, a `detail`, and `unblock` / `unblock_by`:
what would resolve it and who can. The codes are listed in sdrf-skills under
[Blocked datasets](https://github.com/bigbio/sdrf-skills/blob/main/skills/sdrf-annotate/references/gather-context.md#blocked-datasets).
A `BLOCKED.md` next to it may hold the longer explanation. CI checks this for every new folder.

```bash
sdrf-tools blockers sandbox/ --reason no-channel-map
```

## CI

GitHub Actions **does not** require `sandbox/**/*.sdrf.tsv` to pass validation. It
only validates SDRF files under `datasets/`; a new folder here needs `blockers` (above). Pushes that touch only `sandbox/`
still trigger the workflow so the job can validate `datasets/` when both areas
change in one PR.

## Promoting a sandbox accession to `datasets/`

Remove `blockers` from the evidence manifest first: the provenance check rejects a manifest that still has it.

When a sandbox SDRF finally passes validation, move it with `git mv` so history
follows the file:

```bash
# 1. Validate locally
pip install git+https://github.com/bigbio/sdrf-pipelines@main
parse_sdrf validate-sdrf --sdrf_file sandbox/{ACC}/{ACC}.sdrf.tsv

# 2. Move and commit
git mv sandbox/{ACC} datasets/{ACC}
git commit -m "Promote {ACC} from sandbox/ to datasets/."

# 3. Push and open a PR
git push -u origin promote/{ACC}
```

Keep the diff scoped to the rename plus any small fixes made in the same pass.
CI will then validate the file on the canonical path. Merge once the `validate`
job is green.
