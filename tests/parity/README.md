# Parity harness

A byte-exact snapshot suite that locks the rendering behavior of the
renderer (`create()` in `src/typograms.ts`) to its upstream-archive baseline
(git tag `upstream-archive`). Every fixture is the source text of a typogram
example from the documentation pages paired with the SVG that the renderer
produced for it. The harness re-renders each fixture and asserts
byte-for-byte equality against the captured SVG.

This is the parity contract: any change that is not meant to alter
rendering must leave this suite green.

## Layout

```
tests/parity/
  run.spec.ts     # vitest spec, one test per fixture
  render.ts       # renderFixture(): create() + XMLSerializer
  README.md       # this file
tests/fixtures/
  <name>/
    source.txt    # typogram source as it appears between <script> tags
    meta.json     # { zoom, debug, origin }
    expected.svg  # captured SVG, byte-exact
    actual.svg    # written on mismatch only; gitignored
scripts/
  parity-capture.ts  # regenerates tests/fixtures/ from docs/*.html
```

The spec runs in vitest's `jsdom` environment (set in `vitest.config.ts`),
which supplies the `document` and `XMLSerializer` globals the renderer
needs. There is no separate DOM setup file.

## Running

```
npm run test:parity
```

`npm test` runs the same suite. Expects all fixtures to pass. A mismatch
writes the diverging output to `tests/fixtures/<name>/actual.svg` so it can
be diffed against `expected.svg`.

## Regenerating fixtures

```
npm run capture
```

This runs `scripts/parity-capture.ts` under `tsx`. The capture script:

1. Parses `docs/index.html` and `docs/test.html` with jsdom.
2. For each `<script type="text/typogram">` without a `disabled` attribute,
   extracts the source, the `zoom` attribute (default 0.3, matching
   `src/browser.ts`), and the `grid` attribute (which maps to the renderer's
   `debug` parameter).
3. Names each fixture by the nearest preceding heading's `id` if it has one,
   otherwise by slugifying the heading text. Collisions get suffixed
   `-01`, `-02`, etc.
4. Renders each one and writes `source.txt`, `meta.json`, and
   `expected.svg`.

Regeneration is idempotent: re-running with no renderer change leaves
`git status` clean.

Because fixture names come from headings, renaming a heading in `docs/`
changes the fixture's name on the next capture. The script writes the new
directory but never deletes the old one, so remove the stale directory in
the same commit.

## Why byte-exact

The upstream renderer is deterministic: no `Math.random`, no `Date.now`, no
unordered iteration, no layout-dependent measurements. Byte-exact equality is
therefore the strongest "did we change anything?" signal available and
requires no normalization infrastructure. If a later change produces noise
that is cosmetic rather than behavioral (e.g. attribute ordering shifts),
the right escalation is a normalized XML diff, not loosening the assertion.

## Renderer invocation contract

The harness drives the renderer exactly the way `src/browser.ts` does, then
serializes the result:

```ts
const svg = create(source, zoom, debug);
new XMLSerializer().serializeToString(svg);
```

The spec makes these calls through `renderFixture()` in `render.ts`. The
capture script runs outside vitest, so it makes them through
`renderToString()` in `src/headless.ts` (the helper the CLI also uses),
which installs jsdom globals first. Keep the two in step: if one changes how
it invokes or serializes, the other must match.

## Boundaries

- Renderer bugs surfaced by fixtures are captured as-is; the fixture is the
  contract. See [`FORK.md`](../../FORK.md) for the maintenance posture.
- This is the repository's only test suite. The upstream test file
  `tests/typograms.js` was removed; see the 2026-05-15 decision in
  `FORK.md`.
