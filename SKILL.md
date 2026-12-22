---
name: figure-digitization-triage
description: "Extract graph-only study data, reconcile accepted figures with analysis inputs, resolve source-backed facts under existing approvals, and escalate only genuine new decisions while preserving human attestation and synthesis gates."
---

# Figure digitization triage

Use this when a study reports its outcome only as a graph and the numbers have
to be recovered, at a scale where doing it by hand once per paper is not a
protocol. It is a pipeline, not a helper: the point is that the number which
ends up in a meta-analysis can be traced to a raster, a calibration, a reader
version, an environment, the actual observer and the applicable approval record.

## Get the code

Every script named below lives in the repository, not in this skill:
https://github.com/hpend2373/figure-digitization-triage. Clone it and run from
the clone:

    fdt/         the pipeline - every command below is `python3 fdt/<script>.py`
    templates/   every CSV schema, generated from its column function
    docs/        the step-by-step procedure and the review guides
    tests/       the suites; `bash .github/run_suites.sh` is the check that
                 the clone is whole
    examples/    a synthetic figure taken through compile -> run -> review queue

Start with [docs/PROCEDURE.md](docs/PROCEDURE.md) for the order of the steps and
who does each one; this file is the run contract, and the protocol behind each
step is in the files listed at the end. Keep publisher PDFs,
figures, runs and review answers OUTSIDE the clone and point `--file-root` /
`--doc-root` at them: the repository is public and refuses to track them.

## After numerical review

For version authority, publication/cell linkage, duplicate measurements and
synthesis readiness, read [ANALYSIS_RECONCILIATION.md](docs/ANALYSIS_RECONCILIATION.md).
Complete source checks and apply the user's existing policies before building a
new decision page. Delegated AI findings, actual human attestations, numerical
approval and synthesis eligibility are separate records.

For factor names, incomplete legends, cap/stem judgments, reframing and preserved
review answers, read [IDENTITY_GEOMETRY_REVIEW.md](docs/IDENTITY_GEOMETRY_REVIEW.md).
For connecting protocols, screening and risk-of-bias records to outcome-specific
input tables, read [SYNTHESIS_HANDOFF.md](docs/SYNTHESIS_HANDOFF.md). A numerical review
completed for its declared scope does not establish completion of the whole review.

For a preparation-only request with existing accepted records, start with those
references. Preserve the accepted extraction and validate the new linkage/output
scope; re-extraction is not a prerequisite. Historical approvals described in `docs/`
are examples, not authority for another project or a new methodological choice.

## Run it

```
INPUT      one extraction-plan JSON  (schema figure-digitization-triage/extraction-plan/1)
COMPILE    python3 fdt/compile_plan.py PLAN.json MANIFESTS/ --file-root RUN/
RUN        python3 fdt/run_batch.py MANIFESTS/ OUT/ --file-root RUN/ [--doc-root PDFS/]  -> MACHINE_QC_PASSED
REVIEW     for every row of OUT/review_queue.csv, open what its Review_Mode names
           (OVERLAY -> Overlay_File, WPD_ONLY -> WPD_Project_File in WebPlotDigitizer),
           then fill Review_ID / Decision / Reviewer_ID / Reviewed_At in value_review.csv
FINALIZE   python3 fdt/finalize_batch.py OUT/ --review value_review.csv   -> FINALIZED
```

Reviewing is a branch, not a single instruction. `Review_Mode` says what the
run produced for this panel and therefore what to look at:

| `Review_Mode` | open | approve only if |
|---|---|---|
| `OVERLAY` | `Overlay_File` | every cross sits on the mark a reader would give it, and none is missed |
| `WPD_ONLY` | `WPD_Project_File`, in WebPlotDigitizer | the marks re-derive the values in the row |
| `BAR_MONO_GEOMETRY` | `geometry-review/index.html` — the panel picture, then every row crop | the drawn axis lines fall on the printed tick labels, and each bar's marked top and cap are where you would put them |
| `BAR_MONO_GEOMETRY_RESOLVED` | the same, plus `geometry-review/identity__<Panel_ID>.csv` and the `geometry-review/evidence__*` files it cites | all of the above, **and** each resolution's evidence really names that series |
| anything else, or the named file is absent | — | **do not approve.** The finalizer refuses it anyway (`REVIEW_MODE_UNKNOWN` / `REVIEW_ARTIFACT_MISSING`) |

