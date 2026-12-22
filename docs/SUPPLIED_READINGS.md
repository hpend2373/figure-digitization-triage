# Supplied readings: panels no reader can read

Points placed by an AI agent or a person, hidden error-bar ends (`BOUND`),
mean-only cells, and reading the rest of a corpus. Dated batches (run2) are
records of one corpus: examples, not authority for another project. "Category (2)"
and the standing approvals are defined in [DECISION_BUNDLES.md](DECISION_BUNDLES.md).

## A panel no reader can read, read by an AI agent, confirmed by the person

A panel a person routed to MANUAL (`Read_Route=MANUAL` on the identity card, so
`Panel_Mode=MANUAL`) used to stop at `MANUAL_POINT_READ` with every cell in the queue.
The person chose (2026-10-18, option 1 of G01): **the AI agent reads the points first, on
the 600 dpi raster, and the person confirms them on the overlay through the ordinary value
review and `finalize_batch`.** The registered reviewer confirms the placed points
on an overlay bound to the run fingerprint. The direct digitization page also
lets a person place points for a confirmed manual panel.

**What the agent writes.** `seg/readings600/supplied_readings.csv` in the run, one row per
cell, by the names the person confirmed on the identity card:

    Proposal_ID, Series (legend name), X_Label (x label as confirmed),
    Mark_X_Px, Mark_Y_Px          the mark's centre / a bar's top edge, 600 dpi raster pixels
    Upper_Y_Px, Lower_Y_Px        the error-bar ends above / below it; blank if not drawn
                                  or hidden (a bar hiding its lower whisker)
    Reader_Kind=AI_AGENT, Read_By (the agent, e.g. claude-opus-5-5), Read_At (YYYY-MM-DD),
    Raster_SHA256 (the raster the pixels are on), Note

No number is written. `make_plan` carries the rows into the plan under the plan's own
series and position ids, `compile_plan` writes `supplied_readings.csv` (an optional manifest,
empty when nothing was read, hashed into the stamp either way), and `run_batch` reads a
MANUAL panel from its readings: the number is the panel's calibration at the pixel; the
spread is half the distance between two placed ends, or one end's distance from the mean.
A MANUAL panel with no readings is queued exactly as before.

**What it costs the reviewer, and why.** Every placed point is R2: `AI_PLACED_POINT`, its
ends `AI_PLACED_CAP`, and on a panel with more than one series `AI_ASSIGNED_SERIES` (one
series is `DECLARED_SINGLE_SERIES`). The arithmetic is re-made at finalization; where the
agent looked is not re-measured by anything, so it is not `MANUAL_DIGITIZED` (R0, a person's
own digitizing - a different claim, not built). R2 means the panel's approval needs
`Inference_Checked=CONFIRMED` beside `Marks_Checked`: the overlay draws every placed point
and both placed ends, labels them with `@`, and its footer counts them as placed by an AI
agent. An approval without it finalizes nothing.

**What is refused, and where.** Before the run (`batch_manifests.check_supplied_readings`):
a reading on a reader's (AUTO) panel, on a non-continuous unit, of an undeclared panel,
series or position, a cell read twice, a Reading_ID used twice, a pixel that is not a finite
number or lies outside the plot area, an upper end below the mark or a lower end above it,
a point nearer another position's column than its own, a raster that is not the panel's, a
`Reader_Kind` with no method, no `Read_By`, a `Read_At` that is not a date. At
finalization: the route's own contract (`provenance.route_of` - a MANUAL panel is held to
`SUPPLIED`, so a reader's panel cannot claim a placed point and a supplied panel cannot
claim a reader's measurement), and a verifier that compares each mark with its declared
reading field by field and re-makes every number from the reading's pixels. A reading edited
after the run is a manifest the run did not validate (`RUN_MANIFEST_MODIFIED`).

