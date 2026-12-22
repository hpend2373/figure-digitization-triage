# Decision bundles, blinded cross-checks and delegation

How open questions reach a person on one page, which of them a second blinded
check may settle, and what the AI carries on without the person. Dated batches
(run2) are records of one corpus: examples, not authority for another project.

## Bundle what is left, so a person decides only what needs a person

At a hundred publications the census of the plans (`make_plan.py` ->
`compile_plan.py` -> `run_batch.py`, read for manifest problems only) leaves a
few hundred open questions: a figure nobody has disposed of, a drawn panel whose
outcome has no name, a monochrome bar whose fill was never declared, a marker
shape nobody named, a tick pair that lands outside its panel. Asked one page at a
time, each costs a person a context switch; asked without a proposal, each costs
them the reading as well. The decision bundle asks all of them on one page, and
**every line carries a proposal**, so the person's work shrinks to the lines
where the proposal is wrong.

    census_copy.py / any census   man_<pub>/ manifests + out_<pub>/manifest_problems.csv
      | bundle_items.py           one question per problem code; measures what the
      |                           raster can answer; the rest needs a proposal from
      |                           someone who LOOKED -> exit 2 and WORK/todo.json
      v                           until every question has one
    spec.json
      | bundle_page.py            one local page: picture, current state, options,
      v                           proposal, reason, who proposed it
    bundle_answers.csv            written by the page; nothing on it is pre-selected
      | bundle_route.py           answers -> one answer file per existing gate,
      v                           all or nothing
    *_answers.csv, unrouted.csv, held.csv, route_log.json
      | census_copy.py            the gates write to a COPY of the run; the same
      v                           census before and after
    compare.json                  what the answers WOULD change, per problem code
      | record_dispositions.py / record_errorbar.py / record_outcomes.py /
      | record_legends.py / record_identity.py --replace / record_geometry.py --replace
      v                           on the real run, --when = the day it was decided
    the next census

The questions, by problem code (`bundle_items.py`):

| section | problem | the question | gate |
|---|---|---|---|
| X | `SOURCE_PANEL_UNRESOLVED`, `SOURCE_PANEL_RUN_LINK_MISSING` | what to do with this figure | `record_dispositions` |
| C | `MISSING_TARGET_OUTCOME_LABEL` on a drawn panel | the outcome's name and unit, or not a target | `record_outcomes` |
| F | `MISSING_SERIES_DISCRIMINANT`, monochrome bars | each series' fill | `record_identity` |
| M | `MISSING_SERIES_DISCRIMINANT`, lines and markers | each series' marker | `record_identity` |
| L | `IDENTITY_DOMAIN_FILL_CONFLICT` | one figure, two legends | `record_legends`, or `record_identity` (MANUAL) |
| K | `CALIBRATION_OUTSIDE_PANEL` | move the tick pair, or the box | `record_geometry` (the box: none yet) |

**Measure what can be measured; ask for the rest.** K looks for tick marks
within 12 px of the pair (spine ticks, gridlines) and proposes PAIRS when every
pair moves onto one inside the panel, BOX otherwise - and BOX is a path still to
build, because neither card gate takes a box from an answer (below). F measures each bar's dark
fraction against the reader's own bands (`FILL_BANDS` must equal
`mark_readers._FILL_BANDS`, and a scenario holds them together): one band is a
proposal, mixed bands are MANUAL. The options are worded in the reader's terms,
because the reader's terms are not a person's: a bar filled white looks "solid"
and is OPEN to the reader, and a person who answered SOLID for black and white
bars meant two plain fills, which in one series is MANUAL. Everything else needs someone to look at the
figure, and `bundle_items.py` writes no spec while any question lacks a
proposal - the questions, the measurements and the pictures go to
`WORK/todo.json` for whoever (a person or an agent) writes them. A proposal for a
question this census did not ask is refused (`STALE_PROPOSAL`). Work that is not
a question - drawing the panels of a PARTIAL figure, a RECROP, a REDRAW, naming an
undrawn panel - goes into the spec's notes as a person's task.

**Undrawn panels are drawn on the panel page, with a proposal on every box.**
`panel_page.py` takes a queue (`pid,fig,axes`) and a proposals file (one JSON line
per figure: crop size and SHA-256, boxes with kind and count, and a note from
whoever proposed them); `record_panels.py` records the answers into
`seg/panel_decisions.csv`. A drawing answers the disposition that asked for it:
`make_plan.py` takes a PARTIAL figure drawn on or after the day of its disposition,
and a REDRAW figure drawn on a later day, as an ordinary figure standing on the
drawn panels, and notes on the figure which disposition the drawing answered
(`drawing_answers`). The panels a PARTIAL figure does not read are drawn as
"no values to read", or - when they hold data that is not a target - drawn with
their kind and closed through `record_outcomes.py` as NON_TARGET. A RECROP is not
answered by a drawing: the crop itself was judged wrong. The records keep days,
not hours, so a REDRAW drawing from the decision's own day is not taken; it may
be the drawing that was refused.

**Three kinds of answer, and `bundle_page.js` decides which.** The page moves
values; the rules are a pure module with its own node suite, as on every other
review page.

