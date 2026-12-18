# fluxpinel-watch

This repository watches the Fluxpinel job of [matz/spinel](https://github.com/matz/spinel).

Fluxpinel is the interpreter in the directory `fluxpinel/` of Spinel.
The Fluxpinel job runs the checks of Fluxpinel on each push to the master of Spinel.
A failed check does not fail the run on a master push.
Thus GitHub sends no mail for the failure.

The workflow [watch.yml](.github/workflows/watch.yml) fills the gap:

- It reads the newest run of the Fluxpinel job that ran to its end.
- It fails when that run has a failed check.
- GitHub then sends its mail for a failed workflow.

A run that a newer push replaced is cancelled, and the workflow skips it.
An older run with a failed check does not fail the workflow.
A later commit fixed that check, and the master needs no work.

The summary of a failed run names the commit, the failed checks and the run on matz/spinel.
It also names 2 older runs:

- the last run with no failed check
- the first run with a failed check after it

The commit that broke the check is between those 2 runs.

## The two starts of the workflow

- **The schedule of GitHub.** The workflow asks for 2 starts a day.
  GitHub can delay or drop a scheduled start, and many hours can pass between two starts.
  GitHub sends the mail of a failed run to the person who set the schedule.
- **A timer on a machine of the maintainer.** The timer starts the workflow 2 times a day with `gh`.
  GitHub does not drop such a start.
  GitHub sends the mail of a failed run to the person who started the run.

Each start reads the newest run only, and the workflow keeps no state.
Thus each start fails while the newest run has a failed check.

## The timer

The timer is a pair of systemd user units.
`gh` must be signed in as a person who can write to this repository.

`~/.config/systemd/user/fluxpinel-watch.service`:

```
[Unit]
Description=Start the watcher of the Fluxpinel job of matz/spinel

[Service]
Type=oneshot
ExecStart=/usr/bin/gh workflow run watch.yml -R hasumikin/fluxpinel-watch
```

`~/.config/systemd/user/fluxpinel-watch.timer`:

```
[Unit]
Description=Start the watcher of the Fluxpinel job of matz/spinel, 2 times a day

[Timer]
OnCalendar=*-*-* 08,18:05:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable the timer:

```
systemctl --user daemon-reload
systemctl --user enable --now fluxpinel-watch.timer
```

Read the log of the starts:

```
journalctl --user -u fluxpinel-watch.service
```

## Start by hand

Start the workflow from the Actions tab or with `gh`:

```
gh workflow run watch.yml -R hasumikin/fluxpinel-watch
```

The workflow takes no input.

## Keep the workflow alive

GitHub disables a scheduled workflow after 60 days with no activity in the repository.
A disabled workflow does not start, from the schedule or from the timer.
Enable the workflow again from the Actions tab, or push a commit before the 60 days end.