**What the agent should do to read well.** Place points on the 600 dpi raster the panel's
box and ticks were confirmed on (the region raster in `panel_regions_600.csv`), never on the
200 dpi crop. Put a bar's point on the top edge of its outline (the unit's
`Bar_Top_Definition`), a marker's on its centre. Leave an end blank rather than guess one
hidden by a bar or another series; leave a cell out rather than guess a mark it cannot see -
an unread cell is a missing cell the queue names, not an error. One reading per printed mark.
The agent does not fill the review's confirmation columns; those are the person's.

**Recorded on run2 (2026-10-19).** 229 continuous MANUAL panels: 36 declared NO_ERRORBAR were
not read; 20 were skipped whole because no error bar is drawn although a dispersion is
declared (individual-subject lines or bars, step plots, fitted lines); 173 were read into
1,676 readings. Every bar panel the automatic measurement passed was looked at again by a
second instance (88 of 94 needed corrections), every failed one was read by hand, and every
line panel was read by eye. Rehearsed on a copy, then the run gained one new file and no
changed record. On the Mac (real crops, all 98 papers clean) 321 placed values pass machine
QC; the rest wait on a group's n, on an end that could not be seen, or on cells left out.
What reading taught, for the next agent:

- **A cap is wider than its stem.** Counting any row a few pixels wide as cap takes a thick
  stem's own rows, and the cap lands 1.5-2 px toward the mark - short whiskers lose up to a
  tenth of their spread. Take the stem's width as the median over its rows (not the
  narrowest: an antialias row is one pixel) and the cap as rows at least 4 px wider.
- **A snap that cannot isolate a mark must say so.** Where ink fills the search window
  (overlapping marks, a marker larger than the window) the "centre" is the pick itself.
  Read those on a zoomed pixel ruler and give them as placed.
- **Put the point where its own whisker is symmetric.** Triangles differ by plotting
  program - some centre the data on the bounding box, some on the centroid - and the caps
  say which. With two marks on one column, give each the pair of caps symmetric about it,
  and only when the other pairing is clearly worse; otherwise leave both ends blank.
- **Faint marks need their own threshold** (light-grey markers and whiskers vanish at the
  usual dark cut), and blocky upsampled scans limit placement to about the block size.
- **A drawn point nearer another position's column is refused by the run** (the anchor
  check). Skip that cell and say why; do not move the point.
- **A bar whose outline is the fill's colour** has no visible outline centre. These were
  read at the fill edge, as the released readers read; a unit declaring OUTLINE_CENTER sits
  half an outline (1.5-3.5 px here) further in. One rule for every reader is the person's
  call.

**A point the person placed (built 2026-10-20; the person, holding one panel: "중간에
빼먹은 거 있어서 이거 내가 추가적으로 찍을 수 있게 해줘").** Where the agent left a cell out
- both error ends merged into the other series' caps, so no spread could be read - the
person can place it, on the same raster, into the same `supplied_readings.csv`:

    Reader_Kind=PERSON     Read_By must be a HUMAN in reviewer_registry.csv
                           (SUPPLIED_READER_NOT_REGISTERED, SUPPLIED_READER_NOT_HUMAN);
                           Read_At not after today (SUPPLIED_READING_DATE_FUTURE)
    methods                MANUAL_DIGITIZED, MANUAL_PLACED_CAP, and PERSON_ASSIGNED_SERIES
                           on a panel of several series - all R0, the person's own
                           digitization. One table (`provenance.SUPPLIED_KIND_METHODS`)
                           for the run and the finalizer, and the finalizer takes the
                           kind from the DECLARED reading, not the mark's copy
    overlay, value page    `P` where an agent's point is `@`; a panel with any agent's
                           point still asks `Inference_Checked`

The page the person places from shows the 600 dpi panel at 1-6x with the agent's points
thin, a dashed guide at the cell's calibrated column, and three clicks per cell (centre,
upper end, lower end - an end may be "not visible", both may not); the ID and the date are
typed, never filled. The cell's n comes from the arrows like every other minute.
Pinned in `tests/test_supplied_readings.py`.