`--doc-root` is where the source PDFs are when they are not under `--file-root`
(a run folder holds crops and rasters; the papers usually sit in a library folder
of their own). A `Source_File` is then a bare file name, looked up in that folder
or one level below it, and its SHA-256 is still checked; a name carrying a path,
or a link that leads out of the folder, is refused rather than followed. Without
it every document is `SOURCE_DOCUMENT_FILE_NOT_FOUND`, which is a setting, not a
finding.

`WPD_ONLY` is uncommon: it means the picture could not be drawn, which never
fails a panel that produced values but does change what a reviewer has to open.

The confirmation columns are separate claims, and the finalizer requires the
ones the mode declares: `Marks_Checked` always, plus `Axis_Labels_Checked` and
`Calibration_Checked` for the two geometry modes, plus `Identity_Checked` for
the resolved one. Write `CONFIRMED`; blank is not confirmed and `APPROVED` alone
is a signature on a filename.

**Three questions per cell, not two.** `Identity_Method` says how the SERIES was
named, `Value_Method` how the NUMBER was got, and `Dispersion_Method` how the
ERROR BAR was got — the last one decides the weight in a continuous
meta-analysis, and a cell whose mean came off the ink and whose cap no stem
connects to it is not a measured cell. The review tier is the worst of the three,
derived where it is needed and written into no file.

**And one more confirmation, asked by the VALUES rather than by the mode.** `Inference_Cells`
on the queue row is how many of this panel's cells had their series reasoned to
instead of measured — named by elimination, or matched against a fill prototype
formed elsewhere in the figure. When it is not zero, the same decision row also
needs `Inference_Checked=CONFIRMED`, whatever mode the panel is in. The overlay
stars those marks (`*`) and counts them in its footer; on a `BAR_MONO_GEOMETRY`
panel they are the bars whose `Auto_Fill_Pattern` came from another group's
prototypes. The number is measured; the row heading is not, and the row heading
decides which column of the analysis the number lands in — `Marks_Checked` says
the marks are in the right places, which is a different sentence.

A cell whose NUMBER was reconstructed goes one grain finer — interpolated across
a stretch the ink does not cross, or taken from the edge of a run too thick to be
one stroke. One wrong cell in twenty does not show up in a panel-level answer, so
each one is asked about by name in `inference-review/inference__<Panel_ID>.csv`:

    python3 fdt/finalize_batch.py OUT/ --template     # writes both review files
    # fill Reviewer_ID / Inference_Confirmed / Reviewed_At for EVERY row of
    # inference_review.csv - CONFIRMED or REJECTED
    python3 fdt/finalize_batch.py OUT/ --review value_review.csv

`--template` pre-fills `Inference_ID` from the run, so nobody types a hash. The
contract is an exact set: a missing answer, two answers for one cell, or an
answer for a cell this run did not produce holds the whole panel. `REJECTED` is
an answer — it drops that one value and keeps the rest, and the finalize stamp
counts them in `Values_Inference_Rejected`.

**Look at the picture, not the pixel numbers.** Beside each row the run writes
one crop — `inference-review/context__<Panel_ID>__<Cell_Key>.png`, registered in
`panel_artifacts.csv` against that row's `Inference_ID` — showing the stretch of
figure between the two supporting columns, each support in blue, and the column
and row where the value was placed in red. A value sitting outside its own two
supports is the defect the picture exists for. The finalizer refuses a panel
whose reconstructed cell has no such crop: the row alone gives the supports as
pixel coordinates, and confirming those against a printed figure by eye is
arithmetic nobody can check.

**Before a person starts, run the preflight.**

    python3 fdt/review_preflight.py OUT/ --review value_review.csv

