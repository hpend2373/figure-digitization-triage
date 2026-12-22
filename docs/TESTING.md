# The test suites

What each suite is for, and what a passing fixture does not prove.

## The suites, and how to run them

    bash .github/run_suites.sh            # every Python suite, one marker each
    for t in tests/test_*.mjs tests/sheet/test_*.mjs; do node "$t"; done

Each suite is a standalone script (`python3 tests/test_kernel.py` works from any
directory) that exits non-zero on its first failure and prints exactly one
`FDT_SCENARIOS_RUN=N` line. CI runs them all twice: once in the pinned core
environment with the PDF backends removed, once with poppler, tesseract and the
intake extras installed. Run all of them after ANY edit. They fail in different
ways on purpose:

    tests/test_kernel.py          the field-level validator against hand-built rows
    tests/test_grid_engine.py     the four-grain grid + value engine
    tests/test_bar_reader.py      colour bar reader against synthetic rasters with known truth
    tests/test_mark_readers.py    non-bar readers, adapter, reader -> gate chain
    tests/test_mono_bar.py        monochrome bars, fill patterns, the cap trap
    tests/test_run_batch.py       source inventory -> manifests -> values -> gate -> queue
    tests/test_finalize.py        decisions -> accepted values, and every way a decision is refused
    tests/test_reproducibility.py clean-room import (no scipy), pinned environment, shipped
                                  schemas, this file's contract, CI coverage, nothing private tracked
    tests/test_runbook.py         every command, file and exit code docs/REVIEW_RUNBOOK.md promises
    tests/sheet/                  the panel-count sheet

`tests/test_run_batch.py` includes the completeness counterexample: a physical
figure declares 36 visible panels while 14 virtual rows each appear internally
complete. The batch must fail with `SOURCE_PANEL_COVERAGE_INCOMPLETE`. A second
fixture shows that unconfigured manual/no-reader panels survive in the source
coverage ledger and queue instead of blocking readable panels or disappearing.

**A synthetic fixture proves a reader is self-consistent, not that it survives a
real figure.** JPEG softening, a 1 px hatch outline that misses the threshold,
two panels of one figure whose axes are four pixels apart - every one of those
broke the monochrome bar reader the first time it met a publisher figure. The
publisher figures cannot ship in a public repository, so before a reader is
trusted on a new kind of panel, run it on a few of your own figures against an
independent reading (a different primitive - a column scan and median instead
of a row profile and run centre - not the same method twice), and keep that
check, with its rasters, outside this repository.

**A frozen fixture proves stability, not accuracy.** A fixture that locks bars
against whatever the reader currently produces catches regressions and nothing
else. Independence belongs in the primitive, not in the definition: when two
readings used different cap definitions they differed by 3 px, and aligning the
definition while keeping the methods distinct is what made the comparison
meaningful.

**Reproduce the defect, do not merely assert the fix.** `read_bar_panel` takes
`stem_required=False` to restore the broken behaviour on demand, so the suite can
show the glyph trap costing +18 units and, on a glyph-free chart, show the rule
costing nothing.