**And a box (built 2026-10-20; the person: "1,2 둘다 하나로 만들어줘", where 1 was the 28
MANUAL panels nobody had read - every one a box plot of two series, which the box reader
cannot read: it takes one series per position).** The same file, two optional columns
(`BM.SUPPLIED_BOX_COLUMNS`, written only when some reading is a box's, so every other
batch is byte for byte what it was):

    Mark_Y_Px                the median line
    Box_Upper_Y_Px/Lower     the box's two edges on the page - required for a
                             QUANTILE_SUMMARY unit (SUPPLIED_READING_BOX_EDGES_MISSING),
                             refused on a mean (SUPPLIED_READING_BOX_ON_MEAN)
    Upper_Y_Px/Lower_Y_Px    the whisker ends
    order                    whisker, box top, median, box bottom, whisker, top to bottom
                             (SUPPLIED_READING_BOX_INVERTED; the median may sit on an edge
                             and a whisker may have no length - a box is asked this order,
                             never a mean's strict two-ends rule)

The run makes the five numbers with `provenance.supplied_box_numbers` (quartiles sorted, so
an inverted axis does not swap them; two whisker ends are the lower and the upper in value
order; a lone whisker keeps its side and the grid gate says WHISKER_HALF_FILLED) and the
finalizer makes them again; the overlay draws the five rows. The first real batch found both
rules too strict for a box whose median, first quartile and lowest value share one row: the
mean's ends rule refused the whole batch, and sorting the ends by the median put the lowest
value on the upper side (2026-10-20, `test_supplied_readings.py` +4).
A mean's mark gets no box key at all - a null key would still have changed every existing
`Mark_Record_SHA256`. A whisker that is not drawn because the extreme IS the box edge (a box
sitting on zero) is that edge, not a blank: blank means nobody could see it.

**And an end nobody can see (built 2026-10-21; the person: "끝이 없는 칸도 넣어줘야해").** A
mean whose error bar is hidden - inside its own marker, under other marks, or on a bar two
series share - goes in with its ends set at the edge of what hides them, and the optional
column `End_Basis` says so: blank or `CAP` = printed caps, as before; `BOUND` = an UPPER
BOUND on the spread. The number is made exactly as a cap's; the value's `Dispersion_Method`
is `BOUND_HIDDEN_END` (R3) whoever placed it, so a bound never passes for a cap, the run asks
about each bounded cell on its own (`inference-review/`, `Inference_Confirmed` per cell), and a
sensitivity analysis can drop them by method. Refused before the run: an End_Basis this file
does not define (SUPPLIED_END_BASIS_UNKNOWN), a bound with neither end
(SUPPLIED_END_BOUND_WITHOUT_END), a bound on a box's whiskers (SUPPLIED_END_BOUND_ON_BOX).
Written only when some reading has it, so every other batch is byte for byte what it was.
A cell with no error bar drawn at all has nothing to bound and stays out.

**And a mean kept without its error bar (built 2026-10-21; the person, of cells whose ends
they had placed inside the marker and then dropped: "평균만이라도 넣어줘", and on the page that
asked how: "평균만").** `End_Basis=NONE` with both ends blank keeps the mean and records that
no end is placed on purpose. The value's `Dispersion_Method` is `MEAN_ONLY_DECLARED` (R0:
nothing is claimed about a spread), the grid gate asks it for no spread (`MISSING_DISPERSION`,
`ASYMMETRIC_NEEDS_BOUNDS`) and refuses one that carries a spread anyway
(`MEAN_ONLY_WITH_SPREAD`); the overlay labels it `=` and foots it "MEAN ONLY". A blank-ended
reading without the word is still a missing spread. Refused before the run: NONE with an end
placed (SUPPLIED_END_NONE_WITH_END), NONE on a box (SUPPLIED_END_NONE_ON_BOX). Such a value has
no weight in a variance-weighted pool; whether and how it enters an analysis (an imputed SD,
a descriptive table) is the analysis plan's call, and the method says which values they are.