It lists every cell that will be asked about and why, checks that each one has
its manifest row and its picture, checks the answers for blanks, duplicates and
answers to questions this run did not ask, and — with `--second FILE` — compares
two independent reviewers cell by cell. It prints what the finalizer WOULD say
first, by calling the finalizer's own decision function rather than a second
implementation of it, so a bundle the preflight calls clean is not one
`finalize_batch.py` then refuses. Pass `--manifests DIR` when the run has been
moved, exactly as you would to the finalizer. **Its exit code is the finalizer's
answer**: 0 if the run would finalize, 2 if it would not. A reconstruction a
person correctly REJECTED is a review done right — the run finalizes without that
cell — so it is printed as `EXCLUDED` and does not fail the preflight; use
`--require-all-values` when a batch is only acceptable whole. It writes nothing
and signs nothing: the
confirmations are a person's claim about what they saw, and a program filling one
in is the failure this whole package is built to prevent.

**Values no signature can finalize are work, not a footnote.**
`method_blocked_cells.csv` is written by the RUN, before anybody reviews: one row
per cell whose number was not read off the ink (`FIT_FALLBACK`,
`EXTRAPOLATED_CURVE_INK`, `NONLOCAL_INTERPOLATION`, or a reader that says
nothing), with `Cell_State=MODEL_ESTIMATE_ONLY`, `Next_Action=MANUAL_REDIGITIZATION`
and the raster to re-read it from. `Values_Method_Blocked` on `run_stamp.json` is
the count. The panel still goes to review — its other cells stand — but nobody
has to discover the refusal from a number on a finalize stamp after signing.

The axis question is the one worth being slow about. If a tick VALUE was typed
wrong — a printed 30 entered as 3 — every bar in the panel is ten times out
TOGETHER, no arithmetic can see it, and the panel picture is the only place it
shows.

**A bar whose fill could not be sampled.** A monochrome series is identified by
its FILL, and a bar too short to have an interior (fifteen pixels, say) has a
mean, an SE and no measurable fill. Its cell is queued, not guessed. To supply
the identity, read the row out of `OUT/mono_bar_geometry.csv` and add a line to
`MANIFESTS/identity_resolution.csv` — copying its `Geometry_Row_SHA256`, naming
the series, and recording the evidence (`LEGEND_DECLARED` for a legend crop,
`TEXT_DECLARED` for a sentence, `REVIEWER_INSPECTION` for your own reading,
which needs a Note saying what you saw) — then run again. The file is optional
and most batches have none. It may only supply an identity the reader could not
measure: naming a bar the reader named itself refuses the whole panel.

Paths in the queue and in the values are recorded **relative to the run
directory**, so a run can be moved or handed to somebody else with its
provenance intact. Resolve them against the run directory, not the working one.

**Success** is `OUT/figure_values_accepted.csv` beside an
`OUT/finalize_stamp.json` whose `Status` is `FINALIZED` and whose
`Accepted_SHA256` is the hash of that file. Nothing else is a result.

**Failure states, and what each means**

| where | status | means |
|---|---|---|
| compile | problems returned, no manifests written | the plan is wrong; fix the plan |
| run | `MANIFEST_REJECTED` | the manifests contradict each other or the files |
| run | `INPUT_LOAD_FAILED` | a manifest could not be read at all |
| run | `DEMO_OUTPUT_REFUSED` | the reviewer registry is a demo identity |
| run | `GEOMETRY_REVIEW_FAILED` | a BAR_MONO review bundle could not be written; nothing is reviewable |
| run | `INTERNAL_ERROR` | a reader has a defect; the whole batch stops |
| run | `RAN` | finished — read `run_stamp.json` for the verdict |
| finalize | `NOTHING_APPROVED` | no valid approval; the default |
| finalize | `RUN_NOT_FINALIZABLE` | not a completed ATTESTED run |
| finalize | `RUN_ARTIFACT_MODIFIED` | something changed after the run |
| finalize | `FINALIZED` | the only state that produces approved extraction values |

**Never**

- write the eleven manifests by hand — that is what `compile_plan.py` is for,
  and hand-written manifests are where two files quietly disagree
- pool `figure_values_machine_qc.csv` — machine QC finding nothing wrong is a
  different claim from anybody having looked at where the marks landed
- treat a `DEMO_ONLY` run as data
- add a rule keyed on a publication ID; every check here is keyed on a declared
  data type or a declared dimension, and a per-paper exception is a defect

## Files

