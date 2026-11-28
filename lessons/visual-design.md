# Visual design

How the look, colour and layout of interfaces made with AI were measured: how alike the designs of different tools
or runs are (sameness), how consistently components are used, how close a build comes to a target, and what each
measure can and cannot show. Which look is better stays with a person.

Evidence base: every lesson here comes from the **cases** in [this collection](../index.md): products, benchmarks and studies of interfaces designed, built, changed or checked with AI. The maintainer's own projects are marked and never count toward a lesson's strength. The lessons measure; they never say which look is better.

`[stated]`: a source says it or reports it as what worked or failed. `[ours]`: our inference from what a source reports. "Depends on model ability" (`yes`, `partly`, `no`): `yes` when the lesson states what models or agents can or cannot do, `partly` when it is a process whose need comes from such a behaviour, `no` when it holds whatever the model; the index marks a `yes` lesson whose newest case is over a year old as possibly outdated. "Checked against people" (`yes`, `partly`, `checker`, `model`, `none`): what told right from wrong in the lesson's evidence: people's results, users or experts measured (`yes`); people's results for part of the claim, the rest from checkers, models or the author's account (`partly`); only deterministic checks such as axe, contrast maths, tests or a scripted walk, learned models that are not language models included when public code runs them, such as an image-similarity model (`checker`); only model judges or simulated users (`model`); only the author's account (`none`); authors count as people when they code items to a stated protocol, never when they judge their own work, and the maintainer's own use of a project is the author's account; it says where the evidence came from, not where the lesson applies. "Era": the years the cited cases ran (their publication year when they give no period), then the newest model family: the family of the most recent cited case that names a model (its highest version when it names several), `unstated` when none names one; each case lists its models. "Strength", capped by the cases in "Cases" (the validator checks it): `strong` needs two or more cases, or one whose source shows its data, and at least one case whose author does not sell the tool; `medium` needs two or more cases, or one that shows its data; any other lesson is `weak`. The maintainer's own projects never count toward the cap, and a lesson that rests only on cases whose authors sell the tool is at most `medium`.

- **VIS-1** [stated] Across tool pairs, distances between five tools' pages for one brief spread less in look and layout than in colour; with no designs by people measured, this compares the tools only with each other.
  - Depends on model ability: yes. Checked against people: checker. Strength: weak. Era: 2026; newest: GPT-5.x.
  - Cases: [Design Theater: what went wrong][dt-wrong], [Design Theater: numbers][dt-numbers].
  - Against: None found; first screens only, a flat layout tree, learned image models behind two measures, unpublished screenshots and distances, one run per brief, plain HTML that may cut variety, and no scale for a distance.
- **VIS-2** [ours] Before calling AI-made designs alike, measure designs made without AI for the same briefs, and one tool's pages across briefs, the same way; distances between tools show only how alike the tools are.
  - Depends on model ability: no. Checked against people: none. Strength: weak. Era: 2026; newest: GPT-5.x.
  - Cases: [Design Theater: what went wrong][dt-wrong].
  - Against: None found; drawn from the limits of one benchmark that measured neither reference, so how far either would change its reading is unknown.

[dt-numbers]: ../cases/2026-07-24-northeastern-design-theater.md#numbers
[dt-wrong]: ../cases/2026-07-24-northeastern-design-theater.md#what-went-wrong