**Three paths the person opened on 2026-10-20 (decision page v8: D01, D14, D15).**

    MEASURED definition   `record_errorbar` Definition_Basis=MEASURED: the dispersion type was
                          measured on the figure, not read from a sentence (the paper said SD;
                          two independent checks found the bars equal to the SE of the plotted
                          individual values in 22 cells). The quote cell describes the
                          measurement and is not looked up in the source; Note and Verified_By
                          are required. `make_plan` carries MEASURED_NOTE to the unit, like
                          BORROWED_NOTE, so a sensitivity analysis can drop those values.
    one categorical slot  A panel with a single x position is calibrated on that slot alone:
                          `make_plan` writes x_calibration [[0, px]] and the gate takes
                          X1 = slot 0 at a pixel with X2 blank as a whole x calibration.
                          Any other blank in the four X/Y cells is still MISSING_PROVENANCE.
    shape and scale       `record_shape` writes `shape_decisions.csv` (run root):
                          Distribution_Shape (RIGHT_SKEWED / LEFT_SKEWED / SYMMETRIC / UNKNOWN),
                          Value_Scale (RATIO / CHANGE) and the basis (no hedging words), with
                          the approval cells. `make_plan` puts them on the unit, the basis in its
                          note. A large SE on a right-skewed outcome then passes
                          DISPERSION_IMPLIES_SKEW, and a change score leaves the ratio-scale check.

## Finding every cell a hidden end left out, and asking about each bound

`End_Basis=BOUND` (above) is the path; this is how it was used the first time (run2,
2026-10-21). The person asked for a survey, not a fix of the cells at hand: "끝이 없는 칸도
넣어줘야해. 당연히. 그거 전수조사해서 다시 넣어줘". And of the cells they had left unclicked on
the click page: "ai 가 잘 찍은 칸은 일부로 비워둔거야" - an unclicked cell keeps the agent's
reading; it is not a cell to read again.

**Where the left-out cells are.** Two kinds, found from the run's own records:

    whole panels   the grid gate's NO_VARIANCE: the reader found the means and confirmed no
                   error bar anywhere. Every drawn cell is read again, means and ends, as a
                   MANUAL panel (the standing approval for panels a reader missed); the
                   card's series, labels and n stay as they were
    single cells   cells left off a card because no end was visible - the agent's "both
                   ends hidden" (the SPARSE grid, DECISION_BUNDLES.md) and the person's NO_ENDS on the
                   click page. Only those are read

