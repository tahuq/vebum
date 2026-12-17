# vebum

vebum validates calendar files for priority map and reports problems in a stable, sortable format.

Priority map checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about priority map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vebum/releases) and [wiki](https://github.com/tahuq/vebum/wiki)

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Quick start

```sh
npx vebum sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/vebum
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N events |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[FIXABLE] vebum event=1 all-day events use DATE values, not midnight date-times
[FIXABLE] vebum event=2 VTIMEZONE blocks can disagree with the current IANA rules
[OK] vebum event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] vebum event=4 UID collisions make clients merge unrelated events
[WARN] vebum event=5 lines longer than 75 octets must be folded
[FIXABLE] vebum event=6 recurrence rules with time zones expand differently across D
[WARN] vebum event=7 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