- **seen** - the person pressed "직접 보았다" (I looked myself): `Seen_By_Person=1`.
- **approved observation** - the person chose the proposal without looking:
  `Seen_By_Person=0`, `Observed_By` = whoever made the proposal (planted on the
  item), `Approval_Ref` = this answers file, the approver and the date. The gates
  accept it as an approval (`approval.py`) and refuse it when the observer is the
  approver (`OBSERVER_IS_APPROVER`).
- **held** - HOLD writes nothing and claims nothing.

An answer that differs from the proposal is not an answer without "seen": a
choice nobody looked at is nobody's observation - the proposer did not see it
that way, and the person did not see it. A rewritten name (EDIT) is text a person
typed, so it is always seen. "Fill with the proposals" fills empty lines only;
overwriting a line the person chose differently would turn it into an approval
they never gave. The spec itself is refused before a page is built when a line
has no proposal (`NO_PROPOSAL`), no reason (`NO_REASON`) or nobody who proposed
it (`NO_OBSERVER`).

**Every answer names the question it answers.** The CSV carries `Item_SHA256`
(target, current state, options, proposal, reason, proposer) and `Image_SHA256`
(the picture shown). `bundle_route.py` refuses an answer to a page built from
another census (`STALE_ITEM`), an item answered twice, an unseen change
(`UNSEEN_CHANGE`), an approval naming someone other than the proposer
(`OBSERVER_MISMATCH`), an unseen EDIT, an edit to a card that does not exist
(`MISSING_CARD`), two items setting one field differently
(`CONFLICTING_EFFECTS`), and one card touched by a seen answer and an approval,
or by two people (`MIXED_PROVENANCE`) - a card row carries one provenance. **One
refused row and no gate file is written**: a bundle recorded half-way is worse
than one not recorded. A card file named on the command line but absent stops
it, rather than turning every card answer into `MISSING_CARD`.

**A card answer can only change what the gate takes.** `record_identity` and
`record_geometry` rebuild the card from their PROPOSAL row and lay on it only the
fields a person gives - the series, the factors, the read route; the verdict, the
tick values and pairs. A box, an axis region or anything else set in an answer
is silently dropped, so `bundle_page.CARD_TAKES` lists what each gate copies, a
scenario reads those names off the two gates' code, the page refuses an option
that sets anything else (`BAD_EFFECT`) and the router refuses it again
(`FIELD_NOT_TAKEN`). The same rebuild is why a geometry card on a frame a person
drew (`Frame_Source=DRAWN`) goes with its frame as `Drawn_Frame`: without it the
gate stands the new tick pairs on the READER's frame, and the frame the person
drew is gone while only the pairs were meant to change. Both were found by
recording a real bundle on a copy and diffing the cards - a census of problem
counts did not show either.

**No route is not a route.** An answer whose gate does not exist yet goes to
`unrouted.csv` with what it needs. It is not dropped, and it is not written into
a record where it does not belong. The small fixes (below) stay there: their
answer is the approval, and the tool that does the fix is run by hand.

