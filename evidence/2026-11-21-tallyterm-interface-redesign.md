# Evidence: the tallyterm interface redesign with agents (November 2026)

## About this file

tallyterm belongs to the maintainer and lives in a private repository. It is a native desktop program for one
person: a window with a list of agent sessions on the left and live terminals on the right, written in Rust with the
iced 0.14 toolkit, which draws every pixel itself (there is no browser engine, markup or style sheet inside). This
file is our summary of the project's records for the week that began on 2026-11-21 and ended on 2026-11-28: the
report of the checklist route's first step, the review record and its four baseline files, the design pages (one in
words, five choice pages with their numbers, one study of reference photos), the status files of the packages that
built and checked the work, the owner's dated decisions and the coordinator's handoff for those days. It also reads
four notes the project's coordinator posted to this collection's private tracker: one before the route ran, one
after it, one after the owner's first use and one after a night of work on the looks. Those notes are a summary;
where a record and a note differ we follow the record and say so. It was written on 2026-11-28 from copies of the
records kept in the maintainer's private archive, taken at the project's commit of that day.

Every record behind it, apart from the owner's words it reports, was written by model sessions: the workers ran on
Opus 5.5 at high or medium effort, with Sonnet and Opus subagents as reviewers, researchers and helpers; the records
read here do not name the coordinator's model. Nobody outside the project has checked any of it, so it is never
independent evidence. Numbers appear as the records give them; where two records disagree, both are shown. The
owner's words are paraphrased. It is the first case in this collection that is not a web page, and the run met the
checklist's web wording at almost every question; what stood in for each part is in "Running the route without a web
page".

## The product and why it was redesigned

The owner uses the app every day to watch and steer many agent sessions. On 2026-11-21 the owner asked for three
things: a Settings screen with fewer and clearer options, a better session list, and different looks for the whole
app, naming pixel art as one example. Later that evening the owner added that the hover over a session was too
simple and confusing. An earlier rebuild of Settings, on 2026-11-07, had been undone after the owner preferred the version before
it, and the owner had already said once that its options did not say what they apply to or when.

## Timeline

| When | What happened |
| --- | --- |
| 2026-11-21, evening | One worker runs step 1 of the checklist route, read only, and reports 11 marks and 13 proposals; the owner says to go ahead with what is recommended and hands over the decisions that are not taste. |
| 2026-11-21, evening and night | The baselines, a job-walk test and a word-contrast fix land; three choice pages go to the owner (Settings sketch cards, hover and row cards, pixel looks); the owner picks the hover and five of six pixel looks and asks for everything; a design in words fixes that a look is data. |
| 2026-11-21, night | Detail pages for the hover card and for Settings follow; the owner approves the hover and says not every step needs the owner's eye. |
| 2026-11-21 night to 2026-11-22 morning | The look tokens land before the owner sleeps; then packages build five pixel looks, retro effects for terminals, the hover card, keyboard focus, six row styles and Settings as one wide sheet, the coordinator's pick. |
| 2026-11-22, afternoon | The owner uses the build for the first time: praise for the looks, and faults no count had flagged (see "First use by the owner"). |
| 2026-11-22, afternoon to night | The owner picks another Settings sketch, sees its detail page, picks a variant; a second looks page draws twelve looks and the owner takes all of them; a token layer in four steps, then the twelve looks; a rebuild of Settings as columns that guide; the app's own text size; an exit while switching looks found and fixed. |
| 2026-11-22, night | A release of the build; the third note to this collection. |
| 2026-11-28, day | The owner reports parts of the looks outside their panels, asks for looks copied from photos of the real objects, a new cyberpunk look and curved screens; a layout-bounds test and a study of reference photos follow. |
| 2026-11-28, night | The owner leaves the machine running and hands the night's decisions over; packages make the looks real group by group, add the new look and curved glass, and a final pass draws every look with the owner's values. |
| After the night | The owner, away, sees pictures sent as files, approves, and asks for the curved frame on the terminal alone; that becomes its own choice. The fourth note to this collection. |

