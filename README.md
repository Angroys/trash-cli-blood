# trash-cli-blood

Moves files to a trash folder instead of deleting them, and lists, restores or empties it. It uses the
[FreeDesktop.org trash format](https://specifications.freedesktop.org/trash-spec/latest/) and can share a
trash folder with [trash-cli](https://github.com/andreafrancia/trash-cli), which it is modelled on.

Written in [Blood](https://github.com/anomalyco/blood), an early **pre-alpha** language. Treat this as an
experiment and keep backups.

It does not touch the macOS Trash (`~/.Trash`), so trashed files don't show up in Finder.

> **Not a full copy yet.** This first version does part of what trash-cli does. The goal is an exact copy, and the missing parts
> are listed below.

## Build

Needs Blood 0.0.23, macOS 15 or later on Apple silicon, and the Xcode Command Line Tools.

```sh
blood build trash.main -o trash-cli-blood
```

## Use

```sh
trash-cli-blood put old.txt build/       # move to the trash
trash-cli-blood put -- -odd-name         # a name that starts with a dash
trash-cli-blood list
trash-cli-blood restore                  # choose from what was trashed below this folder, e.g. 0,2-4
trash-cli-blood restore --overwrite ~/notes
trash-cli-blood empty 30                 # delete for good what is older than 30 days
trash-cli-blood empty --dry-run
```

`trash-cli-blood --help` lists every option. The trash is `$XDG_DATA_HOME/Trash`, or `~/.local/share/Trash`.

**`empty` asks first only at a terminal.** In a script it deletes at once, like the original.

## Safety

- Each move is one rename that refuses to replace anything. Nothing is copied and then deleted.
- The `.trashinfo` file is removed only after the file is confirmed back in place, or deleted.
- `put` refuses `/`, `.`, `..`, your home folder, the trash itself and anything that holds it.
- A trash whose `files` or `info` folder is a link is refused.

## Different from trash-cli

- One program with commands instead of `trash-put`, `trash-list` and so on.
- Files on another volume than the trash are refused. trash-cli uses a trash folder on that volume; here you
  can name one with `--trash-dir`. `list`, `restore` and `empty` don't look at other volumes either.
- `empty DAYS` keeps files that have no `.trashinfo`, because their age is unknown. trash-cli deletes them.
- If a file can't be deleted, its `.trashinfo` stays.
- `list` is sorted by date.
- Names must be valid UTF-8.

Missing: `trash-rm`, `--all-users`, `--trash-dirs`, `--volumes`, `--size`, shell completion, more than one
`--trash-dir`, and Linux.

## Tests

The tests move and delete real files, so they stop unless `HOME`, `XDG_DATA_HOME` and `TMPDIR` are all inside
a marked throwaway folder:

```sh
T=$(mktemp -d); mkdir "$T/home" "$T/data" "$T/tmp"; touch "$T/trash-cli-blood-test-root"
TRASH_CLI_BLOOD_TEST_ROOT=$T HOME=$T/home XDG_DATA_HOME=$T/data TMPDIR=$T/tmp blood test
```

## Measured

Against trash-cli 0.26.9.29 on Python 3.15, on a busy Apple silicon Mac, so times are approximate.
Median of 3 runs (5 for start-up).

| | trash-cli-blood | trash-cli |
|---|---|---|
| Start-up (`--version`) | about 3 ms | 40 ms |
| Put 1 file | under 10 ms | 40 ms |
| Put 2,000 files | 2.6 s | 4.2 s |
| List 2,000 entries | 0.02 s | 0.09 s |
| Empty 2,000 entries | 1.1 s | 1.5 s |
| Peak memory | 2 to 3 MB | 25 to 27 MB |

## Credit and licence

Behaviour and messages follow trash-cli by Andrea Francia and contributors, whose source was the reference.
This is an independent rewrite and not affiliated with that project. Licensed under the GNU General Public
License version 2, as the original is; see [LICENSE](LICENSE).