**A panel's outcome and a figure's legends are records of their own.** A panel a
person reads by hand (`MANUAL_DIGITIZE`), or one in a figure set aside for want of
an error definition, never passes the identity page, so nothing gave it the name
the plan requires of every target panel. `record_outcomes.py` takes, per panel
(`<Draft_ID>_P<n>`, the plan's name), LABEL with the name the paper printed, or
NON_TARGET; `make_plan.py` puts the name on a target panel that is not read
automatically - an automatic panel keeps the name its identity card confirmed -
and closes a NON_TARGET panel as `NON_TARGET_OUTCOME` before it gets a unit. A
guess ("TBD", "unknown", "assumed") is refused as a name: a panel that looks named
and is not is worse than one that is plainly unnamed. A name on a panel the plan
has closed is refused too; reopening it is the figure's disposition's job.
`record_legends.py` takes the legend groups of one figure (`p1,p3|p2`); `make_plan`
gives each group its own `Identity_Domain_ID` (`F_<figure>__L<n>`), so the same
hatching may mean "before bed rest" in panel A and "before diuretic" in panel B
without the fill check stopping the figure. One group is the default and is not
written; a panel in two groups is refused.

**Small fixes are tools, each with the evidence it needs.** `clip_frames.py`
cuts a drawn frame back to the picture (a frame drawn to a region that ends at
the picture's edge can overshoot by a few pixels, and the reader stops on a box
outside the image). It moves both cards together - `make_plan` reads identity
only on the frame geometry stands on - by re-recording them through their own
gates, rehearsed in a temporary folder first; a re-recorded card that differs
from the old one anywhere but the frame and the record's who/when means the
proposal was re-made since, and nothing is written. The card keeps the weaker
provenance: a card that was an approved observation stays one even when a person
saw the clip. `rehash_moved_pages.py` repairs rows the review sheet moved to the
next page before it learned to move the page's hash with the page: it rewrites a
hash only when it is exactly the moved-from page's, and stops on anything else.

**Census on a copy, then record.** `census_copy.py` builds a link tree of the
run, real-copies only the files the gates write, records with the gates
themselves (not a re-implementation of them), and runs the same census before
and after. The run's own gate files are hashed before and after, and a change is
`RUN_CHANGED` - a gate wrote to the run instead of the copy. Any gate refusal
stops it before the second census, and so does a gate that falls over
(`GATE_FAILED`, written to `recorded.json` with the others). What a gate is known
to need is checked before the first census, which takes minutes: error-bar
answers need `--pdf-root` and the run's `errorbar_unstated.csv`. Read `compare.json` - every problem code that
moves, by publication - before the gates touch the real run.

**The page holds publisher figures.** It is a local file for the person
deciding; it is not committed, published or shared.

    python3 fdt/bundle_items.py --census CENSUS/ --run RUN --plans PLANS/ --work WORK/ \
        [--proposals proposals.json] --spec WORK/spec.json      # exit 2: WORK/todo.json
    python3 fdt/bundle_page.py WORK/spec.json --out bundle.html --items WORK/items.json --root WORK
    # the person answers on bundle.html and saves bundle_answers.csv
    python3 fdt/bundle_route.py --items WORK/items.json --answers bundle_answers.csv \
        --identity RUN/seg/identity600/identity_decisions.csv \
        --geometry RUN/seg/geometry600/geometry_decisions.csv --out ROUTED/
    python3 fdt/census_copy.py --run RUN --routed ROUTED/ --when YYYY-MM-DD \
        --reviewers reviewers.json --out CHECK/ [--pdf-root PDFS/]
    # outcomes and legends are recorded against the plans they answered
    python3 fdt/record_outcomes.py --run RUN --plans PLANS/ --answers ROUTED/outcome_answers.csv --when YYYY-MM-DD
    python3 fdt/record_legends.py --run RUN --plans PLANS/ --answers ROUTED/legend_answers.csv --when YYYY-MM-DD
    # small fixes, each approved on the page and run by hand
    python3 fdt/clip_frames.py --run RUN --answers clip_answers.csv --when YYYY-MM-DD
    python3 fdt/rehash_moved_pages.py --run RUN [--write]

## Drawn panels to axes and series, on one page

A panel drawn on the panel page is a box on a 200 DPI crop. Before `make_plan` can
plan it, it needs a 600 DPI raster, a confirmed geometry (frame and a tick pair)
and a confirmed identity (x positions and labels, series and their marks, outcome
and unit) on the same frame. This is the path from the one to the other, and it
asks the person one thing per panel: look at two pictures and say whether the
proposal is right.

    # 1. 600 DPI, into a NEW folder - nothing of the run changes
    python3 fdt/panel_to_page.py --run RUN --decisions RUN/seg/panel_decisions.csv \
        --pdfs RUN/seg/_pdf_locations.json --out RUN/seg/regions600_DATE \
        --verified-at DATE --outcomes RUN/outcome_decisions.csv \
        --pages RUN/pages --doc-root PDFS/ --budget 150 [--resume]
    # 2. reader proposals (call again until "남음 0"; a remote shell that dies at 3 min is why)
    python3 fdt/propose_run.py geometry --run RUN --regions RUN/seg/regions600_DATE/panel_regions_600.csv \
        --out RUN/seg/geometry600_DATE --budget 150
    python3 fdt/propose_run.py identity --run RUN --regions .../panel_regions_600.csv \
        --geometry RUN/seg/geometry600_DATE/geometry_proposal.csv --out RUN/seg/identity600_DATE --budget 150
    # 3. a proposal on every panel (PROPOSALS.json, schema in axis_series_page.py), then
    python3 fdt/propose_run.py reframe --run RUN --geometry .../geometry_proposal.csv \
        --identity RUN/seg/identity600_DATE --frames PROPOSALS.json
    # 4. the page - a local file, it holds publisher figures
    python3 fdt/axis_series_page.py --run RUN --geometry RUN/seg/geometry600_DATE \
        --identity RUN/seg/identity600_DATE --proposals PROPOSALS.json --out axis_series.html --date DATE
    # 5. the answers: rebuilt and compared, routed; the new proposals appended - on a COPY first
    node fdt/axis_series_recheck.mjs axis_series.html axis_series_answers_DATE.csv
    python3 fdt/route_axis_series.py route --answers axis_series_answers_DATE.csv --proposals PROPOSALS.json \
        --geometry RUN/seg/geometry600_DATE --identity RUN/seg/identity600_DATE --out ROUTED/ \
        --reviewers reviewers.json [--rename TYPED=REGISTERED]
    python3 fdt/route_axis_series.py merge --run COPY --geometry ... --identity ... \
        --regions .../panel_regions_600.csv --when DAY --write
    python3 fdt/record_geometry.py --proposals COPY/seg/geometry600 --answers ROUTED/geometry_answers.csv --when DAY
    python3 fdt/record_identity.py --proposals COPY/seg/identity600 --answers ROUTED/identity_answers.csv --when DAY
    # census on the copy, compare, then the same on the run with backups

**Only the panels that need it, from a new folder.** `--verified-at` takes one
panel page's drawings; `--outcomes` leaves out the panels already closed as
NON_TARGET, which would otherwise get proposals and come back to a person. The
rasters, regions and proposals go into dated folders; the run's own
`seg/regions600`, `seg/geometry600` and `seg/identity600` are touched only by
`merge`, with a backup, after the answers.

**Find the inputs; never guess them.** A draft's `Page_Raster` can be the absolute
path of the session that made the run. `--pages` looks for the part after `/pages/`
under the run's page folder and takes it only when its SHA-256 is the draft's
`Page_Raster_SHA256` (`PAGE_RASTER_CHANGED` otherwise). A PDF missing from the
locations file is found by name under `--doc-root` or one folder below it,
compared in NFC because a Mac may store the name decomposed; its SHA-256 is
checked against the draft as always.

**The proposals are written by looking, not by reading numbers.** Whoever writes
PROPOSALS.json (an agent, as a rule) looks at the whole figure and at both
overlays of every panel, and measures on the raster what the picture shows. The
rules that made the 2026-10-16 batch (96 panels, 27 figures) pass both gates:

- **Precedent first.** The same paper's confirmed cards decide the factor names, the
  series names and marks, the outcome naming (a breathing condition or a group in
  the outcome's name, as the paper's other figures have it) and MANUAL. A new
  factor name is taken from the corpus vocabulary before it is invented.
- **The reader's tick values stand when they agree with the print.** When the reader
  refused, or its residual is a few pixels, type the top and bottom values at the
  reader's measured tick rows, or at the tick rows measured on the raster (`rows`).
- **Redraw a frame that is not the plot**: one that takes in the title or the x
  labels, or cuts a group in two. On the axis lines, in whole pixels (the geometry
  gate rounds and the identity proposer truncates, so a .5 frame splits the two
  cards), then `reframe` - `axis_series_page.py` stops on `FRAMES_DISAGREE` otherwise.
- **Not read by the reader** (identity REJECTED, read by a person) when x is a
  measured value per point (correlation scatters, Starling curves, anything on a
  continuous measured axis) or the curve is a dense time course. Name the
  precedent in `say`.
- **Only what is drawn as a series is a series.** Individual lines are not series;
  a mean drawn apart is ("Mean", R6). Series that share colour and marker, or use a
  shape the reader does not know (TRIANGLE_DOWN, STAR, a circle with a cross), are
  MANUAL with a `cue` for each.
- **x is where the marks are**: group centres for bars and boxes, the mean symbol's
  column when means are drawn beside the labels, the data columns when the axis is
  numeric (`GRAVITY_LEVEL` at 0, 0.16, 0.38, 1 G). Measured on the raster - tick
  marks, bar tops, error-bar columns - not from a screenshot.
- **What a person must see goes in `look`**, not into the decision: a figure whose
  values repeat another's, a one-position x axis, a group name taken from the
  caption. Duplicates are closed later as outcomes, not here.
- **SCATTER only when x is a measured value.** Individual points beside a mean, at
  two or three category positions (before/after), are a positional mark: LINE_MONO
  with the mean as the series, as the corpus's 54 such cards have it. SCATTER there
  makes the plan an association and the census charges four codes per panel.
- **Leave `line_style` blank on LINE_MONO.** Its reader matches by marker only, and a
  line style it will not apply stops the plan (`LINE_STYLE_NOT_READ`); series that
  differ only by line style are LINE_MONO_STYLE.

**The page asks to look, and preselects the rest.** Every card opens with "as
proposed" chosen for both parts; "I looked at both pictures" is never preselected,
because choosing is judgement and looking is a witness. A wrong part is switched
to "needs fixing" with a note, or held; those come back in `not_accepted.csv` and
are asked again on a page of their own (`--subset`). "As proposed" exports the
gate row the geometry and identity pages' own `verdictOf` build - the page adds no
rule of its own except emptying a unit the reader read where the figure has none
(`unitBlank`, written into the Note).

**Route all or nothing; merge, then record, on a copy.** `route` refuses an answer
that was not seen, has no name, answers a panel twice, or carries a gate row for a
different panel, reviewer, witness or verdict than the proposal - and then writes
nothing. `merge` refuses a Proposal_ID already in the run, a target that is a link,
a column the target lacks that a new row fills (a column every new row leaves blank -
a decision column the proposer gained after the run's file was written - is left
out), a different picture under the same name, and a backup that already exists. In the 2026-10-16 batch the routed test answers were taken by
both gates for all 96 panels on a copy, and every confirmed identity stood on the
geometry's frame.

## When the answers come back

The page's answers are a person's claim; before anything is written, check that
they answer the questions the page asked, under a name the records know, and find
out what they will change - on a copy.

1. **Rebuild every row.** `node fdt/axis_series_recheck.mjs PAGE.html ANSWERS.csv` takes the
   proposals out of the page and rebuilds each "as proposed" gate row with this
   checkout's `verdictOf`; every row must be the same, field for field, and "fix" or
   "hold" rows must carry none. A difference means another page, another proposals
   file or a hand-edited answer. (A page built by an older version may differ for
   that reason alone - rebuild it with this version and compare again.)
2. **Names against the registry.** `route --reviewers` stops on a name the registry
   does not have (`UNREGISTERED_REVIEWER`). The 2026-10-17 answers came in as `miyeop`
   for `minyeop`; the gates write names as typed, so a typo becomes a second person.
   The fix is a person's call, made once (run2: "검토자 이름은 모두 minyeop으로 통일") and
   passed as `--rename miyeop=minyeop`: the answer and its gate row change together,
   the gate row's Note says so, and the downloaded file stays as it was typed.
3. **Merge and record on a copy, then the census.** A link tree of the run with real
   copies of the files `merge` and the two gates write (never a link to a directory
   of the run); `merge --write`, `record_geometry`, `record_identity`; the run's own
   `seg/*600` fingerprints compared before and after; `census_copy.census` on the run
   and the copy, with `--file-root` the run itself (`compile_plan` refuses files that
   resolve outside the file root, and a link tree's files do). On 2026-10-17: 192
   rows, recheck 192/192, both gates 96/96 with nothing refused and no old row
   changed, census 98 -> 70.
4. **The next bundle comes from that copy's census.** What the census still asks is
   the next page (`bundle_items.py` on the copy's census, with proposals): outcome
   names of the panels a person will read, cards the census charged, error
   definitions. Questions no question code covers go in as `extra_items` with an
   effect on an existing gate, or `{"gate": null, "needs": ...}` when no gate takes
   them yet. Answer the page with every proposal (name TEST) in a browser, route it,
   and run `census_copy.py --run COPY --file-root RUN` on top of the first copy: on
   2026-10-17, 56 items, nothing refused, census 70 -> 2 (one RECROP left, a person's).

Rules that came out of that bundle:

- **Names come from the axis title and the panel title**, so a name question shows
  the panel with a margin wide enough for both (`bundle_items.NAME_PAD`).
- **Close a panel whose y values repeat another's.** The same means plotted against a
  second x (calf resistance against burst rate, then against total MSNA) is one
  outcome twice: name the first, close the second as NON_TARGET with the reason.
- **A continuous trace whose stage means are drawn elsewhere with their errors** (a
  14-subject mean time course beside bars of the same stages) is proposed NON_TARGET:
  reading it by hand adds no summary statistic. The person can still name it.
- **"95% confidence intervals" in a caption is not always the error bar.** In a
  caption about regression ("broken lines show the 95% confidence intervals") it is
  the band of a fitted line; the bars are whatever the statistics section says
  ("Data are given as the mean ± SD"). Two such figures read as CI95 in run2.

**Error definitions the old pending list does not know.** `errorbar_unstated.csv` was
made before the panels were counted, so a figure opened later, or one whose caption
a rule misread, used to be `NOT_PENDING`. `record_errorbar --plans PLANS/` (the plan
folder of the current census) also takes:

- a figure the plan is still waiting on - no definition found anywhere (in run2 one
  figure with no bars, NO_ERRORBAR, and one with bars and no definition, DROP);
- a figure whose definition a rule read from the caption or the document, as a
  correction: a figure answer only, the reason in `Note` (`CORRECTION_UNEXPLAINED`),
  and a type other than the reading (`SAME_AS_READING`). The two run2 figures read
  as CI95 from a regression band are of this kind; their statistics sections say SD.

A document-level answer never reaches a figure that came from the plan, and a figure
a person already decided is not pending (that is `--replace`). `census_copy` gives
the gate the census's own plans. `bundle_page` asks a quote only of an answer that
names a dispersion: DROP must not carry one (`record_errorbar` refuses it) and
NO_ERRORBAR needs none, so a bundle can route both.

`make_plan` no longer falls back to the 200 dpi crop when a region's `Raster_600` file
is missing (the 600 dpi boxes then sat on the wrong picture, and the run stopped only at
reading time, `INTERNAL_ERROR`): the panel stays unauthored with `RASTER_600_MISSING`
and the file's path, on the panel and on the figure.

## A second check that did not see the proposal, before the person

On 2026-10-18 the person answered a 54-item bundle, chose the proposal on 53, and
said checks like these should be automated: "이 정도 검사는 ai로 자동화하는 게 좋을 거
같아. 앞으로 그렇게 해주도록". The standing approval they chose: **an item is written
without the person when a second check that never saw the proposal answers it the
same way, with evidence and HIGH confidence; everything else goes to the person.**
`cross_check.py` is that rule.

    spec.json + items.json            (bundle_page.py, as before)
      | cross_check.py brief          question, target, options WITHOUT effects, pictures,
      v                               the review's rules - no proposal, why, facts, now,
    brief.json                        or who proposed (BLINDED, checked by the scenarios)
      | a second agent answers it     choice, HIGH/LOW, evidence (quote + page, a card or
      v                               plan fact, what was measured), a name if it names
    verdicts.json
      | cross_check.py split          agreed + HIGH + evidence -> auto_answers.csv
      v                               the rest -> person_spec.json (with the second
    auto_answers.csv, person_spec.json, cross_check.json      check's answer in its facts)
      | bundle_page.py person_spec.json -> the person answers only those
      | cross_check.py merge          one answers file -> bundle_route.py with the
      v                               ORIGINAL items.json, then census_copy, then the gates

An automatic line is an **approved observation** (`approval`), never a seen one:
`Seen_By_Person=0`, `Observed_By` = whoever proposed it (the item's own, so
`bundle_route` checks it as it checks any approved line), `Verified_By` = the person
who gave the standing approval, `Approval_Ref` = where that approval is, which second
check agreed, and the hash of its verdicts file. Its `Note` carries the second
check's evidence. A name (LABEL) is written as the proposal wrote it, and only when
the second check wrote the same name and unit (case and spacing aside).

Still the person's, however sure both checks are:

- **new paths and code changes** - an item whose target is `fdt:...`, or one marked
  `person_only`;
- **a person's own text** - an EDIT proposal (`bundle_route` refuses an unseen EDIT);
- **disagreement, LOW confidence, no evidence, a different name, a hold, no answer**;
- **an item on the same identity or geometry card as an item the person still has**
  (`SHARED_CARD`): two answer files built from one card row overwrite each other, so a
  card is answered from one side only;
- anything a gate takes only as seen (`record_panels`, the seen-box of any page) -
  those gates never see an approved observation.

`split` stops when the second check has the proposer's name, when the proposer has
the approver's name, when the verdicts do not say who checked, when the standing
approval or its reference is missing, on two answers to one item, on an answer to an
item the brief did not ask, and on a spec and items file from different builds.

What independence means here: the brief carries nothing of the proposal, and the
prompt that starts the second check names what it may open - the brief, the
pictures, the paper's text, the run's records (cards, plans, earlier decisions) - and
what it may not: the spec, the items file, the bundle's own notes and answers. Two
instances of one model are independent in what they saw, not in how they reason; a
habit both share will agree with itself. That is why the evidence is kept on the
line and the person's page shows the second check's answer next to the proposal.

    python3 fdt/cross_check.py brief --spec WORK/spec.json --out WORK/brief.json --rules rules.md
    # second check(s): answer WORK/brief.json -> verdicts.json {"verifier": ..., "verdicts": [...]}
    python3 fdt/cross_check.py split --spec WORK/spec.json --items WORK/items.json --verdicts verdicts.json \
        --approver NAME --approval-ref "where the standing approval is" --when YYYY-MM-DD \
        --answers-file bundle_answers.csv --out XC/
    python3 fdt/bundle_page.py XC/person_spec.json --out person.html --items XC/person_items.json --root WORK
    python3 fdt/cross_check.py merge --auto XC/auto_answers.csv --person person_answers.csv \
        --record XC/cross_check.json --out bundle_answers.csv
    python3 fdt/bundle_route.py --items WORK/items.json --answers bundle_answers.csv ... --out ROUTED/

**Measured once, on a bundle the person had already answered** (run2, 2026-10-18; four
blinded agents, 52 verdicts for the 52 items that are not `fdt:` paths). The rule would
have written 43 items without the person and sent 11: 2 new paths, 3 disagreements, 6
LOW. Of the 43, 42 are what the person chose. The one that is not is the only item on
which the person had departed from the proposal - a panel both checks closed as "not a
before/after comparison", which the person chose to read. So agreement between two
instances of one model is not agreement with the person; it is a cheaper first filter,
and the line says so (`Seen_By_Person=0`, both names, the evidence). The three
disagreements were worth a person's look: in one, the second check measured the bars
and showed that reading them as SD makes a difference the paper calls non-significant
come out at p < 0.01 - evidence the proposal had not weighed. Merged with the person's
own answers to the other 11, the automatic file routes in one pass against the
original items with nothing refused.

### The same idea before the value review: a second look at every overlay

The value review asks a person to look at each queued panel's overlay. Before the
page is built, two agents look at every overlay separately (run2, 2026-10-19: 156
panels, two passes of eight agents). Each sees only the overlay and the read numbers
of its panel - no reading notes, confidence or earlier answers - enlarges every mark,
and answers OK or LOOK with the cells and a one-line reason in Korean. A panel goes to
the front of the page when either pass says LOOK or is not HIGH. **This orders the
page and says where to look; it approves nothing and fills no confirmation box.**

On run2 the two passes agreed on 148 of 156 panels (87 OK, 61 LOOK), and what they
found was mostly not for the person to reject one by one but for the code to fix:

- **Box whiskers ended at the far edge of the point on the cap, not at the cap.**
  One paper draws its minimum and maximum subject on the caps; `read_box_violin_panel`
  took the stem's last row, 5-7 px past the cap on every capped whisker. It now takes
  the middle of the cap the stem ends in (`_cap_at_stem_end`; no cap, the stem's end).
- **The stem was looked for at the declared x.** Four pixels off, the three-pixel
  column found only the points stacked on it and read whiskers 15-23 px short. It is
  now looked for at the middle of the box's own rules (`_box_middle`) - rules that
  cross the group's column, so a box glyph beside it is still not its box. Two grey-box
  panels whose declared colour was the points' orange, read before as rows of points,
  are now refused instead.
- **A marker reader's error-bar ends were never drawn.** The line and point readers
  report `Errorbar_Top_Px`/`Errorbar_Bottom_Px`; the overlay drew only `cap_px`, so
  neither the person nor the checks could see the ends. `review_overlay` now draws
  them for any mark that carries no cap of its own.

After the fixes (816513b) the Mac census ran again (98 publications clean, 154
panels, 1,329 values). The 103 panels whose overlay and values were byte-identical
kept their checks; the 51 that changed were checked again by two fresh passes. The
page then had 29 panels in front and 125 behind, against 69 and 87 before the
fixes. What stayed in front is for the person: a few readers' marker centres 10-24
px off (one paper), box rules read on rows of points (two panels), a collapsed lower
whisker read on a point, bar styles that may or may not be one series. Where a check
asked about the order of position labels, the printed axis was looked up and the
answer written on the card as a fact with who checked it - not as a verdict.

Found by `finalize_batch` after the person answered: all eight approved panels of
publication 323 were refused for METHOD_EVIDENCE_INCOMPLETE. The colour bar reader
asked its own mask about one pixel - the middle column, four rows under the top -
and 323 draws two-sided black error bars down the middle of red and blue bars, so
that pixel was black on all 141 bars and `own_mask_hit` was 0. It now asks at three
points (the middle and a quarter of the width either side) on the first row of the
bar's body, below the outline and its ramp; the 141 bars read the same numbers and
now carry `own_mask_hit=1`, `mask_overlap=0`.

Found while testing the page end to end, not by the checks: a value page built
without `--when` exports `Reviewed_At=""`, which `finalize_batch` refuses on every
row; the page exports HOLD, which `finalize_batch` takes only as APPROVED/REJECTED
(it flags HOLD and goes on); and `finalize_batch` removes the previous run's stamp
first, which a folder that forbids deletion (the Mac bridge) refuses - move it aside.

## What the AI carries on without the person

After the bundles of 2026-10-18 the person said the rest could go to the AI: "남은 건 ai로
자동으로 넘길 수 있을 거 같은데". What remains falls into four kinds:

1. **A path the person already approved on a page** (an item whose answer was BUILD,
   FIX, MOVE, or whose effect was `needs`). It is built without asking again. The gate is
   the package's own: scenarios for every way the path could write wrongly, each new
   guard reverted once in a scratch copy to show a scenario turns red without it, both
   CI profiles green. Then the answers that waited
   for it are recorded the usual way - on a copy first, the run's own fingerprints
   guarded, the census before and after, backups, then the runs - and the person gets a
   report, not a page.
2. **What the papers state**, missing from the records (a group's n, a unit). Use
   the existing evidence and cross-check gates: agreed, HIGH and evidenced facts
   may be recorded under the user's delegation. Finish source checks first.
   An unresolved factual question stays on source hold unless the person has
   information or a genuine choice that can resolve it; do not ask them to guess.
3. **An existing analysis policy**, applied within its approved scope. Verify its
   conditions and exceptions, apply it, and record the affected set and approval
   reference. A new panel is not a reason to ask again about the same approved
   category or method. A named-target approval does not expand itself to a category;
   consult the actual rule and later delegation. [ANALYSIS_RECONCILIATION.md](ANALYSIS_RECONCILIATION.md)
   gives the source, duplicate and variance checks needed before applying it.
4. **Still the person's**: a consequential choice not covered by an existing rule
   or delegation, a change to the review's protocol, and actual human value
   attestation. `finalize_batch` takes a registered person's look at the overlay;
   source-backed AI recording does not invent that claim or grant clinical
   synthesis eligibility.

The three paths built under (1) on 2026-10-18:

- **A panel this gate closed, reopened by this gate.** `record_outcomes --replace` takes
  LABEL on a panel the plan closed *only* because of this file's own NON_TARGET row (the
  plan's reason starts `outcome_decisions:`). A figure's disposition, NOT_DATA, an answer
  without `--replace`, or a plan saying so with no NON_TARGET row in the record is still
  `PANEL_CLOSED`. (run2: a panel closed as the duplicate of another figure's column had to
  come back when that column's axis turned out to be borrowed.)
- **`RASTER_600_MISSING`** in `make_plan` (above).
- **`move_panels.py` - a drawn panel credited to the wrong figure.** A crop that holds two
  figures gets panels drawn for both; the ones that belong to the other figure move to it
  with everything that names them: the drawn boxes and 600 dpi regions (Draft_ID, index),
  every geometry and identity CSV - proposals as well as decisions, because `--replace`
  rebuilds a card from its proposal row - including other columns that name a moved card
  (a shared axis), the outcome rows, and the overlay images (copied, not removed). The
  target's "no panels" row goes. It refuses a move onto itself, across papers, of a panel
  the source does not have, onto a figure already drawn, over any name already taken,
  from a figure with legend groups (written by panel number), and without an approval
  reference; and without `--write` it only shows. The target's disposition (a RECROP, say)
  is changed through `record_dispositions`, not here.

    python3 fdt/move_panels.py --run RUN --from DRAFT_A --panels 2,4 --to DRAFT_B --when YYYY-MM-DD \
        --approval-ref "where the person chose MOVE" [--write] [--log moved.json]

Recorded the same day on run2, with no page: the reopened panel (an approved observation
naming the answer that chose it) and the move with its RECROP withdrawn, rehearsed on a
copy, then the container and the Mac with the same fingerprints. A run may hold old review
CSVs among the cards that the copy did not have; the move renames inside them too, and
their before and after go in the log rather than the comparison. The census on real crops
went from 2 manifest problems to none: 98 of 98 papers compile and run clean.

**What the census says about the values, before anyone reads them.** The census is not a
reading run - it is read for manifest problems - but its runs do read, and on run2
(2026-10-18, real crops, 98 papers) no value passed machine QC. The reasons are not the
readers' alone: `N_Outcome` is missing on 804 units in 76 papers (nobody has entered the
groups' n), 4,635 declared factor levels were never read (the reader found fewer marks
than the card declares), and 705 grids miss cells. The n is category (2) above: stated
in the papers, carried by the identity card (`N_Outcome` is a field the card gate takes),
so it can go through a bundle and the cross-check. The unread levels are the reading
path's: G01, decided by the person on 2026-10-18 ("1로 가자") - see
[SUPPLIED_READINGS.md](SUPPLIED_READINGS.md).

**The n, recorded on run2 (2026-10-19).** 808 units without `N_Outcome`, one item per
identity card, options N (the number goes in the item's text, so the blinded check writes
its own and `TEXT_DIFFERS` compares them), NOT_ONE_N, NOT_STATED, UNCLEAR. Four proposer
instances read the papers' methods, captions, tables and results with quotes and pages;
four checkers that never saw a proposal answered the same brief from the text, the panel
and the packet. 627 agreed with HIGH and evidence: 411 cards got their n through
`record_identity --replace` (rehearsed with `census_copy`, the same fingerprint on the
container and the Mac), and 216 agreed there is no single n. 181 went to the person on a
second page whose options carry both checks' numbers, so whichever the person picks goes
through the same gate. Sent to the person whatever the checks said: a proposal of
"unclear", an n derived only from an ANOVA's degrees of freedom, and an n of 1 on a panel of
individual subjects (whether such panels enter the pool is the review's protocol, not a
paper's statement). The two instances disagreed on individual-subject panels - the
proposers wrote 1 per plotted point, the checkers the number of subjects drawn - which is
exactly why that kind stays the person's.

**A group's own n (built 2026-10-19; the person: "1은 만들어주고").** `N_Outcome` is one
number per card, and a panel whose series are groups of different size (women and men,
finishers and non-finishers) has none - its values failed machine QC however well they
were read. Each group now carries its own:

    identity card    Series[i].n, a positive whole number; all series or none
                     (SERIES_N_PARTIAL), never beside the card's N_Outcome (N_TWICE),
                     never anything else (SERIES_N_BAD) - `record_identity`
    make_plan        the plan's series get n_outcome and n_source; a bad value is
                     carried as written so the batch layer refuses it out loud
    compile_plan     series_n.csv (Panel_ID, Series_ID, N_Outcome, N_Source), an optional
                     manifest written with its header when nobody has one, hashed either way
    batch layer      unknown panel or series, a series twice, not a whole number, no
                     source, some series but not all, beside the unit's n, a unit that is
                     not continuous or a quantile summary - all refused before the run
    run_batch        each value carries its group's n as N_Cell, found by the level its
                     series puts in the Cell_Key (a value row names no series)
    grid gate        a unit whose cells carry their n is not missing one; a cell without
                     it beside cells with theirs is; N_Cell must be a whole number and is
                     never beside the unit's n; the SE-implies-SD check reads the cell's n
    finalize         re-gates the raw file with N_Cell, and a candidate whose N_Cell is
                     not the raw row's is not derived from it

Filled from the papers the same way as the card's n - a bundle item per card whose
BY_SERIES answer is the text `name=n; name=n` in the card's series order, proposals with
quotes, a second check that never saw them, the cross-check rule - and what it does not
cover stays without n: an n that changes along the x axis (time points with dropouts,
groups laid out on the x axis) is per cell, not per series.

Recorded on run2 the same day: of 267 cards where a check had said the n differs per
mean, 185 agreed with HIGH and evidence - 103 got each group's n (303 series) and 82
agreed the n changes along the axis - and 82 went to the person, merged with what was
left from the first n bundle into one page whose every offered number goes through the
identity gate. Rehearsed with `census_copy`, the same fingerprint on the container and the
Mac; the Mac census (real crops, all 98 papers clean) went from 619 values passing machine
QC to 1,195, 576 of them carrying a group's own n.

**And a cell's own n (built 2026-10-19; the person: "9개로 해야할 거 같아", "화살표로
분마다 n").** A time course drawn "until 50% of the subjects had finished", with an arrow
at each subject's finish, has a different n at every minute, and each group stops at a
different minute. The same path, one level down:

    identity card    Series[i].n_by_x = {x label: n}; keys are the card's x labels
                     (SERIES_N_X_UNKNOWN), never beside the series' n (SERIES_N_TWICE)
                     or the card's (N_TWICE); a series with n_by_x counts as having its
                     n for SERIES_N_PARTIAL; a series may say n and another n_by_x
    make_plan        n_by_position keyed by position id; an x label a series does not
                     name is a cell it is not drawn at, so the unit's grid is SPARSE,
                     with the justification spelled out per series
    compile_plan     one series_n.csv row per cell, with Position_ID - a column written
                     only when some cell has its own n, so every other batch is byte for
                     byte what it was (BM.SERIES_N_OPTIONAL_COLUMNS)
    batch layer      a position the panel does not declare (SERIES_N_POSITION_UNKNOWN),
                     a series said both per series and per cell (SERIES_N_LEVEL_MIXED),
                     a cell twice (SERIES_N_DUPLICATE)
    run_batch        N_Cell from the cell's own row (series AND x level in the Cell_Key),
                     else the series' row

Pinned in `tests/test_series_n.py`.

Which minute an arrow counts against is a reading, not arithmetic, so check it against the
figure. Count n(m) as the subjects still testing at some moment of the minute that ends at
m, `#{finish > m-1}`, not `#{finish > m}`: under the stated rule a curve stops at the last
minute with n > N/2, and in the figure this was built for the after-bed-rest curves of all
three groups stop exactly there under (m-1, m] and none does under [m, m+1). The
before-bed-rest curves run one or two minutes past it in two groups under either count;
the card's note says so instead of bending the count to fit. Two blinded readers per
figure read the arrows (counts equal to the caption's n, times within 0.05 min); an arrow
within 0.15 min of a minute boundary can move that cell's n by one, and the note lists
those cells. A cell whose two error ends are both hidden has a mean and no spread: it is
left out of the card (the grid is SPARSE) rather than given a guessed end.
