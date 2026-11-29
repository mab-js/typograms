# Contributing

Thanks for your interest in typograms. This repository is a maintained fork
of the archived [`google/typograms`](https://github.com/google/typograms);
read [`FORK.md`](FORK.md) before starting, because it sets what kind of
change the fork accepts.

## What fits

The feature set is frozen, and rendered output stays identical to the
`upstream-archive` reference. Contributions that fit:

- Correctness fixes, with a clear account of what was wrong.
- Security fixes and dependency updates.
- Build, test, packaging, and documentation improvements.

What doesn't fit: new diagram primitives, new glyphs, or restyling how
existing diagrams look. Changes to rendered output face a high bar. A
renderer quirk that upstream also had is part of the parity contract, so
fixing one needs its own pull request and a clear case that the old output
was wrong.

For anything bigger than a small fix, open an issue first so we can agree
on the approach before you write the code.

## Development setup

Node 22 or newer.

```
npm install
```

`npm install` also builds `dist/`. Before sending a change, run the same
checks CI runs:

```
npm run lint
npm run typecheck
npm test
npm run build
```

`npm run build` also refreshes `docs/typograms.js`, `docs/NOTICE`, and
`docs/LICENSE`. If any of them change, commit them with your change, since
GitHub Pages serves those files straight from the repository.

## The parity suite

`npm test` runs a byte-exact snapshot suite: each example diagram from the
docs pages is re-rendered and compared with the SVG captured from the
upstream renderer. A change that isn't meant to alter rendering must leave
it green. See [`tests/parity/README.md`](tests/parity/README.md) for how it
works.

If your change deliberately alters output (a correctness fix), say so in the
pull request, explain why the old output was wrong, and regenerate the
affected fixtures with `npm run capture` in the same commit.

## Pull requests

Send pull requests against `main`. Keep each one focused on a single
change, and explain what it changes and why in the description.

Commit messages follow the existing history: a capitalized, imperative
subject of 50 characters or fewer with no type prefix (`Fix arrow offset
on wide grids`, not `fix: arrow offset`), a blank line, then a body wrapped
at 72 columns that explains what changed and why.

## Licensing

typograms is licensed under the [Apache License 2.0](LICENSE). Under
Section 5 of that license, any contribution you intentionally submit for
inclusion is licensed under the same terms, without additional conditions,
unless you explicitly state otherwise. No contributor license agreement is
required.

Keep the existing license headers and the attribution in
[`NOTICE`](NOTICE) intact; Apache 2.0 requires that attribution to travel
with the code.
