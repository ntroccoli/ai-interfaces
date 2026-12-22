# Simulated users

What happens when a language model walks an interface in a person's place (a walkthrough, a
think-aloud, a usability test), and how its path, its doubts and its ratings compare with those
of real people on the same tasks.

Evidence base: every lesson here comes from the **cases** in [this collection](../index.md): products, benchmarks and studies of interfaces designed, built, changed or checked with AI. The maintainer's own projects are marked and never count toward a lesson's strength. The lessons measure; they never say which look is better.

`[stated]`: a source says it or reports it as what worked or failed. `[ours]`: our inference from what a source reports. "Depends on model ability" (`yes`, `partly`, `no`): `yes` when the lesson states what models or agents can or cannot do, `partly` when it is a process whose need comes from such a behaviour, `no` when it holds whatever the model; the index marks a `yes` lesson whose newest case is over a year old as possibly outdated. "Checked against people" (`yes`, `partly`, `checker`, `model`, `none`): what told right from wrong in the lesson's evidence: people's results, users or experts measured (`yes`); people's results for part of the claim, the rest from checkers, models or the author's account (`partly`); only deterministic checks such as axe, contrast maths, tests or a scripted walk, learned models that are not language models included when public code runs them, such as an image-similarity model (`checker`); only model judges or simulated users (`model`); only the author's account (`none`); authors count as people when they code items to a stated protocol, never when they judge their own work, and the maintainer's own use of a project is the author's account; it says where the evidence came from, not where the lesson applies. "Era": the years the cited cases ran (their publication year when they give no period), then the newest model family: that of the most recent cited case that names a model (of several from one maker, the highest version; of several makers, one family each, Gemini and Gemma counted apart, since version numbers do not compare across makers, leaving out a maker whose models the case dates earlier than another's), `unstated` when none names one; each case lists its models. "Strength", capped by the cases in "Cases" (the validator checks it): `strong` needs two or more cases, or one whose source shows its data, and at least one case whose author does not sell the tool; `medium` needs two or more cases, or one that shows its data; any other lesson is `weak`. A lesson checked against people `none` is at most `medium`. The maintainer's own projects never count toward the cap, and a lesson that rests only on cases whose authors sell the tool is at most `medium`.

- **SIM-1** [stated] A model that walks tasks in a person's place finishes more of them, in fewer steps and on straighter paths, so its run is no estimate of how much the tasks cost people.
  - Depends on model ability: yes. Checked against people: yes. Strength: medium. Era: 2025; newest: Gemini 2.x, GPT-4.x.
  - Cases: [UW walkthrough: what went wrong][scw-wrong].
  - Against: None found; on terminal apps a keyboard agent's overall success came close to six programmers', though it matched theirs poorly task by task, and its key and reasoning costs ranked the tasks much as their keys and time did, so its run estimated which tasks cost people more, not how much ([TUINaut: numbers][tn-numbers]); the walkthrough was one study of two mobile apps with ten people, on screens assembled by hand rather than a live app, and the models kept a full history people did not; on a live demo at studio-go (maintainer's own) a newcomer agent took up to 2.6x the shortest route's clicks ([studio-go: numbers][sg-numbers]).
- **SIM-2** [stated] Asked like people to say what confuses it, a simulated user voices far fewer doubts; an explicit confusion rating per screen during the walk recovers where people hesitate.
  - Depends on model ability: yes. Checked against people: yes. Strength: medium. Era: 2025; newest: Gemini 2.x, GPT-4.x.
  - Cases: [UW walkthrough: what went wrong][scw-wrong], [UW walkthrough: what worked][scw-worked].
  - Against: None found; the ratings were tested against the doubts of the same ten people on tasks written around problems the authors had already found, and false alarms are not reported.
- **SIM-3** [stated] Give a simulated user the history of its walk when it rates screens; the same screens rated one at a time gave weak ratings that changed from run to run.
  - Depends on model ability: partly. Checked against people: yes. Strength: medium. Era: 2025; newest: Gemini 2.x, GPT-4.x.
  - Cases: [UW walkthrough: what worked][scw-worked], [UW walkthrough: what went wrong][scw-wrong].
  - Against: None found; with and without history the models rated different sets of screens, so history is not the only difference.
- **SIM-4** [ours] Run a simulated user several times and measure how far the runs agree before acting on one run's ratings.
  - Depends on model ability: partly. Checked against people: partly. Strength: medium. Era: 2025; newest: Gemini 2.x, GPT-4.x.
  - Cases: [UW walkthrough: how it was checked][scw-checked], [UW walkthrough: what went wrong][scw-wrong].
  - Against: None found; agreement between runs says the ratings are steady, not that they are right.
- **SIM-5** [stated] Compare a simulated user's success with people's task by task: similar totals hid weak per-task agreement, while its key and reasoning costs ranked tasks much as people's keys and time did.
  - Depends on model ability: yes. Checked against people: yes. Strength: medium. Era: 2026; newest: DeepSeek 4.x, Claude Opus 5.x, GPT-5.x.
  - Cases: [TUINaut: what went wrong][tn-wrong], [TUINaut: what worked][tn-worked].
  - Against: None found; one study of terminal apps, six experienced programmers of a single kind, with one maker's models as the user, and only task rankings lined up, not absolute costs, whose units differ for interpretation; the simulated user was a DeepSeek model in every setup, though the Era names the newest model the case lists, a builder.
- **SIM-6** [stated] Keep one screen format and model when a simulated user compares apps: richer formats gave no steady gain, and setups shifted absolute costs while ranking tasks alike.
  - Depends on model ability: partly. Checked against people: partly. Strength: medium. Era: 2026; newest: DeepSeek 4.x, Claude Opus 5.x, GPT-5.x.
  - Cases: [TUINaut: what worked][tn-worked], [TUINaut: what went wrong][tn-wrong].
  - Against: None found; five setups, all from one model maker, and the screenshot setup changed the model as well as the format, so images alone were not tested; the simulated user was a DeepSeek model in every setup, though the Era names the newest model the case lists, a builder.

[scw-wrong]: ../cases/2025-12-03-uw-synthetic-cognitive-walkthrough.md#what-went-wrong
[scw-worked]: ../cases/2025-12-03-uw-synthetic-cognitive-walkthrough.md#what-worked
[scw-checked]: ../cases/2025-12-03-uw-synthetic-cognitive-walkthrough.md#how-it-was-checked
[sg-numbers]: ../cases/2026-11-14-studio-go-interface-redesign.md#numbers
[tn-numbers]: ../cases/2026-10-04-hit-tui-interaction-cost.md#numbers
[tn-worked]: ../cases/2026-10-04-hit-tui-interaction-cost.md#what-worked
[tn-wrong]: ../cases/2026-10-04-hit-tui-interaction-cost.md#what-went-wrong