## Running the route without a web page

### How step 1 ran

One worker session read the checklist and its procedure from a local copy of this collection's public repository
(the procedure says to download it; the brief pointed it at the copy instead). It changed nothing in the product. The project forbids opening a window outside hidden tests and forbids
synthetic key input, so the run counted from the code and from the project's headless render tests (pixel pictures
drawn by the toolkit's test driver), and ran the test suite once (215 tests passed). The 21 jobs were derived from the
product's own documents and help and marked as needing the owner's confirmation. The coordinator asked for a short
head above the route's template (a table of the eleven marks, then one line for each proposal) and relayed that head
to the owner.

### What each question met

| Question | What the text assumed | What the run used instead | Mark |
| --- | --- | --- | --- |
| 1 | each full page load is a screen; a newcomer begins on a start page; static counts come from routes and forms | clicks and keys only, since everything happens in one window; the default list with Settings closed as the start; counts read from the code that handles each message and draws each view | gap: 21 jobs, none with a baseline |
| 2 | a test of a whole job drives a browser or replays HTTP requests | the toolkit's in-process test driver, which clicks widgets found by the words they show, over fake sessions | partial gap: a click test for 5 of the 21 jobs, for none of the 4 in Settings |
| 3 | some rule checker exists for the page or its templates | none can run: iced 0.14 gives assistive software no tree of controls, so platform checkers would see one opaque window; candidates listed from the code instead (no control is named for assistive software; 18 colour squares with neither name nor tooltip) | gap: no checker run is possible |
| 4 | pairs come from design tokens and style sheets, used pairs from selectors | the colours are fields of a struct in the code; used pairs were found where a colour is passed to text; the project's contrast test was read and turned out to treat coloured words like marks, at 3:1 | gap: of 216 text pairs, 73 under 4.5:1 |
| 5 | static web proxies (tab order attributes, roles, clicks bound to elements that are not controls) | does Tab move focus at all, which widgets can hold focus, which actions have a key | gap: none of the 132 Settings controls could be reached from the keyboard |
| 6 | style values outside the tokens; pages drawn with real data | counted from the Settings code in the state the test pictures use (the data are fake, so the internal names counted are a floor); for each control, whether the decisions log shows the owner asking for it | partial gap: 132 controls, 27 labelled options, 8 never asked for in the records |
| 7 | — | one model adviser's suggestions had been built while the owner was away; no item rated by people | gap |
| 8 | — | no model acts as a user of the app; the command line does have a model walking it, and the checklist leaves open whether a command line counts as the interface | not applicable |
| 9 | session logs for tool calls; whether each choice page is one file a phone can open | status files in place of session logs (the brief ruled out reading transcripts); 3 of 15 choice pages were single files, which cost nothing since the owner opens them at the machine | partial gap |
| 10 | — | 53 test pictures and 6 contrast tests gate every change; none of the job, keyboard or control counts do | partial gap |
| 11 | it applies when a redesign deletes or swaps out a page | Settings was to be rebuilt in place, which also removes controls; the run used its table of every Settings control as the list ahead of time | not applicable, list kept |

The report template's line for a running page offers two answers, used or not; this run sat between them (pictures
drawn headless, no live window). The route treats a measured accessibility failure as a cost seen, so a "do", and
also says an owner's earlier choice stays the owner's; the owner had declined keyboard reach on 2026-11-08 for the
time being, so the worker put it under "later" and named that choice. The same evening the owner told the
coordinator to drop every such earlier postponement, and keyboard reach was built.

### The proposals and their fate

