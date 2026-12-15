# AGENTS.md

`skill` is a command-line assistant for tracking personal skills. It adds
skills, logs practice sessions, sets goals, and shows progress.

## Repository layout

- [README.md](README.md) has usage examples.
- [skill.py](skill.py) contains the CLI, skill and progress logic, and JSON storage.

## Run and verify

Run `python3 skill.py --help` from the repository root. The script uses the
Python 3 standard library and requires no package installation. The README's
`python` command requires that name to resolve to Python 3.

The default database is `skills.json` next to `skill.py`. Put `--db` before the
subcommand to use a different file.

The repository has no automated test suite. Run this smoke test with a fresh
temporary database:

```bash
scratch=$(mktemp -d)
db="$scratch/skills.json"
python3 skill.py --db "$db" add "Guitar" "Practice fingerstyle guitar" --category Music
python3 skill.py --db "$db" practice "Guitar" 45 --intensity high --notes "Worked on arpeggios"
python3 skill.py --db "$db" goal "Guitar" --target-level 5
python3 skill.py --db "$db" progress "Guitar"
rm "$db"
rmdir "$scratch"
```

Expect level 1, `27.0/60.0 XP`, and a level 5 goal. On Python 3.15.2, `practice`
completes with a `datetime.utcnow()` deprecation warning.

## Changes

Submit changes through a pull request. Obtain maintainer authorization before
merging into the default branch.
