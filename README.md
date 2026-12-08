# fluxpinel-watch

This repository watches the Fluxpinel job of [matz/spinel](https://github.com/matz/spinel).

Fluxpinel is the interpreter in the directory `fluxpinel/` of Spinel.
The Fluxpinel job runs the checks of Fluxpinel on each push to the master of Spinel.
A failed check does not fail the run on a master push.
Thus GitHub sends no mail for the failure.

The workflow [watch.yml](.github/workflows/watch.yml) fills the gap:

- It starts 2 times an hour.
- It reads the runs of the Fluxpinel job that completed after its own previous start.
- It fails when one of the runs has a failed check.
- GitHub then sends its mail for a failed scheduled workflow to the owner of the schedule.

The summary of a failed run names the commit, the failed checks and the run on matz/spinel.

## Start by hand

Start the workflow from the Actions tab or with `gh`:

```
gh workflow run watch.yml -f since=2026-12-07T12:00:00Z
```

The input `since` is optional.
Without the input, the workflow uses the start of its previous run.

## Keep the schedule alive

GitHub disables a scheduled workflow after 60 days with no activity in the repository.
Enable the workflow again from the Actions tab, or push a commit before the 60 days end.
