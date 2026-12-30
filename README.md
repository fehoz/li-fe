# pepir

pepir validates HTML pages for canonical sort and reports problems in a stable, sortable format.

Canonical sort checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/li-fe/releases) and [wiki](https://github.com/fehoz/li-fe/wiki)

## Quick start

```sh
npx pepir sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Inline event handlers block a strict content security policy. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Setup

```sh
npm install github:fehoz/li-fe
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] pepir page=1 inline event handlers block a strict content security policy
[WARN] pepir page=2 heading levels are often skipped, which hurts navigation for
[FIXABLE] pepir page=3 the lang attribute affects hyphenation and screen reader voi
[OK] pepir page=4 browsers repair broken markup differently than strict parser
[WARN] pepir page=5 relative links resolve against the base element when one is 
[WARN] pepir page=6 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

pepir only handles canonical sort for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
