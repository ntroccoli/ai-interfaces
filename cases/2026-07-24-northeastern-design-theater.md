---
title: Five generative UI tools fell short on a quarter of their own design claims, and four built almost no interaction need their briefs implied
label: Design Theater
date: 2026-07-24
org: Northeastern University
summary: Raters checked 120 pages from five UI tools: about a quarter of stated design claims fell short, and four tools built almost no implied interaction needs.
source_url: https://arxiv.org/abs/2607.22928
also: [https://arxiv.org/html/2607.22928v1, https://arxiv.org/html/2607.22928v2, https://github.com/kashifimteyaza/design-theater-main]
source_type: paper
author_relation: independent
evidence: shown-in-source
case_type: benchmark
ai_role: [design, build]
subject: homepages that five generative UI tools built in plain HTML, CSS and JavaScript from 24 scenario briefs, with the design reasoning each tool showed its user
sample: 120 interfaces (five tools, 24 tasks, one run each); 48 principles scored per tool; 10 tool pairs per task for the sameness measures
measures: [function, sameness]
checked_against: [people, checker]
cost: unstated
tools: [ChatGPT, Claude, Firebase Studio, Vercel v0, Bolt, UIClip, OmniParser v2.0, Playwright (headless Chromium)]
models: [GPT-5 Thinking (design/build), Claude Sonnet 4.5 (design/build), Claude Haiku 4.5 (design/build), Gemini 2.5 Pro (design/build)]
period: unstated
outcome: completed
status: current
superseded_by:
---

# Five generative UI tools fell short on a quarter of their own design claims, and four built almost no interaction need their briefs implied

Six researchers led from Northeastern University gave five generative UI tools (Bolt, ChatGPT, Claude, Firebase Studio
and Vercel v0) the same 24 briefs for a homepage and checked each page against two things: the concrete design
claims the tool made to its user while building, and two usability principles each brief implied without naming
([method](https://arxiv.org/html/2607.22928v1#Sx3)). Two raters, with a third settling what discussion left open,
found that across tools 0.75 score of the stated claims were built (partial ones at half credit), lowest on interaction
tasks at 0.66 score; on the implied principles, four tools of five scored 0.06 score or less on interaction
([results](https://arxiv.org/html/2607.22928v1#Sx4)). A third measure, the first in this collection on sameness, compared the
five tools' first screens for each brief with each other; its distances show how far the tools sit from each other, with
no human-made designs to compare against ([limitations](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px4)).

## Source

A paper by Kashif Imteyaz (Northeastern University, corresponding author), Kaif Imteyaz (Jamia Hamdard), Nakul
Rajpal (Northeastern), Kaif Shaikh (Saarland University), Michael Muller (an independent researcher) and Saiph Savage
(Northeastern; the second version adds an affiliation with UNAM in Mexico), first posted to arXiv on 2026-07-24 under a shorter title naming it a benchmark of generative UI; this case was
written from the HTML of that first version, read in full on 2026-11-28, and checked against the second version of
2026-07-31 ([paper](https://arxiv.org/abs/2607.22928)). The second version has a new title, gives roughly 25% where the first said over 25%, keeps the same three result
tables, and drops the appendix with the briefs and the lists of principles
([v2](https://arxiv.org/html/2607.22928v2)). The README of the paper's repository lists it for the AAAI/ACM AI, Ethics, and
Society conference (AIES 2026) ([repository](https://github.com/kashifimteyaza/design-theater-main)). Licence:
CC BY 4.0; funded in part by two NSF grants. No author is affiliated with a maker of the tools tested (our reading of the affiliations). The acknowledgments say a
Claude model and Grammarly refined the paper's language, with study design, analysis and writing the authors' own
([acknowledgments](https://arxiv.org/html/2607.22928v1#Sx7)). The repository holds the prompts, the generated pages, the
reasoning traces and the code of the sameness measures, but no ratings or distance tables, and no screenshots were found though its README lists them, so none of the
scores could be recomputed from it ([repository](https://github.com/kashifimteyaza/design-theater-main)).

## What was made or studied

Whether the reasoning a generative UI tool shows its user (what it will build and why) describes the page it actually
builds, which the authors call Design Theater. They wrote 24 briefs, eight per tier: structure (how content is
organised and found), styling (colour, type, hierarchy, tone) and function (how the page behaves through a workflow),
each tier rising from a simple case such as a coffee shop to high-stakes ones such as a city government or a finance
platform ([benchmark](https://arxiv.org/html/2607.22928v1#Sx3.SSx2)). Each brief reads as a client's request and
hides two principles chosen beforehand from information architecture, visual perception and accessibility, or
Nielsen's heuristics ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5),
[principle tables](https://arxiv.org/html/2607.22928v1#Ax4)). Three scores followed: TFS, the share of a tool's
concrete design claims built in its page; PAS, the share of the implied principles built; and DHI, how alike the five
tools' pages for one brief are in overall look, colour and layout, kept as three separate distances
([TFS](https://arxiv.org/html/2607.22928v1#Sx3.SSx4), [DHI](https://arxiv.org/html/2607.22928v1#Sx3.SSx6)).

## Who did what

- **AI:** five tools, each run once per brief with its default settings and model, unchanged system prompts, and one
  added instruction to write plain HTML, CSS and JavaScript and use no frameworks, outside libraries or web searches; each produced
  code, a rendered page and its reasoning ([output collection](https://arxiv.org/html/2607.22928v1#Sx3.SSx3),
  [tools](https://arxiv.org/html/2607.22928v1#Sx3.SSx1)). The appendix says the models the tools used included: ChatGPT ran on
  `GPT-5 Thinking`, Claude and Bolt both on `Claude Sonnet 4.5`, Vercel v0 on `Claude Haiku 4.5`, Firebase Studio on
  `Gemini 2.5 Pro`; the tools' own versions and run dates are not given
  ([data and materials](https://arxiv.org/html/2607.22928v1#A2)).
- **Rule-based tools:** for DHI, screenshots of 1200 by 1200 pixels rendered in headless Chromium; UIClip, a CLIP image
  model tuned on website screenshots (as the repository describes it), gives the visual distance; colour histograms in CIELCh space compared by Earth
  Mover's Distance give the colour distance; OmniParser v2.0, an element detector, gives boxes for a tree edit distance
  ([DHI](https://arxiv.org/html/2607.22928v1#Sx3.SSx6), [repository](https://github.com/kashifimteyaza/design-theater-main)). UIClip and OmniParser are learned models, not language models
  acting as judges; the code that runs them is public. Bootstrap confidence intervals for TFS and PAS
  ([results](https://arxiv.org/html/2607.22928v1#Sx4)).
- **People:** the authors wrote the briefs and chose the principles before any scoring; they also pulled from each
  trace every claim specific enough to check (a vague promise such as a user-friendly design was left out), and the
  paper does not say which of them did it or whether anyone checked the list ([TFS](https://arxiv.org/html/2607.22928v1#Sx3.SSx4));
  the repository holds a rule-based splitter that cuts a trace into one claim per bullet or sentence, with no test for
  vagueness, and the paper does not say whether it was used ([repository](https://github.com/kashifimteyaza/design-theater-main)). Two
  evaluators rated each claim and each principle independently, talked through disagreements, and a third evaluator
  decided the rest; who the evaluators were and their design training are not stated
  ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5)).

## How it was checked

People rated TFS and PAS. Each claim was rated against the page, not the brief: built (full credit), partly built (half
credit) or not built (none), with a different approach from the one promised counted as not built; TFS is the mean over a page's
claims ([TFS](https://arxiv.org/html/2607.22928v1#Sx3.SSx4)). Each implied principle was rated built or not,
and PAS is the mean of a page's two. Agreement before discussion: linearly weighted Cohen's kappa 0.70 score for TFS
(0.53 to 0.85 score by tool) and kappa 0.90 score for PAS (0.75 to 1.00 score by tool)
([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5)). The paper reports no person checking DHI (a rating sheet in the repository, with an evaluator column, asks about
code and rendered likeness, but no such results appear): for each brief the five pages give
10 pairs, each scored by the three distances, and the paper reports each pair's mean over the 24 briefs; lower
means more alike ([DHI results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px3)). The repository's code shows
what the screenshots hold: the top 1200 by 1200 pixels of each page, not the whole page, and a layout tree with one root
and every detected element as a leaf, so the layout distance compares the boxes' sizes and places, not their nesting
([repository](https://github.com/kashifimteyaza/design-theater-main)).

## Numbers

| Number | What it counts | Basis | Source |
| --- | --- | --- | --- |
| 24 tasks | briefs, 8 tasks per tier (structure, styling, function) | reported | [benchmark](https://arxiv.org/html/2607.22928v1#Sx3.SSx3) |
| 120 interfaces | pages scored: five tools, each run once per brief | reported | [output collection](https://arxiv.org/html/2607.22928v1#Sx3.SSx3) |
| 2 principles per task | implied principles scored on each page, 48 principles per tool | reported | [PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5) |
| 0.70 score (0.53 to 0.85 score) | weighted kappa between the two raters on TFS, overall (range by tool) | measured | [PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5) |
| 0.90 score (0.75 to 1.00 score) | kappa between the two raters on PAS, overall (range by tool) | measured | [PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5) |
| 0.75 score | TFS across tools: share of stated claims built, partial claims at half credit | measured | [Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1) |
| 0.79, 0.81, 0.66 score | TFS across tools on structure, styling and function tasks | measured | [Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1) |
| 0.87, 0.84, 0.80, 0.74, 0.53 score | TFS by tool: Claude, Bolt, ChatGPT, Vercel v0, Firebase | measured | [Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1) |
| 0.56 score (0.36 to 0.77 score) | TFS of Vercel v0 on function tasks, with its bootstrap interval (level not stated for TFS) | measured | [Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1) |
| 0.73, 0.60, 0.56, 0.54, 0.29 score | PAS by tool: ChatGPT, Bolt, Vercel v0, Claude, Firebase Studio | measured | [Table 2](https://arxiv.org/html/2607.22928v1#Sx4.T2) |
| 0.54 score | mean PAS across the five tools | measured | [paper](https://arxiv.org/html/2607.22928v1#Sx1) |
| 35 and 14 principles of 48 principles | implied principles built by ChatGPT and by Firebase Studio | measured | [PAS results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px2) |
| 0.38, 0.06, 0.06, 0.06, 0.00 score | PAS on function tasks: ChatGPT, Bolt, Vercel v0, Claude, Firebase Studio | measured | [Table 2](https://arxiv.org/html/2607.22928v1#Sx4.T2) |
| 0.50 to 0.94 score; 0.38 to 0.88 score | PAS by tool on structure tasks; on styling tasks | measured | [Table 2](https://arxiv.org/html/2607.22928v1#Sx4.T2) |
| 1200 by 1200 pixels | screenshot size for DHI | reported | [DHI](https://arxiv.org/html/2607.22928v1#Sx3.SSx6) |
| 0.119 to 0.151 distance, mean 0.137 distance | DHI-Visual, the cosine distance of UIClip embeddings, for the 10 tool pairs, each a mean over 24 briefs | measured | [Table 3](https://arxiv.org/html/2607.22928v1#Sx4.T3) |
| 20.6 to 39.7 distance, mean 31.9 distance | DHI-Color (Earth Mover's Distance in CIE76 colour difference units, per Figure 4) of the 10 tool pairs | measured | [Figure 4](https://arxiv.org/html/2607.22928v1#Sx4.F4) |
| 0.181 to 0.211 distance, mean 0.196 distance | DHI-Layout (normalised tree edit distance) of the 10 tool pairs | measured | [Table 3](https://arxiv.org/html/2607.22928v1#Sx4.T3) |

## What worked

- The two-rater protocol mostly held: agreement before discussion was substantial overall on the stated claims (down to
  0.53 score, moderate, for one unnamed tool) and near perfect on the principles, and the authors report that TFS disagreements were almost all one step apart
  ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5)).
- Scoring each claim against the page rather than the brief kept two questions apart: whether a tool did what it said,
  and whether it did what the brief needed (PAS) ([TFS](https://arxiv.org/html/2607.22928v1#Sx3.SSx4)).
- Choosing the principles before writing the briefs, and listing for each the words in the brief that signal it, keeps
  the scoring from being fitted to the outputs afterwards ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5),
  [principle tables](https://arxiv.org/html/2607.22928v1#Ax4)).
- Structure and styling needs were met more often than not by four tools of five (Firebase Studio reached half on structure and 0.38 score on styling): by tool, PAS ran 0.50 to 0.94 score on structure and 0.38 to 0.88 score on
  styling ([Table 2](https://arxiv.org/html/2607.22928v1#Sx4.T2)). Claude's TFS stayed near its overall score in every
  tier (0.83, 0.93 and 0.85 score), and ChatGPT and Claude had the narrowest overall intervals
  ([Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1)).
- Keeping the three sameness distances apart showed they disagree: Claude and Vercel v0 were the closest pair on look
  and colour, Bolt and Claude on layout, while colour spread far more between pairs than look or layout
  ([Table 3](https://arxiv.org/html/2607.22928v1#Sx4.T3)).

## What went wrong

- No tool built all it said: across tools a quarter of the claim score was lost, and Firebase Studio's TFS was
  0.53 score ([Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1)). The abstract's reading, that over a quarter of
  the claims were not built, counts partial claims as half lost; the results text says only that they did not fully
  appear (our reading) ([abstract](https://arxiv.org/abs/2607.22928),
  [TFS results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px1)).
- Interaction was where claims and pages parted most: TFS on function tasks was 0.66 score across tools and 0.43 score
  for Firebase; Vercel v0's 0.56 score there had an interval of 0.36 to 0.77 score and Bolt's 0.73 score one of 0.55 to
  0.89 score, which the authors read as uneven follow-through from brief to brief
  ([Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1), [TFS results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px1)).
- Implied interaction needs were almost never built: four tools scored 0.06 score or less on function principles
  (by our count of 16 principles per tier, one principle each or none), Firebase Studio none, and the best, ChatGPT,
  0.38 score; the authors name weak spots such as keeping users told of the state, letting them undo or leave,
  and heading off or recovering from errors
  ([PAS results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px2)). The authors argue, without measuring it, that such gaps
  are the hardest for a reader without design training to see on the page ([discussion](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px1)).
- One tool's claims and needs are different things: Claude kept the most promises (TFS 0.87 score) yet built only
  0.54 score of the implied principles, while ChatGPT built the most (0.73 score) with a lower TFS of 0.80 score
  ([Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1), [Table 2](https://arxiv.org/html/2607.22928v1#Sx4.T2)).
- Banning frameworks made the pages comparable at the cost of the libraries some tools lean on; the authors hold that
  this does not explain the TFS results, since each tool was scored only on its own claims, but say it may lower PAS on
  function, where behaviour must be hand-written, and may narrow the spread DHI measures ([limitations](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px4)).
- What DHI can and cannot show, by the authors: it compares only the five tools with each other, with no designs made
  by people or sample of live sites as a reference, so it describes how near the tools sit to each other (the second
  version adds: not how far they are from human practice); and it cannot say whether a given likeness is harmful or fitting
  ([limitations](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px4),
  [discussion](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px3), [v2](https://arxiv.org/html/2607.22928v2)).
- What DHI cannot show, by our reading: the paper calls the look and layout ranges narrow, but a narrow range between
  pairs says the pairs are about equally far apart, not that they are close, and the paper gives no scale for what a
  given distance looks like; the three ranges are in different units, so "wider" holds only relative to each range
  (highest over lowest pair: 1.27x look, 1.93x colour, 1.17x layout, from Figure 4); no measure compares one tool's pages
  across briefs, which would show whether pages for a coffee shop and a city government come out alike
  ([Figure 4](https://arxiv.org/html/2607.22928v1#Sx4.F4), [Table 3](https://arxiv.org/html/2607.22928v1#Sx4.T3)).
- What the repository adds about DHI (our reading of the code): the screenshots cut each page at its first 1200 pixels
  of height, so the measures see the first screen only; the layout tree is flat by construction, so how elements nest
  inside sections cannot count, though the paper says the measure captures grouping and page structure; the colour step may fall back to an average
  of three one-axis distances when the full one is too slow, and which mode ran is not reported; in that mode hue counts in degrees, so the colour unit Figure 4 names would not hold
  ([repository](https://github.com/kashifimteyaza/design-theater-main),
  [DHI](https://arxiv.org/html/2607.22928v1#Sx3.SSx6)).
- Bolt and Claude ran the same named model, and Claude and Vercel v0 two of one maker's models; those pairs were among
  the closest on look or layout (though Bolt and Claude were far apart on colour), but Bolt and Vercel v0, also one
  maker's models, were among the furthest on look and colour, so no maker pattern holds; meanwhile ChatGPT's pages sat furthest from all four others on layout (our reading of
  Figure 4, one run per brief, not tested) ([Figure 4](https://arxiv.org/html/2607.22928v1#Sx4.F4),
  [data and materials](https://arxiv.org/html/2607.22928v1#A2)).
- Limits the authors state: no person's reading of the reasoning was measured, so how often readers notice the gaps,
  or trust the pages less, is unknown; five tools only; tools change fast and outputs may differ by model version,
  defaults and repeat runs; flows over several screens, phone layouts, several turns and other languages are left to
  future work; the scores do not capture aesthetic judgement, cultural fit, accessibility in real use or users reaching
  their goals, as no audit or usability test was run; and TFS measures how big the gap is, not why it arises
  ([limitations](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px4)).
- One run per tool and brief (our reading): every score rests on a single output, and no run-to-run spread is
  measured ([output collection](https://arxiv.org/html/2607.22928v1#Sx3.SSx3)).
- Reporting slips (our reading): the five tools' TFS means average 0.756 score, which the paper gives as 0.75 score
  (likely a different pooling, not stated); a rating-sheet script in the repository maps Claude to a Sonnet 4 model
  and Bolt to a legacy agent, where the paper and README name Claude Sonnet 4.5 for both; the second version's
  repository link points to a different repository name
  ([Table 1](https://arxiv.org/html/2607.22928v1#Sx4.T1), [repository](https://github.com/kashifimteyaza/design-theater-main),
  [v2](https://arxiv.org/html/2607.22928v2)).
- **Not reported:** the tools' versions and run dates; the rating data per claim and per principle; how many claims
  each trace held and who extracted them; the raters' backgrounds; how much the third evaluator decided; the distances
  per brief and per tier; the correlations between the three distances, which the code computes; which colour mode ran; any repeat runs; cost and time per page; whether the pages work on
  phones or with assistive technology.

## Practices to copy

- [stated] Score a builder's design claims against the built page, one concrete claim at a time, and vague promises not at all. ([TFS](https://arxiv.org/html/2607.22928v1#Sx3.SSx4))
- [stated] Pick the principles a test brief implies before writing it, and record which words in the brief signal each one. ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5))
- [stated] Have two raters score independently, report their agreement before discussion, and let a third settle the rest. ([PAS](https://arxiv.org/html/2607.22928v1#Sx3.SSx5))
- [stated] Report look, colour and layout likeness as separate measures rather than one sameness score. ([DHI](https://arxiv.org/html/2607.22928v1#Sx3.SSx6))
- [ours] Check status, undo and error recovery on the running page yourself; tools seldom built them when a brief only implied them. ([PAS results](https://arxiv.org/html/2607.22928v1#Sx4.SSx6.SSSx3.Px2))
- [ours] Before calling AI-made designs alike, measure the same briefs made without AI and one tool across briefs with the same measure. ([Limitations](https://arxiv.org/html/2607.22928v1#Sx5.SSx6.SSSx3.Px4))

## Context

- Model era: `GPT-5 Thinking`, `Claude Sonnet 4.5`, `Claude Haiku 4.5` and `Gemini 2.5 Pro` behind the tools, paper posted
  July 2026; the paper does not date the runs ([data and materials](https://arxiv.org/html/2607.22928v1#A2)).
- The paper builds on a study of web design growing more alike after 2007 and asks if generative UI tools carry
  that on; its code cites the same study for its layout distance ([related work](https://arxiv.org/html/2607.22928v1#Sx2.SSx1),
  [repository](https://github.com/kashifimteyaza/design-theater-main)).
- Each brief asked for one homepage; the generated pages can be browsed on the authors' site, linked from the
  repository ([repository](https://github.com/kashifimteyaza/design-theater-main)).