All in `fdt/` unless the line says otherwise.

```
compile_plan.py     one typed plan  -> eleven manifests (+ the optional axis and supplied-readings ones)
run_batch.py        manifests       -> values + review queue + artifact ledger
finalize_batch.py   decisions       -> figure_values_accepted.csv
grid_engine.py      the universal factorial gate
kernel.py           the field-level checks the gate is built from
mark_readers.py     readers for line, marker, box/violin and scatter panels
bar_reader.py       colour and monochrome bar readers
review_overlay.py   the picture a person judges
templates/*_TEMPLATE.csv  every schema, generated from its column function

bundle_items.py     census problems -> one question each, measured or proposed
bundle_page.py      the decision bundle: one page, a proposal on every line
bundle_page.js      what counts as an answer on it (seen / approved / held)
bundle_route.py     the page's answers -> each gate's answer file, all or nothing
census_copy.py      the gates on a copy of the run, census before and after
record_outcomes.py  a drawn panel's outcome name, or "not a target" (R4)
record_legends.py   which panels of one figure share a printed legend
clip_frames.py      a drawn frame past the picture's edge, cut back on both cards
rehash_moved_pages.py  a row moved to the next page, still carrying the old page's hash
cross_check.py      a second check that never saw the proposals; agreed items written without the person
move_panels.py      drawn panels credited to the wrong figure, moved with their boxes, cards and names
templates/supplied_readings_TEMPLATE.csv  the points an AI agent placed on a MANUAL panel (G01, read by run_batch)

panel_to_page.py    drawn panels (200 DPI crop boxes) -> 600 DPI rasters and regions
propose_run.py      geometry / identity proposals on those regions, budgeted and resumable;
                    `reframe` re-proposes identity on a frame someone redrew
axis_series_page.py the axis-and-series page: both proposals on one card, "as proposed" preselected
axis_series_page.js what counts as an answer on it (the two pages' own verdictOf); `recheck`
axis_series_recheck.mjs  the answers that came back, rebuilt from the page's proposals, row by row
route_axis_series.py  its answers -> record_geometry / record_identity answers (registered names,
                    a person's rename); `merge` appends the new proposals to the run's proposal files
```

## Rules that hold in every step

- **A person's claim is a person's.** Never fill in a review answer, signature,
  date, `Seen_By_Person` or confirmation column, and never invent a HUMAN
  reviewer to satisfy a recorder. If a recorder takes only a human review and the
  person delegated without looking, use a separately authorized delegation route
  or leave that step blocked, and say why.
- **An AI check that agrees is an approved observation, not a look.** Record one
  only under a standing approval given for this project, when a second check that
  never saw the proposal agrees with HIGH confidence and evidence.
- **Go to the person** for a choice no existing rule or delegation covers, a
  change to the review's protocol, a disagreement or LOW confidence between
  checks, and value attestation. Finish source checks first, and do not ask again
  about something already approved.
- **Identity is declared, never inferred** from drawing order or position. Leave a
  cell out rather than guess a mark, an n or an error-bar definition.
- **Rehearse on a copy.** Record answers on a copy of the run, compare the census
  before and after, then record on the run with backups.
- **Publisher figures stay local.** Pages and crops that hold them are not
  committed, published or shared.

## Read before that step

What each rule exists to prevent, stated against the defect that produced it, is
in these files. Read the one for the step at hand.

| when | read |
|---|---|
| writing a plan, counting panels, recording error bars, p values, n or point files; reading a run's output files | [EXTRACTION_PROTOCOL.md](docs/EXTRACTION_PROTOCOL.md) |
| asking a person about open questions, routing answers, running a blinded second check, or deciding what the AI may settle alone | [DECISION_BUNDLES.md](docs/DECISION_BUNDLES.md) |
| placing points on a MANUAL panel, a hidden error-bar end, a mean without its bar, or reading what the readers missed | [SUPPLIED_READINGS.md](docs/SUPPLIED_READINGS.md) |
| a marker that looks absent, clipped or covered | [MARKER_REVIEW.md](docs/MARKER_REVIEW.md) |
| changing code or trusting a reader on a new kind of figure | [TESTING.md](docs/TESTING.md); run every suite after any edit |