| Proposal | Recommendation | What happened |
| --- | --- | --- |
| Write the four baselines first | do | built the same evening |
| A job walk as a test with committed counts, Settings first | do | built: it walks 14 of the 21 jobs and names why the other 7 are not walked |
| Faint words up to 4.5:1 | do | built after the owner's hand-over |
| Coloured words up to 4.5:1 in each theme | do | built with the faint words |
| The contrast test reads words as words | do | built with them: it fails with the old colours |
| Each Settings option under a single name | do | built in the Settings rebuild |
| Ahead of a build, a rendered sample next to today's look | do | taken up as the coordinator's practice, not a product change; not applied to the wide Settings sheet, built from a page nobody had opened, nor to the night of looks, which dropped its plan to show the owner three finished looks first |
| Keyboard reach, with a focus ring you can see | later (the owner's earlier postponement) | built once the owner withdrew it |
| A tree of controls for assistive software | later (the toolkit must offer it first) | waits on the toolkit |
| Fold away internal names | later | put into the Settings rebuild by the coordinator; whether it was built is not recorded |
| Names for the colour squares | later | the squares went from 18 to 4 in the rebuild, named in tooltips |
| The owner sees an adviser's findings before anything is built | later | later |
| Choice pages as single files | skip | skipped |

## Counts before and after

"Before" is the review of 2026-11-21, counted from the code; "after" is the records at the end of 2026-11-22 unless
stated. The keyboard count counts every focus stop and field drawn, so its total differs from the control count.

| Count | Before | After | Basis of "after" |
| --- | --- | --- | --- |
| Settings controls on the surface | 132 controls over 4 pages (plus 5 for the tabs and the close button) | 60 controls on one sheet (rejected, below); then 10 controls when the columns open, 37 controls at most at once with the lists closed | a test that Tab reaches every control once; the columns counted the same way at two window sizes |
| Labelled options | 27 options, 8 never asked for in the records | 14 options on the sheet | the choice page's count, which the build matched |
| An option named one way on its tile and another way beside it | 3 pairs | 0 pairs | the names in the code |
| Settings controls the keyboard reaches | 0 of 132, with no Tab movement at all | 175 of 175 focus stops on the four old pages | a test pressing Tab through each page; later Settings layouts kept that test |
| Text colour pairs under 4.5:1 | 73 of 216 pairs, with the project's contrast test passing | 0 of 396 word pairs, the lowest at 4.50:1 | the drawn colours of words, taken from the new test, which prints 100 lines of failures on the old colours |
| Jobs a test drives | 5 of 21 jobs, none in Settings | 14 of 21 jobs, failing when a count changes | the job walk; raising one count by hand made it fail |
| Settings jobs from closed (clicks and keys) | theme 1 click and 1 key; colours of all terminals 2 and 1; colours of one terminal 3 clicks; list layout 2 and 1 | sheet: equal or one click fewer; columns: theme and the colours of all terminals one click more than before, the other two equal | the job walk's lines, each raise noted with the owner's pick |
| Counts that gate a change | none of the job, keyboard and control counts | the job walk and the keyboard test, at every change | the gate |

Still mouse-only after the keyboard work: dragging rows (the row menu can move a row up or down), the divider beside
the list, the open menu of a pick list and a second window shown at one kind of start. Nobody tried a screen reader
(there is no tree of controls).

## Sketch pages and the owner's picks

Each choice page kept its numbers in one block of data, and the page's own script measured what it drew against
them (see "Pages that measure themselves"). The coordinator's design in words came first: each option on screen
once, saying where it applies and from when; a look as one pick of colours, fonts, corners, borders and shadows; a
new look added as data. Then:

| Page | What it drew | The owner's answer |
| --- | --- | --- |
| Settings sketch cards | today and eight ideas, between 7 and 74 controls on the surface (today 132) with the clicks for each Settings job | none at first; the owner asked which would work better, and the coordinator designed "looks first" from that |
| Hover and row cards | 7 hover cards and 7 row cards, today's included | every new hover idea; all row styles to be selectable |
| Pixel looks | 6 pixel looks beside today's, with seven free fonts | five of the six, all to be built |
| The detailed hover card page | two placements, eight moments each | approved |
| Settings "looks first", drawn in detail | a side panel and a wide sheet with nine stills apiece: 60 controls and 14 options against 132 and 27 | not opened by the owner; told the coordinator leaned to the sheet by its numbers, the owner said to carry on with all the work, and the sheet was built |
| Settings in columns (after the first use) | two variants of the owner's new pick, the extra click per job shown | one variant picked |
| More looks | twelve looks beyond pixels, each with its contrast and what it needs drawn new | all twelve |

The records show no build undone after an owner's pick. The one whole-screen build the owner rejected was the
coordinator's pick, built before the owner had seen its detail page.

## The build

Packages took turns in the view files they shared and built: the look tokens (views take only the look's values, and
a test fails on a literal corner radius, border, shadow or font written into a view), five pixel looks with their
fonts, retro effects for terminals (scanlines, a screen frame, a glow, each a switch, off by default), the hover card
in two placements, keyboard focus with a ring that shows, six row styles beside the four layouts, and Settings as the
wide sheet. Every package passed the project's gate, and a code review when large; each design package first had a
subagent argue against it. In the new Settings each preview tile is drawn by the code of the part it shows, and a
test compares tile and part pixel by pixel over the part's bounds (10 row styles matched).

## First use by the owner

On the afternoon of 2026-11-22 the owner used the built app, praised the work, and over that day's messages raised
these faults. The notes to this collection group them as seven; by our reading of the records none was flagged by a
count, a test or a check before the owner met it.

| Fault | What the counts and tests showed | What followed |
| --- | --- | --- |
| After clicking a session's row the owner had to click its terminal before typing | no part of the job walk looked at where the keyboard went after a step; the test driver makes a new widget tree for every view, so state lost between frames never shows to it | the cause was the new hover card's layer, put into the view only while the card showed; the brief's first guess blamed the keyboard package; a test now keeps one tree from frame to frame and checks that the keyboard lands in the terminal |
| Settings still not liked | every count better: 132 to 60 controls (76 with its folds open, since a fold counts as one), 27 to 14 options, no word pair under 4.5:1, each Settings job at equal or fewer clicks; limits noted at its acceptance: in pixel looks its columns need scrolling, and the sheet covers the terminals it changes | the owner picked another sketch, saw its detail page and picked a variant; the owner later (2026-11-28) reported parts of some looks outside Settings (a layout fault, below), and no complaint about the columns themselves is recorded |
| The current look carried the word for "today", meaningless to the owner | not an internal name, so the internal-name count left it out; it meant something only to the builders | renamed Standard |
| Five pixel looks stood in one flat row beside the standard one | the control count was right; nothing counted structure | grouped by family |
| The owner had asked for different looks and was shown pixel looks only | no count; the first looks page took the owner's example for the whole request | a second page drew twelve looks in several families, and the owner took them all |
| Text too small on the owner's 3840 by 2160 screen | the route measures contrast, not the size of text on the person's screen | the app's text gained its own size choice, between 100 % and 175 % |
| The app exited while the owner picked one look after another | each look had test pictures, each drawn once from a clean start; no test went from one look to the next | a test now picks every look after every other on one widget tree kept throughout (241 picks) and fails on the old code |

## The second round

### Looks as data, through a token layer

The first token package made a look one entry of values that every view reads; the standard look drew the same
pixels after it, which proved the change, and a test failed when a radius literal was planted in a view. When the
owner asked for all twelve new looks, a vocabulary package declared every new ingredient as a value (43 values in
three groups, with a test listing those not yet drawn); three packages then drew the surfaces (14 values), the marks
and gauges (12 values) and the controls (17 values), each proven on test looks with the standard look's pixels
unchanged; and one package added eleven looks as entries. The twelfth, a flat modern look, came with the vocabulary
package.

### Pages that measure themselves

- The Settings cards' page was run headless with a stand-in document, and the controls each card drew matched its
  data.
- The hover card's page measured each still on load and marked any difference in red; a script with a stand-in
  document found 16 of 16 stills matching.
- On the page drawing "looks first" in detail, one number was changed in a copy and the red mark appeared, so the
  check was seen to fail.
- The columns page listed each job as a route of states and controls and, on load, checked every control was there in
  its state; its code review found the walk did not check that a click leads on to the next state, and that check
  was added.
- The second looks page checked the word pairs of each look on load; a reviewer arguing against the page said the check ignored the
  scanlines, and once it also checked beneath them, four pairs fell under 4.5:1, all raised before the owner saw the
  page. The same review found a colour written straight into a template every look shares, which escaped two looks' rules, and samples
  drawing what the toolkit cannot (inner shadows, elliptical corners, letter spacing, blurred text), which were then
  labelled as new work or removed.

### Frame rate and memory per look

Each package measured its looks while scrolling at 3840 by 2160, one run per look, on both renderers, CPU and GPU
(GPU is the app's default). After the twelve looks were in:

| Look | CPU renderer, frames a second | GPU renderer, frames a second |
| --- | --- | --- |
| Standard | 58.4 | 78.4 |
| Walnut television | 23.1 | 72.6 |
| Bakelite television | 19.5 | 69.2 |
| Amber phosphor | 29.9 | 72.7 |
| Neon | 43.4 | not run |
| The other seven new looks | 53.7 to 66.2 | not run |

The first build of a test cabinet look managed 1.9 frames a second with the CPU renderer, because that renderer fills
every box's whole area on each frame; keeping the terminal's place out of the ground brought it to 25.9. The table
went to the owner with the looks. Memory: 70.0 MB when the app starts in the standard look, 79.3 MB once every look's tile was
drawn and 20 look fonts were loaded (each look's fonts are read in only once it is chosen or its tile appears). A test look full of
keyed controls and glows cost 4 % more per frame, inside the noise of about 7 %.

## The night of looks from reference photos

### What the owner asked

The owner reported on 2026-11-28 parts of the looks spilling out of the list and out of Settings, said the controls
did not look professional or real (naming a television look's buttons, which cast no shadow, and its frame), asked
for photos of similar real things to be copied, asked for a new cyberpunk look and for curved screens like old
monitors, and asked that every look be checked, now and for each new one. Later that day the owner left the machine
running overnight, said the work did not need the owner's eyes, and handed over the decisions.

### A layout test from the toolkit's own layout

A test walks the toolkit's layout tree with a widget operation and checks, for every look and size, that each widget
lies inside its parent and inside the window, that siblings do not partly overlap, and that no one-line text is
wider than its box by over 5 %. It lays out without drawing: 18 looks by 7 sizes by every view (the list, each
Settings part, the inbox, the hover card, the menus and others), plus text sizes and row styles, 3,386 windows in
about 50 seconds. A first run over 14,976 windows found 3,806 distinct faults from about fifteen causes, among them
boxes sized for the standard font in looks with wider words, fixed widths for words, and rows of buttons that could
not wrap. The test now passes. Before it, the test pictures of each look, kept since the looks were built about a
week earlier, drew every look once, at one list width and the default text size, which a person looked at; no check
looked at bounds.

The worker named what the test leaves out: 1,078 of its 3,386 views, mostly where a small window next to a wide list
left Settings no room, so "every size" did not hold. The coordinator then had Settings take the whole window when its
pane is too narrow, and a later package laid those views out too, leaving none out. The test also cannot see widgets
that report no layout (drawn marks, rich text), the toolkit's own tooltips, pixels a widget paints beyond its bounds,
or a cut smaller than 5 %.

### Reference photos turned into values

A study gave the builders values, never adjectives: for each look, what the real object shows and what ours lacks, as
ratios, offsets and colours, each marked as seen in a photo, stated by a page, or estimated. Four research agents found
the photos; three of the four at first reported no way to see pictures, until told to fetch the image and then read the
saved file. Colours were picked by eye, to within 10 to 15 %, and sizes were measured on renders about 960 pixels
wide. No photo went into the repository (their licences are not the project's), and the builders worked from the
study, not the photos. The study listed what nobody had seen; three looks whose numbers were recall were
researched again before building them; other values stayed estimates, and the opposing reviewer said estimates were
passed off as copies of photos (the study then ranked them below the seen values and marked them in code). A separate reviewer argued against the draft and changed its order and some
values (for example, the television's glass corner, from a share of its width that would have eaten the terminal to
a smaller one).

### Effects the toolkit allows, read from its source

Before any build the study read the toolkit's source and listed each effect with whether it can be drawn, how, and
its cost on each renderer: one shadow per box, linear gradients only, no inner shadow, no radial gradient, no opacity
for a group, no blend modes, no blur of what lies behind, no processing of another widget's picture afterwards, and a
gradient box on the GPU renderer that loses its shadow. The owner's curved screen became two answers before anything
was built: both renderers can draw how a curved glass tube looks; the toolkit as it stands cannot bend the terminal's
picture, and would break selecting text with the mouse. The owner was told.

### Fresh reviewers in the owner's place

Each builder read its own pictures at full size; then fresh Opus reviewers that had not built the look got the
study's text and the pictures, one question each, and listed what still looked unlike the real thing. The televisions
had two rounds (12 points, then 8), the other 3D looks one round (10 points), the pixel, modern and retro groups one
round each (19, 10 and 9 points), the new look two rounds. Points judged to be taste, or that would alter the owner's
choices, were left unbuilt: they went onto a list for the owner, each with a picture. Three such items were left to the
owner; the owner went with the coordinator's suggestions, which built one of them. The records do not keep the
reviewers' exact question. Their last verdicts: the two televisions did not yet read as the real objects, though their
ivory keys and knobs came near; none of the other four 3D looks read as the real thing; in the retro group one look
stayed furthest from its reference.

### A pass drawn with the owner's values

A final package drew all 19 looks with the owner's values (theme, list width, text size, terminal effects) at the
owner's two window sizes, Settings closed and open, and gave the pictures to the worker and to five fresh reviewers,
then to three more. Every fault it fixed was in no committed test picture: the inbox hanging past its panel, the
hover card covering the ends of the rows, the app-wide scanlines and glass laid over a television's own screen (to a
reviewer, as recorded, like a set seen through a second screen), and one look's Settings sheet stretched across the
pane. Its first set of pictures dropped the owner's scanlines in every look after a television (picking such a look clears the
terminal switches), and the test was changed to set the owner's values before each look. A second part then drew the
window just as the app reads the owner's settings file, and found nothing to fix.

### Frame rate as an acceptance check

Each look group was measured against its last run, with a limit of 2 frames a second slower on the CPU renderer
(four 3D looks whose drawing path did not change were not measured in their package). In the group packages no
measured look got slower on that renderer; in the final pass one look fell about 3 frames a second below
a single earlier run (two new runs against one old one, about the noise per frame), which the worker reported rather
than chased. Design changes made three looks faster: the walnut television went from 23 frames a second to 41, and the bakelite one
from 19.5 to 25.8, once the glass highlight across most of the pane shrank to a small glare, and the amber look from
29.9 to 44.6 because its terminal glow was now off by default.
The new look ran at 67.4 frames a second (CPU) and 73.7 (GPU), and curved glass cost the CPU renderer 1.4 frames a
second. One set of GPU runs read about 4 frames a second for every look because the screen was locked;
they were repeated without vertical sync and cannot be set beside the earlier GPU rows.

### The owner's look at the pictures

The owner, away, saw pictures sent as files, found everything good, and asked to have the curved frame on the
terminal only, like an old television, as an option. The frame's place had followed an older switch for the
whole-app scanlines, so a frame on the terminal alone would have cost the owner those scanlines; where the
frame sits became its own choice. One look at pictures has judged the result; days of use have not.

## Who did what

- **Models:** worker sessions on Opus 5.5 ran the route, built every package and measured; fresh subagents argued
  against each design package before it was built (Sonnet in several, the model unnamed in others); fresh Opus
  reviewers read the look pictures; research agents found prior art and photos; a helper wrote an inventory of the
  controls outside Settings. A coordinator session planned, briefed, accepted and decided what the owner handed over.
- **Rule-based tools:** the toolkit's in-process test driver and its headless renderer (pixel pictures that fail on
  any change), the job walk with committed counts, the contrast tests, the keyboard test, the token-literal test, the
  layout-bounds test, the look-after-look test, the pixel test of preview tiles, the choice pages' own checks, a
  frame-rate script (it runs the real app's window), the project's gate and code reviews.
- **People:** the owner alone: the goals, the picks on choice pages, the first use and its faults, and the look at
  the night's pictures. No other person used or rated the interface.

## What broke or misled

- Every count of the rejected Settings sheet was better than before, and the owner did not like it; a direction and a
  detail page chosen by the coordinator under the owner's leave did not stand in for the owner's look at a screen used
  every day.
- Seven faults of the first use were flagged by no count (table above).
- A walk that counts clicks passed a job whose keyboard focus was lost; tests that build a new widget tree every time
  could not see it.
- Test pictures of each look, each from a clean start, passed while switching looks made the app exit.
- Test pictures at one width and size passed while thousands of layout faults stood in other sizes and looks.
- A label that meant something only to the builders passed the internal-name count.
- The first looks page took the owner's example for the whole request.
- The coordinator misread the owner's settings file (a frame size was set, yet the frame was off) and sent a worker
  after a fault that did not exist.
- A new effect's place was tied to an older switch, and the owner wanted it elsewhere at first sight.
- Briefs stated facts that were false (one gave 19 looks where there were 18, one said no other work was running in
  the repository when some was); the coordinator's log counts four wrong details in briefs that week. The note to this
  collection says none led to a wrong build.
- The coordinator had two builders edit one set of drawing files together to finish before morning, at the price of one
  conflicted rebase.
- A choice page's samples drew effects the toolkit cannot draw, until a reviewer studied its style rules.
- The practice adopted from the route (show a rendered sample next to today's look ahead of building) was not used for the
  wide Settings sheet or for the night of looks.
- After the night the reviewers still found the looks short of the real objects (see "Fresh reviewers in the owner's
  place").

## Still open

- Weeks of daily use: which looks, row styles and hover the owner keeps, and whether the columns hold.
- The tree of controls for assistive software, which waits on the toolkit; a screen reader was never tried.
- Several reviewer points left as taste or new drawing, and a few GPU measurements still owed.
- Nothing yet on the second platform the app targets.

## Limits of this record

- The maintainer's own project, with one owner who is also the only user; no other person used or rated the
  interface.
- Every record was written by model sessions about their own work, except the owner's words they report; the notes
  sent to this collection were written by the coordinator who ran the work.
- The before counts are static, read from the code and from pictures with fake data; the keyboard and control counts
  after are tests on the toolkit's headless driver, never real key presses; only the frame-rate runs and one hand run
  of the look-switching walk used the real window.
- Frame rates are one run each, with noise per frame of about 7 % (CPU renderer) and 12 % (GPU renderer);
  some runs were made while other builds ran on the machine.
- The reference photos' colours and sizes were read by eye by models; the reviewers who stood in for the owner were
  models too; the owner judged the night only from pictures.
- No time per job was measured for anyone; tokens, money and the owner's hours were not recorded for this work.