Not surveyed, each for a reason that is written down: a panel that draws no error bars by
design (NO_ERRORBAR, or the paper shows none); a cell whose mark itself is covered (no mean,
so nothing to bound); the baseline cell of a change-from-baseline axis, 0 ± 0 by definition,
where a bound would invent a spread (the person's call, asked on the page); an
individual-subject series of n = 1; a cell the run already holds the person's own reading of.

**The reading spec, one entry per panel**: the image and its SHA-256, the plot box, the
confirmed y ticks as [value, pixel row], the series (the name to write and how each is drawn),
the positions (the label to write and its column), the dispersion type, the bar-top
definition, the readings the run already has (context only), and for a cell the person
placed, `given_mean` - used exactly as `Mark_X_Px`/`Mark_Y_Px`. The reader writes one row per
cell, all CAP or all BOUND:

    CAP     an end it can see whose stem visibly reaches this mark (or a cap in this
            series' own colour where the stem is hidden); one end seen and the other hidden
            is a CAP with one end
    BOUND   no end of this cell can be seen. 1: hidden in its own marker - the marker's
            outer top / bottom edge (a one-sided bar: the top only); 2: hidden under other
            marks - the farthest row, in the direction the bar would go, of what covers the
            place the cap would be; 3: a column whose caps cannot be given to one series -
            the outermost visible cap above / below this mark; 4: CI95 needs both ends, each
            by 1-3. The Note says which rule and what hides the end

Before writing, the reader draws its own readings on the panel, bounds in another colour,
and looks at the drawing.

**Assembling the readings.** A cell whose mean the person placed and whose ends the person
called invisible stays the person's (`Reader_Kind=PERSON`), and its end is a BOUND even where
the agent thinks it sees a cap: the person said there was none, and a bound is asked about
cell by cell. A whole-panel reading is `Read_Route=MANUAL`; a bar with no outline is
`FILL_ONLY`, any other `OUTLINE_CENTER`; labels are ordered by pixel, not by the spec's order.
Then as always: on a copy, the run's fingerprints before and after, backups, then the runs.

**What the first survey found (run2).** 61 panels (47 whole, 14 by cell); 403 readings in 57
panels, 323 caps and 80 bounds. Run again, 44 panels passed machine QC and went to the page,
and 13 did not:

- **No n** (10 panels): these cells reached the n check for the first time. Two checks that
  never saw each other gave the same per-cell n, both MEDIUM (an n from the methods, not
  stated for the figure; values the paper may have dropped), so under the standing rule it
  was not written - the page asked.
- **A bound meets a check made for a cap** (3 panels): `ERRORBAR_STEM_UNCONFIRMED` asks
  whether a cap's stem reaches its mark, and a bound has no visible stem by definition;
  `DISPERSION_IMPLIES_SKEW` reads SE×√n against the mean, and a bound is larger than the spread
  it bounds. The person chose (decision I02, 2026-10-21) that both skip a bound:
  `grid_engine.fig_is_bound`. The SE×√n comparison and the cell's stem check pass over a
  `BOUND_HIDDEN_END` value; the unit's stem question is dropped only when every spread of
  the unit is a bound (one read cap among them and it stands); the ends' order, the mean
  between them and a positive spread are still asked of a bound.
- **SD or SE.** Where a paper says "means ± SD" for every figure, two blinded checks compared
  bar lengths with the numbers in the text: in one figure the bars matched the text's SD/√n
  and not its SD (MEDIUM: one panel to compare), in another the text gave no numbers to
  compare. That is a MEASURED definition (the path above), asked of the person.

**The page asks about each bound.** A bound is R3, so `finalize_batch` takes its panel only
with `--inference-review`: one row per bounded cell, `Inference_ID` from the run's
`inference-review/inference__<Panel_ID>.csv`, `Inference_Confirmed` CONFIRMED or REJECTED,
`Reviewer_ID`, `Reviewed_At`. The run2 page put a small table under each card (cell, mean,
the two ends, method, two choices) and exported one CSV with three kinds of row:

    value rows                as before (Panel_ID, Review_Subject_SHA256, Decision, checks)
    Panel_ID DECISION:<id>    a decision's choice; its subject is the hash of the decision's text
    Panel_ID INFERENCE:<id>   one bounded cell; its subject is the PANEL's, its Note the panel

It refuses to download while an approved panel has a bounded cell unanswered (`finalize_batch`
would hold that panel). Splitting the file checks each INFERENCE row against the run's
questions and writes `inference_review.csv` beside the publication's
`value_review_answers.csv`. Tested on a copy of a real run: a REJECTED bound drops that cell
only (`INFERENCE_REJECTED`; the panel's other values are accepted), a CONFIRMED one is accepted
as `BOUND_HIDDEN_END`. The repository's `value_page.py` does not draw this table yet - the run2
page was built on it outside the repository - so without that page, answer
`inference_review.csv` directly (`finalize_batch --inference-review`; the run writes the
questions).

**A page that replaces an older one.** The survey added cells to panels that an unanswered
page still showed, so the new page replaced it instead of standing beside it:

- a panel whose values the survey changed: the new card; the old card is not asked;
- a panel whose values are unchanged and whose overlay is pixel-identical in the new run (the
  files' hashes differed; the pixels did not): carried over with the older page's second checks;
- a panel whose cells equal a version the person already APPROVED (only the attestation hashes
  differ): not asked again;
- a panel the survey blocked: off the page, and the page's intro says why.

Decisions the older page asked are restated on the new one with the one they replace named.

**The footer, fixed with I02.** The overlay footer's line for `~` was written for a spread from
a cap with no visible stem ("the SPREAD is not measured - the cap may be a cap or a
significance glyph"), and a bound is drawn with the same `~`; a blinded check noticed that
the footer contradicted its rules, and the first page carrying bounds said so in each card's
table. A bound now has its own footer line (`review_overlay.BOUND_NOTE`: no end visible, each
end at the edge of what hides it, an UPPER BOUND), counted apart from unstemmed caps.
It changes every overlay with a bound, so those panels' review
subjects change with the next run.

**Second checks, in practice.** A pass that answers OK with MEDIUM confidence leaves its reason
blank, as its rules say, so the page has nothing to show beside it: put the gist of its report
on the card's note, credited to the check. A check that stops part-way (a usage limit) keeps
its work; resume it rather than starting a new one.

## The rest of the corpus: triage by gap, read by AI agents, checked blind, one page

After the readers and the survey above, many panels are still unread: MANUAL panels, panels a
reader missed, AUTO panels the reader failed on. The person extended the standing approval
for missed panels to reader-failed AUTO panels (2026-10-22, "1,2부터 한번에"), and the aim
stays the same: "내가 판단할 것을 줄여주는 게 목표". Reading every panel is not the aim. The
aim is to read the panels that give the review something it lacks, and then hand the person
one page. The run went through six steps.

**1. Triage by gap.** Join the run's panels to the review's figure gate. P1 is a paper with
no effect outside its figures, so any of its panels may be the only data. P2 is a paper
whose figures could fill an outcome domain that its extracted data lack. Two agents assign
each panel to one of the review's fixed outcome domains, or to NON_TARGET. They work from the
caption, the outcome name, the series and the x labels, each with a confidence. Neither sees
the other or the priorities. The decision is computed from their domains, not judged:

    NON_TARGET               drop
    P1                       read
    P2                       read only if the paper lacks that domain
    individual-subject panel drop (traces of single subjects have no spread to read;
                             the person's precedent E01)

When both agents give the same decision and both are HIGH, it is recorded. When they give
the same decision but one is weaker, it goes on the page as a decision with the computation
shown. When they disagree, the panel is read, because reading costs less than asking.

**2. The reading round.** The spec is the one above ("The reading spec, one entry per
panel"). The whole panel is read, and every end is a CAP or a BOUND under the same rules.
Before the agents start:

- Skip panels whose card declares NO_ERRORBAR, and write that list down.
- Drop the panels the person excluded on an earlier page. This happens at assembly too.
- Give each agent at most 9 panels or 70 cells, so it can hold every crop at once.

An agent may skip a panel only for a reason from a fixed list: no error bars, individual
subjects, a calibration that does not match the printed ticks, a broken axis, series that
cannot be told apart, or a crop of the wrong panel. An agent stopped by a usage limit keeps
its finished batches; resume it rather than starting a new one.

**3. Assembling: what failed the first time.**

- `Raster_SHA256` is required. When the manifest leaves the image hash blank, compute it
  from the run's own raster file, not from the crop the agent saw. Otherwise every row
  fails with `SUPPLIED_READING_RASTER_MISMATCH`.
- Every panel that gets readings has its card's `Read_Route` changed from AUTO to MANUAL
  (`SUPPLIED_READING_ON_READER_PANEL`).
- A cell is dropped from a card through its n: SPARSE removes the cell from `n_by_x`, and
  `n_by_x` takes positive integers only. A card without n therefore cannot drop a cell.
  Keep that card whole and say so on its note. When the n is written later, write it only
  for the cells that have readings, and that makes the card sparse.
- A pixel outside the plot area is refused (`SUPPLIED_READING_OUTSIDE_PANEL`). A bound one
  row past the plot edge moves to the edge, with a Note.
- A step that only replaces readings must not re-run `record_identity`, which appends the
  card's note a second time. If it did, restore the cards from the copy.
- Reading dates are checked against today's date (`SUPPLIED_READING_DATE_FUTURE`,
  `BAD_REGISTRATION_DATE`). On a machine whose clock is UTC, a reading dated in the
  person's time zone can fall in the future. Set the time zone and pass the run date to
  the run rather than writing it into a script.

**4. n and unit, category (2).** Some panels pass reading but lack an n or a unit. Two
blinded agents read the paper's methods, legend and tables. Each answers with ONE (one n for
the panel), PER_SERIES or PER_CELL, and both answers are converted to per-cell values before
they are compared. When they agree and both are HIGH, the n or unit is written under the
standing category-2 approval. A ratio of two like quantities with no printed unit is written
as 'ratio (unitless)' (the person's precedent I04). Everything else goes on the page.

**5. Blinded overlay checks.** Two checks, A and B, look at each overlay in chunks. Neither
sees the other or the readers' notes. Each answers OK or LOOK and names the cells it means.

- A panel that both checks mark LOOK is held off the value cards and asked about as one
  re-read decision.
- A panel that one check marks LOOK goes on the page with that check's words on the card.

The same reading faults came up again and again. In each one the reading was off, not the
figure:

- y ticks placed on the centre of the tick label, not on the tick mark. This shifts every
  value in the panel by 2-7 px.
- A page column rotated by 90°, so x and y were swapped.
- Solid black bars whose outline cannot be told from the fill. Read these as `FILL_ONLY`.
- Caps shared by two series in one column. One reader split them by symmetry; another made
  both BOUND rule 3. That is the same panel read two ways, so the page says which was used.
- One-sided error bars read as two-sided.
- Upscaled scans with edges blurred over 2-3 px.

**Missing and overlapping markers require source evidence.** Follow
[`MARKER_REVIEW.md`](MARKER_REVIEW.md) when a marker appears absent, a crop looks
clipped, or multiple series occupy the same location. Inspect the full source
page and native crop; for vector PDFs, inspect separately painted source paths
before concluding that a covered marker cannot be measured. The read-only
`pdf_marker_evidence.py` helper records source hashes, path ranges, fills and
centers as proposals. It cannot supply an approval, group assignment or accepted
value. Preserve measured x/y pairs, unknown series and unticked axes explicitly.
Recheck the actual revised overlay, distinguish leader-line labels from groups,
require explicit target selection for direct clicks, and bind new or changed
points to a new review subject. The review page shows all cards by default and
keeps approved cards visible. Do not carry an earlier signature onto changed
source evidence. Rehearse acceptance, compare actual accepted bytes and verify a
clean rerun. Keep the sources, actual answers and source-specific forward checks
outside this public repository.

**6. One page.** The page holds the value cards for the panels that passed, and the bound
table under each card. It also holds the decisions: the weak triage calls, the re-read set
and the n/unit calls that did not agree. The intro lists every blocked panel with its reason.
The page refuses to download until every bounded cell of an approved panel is answered.

**A click page must check the side.** On a page where the person clicks the edges of a box
for a named series, one click file labelled a box with the wrong series. The page had not
checked which side of the position tick the click fell on. The apply step now changes the
label only when all three of these hold:

- the click's x lies on the other series' side of the tick;
- the agent had dropped that other series' cell, so there is no reading of it in the file;
- the clicked box does not overlap the agent's box for the labelled series. The test uses
  the box, not the whiskers, because whiskers overlap in a crowded column.

If any of them fails, the step stops and does not apply the clicks. Answers the person
rejected on an earlier page are checked against the new clicks.

**When the person delegates finalization without viewing.** Record the actual
instruction, its scope and date as authorization, and record who inspected the
evidence separately. A direction to finalize AI-reviewed results does not mean
the person viewed an overlay or supplied a point. Do not manufacture a HUMAN
reviewer, signature, `Seen_By_Person` or human-confirmation field to satisfy a
recorder. If a legacy recorder accepts only a HUMAN review, use a separately
authorized delegation/provenance route or leave that recording step blocked.
Complete the evidence work and explain the specific schema limitation; a note
cannot repair a falsely attributed structured field.
