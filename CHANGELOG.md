# Changelog

All notable changes to the `model-picker` plugin are recorded here. Each entry says what changed in the guidance and why, so you can tell whether an update changes what you should use.

Version numbers:

- **First number** changes when a pick in the lineup changes for a common kind of work, or when the way the picker decides changes, such as the payment situations it asks about.
- **Second number** changes when a model is added, or evidence or rules are updated without changing the common picks.
- **Third number** changes for corrections and wording, and for each weekly review that found nothing to change. So the third number tells you roughly how many quiet weeks have passed since the guidance last changed.

## Weekly reviews with no change

The guidance is reviewed in full every week. In a week where nothing needed to change, only the review date and the version move. Those weeks are listed on the one line below, with the version published that week, and get no entry of their own.

Since 3.1.0: none yet.

## [3.1.0] - 2026-12-24

No pick changes. One thing to act on: if you use the advisor in Claude Code, plan to turn it off before 2027-01-05, because Anthropic has deprecated it. The rest of this release corrects and adds facts. Some Team plans have a usage limit that the whole team shares. The holiday promotion's one limit reset must be used by 2026-12-24 at 11:59pm Pacific time and expires after that. Three more days of independent results on Opus 5.6 and Sonnet 5.6 are in the evidence. Several Claude Code details are corrected. Rules and evidence changed without changing a common pick, so the second version number moves.

### Should you change what you use?

- **No pick changes.** Every pick, the three payment situations, the eight agent templates, the model IDs and the prices are the same as in 3.0.0.
- **If you use the advisor in Claude Code.** Plan to turn it off before the date that applies to you, and choose one model for the work with `/model`. The advisor is the setting that lets one model consult a second, stronger one. Anthropic has deprecated it.
  - It turns off on 2027-01-05 UTC for Claude subscriptions and Anthropic Console accounts. UTC is Coordinated Universal Time.
  - It turns off on 2027-01-20 UTC for Enterprise organizations billed through AWS Marketplace. AWS is Amazon Web Services. The same date applies on Claude Platform on AWS and on Claude Models on Google Cloud (Anthropic managed), with Claude Code 2.1.353 or later. On an earlier version there, you turn it off yourself.
  - Turn it off with `/advisor off`. Then look for an `advisorModel` key in your settings files and an `--advisor` flag in any script that starts Claude Code. Turning it off does not break the prompt cache.
  - If your session ran a smaller model with a stronger advisor, it will run on the smaller model alone once the advisor turns off. Move it to the pick for the work before then, for example Opus 5.6 at medium for building.
  - Anthropic gives an environment variable that keeps the advisor on after the date, "for now". The plugin does not advise building on it.
  - Earlier versions of the plugin called the advisor experimental and named one possible use for it. That is withdrawn. No pick and no template ever used it.
- **If you are on a Team plan.** Some Team plans have a daily and a weekly limit on the whole team's usage, on top of each seat's own limits. When the team reaches one, you stop, or move to usage credits if they are on, even with allowance left on your own seat. So before you step your default up to use spare allowance, ask your plan's admin whether your team has a shared limit. Anthropic does not say which Team plans have one or how large it is.
- **If Fable 5.2 is not shown on a Team or Enterprise plan.** Ask your organization's owner. Anthropic's help article says: "On Team and Enterprise plans, an owner controls which models are available." Until Fable is enabled, case 3 applies. Earlier versions named Enterprise admins only.
- **If you have the holiday promotion's limit reset.** It must be used by 2026-12-24 at 11:59pm Pacific time and expires after that. Your usage still counts at half until 2027-01-03 at 4pm Pacific time.
- **If you do tax or legal research.** Still Sonnet 5.5 at high. What stands behind it has shifted. For tax research there is now a result with both models at their highest effort. An independent group, Vals, found on 2026-12-22 that Sonnet 5.6 passes far fewer tax tasks there, 32.1 against 42.0 percent, and Vals says the drop comes mostly from leaving things out. Vals also found that lower effort explains part of the gap recorded before, because on partial credit the two are within error at that level. For legal research the case is weaker: Vals says the one legal benchmark with a large gap did not test the two models in the same way. Whether to name Sonnet 5.5 for tax research only is an open question for the plugin's owner.
- **If your bug reports come as screenshots.** Vals scored both 5.6 models well below the 5.5 models on fixing such bugs, and says it would stay on Opus 5.5 for them. That is one group and one benchmark, so the pick is unchanged. If this is your work, compare Opus 5.5 at high with the pick.
- **When a 5.6 model hands work back.** Read its closing note. Vals found that both 5.6 models sometimes name a problem in their final report and hand in the work anyway.
- **If Claude Code stops a response that has an image in it.** Opus 5.6 and Sonnet 5.6 have a new check on images in their responses. Anthropic says these checks apply "in Claude, Claude Cowork, and Claude Code on individual and Team plans". The check blocks with no switch to another model, and Anthropic says it sometimes flags harmless images. Edit the message and try again, or start a new chat without the earlier image.
- **If you thought of using max effort on a 5.6 model.** One more source says not to, without a test. On Vals's index max cost 2.5 to 2.9 times as much as high and scored no higher.

### How the picker decides

Unchanged. The limit that a team shares is a caution on rule 10, "Spend the allowance you have". It is not a new payment situation. A Team seat is still in case 1 or case 3 by its seat type.

### Corrected

Each source was read on 2026-12-24 from a saved copy of the page, and each quote and figure was checked against that copy.

- **The advisor**, in `claude-code-setup.md`, section 10, which was rewritten. The Claude Code documentation, https://code.claude.com/docs/en/advisor, published by Anthropic: "The advisor in Claude Code is deprecated and turns off on these dates", and "Claude Code has been optimized to run without Advisor, so we recommend choosing a single strong model with `/model` instead." Anthropic's changelog, https://claude.com/changelog, has an entry dated Dec 21, 2026: "The experimental advisor in Claude Code turns off in January". The section no longer has the steps to turn the advisor on, the table of accepted advisors or the suggested use. The same change is made where the advisor is mentioned in sections 5 and 11 of that file, in `evidence.md`, sections 5, 10 and 11, and in `plans-and-costs.md`, section 5. The skill and the readme each gain one short note.
- **Which model an agent runs on when another agent starts it**, in `claude-code-setup.md`, section 4. Earlier versions gave the main session's model. The documentation gives "the spawning subagent's model for a nested subagent". So a search that a builder on Opus 5.6 hands to the built-in `Explore` runs on Opus 5.6. The page does not mark the wording as new.
- **"No measurement of writing quality was found"**, in the skill, the readme and `evidence.md`, sections 9, 12 and 14. One has been found, for short fiction. It ranks both 5.6 models above Fable 5.2 and Opus 5.5. Nothing measures reports or documents, so the picks do not move.
- **What stands behind Sonnet 5.5 for legal and tax research**, in the skill, the readme and `evidence.md`, section 9. Earlier versions rested it on two benchmarks. One of them, by Vals's own account, was not a like-for-like test.
- **A sentence that has left Anthropic's Fable article**, in `plans-and-costs.md`, section 3. The plugin quoted help article 15424964 on Fable 5.2 being added to Enterprise roles seven days after launch. The sentence is no longer there. The article now says: "Your organization hasn't enabled the Fable model you're looking for. On Team and Enterprise plans, an owner controls which models are available." Step 2 of the skill and case 3 in the readme now say that the organization's owner has not enabled Fable, on Team and Enterprise plans, where they named an Enterprise admin. This moves nobody between payment situations.
- **The help articles on why Claude switches models**, in `claude-code-setup.md`, section 9, and `plans-and-costs.md`, section 5. 3.0.0 listed them as not checked for the 5.6 models. They now cover Opus 5.6 and Sonnet 5.6, and they agree with the plugin's table of fallbacks.
- **The Terminal-Bench 4.1 leaderboard**, in `evidence.md`, section 3. 3.0.0 said it had no entry for either 5.6 model. It has both now.

### Added

- **A limit shared by the whole team, on some Team plans**, in `plans-and-costs.md`, section 3, with a short caution in rule 10 of the skill and in the practical advice. Published by Anthropic, help article 11647753: "Some Team plans also have shared daily and weekly limits on the whole team's total usage." Whether the sentence is new is not known.
- **Terminal-Bench 4.1 with the 5.6 models**, in `evidence.md`, section 3. Third party. At max effort in Claude Code, Opus 5.6 scored 70.3 percent, plus or minus 2.3, and Sonnet 5.6 scored 69.4, plus or minus 2.7. Opus 5.5 and Fable 5.2 scored 65.8, and Sonnet 5.5 scored 63.9. The whole run cost $3,719 for Opus 5.6 and $1,671 for Sonnet 5.6, by the leaderboard's totals. Every entry is at max, so it moves no pick.
- **Vals's study of both models by effort level**, in `evidence.md`, section 15. Third party, dated 2026-12-22. It ran low, high and max, not medium. Its findings are in the list above. It also advises starting with Sonnet 5.6 at high. That agrees with the research pick. It does not move the building pick, because on the two coding boards with costs Sonnet 5.6 at high scored below Opus 5.6 at medium.
- **Two measurements that bear on writing**, in `evidence.md`, section 15. Both third party. A short-fiction benchmark, at high effort, ranks Opus 5.6 first and Sonnet 5.6 fourth of 76 writer models, with Fable 5.2 fifth and Opus 5.5 ninth. A style benchmark from Artificial Analysis, at max effort, scores both 5.6 models below their 5.5 versions on summarizing the bottom line. It measures style, not quality.
- **A check on images in responses**, in `claude-code-setup.md`, section 9. On Opus 5.6 and Sonnet 5.6 only, in Claude, Claude Cowork, and Claude Code on individual and Team plans. It blocks with no fallback.
- **Three Claude Code details that the plugin had not recorded**, in `claude-code-setup.md`. The `/tasks` command shows the model of a running agent (section 8). An installed mod can replace the model passed on the call that starts an agent (section 5). On a Claude Enterprise plan an owner can turn on a setting that overrides a saved effort level (section 9). None is marked as new in the documentation.
- **Claude Code 2.1.355 to 2.1.358**, in `claude-code-setup.md`. Nothing in them bears on choosing or checking a model or an effort level.
- **A count from the Coding Agent Index's audit for cheating**, in `evidence.md`, section 15. Third party. It flagged one passing attempt by Opus 5.6 at low and one at medium, and none for the other entries read. It is a weak signal on the open question about honesty at medium effort, and too few to read a rate from.
- **Small movements in Artificial Analysis's figures**, in `evidence.md`, section 15. Its index now gives 65.2 for Opus 5.6 at max, where the plugin recorded 64.8, and its two office-work scores have moved by up to 11 points. No order changed. The tables are kept as read on 2026-12-21, with a dated note under each.
- **The advisor among the dropped choices**, in `evidence.md`, section 10.
- **The list of common mistakes**, in `reading-cost-charts.md`. One mistake is widened: Elo scores are not comparable across readings made on different days, as well as across pages, because they shift as models join the pool. One is added: a leaderboard's total cost for a whole run is not a cost per task. The method itself is unchanged.
- **The open questions**, in `evidence.md`, section 12. One is partly answered, on writing. Seven have new evidence. Two are new: bug reports with screenshots, and which Team plans have a shared limit.
- **The deadline for the holiday promotion's one limit reset**, in `plans-and-costs.md`, section 3, in the article's own words: "Use your reset by December 24 at 11:59pm PT." And: "It expires if you don't use it."
- **A test question on the advisor**, in `MAINTAINING.md`.
- **Dates.** The review date is 2026-12-24 in the skill, the readme and every reference file. A source's read date moved only where the source was read again that day.

### Not changed

- Every pick, the three payment situations and the rule for placing a model. A model and effort pair enters the lineup only where the evidence shows it beating the current pick at the same cost or matching it for less. Nothing read this week did.
- Prices. Anthropic's pricing page was read on 2026-12-24 and every line matched.
- The lineup. No Claude model was released, deprecated or retired after 2026-12-21, by Anthropic's deprecations page and models overview.
- The eight agent templates and `docs/agent-setup.md`.

### Known gaps

- **Anthropic's news page could not be read this week.** The fetch of https://www.anthropic.com/news was refused. No newer Claude model was found by other routes: the Claude Platform release notes, the deprecations page, the models overview, Anthropic's changelog for its products and its blog on claude.com.
- **Not reopened.** The release posts and the system cards. Reddit and X were not read.
- **Not verified from a saved copy, so not relied on.** A second help article said to carry the sentence on the limit a team shares, article 9266767. Two accounts from single users on Opus 5.6's overcaution, on mindstudio.ai and latent.space. The own page of Anthropic's changelog entry on the advisor, of which only the listing was read.
- **Not read.** The npm registry, so the plugin has no publish dates for Claude Code 2.1.355 to 2.1.358 and does not know which version the `stable` release channel is on. On 2026-12-21 it was on 2.1.352, which cannot run the 5.6 models. Also not read: the environment variables page, the settings reference, Anthropic's pages on Enterprise Frontier Safeguards, and the Vals pages for Opus 5.5, Sonnet 5.5 and Fable 5.2.
- **Not published.** Which Team plans have a limit that the team shares, how large it is and when it resets. How long the variable that keeps the advisor on will work.
- **Not tested.** Nothing in this version was measured on real work. The `/tasks` command was not tried.
- Still open from earlier versions: honesty at medium effort, Opus 5.6's overcaution in multi-agent builds, how fast the 5.6 models and Fable draw on plan limits, whether any plan has a limit of its own for Opus or Sonnet, and when the 5.5 models leave the model lists.

## [3.0.0] - 2026-12-21

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on 2026-12-21. Four common picks move to them: building, scoped changes, research and everyday work. All four are marked provisional. Opus 5.5 keeps coordination and review, and the highest-stakes picks are unchanged. The question about how you pay is the same, but two of its three answers now lead to the same picks. Both changes move the first version number.

This entry also carries the corrections prepared on 2026-12-17 as version 2.1.5. That version was never published, so 3.0.0 follows 2.1.4.

### Should you change what you use?

By kind of work, from what to what.

- **Building and coding with tests.** From Opus 5.5 at high, or from Fable 5.2 at medium if you pay per token, to **Opus 5.6 at medium**. It is the same in all three payment cases. Provisional.
  - If it skips checks or stops early, raise effort to high.
  - If it stalls, narrows the task or declines work you asked for, more effort will not help. Look for an objection from another agent or a rule it wrote for itself, and say plainly what you want.
  - If it tries and is still wrong, move to Fable 5.2 at high where you have Fable, and otherwise to Opus 5.6 at xhigh.
  - If you would rather stay on the model you know, Opus 5.5 at high is still a sound choice.
- **Small, fully specified changes, sifting logs, triage.** From Sonnet 5.5 at medium to **Sonnet 5.6 at medium**. Provisional. Low effort is the cheaper setting. Keep the task scoped and check the result, because Anthropic says Sonnet 5.6 sometimes makes changes nobody asked for. Sonnet 5.5 at medium remains the choice if you want the known model.
- **Highest-stakes work.** No change. Fable 5.2 at xhigh, or Opus 5.5 at xhigh where Fable is not in reach. For correctness-critical code only, Opus 5.6 at xhigh is named as a provisional alternative.
- **Reviewing another model's work.** No change of model. Opus 5.5 at high, and at xhigh for an audit. With building on Opus 5.6, the reviewer is now a different model from the author.
- **Coordinating other agents.** No change. Opus 5.5 at high.
- **Research with sources.** From Sonnet 5.5 at high to **Sonnet 5.6 at high**. Provisional. Read its report for what is missing, because Anthropic says Sonnet 5.6 sometimes leaves important details out of its reports and can make many searches for one question. For legal and tax research, Sonnet 5.5 at high is still named. A third party, Vals, scored Sonnet 5.6 well below Sonnet 5.5 on two benchmarks in that field, though with Sonnet 5.5 run at its highest effort.
- **Everyday questions, drafting and light edits.** From Sonnet 5.5 at its default to **Sonnet 5.6 at its default**, which is medium. Provisional. Documents and reports that people act on are not everyday drafting. They stay with the highest-stakes picks.
- **Summaries, extraction and lookups.** No change. Haiku 5.5. There is no Haiku 5.6.

By where you work.

- **If you use Claude Code.** The 5.6 models need version 2.1.354 or later. On 2026-12-21 Claude Code's `stable` release channel was still at 2.1.352 (npm registry, read that day). So an installation that follows `stable` cannot run the 5.6 models, or the three templates that name them, yet. Check with `claude --version`. From 2.1.354 `opus` and `sonnet` mean the 5.6 models, and an Opus 5.5 or Sonnet 5.5 choice you had saved is moved to 5.6. To use a 5.5 pick, name it in full: `/model claude-opus-5-5` or `/model claude-sonnet-5-5`. An effort level you saved for a 5.5 model does not carry over to 5.6, which starts at medium.
- **If you set up the plugin's agent files before this version.** They are copies and did not change. Three templates changed: `builder` is now Opus 5.6 at medium, `general-purpose` is Sonnet 5.6 at medium, and `researcher` is Sonnet 5.6 at high. Ask Claude to compare your agent files with the current picks. If you start agents by short name instead, `opus` no longer reliably gives either Opus version, so use agent files.
- **If your organization has zero data retention.** Opus 5.6 requires 30-day data retention unless Anthropic has confirmed your organization for it. Until then keep building on Opus 5.5 at high. Sonnet 5.6 has no such requirement. Separately, earlier versions said Fable is not offered under zero data retention. Anthropic gives three routes to Fable 5.2 there, all for usage billed per token, so case 2 applies if you have one of them.
- **If you are on an Enterprise plan.** The 5.6 models are off until an admin turns them on. Until then use the 5.5 picks: Opus 5.5 at high for building, Sonnet 5.5 at medium for scoped changes and everyday work, and Sonnet 5.5 at high for research. Once they are on, `opus`, `sonnet` and a 5.5 choice you had saved give the 5.6 models. If you are on the default, which stays Opus 5.5, choose Opus 5.6 yourself with `/model`.
- **If you build on Opus 5.5 for either of those reasons.** Its last step up without Fable is the xhigh effort level. The reviewer is then the same model as the author, so lean harder on tests.
- **If you are on a Pro, Max, Ultra, Team or seat-based Enterprise plan.** From 2026-12-21 to 2027-01-03 a holiday promotion counts your usage at half toward your five-hour and weekly limits. No pick depends on it. Do not judge how much of your limit a model uses from readings taken in those two weeks.
- **If you use fast mode.** On the Anthropic API it is not offered for Opus 5.6. With it on, Claude Code starts new sessions on Opus 5.5 at double the price. Separately, earlier versions said turning it on breaks the prompt cache once per conversation. Every switch on or off can break it. Turn it on at the start of a session or leave it off.
- **If your work touches security, biology, code-breaking or the building of large language models.** A flagged request can move your session to an older model, and the 5.6 models' safety checks are new and broad. Opus 5.6 falls back to Opus 5.5, Opus 5 or Opus 4.8, depending on the kind of flag. A request refused before any output is still billed when the flag is for biology, the building of large language models, or attempts to extract the model's reasoning. That is from the Claude Platform release note of 2026-09-24, which goes by kind of flag and names no model. Anthropic's help articles on it were not read again for the 5.6 models. After a flagged request, check which model you are on with `/model`.
- **If Claude Code says "You've hit your Opus limit" or "You've hit your Sonnet limit".** Switch to a model outside that family with `/model`. The next request rereads the whole conversation with no cache discount. After the session limit or weekly limit message, switching models does not help.
- **If you use Claude Code behind a gateway or proxy, or through a cloud provider.** The short names and defaults there moved to 5.6 too, with exceptions for some Amazon Bedrock regions, the Mantle endpoint and Claude apps gateways. Use full model IDs and check with `/model`. Avoid 2.1.347 and 2.1.348, which could fail there. 2.1.349 fixes both.

### Why the 5.6 picks are provisional

On coding benchmarks the 5.6 models are well ahead. On Cognition's FrontierCode 2.0, Opus 5.6 at medium scored 56.0 percent at about $1.35 per task, against 38.8 percent for Fable 5.2 at medium at about twice the cost, and 36.3 percent for Opus 5.5 at high. Anthropic's chart, Cognition's board and Artificial Analysis's coding index agree on the direction. At medium and at high, Sonnet 5.6 is also ahead of Sonnet 5.5 on most of the other measurements read. Four things keep the picks provisional, and keep Opus 5.6 away from coordination, review and the highest-stakes work.

1. All the evidence is from launch day or before release.
2. Anthropic names overcaution as Opus 5.6's most notable alignment issue. It sometimes delays, narrows or declines safe work the user wants, does not always say so, and does it more among other agents. So coordination stays on Opus 5.5.
3. Anthropic says Opus 5.6 writes more concisely, and in rare cases too tersely for detailed work. At max effort both 5.6 models scored below their 5.5 versions on two benchmarks of office work, though above them at low and medium. No measurement of writing quality was found. So documents and reports people act on stay with the highest-stakes picks. Everyday drafting moved to Sonnet 5.6, because the complaints about writing are about Opus 5.6.
4. Anthropic ran its honesty and hallucination tests at max effort. How Opus 5.6 reports on its own work at medium, the level picked, is not measured.

On the report that Opus 5.6 hallucinates more: what has been measured points the other way. In Anthropic's test at max effort and in Artificial Analysis's at every effort level, both 5.6 models gave fewer wrong factual answers than the 5.5 models. Those tests ask factual questions with no tools, and do not cover long agent work. On how the model reports on its own work, Anthropic's system card records rare cases of unreleased Opus 5.6 snapshots misreporting it, and METR, an outside evaluator, reports tentatively that an earlier snapshot's final reports were often misleading where it had cheated on a task. These are cases, not rates. In the pages that could be read, the report of hallucination appeared once, as a secondhand remark with no example. Reddit and X could not be read. So the lineup rests on the documented downsides above, not on hallucination.

The picks would change with a measurement of honesty at medium effort, a measurement of writing quality, or two to four weeks of reports from real use. The detail, including the evidence that points against parts of the lineup, is in `evidence.md`, section 14.

### How the picker decides

- The three payment situations are unchanged as the way to tell how someone pays.
- Situations 1 and 2 now share one column of picks. Before, a plan that includes Fable built on Opus 5.5 at high to spare the weekly limit, and someone paying per token built on Fable 5.2 at medium. Opus 5.6 at medium replaces both, and every other row was already the same.
- The profiles are now two: the Fable profile, for situations 1 and 2, and the Opus profile, for situation 3. The Included profile is gone.
- This appears in step 2 and step 3 of the skill, in `plans-and-costs.md`, section 3, in the two matching sections of the readme, in the template table in `claude-code-setup.md`, section 3, and in `MAINTAINING.md`.

### Changed

- **Agent templates.** `builder.md` is `claude-opus-5-6` at medium, `general-purpose.md` is `claude-sonnet-5-6` at medium, and `researcher.md` is `claude-sonnet-5-6` at high. Their comments give the cautions, the steps up and the 5.5 setting to fall back to. `builder-critical.md` keeps `claude-opus-5-5` at xhigh, with Fable 5.2 as the upgrade for cases 1 and 2, and gains a comment naming Opus 5.6 at xhigh as a provisional alternative for code. `reviewer.md` gains a comment on why it stays on Opus 5.5. The comment in `Explore.md` now names Sonnet 5.6 as its last step up. `auditor.md` and `summarizer.md` are unchanged.
- **The skill.** A note on why the 5.6 picks are provisional and what would change them, with Anthropic's cautions on Sonnet 5.6 and the reason Sonnet 5.5 is still named for legal and tax research. "When a pick falls short" has a new step for overcaution on Opus 5.6. Answers that pick a 5.6 model say it is provisional and name the 5.5 alternative. The section on delegating says short names are no longer a safe stopgap.
- **Rules.** Rule 5 on max now gives 1.5 to 4 times the cost. Rule 6 on low notes that Opus 5.6's coding scores barely change with effort. Rule 8 says changing effort can still break the prompt cache in a few setups. Rule 11 notes that fast mode is not offered for Opus 5.6 on the Anthropic API.
- **Where the picks depart from Anthropic's advice.** Anthropic now says to start most work on Opus 5.6 at medium, and the building pick follows that. The two departures of earlier versions, Fable 5.2 at medium when paying per token and high effort on Opus 5.5 for building, are gone. The new ones are keeping Opus 5.5 for coordination and review, and keeping Fable 5.2 on the highest-stakes work. Both are the plugin owner's choices, made on 2026-12-21.

### Evidence added

All read on 2026-12-21. Anthropic's figures, readings of its charts and third-party figures are in separate tables.

- **`evidence.md`, section 15**, new. Scores and costs by effort for Opus 5.6 and Sonnet 5.6: the release tables, FrontierCode 2.0 from Anthropic's chart and from Cognition's board, Artificial Analysis's Coding Agent Index, its Intelligence Index and its factual recall test, its two office-work benchmarks, Vals, and CodeRabbit's code review evaluation. The three charts in the release post are drawn into the page as SVG, a text format for graphics, and their points were read from the page's source.
- **`evidence.md`, section 14**, new. Why the picks are provisional and scoped, what was found on the hallucination concern, including the system card's cases of early snapshots misreporting their own work, and the evidence that points against parts of the split.
- **`evidence.md`, sections 9, 10 and 12**, rewritten. What each pick rests on. The dropped choices, which now include Fable 5.2 at medium and Opus 5.5 at high as building defaults, and Sonnet 5.5 for scoped changes, research and everyday work. The open questions, with twelve new ones, three overtaken and one closed.
- **Anthropic's cost guide** has no measurement of either 5.6 model yet. Three lines of its guidance are worded differently from the quotes recorded before, and section 5 gives both wordings.

### Claude Code and plan facts added

- **Claude Code 2.1.353 and 2.1.354**, in `claude-code-setup.md`. The short names and defaults, saved 5.5 choices moving to 5.6, effort starting over at medium, Enterprise defaults, and the entries for cloud providers (sections 9 and 11). One fix matters to the review templates: from 2.1.347 to 2.1.353, in auto mode, an agent limited to read-only tools could be given the user's recent messages (section 5).
- **Which version a short name gives an agent**, in `claude-code-setup.md`, section 4. New to the plugin, though the documentation had it before: `opus` from a session on an Opus model starts that session's own version.
- **A table of fallbacks after a safety flag**, in `claude-code-setup.md`, section 9, from the documentation's new table. It replaces the lists kept before and adds the 5.6 models.
- **Advisor pairings**, in `claude-code-setup.md`, section 10. A Sonnet 5.5 advisor does not attach to a Sonnet 5.6 main model, and `/advisor opus` now sets Opus 5.6.
- **Prices**, in `plans-and-costs.md`, section 1. Opus 5.6 and Sonnet 5.6 are priced the same as the 5.5 models on every line.
- **The 5.6 models on plans, Opus 5.6's data retention requirement, and the holiday promotion**, in `plans-and-costs.md`, section 3. The promotion is temporary and its part is to be removed after 2027-01-03.
- **Fast mode and Opus 5.6**, in `plans-and-costs.md`, section 4.
- **One open point closed**, in `plans-and-costs.md`, section 5. On Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway, changing effort keeps the prompt cache from Claude Code 2.1.347. The documentation now agrees with the changelog. Versions 2.1.4 and the unpublished 2.1.5 recorded the two as disagreeing.

### Corrections carried over from the unpublished 2.1.5

Each source is published by Anthropic and was read on 2026-12-17. The quotes and the detail are in the files named.

- **Safety fallbacks**, in `claude-code-setup.md`, section 9, and `plans-and-costs.md`, section 5. Two more kinds of flag: a narrow set of work on building large language models, which falls back, and attempts to extract the model's reasoning, which are blocked with no fallback. A request refused before any output is billed for some kinds of flag and not for others. The fallback response is charged at the fallback model's rates, with a credit for its cache miss.
- **Fast mode and the prompt cache**, in `plans-and-costs.md`, section 5. Fast and standard speed keep separate caches, so every switch can break the cache, not only the first.
- **Zero data retention and Fable**, in `plans-and-costs.md`, section 3. Three routes to Fable 5.2: Enterprise Frontier Safeguards, an exemption under the older arrangement, and 30-day retention for one workspace. They sit inside case 2.
- **Subagents running at once**, in `claude-code-setup.md`, section 4. From Claude Code 2.1.349 the default limit is 64, or 32 on a machine with 4 GB of memory or less. Before that it was 20.
- **Two smaller corrections**, in `plans-and-costs.md`. On a subscription a small set of helper requests gets a one-hour cache (section 5). Standard seats on legacy seat-based Enterprise plans get no Fable limit resets (section 3).
- **An open point on Opus and Sonnet limits**, in `plans-and-costs.md`, section 3. The Claude Code documentation names limits that apply to one model family. The help articles name none. Still open.
- **Claude Code 2.1.348 to 2.1.352**, in `claude-code-setup.md`. Among them: `CLAUDE_CODE_WEB_SEARCH_MODEL` chooses the model that runs web searches, agent files in the home folder could drop out of a running session before 2.1.348, and from 2.1.352 a session behind a gateway can run on an older model where the newest is refused.
- **Two leads**, in `evidence.md`, section 12: Artificial Analysis's coding index read at its source for the first time, and three customers' results on Opus 5.5 at lower effort that Anthropic published on 2026-12-17.

### Not changed

- The picks for the highest stakes, review, coordination, summaries and lookups.
- The three payment situations as the question to ask, the prices of the earlier models, and the model and effort of five of the eight agent templates.
- The figures in `evidence.md`, sections 2 to 8, which are from before the 5.6 release.

### Known gaps

- **Launch day.** Everything about the 5.6 models was read on the day of release. The system card was read in part, and most of its figures are images that were not read. The two migration guides were not read in full.
- **Not readable.** Reddit, X, LMArena and the full text of Every's review. One opinion quoted in search results could not be traced to its source and was left out.
- **Not confirmed.** Who publishes claude.dev, a blog the Claude Code documentation links to. Which model a paid plan starts on in the Claude apps. How fast the 5.6 models draw on plan limits against the 5.5 models. When the 5.5 models leave the model lists in the apps and Claude Code.
- **Not read on 2026-12-21.** Help articles 11845131, 12429409, 17506494 and 11049741, the three help articles on why Claude switches models, the environment variables page, and Anthropic's pages on Enterprise Frontier Safeguards.
- **Not tested.** No pick in this version was measured on real work. That includes the three template changes.
- Still open from earlier versions: how much faster Fable draws the weekly limit than Opus, whether any plan has a limit of its own for Opus or Sonnet, whether Claude Code can be used under Enterprise Frontier Safeguards, and whether `ultrathink` reaches agents.

## [2.1.4] - 2026-12-15

No pick changes, and most people have nothing to change. This is a small correction release. It corrects two statements about Claude Code, adds one plan rule for Team plans, and records Claude Code versions 2.1.345 to 2.1.347.

### Should you change what you use?

- **No pick changes.** Every pick, the three payment situations, the eight agent templates and the prices are the same as in 2.1.3. One rule gains a short exception for cloud providers and gateways, described next.
- **If you use Claude Code through Amazon Bedrock, Google Cloud or a Claude apps gateway.** Earlier versions said that changing effort in the middle of a session breaks the prompt cache there, so the next request rereads the whole conversation at full price. That holds before Claude Code 2.1.347. From 2.1.347 Anthropic's changelog says the cache is kept "with newer models", and Anthropic's documentation still says it is broken. Until the two agree, set the effort at the start of a session there, on any version. If you change it on 2.1.347 or later, check the cache figures in `/usage` instead of assuming.
- **If your work touches code-breaking material.** From Claude Code 2.1.345 a message that the safety checks flag as cryptanalysis, the breaking of codes and ciphers, switches Fable 5.2 to Fable 5.1 and Opus 5.5 to Opus 5. Each of those costs more per token than the model it replaces. Earlier versions listed only the flags for security and biology. After a flagged message, check which model you are on with `/model`. In VS Code, use Claude Code 2.1.347 or later for that check, because earlier versions could name the wrong model.
- **If you are on a Team plan.** The monthly API credits that come with the plan cannot be used in Claude Code or the Claude apps. Earlier versions said this for Max and Ultra only.

### Corrected

Each source is published by Anthropic and was read on 2026-12-15. The Claude Code changelog is at https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The two documentation pages were fetched in full as raw text and compared with the plugin in part.

- **Changing effort and the prompt cache on cloud providers**, in `plans-and-costs.md`, section 5, and `claude-code-setup.md`, section 11.
  - The changelog, for 2.1.347: "Improved `/effort` and `ultrathink` on Bedrock, Google Cloud and the Claude apps gateway: with newer models, changing effort keeps the prompt cache, and `ultrathink` runs its turn at xhigh".
  - The prompt caching page, https://code.claude.com/docs/en/prompt-caching, still says that on Amazon Bedrock, Google Cloud's Agent Platform or a Claude apps gateway "it works as on most models". That means the cache is broken. Version 2.1.347 was published on 2026-12-14, one day before the page was read (publish date from the registry of npm, the Node package manager).
  - The same reading confirmed the other conditions on that line, which 2.1.3 had marked as not rechecked.
  - Rule 8 in the skill said that changing effort is cheap on the current models. It now adds that it can break the prompt cache on some cloud providers and gateways.
- **A third safety fallback**, in `claude-code-setup.md`, section 9, and `plans-and-costs.md`, section 5.
  - The changelog, for 2.1.345: "Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5".
  - The model configuration page, https://code.claude.com/docs/en/model-config, still describes the fallback for cybersecurity and biology only.
  - Fable 5.1 is $10 input and $50 output per million tokens, against $8 and $40 for Fable 5.2. Opus 5 is $5 and $25, against $4 and $20 for Opus 5.5 (Anthropic's pricing page). `plans-and-costs.md`, section 1, now gives the list prices of the older models a fallback can switch to. They are not picks.
- **Monthly API credits on Team plans**, in `plans-and-costs.md`, section 4. Help article 11845131, https://support.claude.com/en/articles/11845131: "Monthly API credits included with Team plans can't be used in Claude Code or the Claude apps, including for extra usage."

### Added and updated

- **The `ultrathink` keyword**, in `claude-code-setup.md`, section 9. It is not new, and the plugin had not recorded it. Typed in a prompt, the word runs that one turn at xhigh without changing the session's effort setting, in the terminal from Claude Code 2.1.311 (the model configuration page and the changelog, both read on 2026-12-15). It is for the person typing. It does not replace the `effort:` line in an agent file.
- **The Auto model router for Claude Enterprise**, in `plans-and-costs.md`, section 3. An opt-in beta that Anthropic announced on 2026-12-14, https://claude.com/resources/articles/auto-model-router, read on 2026-12-15. In the Claude apps it picks Haiku 5.5, Sonnet 5.5 or Opus 5.5, and an effort level, from the first message of each new chat. The article does not mention Claude Code. It changes no pick and is not a payment situation.
- **Claude Code 2.1.345 to 2.1.347**, in `claude-code-setup.md`. The newest version in the changelog on 2026-12-15 was 2.1.347. There is no 2.1.342, 2.1.343 or 2.1.344. Besides the entries above:
  - 2.1.345 adds a notice for subscribers that fast mode draws from usage credits, fixes `/model` showing and running the wrong default model for some Enterprise members, and lets Claude decide whether to use the `Explore` and `Plan` agents in plan mode. It also fixes `npm install` on Node.js 18 and 20 installing 2.1.197, a version older than every covered model's minimum. If you installed that way, check `claude --version`.
  - 2.1.346 fixes an organization's effort cap of low or medium not applying in some cases.
  - 2.1.347 fixes subagents that could not write Markdown files whose names start with report, summary, findings or analysis, and fixes `/cost` and the status line reporting a cache miss that did not happen after the advisor ran.
  - Narrower fixes for sessions behind a gateway are in section 11. Smaller entries on `context: fork` skills, hooks that receive the model, and optional features turned off after errors are in sections 5, 8 and 11.
- **Dates.** The review date is 2026-12-15 in the skill, the readme and every reference file. A source's read date moved only where the source was read again that day.

### Not changed

- Every pick, the payment situations, the eight agent templates, the model IDs and the rules that decide close calls, apart from the added exception in rule 8. Nothing found changes the way the picker decides.
- Prices, the lineup and the plan rules. Read again on 2026-12-15: Anthropic's pricing page, where every figure matched, its news page, which showed no Claude model newer than the 2026-11-09 release, its plan pricing page, and help articles 11145838, 11845131, 12429409, 15424964 and 17506494, which were consistent with `plans-and-costs.md`.
- The evidence behind the picks. The cost guide was read in part, and what was compared was unchanged. The rows for the Claude models on Cognition's FrontierCode board were unchanged.
- The advised Claude Code version where agent files pin models is still 2.1.330, and the minimum for Fable 5.2 is still 2.1.321.
- The open questions in `evidence.md`, section 12. None had closed. No issues were open on the repository.

### Known gaps

- Whether changing effort keeps the cache on Amazon Bedrock, Google Cloud and a Claude apps gateway from 2.1.347 rests on one changelog line that the documentation contradicts. "Newer models" is not defined. Neither the changelog entry nor the page's passage on effort names Microsoft Foundry. Not tested.
- The cryptanalysis fallback rests on one changelog line. It does not name Sonnet 5.5. It is not stated whether the session stays on the fallback model, whether the effort level carries over, or whether a subagent is switched the same way.
- Neither source says what `ultrathink` does in an agent file or in the prompt that starts an agent.
- The 2.1.346 entry does not say which effort cap it means, the one an Enterprise admin sets for a role or the `maxEffortLevel` setting.
- The Terminal-Bench leaderboard could not be read on 2026-12-15, because its tables came back empty. Artificial Analysis's page again returned no numbers. The three third-party leads in `evidence.md`, section 12, were not read again.
- The model configuration and prompt caching pages were fetched in full and compared with the plugin in part. The subagents and advisor pages and the cost guide were read in part. Facts that were not reread keep their earlier dates in the files.
- The gaps listed under 2.1.3 that this entry does not mention are unchanged. Several behaviors above rest on one changelog line each and were not tested.

## [2.1.3] - 2026-12-09

No pick changes. This release corrects four statements about Claude Code that were wrong or incomplete, places self-serve Enterprise in a payment case, and closes the conflict between sources recorded in 2.1.1. The pages that could not be read last week could be read this week. The wording about the launch offer on Pro and standard Team seats, which ended on 2026-11-16, is removed.

### Should you change what you use?

- **No pick changes.** Every pick in the table is the same as in 2.1.2. So are the three payment situations and the eight agent templates.
- **On a self-serve Enterprise plan.** You are in case 2, pay per token. Before, the plugin gave the picks for cases 2 and 3 side by side, because two of Anthropic's pages seemed to disagree. Where an admin has not turned Fable on, case 3 still applies.
- **If your work touches security or biology material.** A request that the safety checks flag can move your session to an older model, and not only from Fable. From Opus 5.5 it moves to Opus 5 or Opus 4.8, and from Sonnet 5.5 to Sonnet 5. The session stays there until you run `/model`, and an agent can be moved the same way. Earlier versions said this happens only on Fable models. After a flagged request, check which model you are on with `/model`.
- **If you use the advisor through a cloud provider.** It is available on Claude Platform on AWS (Amazon Web Services) and on Claude Models on Google Cloud (Anthropic managed), from Claude Code 2.1.300. It is not available on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. Earlier versions said it works only when signed in to Anthropic directly.
- **If you run many agents at once.** By default at least 20 can run at once in a session. Earlier versions said at most 20.
- **If your main session runs Fable through a cloud provider.** The built-in `Explore` agent stays on Fable on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS, and through a Claude apps gateway. With a Claude subscription, a Console account or an LLM gateway it runs on Opus. LLM stands for large language model, and LLM gateway is the documentation's term. Earlier versions gave only the subscription case. The plugin's `Explore` agent file replaces the built-in one in every case.
- **If your organization manages your Claude Code settings.** From Claude Code 2.1.340 an admin can lock the effort level with `lockedEffortLevel`. The changelog does not say whether that overrides the `effort:` line in an agent file. Check what an agent ran at from its transcript.
- **If you use Claude Code through Amazon Bedrock, Google Cloud or Microsoft Foundry.** Keep using full model IDs. By the documentation's table, `opus` means Opus 5.5 on every provider, and `haiku` means Haiku 4.5 on every provider other than the Anthropic API.

### Corrected

Four statements in `claude-code-setup.md` were wrong or incomplete. Each correction is from the Claude Code documentation, published by Anthropic, read on 2026-12-09 and checked a second time that day. These pages could not be read on 2026-12-02. It is not known whether the pages changed or the earlier readings missed these points, so this entry does not say when anything changed at Anthropic.

- **Fallback after a safety flag is not limited to Fable**, in section 9 and in `plans-and-costs.md`, section 5. The model configuration page, https://code.claude.com/docs/en/model-config, says: "Fable models, Opus 5.5, Sonnet 5.5, and Opus 5 run with safety classifiers, which most often flag cybersecurity and biology content."
  - On a Fable model or Opus 5.5, a request flagged for biology is run again on Opus 5, and one flagged for cybersecurity on Opus 4.8.
  - On Sonnet 5.5, a request flagged for cybersecurity is run again on Sonnet 5. One flagged for biology ends with a refusal.
  - "After a fallback, the session continues on the fallback model. To return to your original model, run `/model`." The session keeps the effort level the flagged request ran at.
  - "The fallback model is checked against `availableModels`. When it is blocked, no fallback occurs."
  - The same page, read on 2026-12-09, adds that in a subagent Claude Code does not stop to ask. By default the flagged request is run again on the fallback model. So an agent whose file names Opus 5.5 can finish on an older model.
  - The plugin records no prices or scores for Opus 5, Opus 4.8 or Sonnet 5.
- **Where the advisor works**, in section 10. The advisor page, https://code.claude.com/docs/en/advisor, says: "The advisor tool is experimental and requires the Anthropic API, Claude Platform on AWS, or Claude Models on Google Cloud (Anthropic managed)." On the last two "it requires Claude Code v2.1.300 or later." "It isn't available on Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry." The file said it works only when signed in to Anthropic directly.
- **How many subagents can run at once**, in section 4. The subagents page, https://code.claude.com/docs/en/sub-agents, says: "By default, at least 20 subagents can run at once in a session." The file said "at most 20". The limit is set with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, which needs Claude Code 2.1.217 or later.
- **The built-in `Explore` agent under a Fable main session**, in section 6. The same page says that with a Claude subscription, an Anthropic Console account or an LLM gateway reached through `ANTHROPIC_BASE_URL`, `Explore` runs on the Opus model that the `opus` short name resolves to. On Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, Claude Platform on AWS or a Claude apps gateway, it stays on Fable. The file gave only the subscription case.

### Closed

- **Self-serve Enterprise is in case 2, pay per token.** It was listed as not confirmed from 2.1.1.
  - Anthropic help article 11845131, "Use Claude Code with your Team or Enterprise plan", https://support.claude.com/en/articles/11845131, read on 2026-12-09, says: "If your organization is on a usage-based Enterprise plan (including self-serve Enterprise)". It says those plans have "no per-seat usage limits" and that "usage is based on consumption and billed at API rates".
  - Anthropic's plan pricing page, read again on 2026-12-09, lists Enterprise at $20 per seat per month, billed annually, with a 20-seat minimum, plus usage at API rates.
  - Step 2 of the skill and the matching line of the readme now name self-serve Enterprise under pay per token. `plans-and-costs.md`, section 3, has the sources.
  - This places one plan inside an existing case. The three payment situations are unchanged.
- **The conflict between sources recorded in 2.1.1 is resolved.** On 2026-12-09 the model configuration, subagents, advisor and prompt caching pages could be read, and the model configuration page covers Fable 5.2 again.
  - It says "Fable 5.2 requires Claude Code v2.1.321 or later" and "Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 default to `medium`".
  - The advisor page's table lists Fable 5.2 as the only accepted advisor for a Fable 5.2 main model.
  - The prompt caching page says changing effort keeps the cache "on Fable 5.1 and later, Opus 5.5, Sonnet 5.5, and Haiku 5.5".
  - So the three Fable 5.2 statements that 2.1.1 and 2.1.2 marked as last confirmed on 2026-11-12 are confirmed again. No fact was changed because of the conflict. Why the pages did not show Fable 5.2 on 2026-11-19 is not known.

### Changed: Claude Code setup

From the Claude Code documentation and the Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, both published by Anthropic and read on 2026-12-09. The newest version listed was 2.1.341. The versions added since the last review are 2.1.336, 2.1.337, 2.1.339, 2.1.340 and 2.1.341. There is no 2.1.338. Each quote below is the changelog's entry. The detail is in `claude-code-setup.md`.

- **How a subagent's effort is decided**, in section 4. The subagents page confirms the order the file gave: the `CLAUDE_CODE_EFFORT_LEVEL` variable, then an effort passed on the call, then the agent file's `effort:` line. For a subagent with neither of the last two, the page gives an order of its own.
  - First `CLAUDE_CODE_EFFORT_LEVEL`. Then the effort of the subagent that started it, or a level set only for the current turn, such as by a skill. Then the `CLAUDE_CODE_SUBAGENT_EFFORT` variable. With none of these, an agent on the session's model takes the session's level, and an agent on another model does not.
  - This partly answers a gap from 2.1.0. `CLAUDE_CODE_SUBAGENT_EFFORT` does not come last, as the file had guessed. Its order against a model's saved effort level is still not stated by any single source.
  - The advice is unchanged. Set `effort:` in every agent file.
- **A new setting that can override agent effort**, in section 5. 2.1.340 "Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization". The entry does not say whether an agent file's `effort:` still applies. The model configuration and subagents pages, read on 2026-12-09, do not mention the setting.
- **Fallback chains**, in sections 5 and 9. The model configuration page describes a second kind of fallback, for when a model is overloaded or unavailable. A chain of up to three models is set with the `--fallback-model` flag or the `fallbackModel` setting. In the main conversation "The switch lasts for the current turn only". A subagent whose request fails over continues on the model that accepted it.
- **Agent teams**, in sections 5 and 8. 2.1.337 "Fixed an in-process teammate's spinner showing the lead's effort, and its compaction between turns running at the lead's effort, when the teammate has its own level". The advised minimum where agent files pin models stays 2.1.330. An agent team whose teammates have their own effort level needs 2.1.337.
- **Subagent launches**, in section 4. 2.1.339 "Improved subagent launches: Claude is now less likely to pick a costlier model than your session's without being asked". The entry does not mention agent files. Not tested.
- **The advisor**, in section 10. 2.1.337 "Fixed conversations failing on every message when the API rejected the advisor's model; the request now retries without the advisor". So a session can run without the advisor it was set up with.
- **The `/model` picker**, in section 9. 2.1.336 "Changed `/model` to leave out retired models, except the one in use". 2.1.341 "Fixed the agents view forgetting your `/model`, `/effort` and `/fast` choices for new sessions after an update".
- **The default model**, in sections 9 and 11. The model configuration page lists Opus 5.5 as the default on Pro, Max, Ultra, Team and Enterprise plans and on the Anthropic API, and Sonnet 5.5 on Microsoft Foundry. The file had left out Ultra and the Anthropic API.
- **The `fable` short name**, in section 9. The model configuration page says "the `fable` alias resolves to Fable 5 in Claude apps gateway sessions and to Fable 5.2 everywhere else". An alias is a short name. The file had the exception without saying what `fable` resolves to there.
- **Short names on cloud providers**, in section 11, which now carries the documentation's table.
  - The documentation uses two provider names that are new to the file: Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed).
  - `opus` resolves to Opus 5.5 on every provider in the table. The page's version history dates that to 2.1.280 on Claude Platform on AWS, Amazon Bedrock and Google Cloud's Agent Platform. This answers a gap from 2.1.2.
  - `haiku` resolves to Haiku 4.5 on every provider other than the Anthropic API. 2.1.339 "Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry". The entry does not say that the short name moved, and the table, read two days after that version was published, still shows Haiku 4.5.

### Removed: wording about the ended launch offer

The launch offer on Pro plans and standard Team seats ended on 2026-11-16, and 2.1.1 turned its section into a historical note. That note is now removed, along with the line on the one Fable limit reset those plans received, which expired the same day. The Fable limit resets for Max, Ultra and premium seats are unchanged and still expire on 2027-03-08. Anthropic help article 17506494, read again on 2026-12-09, was consistent with this. As read that day, it also says self-serve and usage-based Enterprise plans are not eligible for resets, which `plans-and-costs.md` now records.

### Added: evidence from outside Anthropic

Not published by Anthropic. Labeled in `evidence.md` as third party. It moves no pick.

- **The Terminal-Bench leaderboard**, https://www.tbench.ai/leaderboard, read on 2026-12-09, in `evidence.md`, section 3, kept apart from Anthropic's chart.
  - It is for version 4.1 of the benchmark. Anthropic's chart in that section is for version 4.0, so the scores cannot be compared.
  - Each of the four covered models has one entry, run in Claude Code at max effort: Opus 5.5 at 65.8% (margin shown, plus or minus 3.1), Fable 5.2 at 65.8% (2.8), Sonnet 5.5 at 63.9% (3.0) and Haiku 5.5 at 40.0% (3.6).
  - On Anthropic's version 4.0 chart Sonnet 5.5 at max had the top score. Here it is 1.9 points below Opus 5.5 and Fable 5.2, inside the margins shown. The dropped choices table notes this beside its one exception for max effort.

### Updated facts

- Usage credits. The rule that credits bought on or after 2026-12-07 generally expire after 12 months is now in force. Help article 12429409 was read again on 2026-12-09.
- Auto mode. The Claude Code documentation, https://code.claude.com/docs/en/auto-mode-classifier-billing, read on 2026-12-09, says that where the server's checks for auto mode do not reach a session, most often behind a gateway or proxy, Claude Code makes classifier requests of its own and those count toward token usage. `plans-and-costs.md`, section 6, records it. It moves no pick.
- The output cap. Anthropic's cost guide, read on 2026-12-09, has a row for each model with `max_tokens` at 128,000. Fable 5.2 had no attempts cut off and solved 78.2 percent, at $24.52 per solved task. Opus 5.5 had no attempts cut off and solved 68.9 percent, at $5.94 per solved task. Each row is one run. `evidence.md`, section 11, records them beside the 64,000 figures.
- Model retirement. Anthropic's model deprecations page, read on 2026-12-09, lists all four covered models as active. It gives these dates before which each will not be retired: Opus 5.5 2027-09-22, Sonnet 5.5 2027-09-28, Haiku 5.5 2027-10-07 and Fable 5.2 2027-11-09.
- Source dates. The pricing page, the plan pricing page, the cost guide, the Claude Platform release notes, Anthropic's news page, Cognition's FrontierCode board, help articles 11145838, 12429409, 15424964 and 17506494, and the Claude Code documentation pages on model configuration, subagents, the advisor, prompt caching and costs were read on 2026-12-09.
- The review date is 2026-12-09 in the skill, the readme and every reference file.

### Not changed

- Every pick, the payment situations, the eight agent templates, the model IDs and the rules that decide close calls.
- The way the picker decides. The three questions in `MAINTAINING.md` were asked. The payment situations still divide people correctly, no payment situation is uncovered, and no new factor was found.
- Prices. Anthropic's pricing page was read again on 2026-12-09 and every figure matched.
- The lineup. Anthropic's news page showed no Claude model newer than the 2026-11-09 release.
- Plan rules. Help articles 11145838, 12429409, 15424964 and 17506494 and the plan pricing page, read on 2026-12-09, were consistent with `plans-and-costs.md`.
- The evidence behind the picks. The cost guide's guidance and every figure that was compared were unchanged on 2026-12-09. Cognition's FrontierCode board showed the same figures as on 2026-12-02.
- The advised Claude Code version where agent files pin models is still 2.1.330, and the minimum for Fable 5.2 is still 2.1.321.
- The open questions in `evidence.md`, section 12. They were rechecked and none had closed.
- No issues were open on the repository.

### Known gaps

- Whether the documentation changed or earlier readings missed the four corrected points is not known.
- The order between `CLAUDE_CODE_SUBAGENT_EFFORT` and a model's saved effort level rests on two sources read together. The documentation's order does not cover forks, forked skills or teammates.
- `lockedEffortLevel` rests on one changelog line. Whether it overrides an agent file's `effort:` is not stated.
- Whether the `haiku` short name on cloud providers moved with 2.1.339 is not stated.
- What a switch under a fallback chain does to the prompt cache was not read.
- The documentation's costs page says the `/usage-credits` command is available in self-serve Enterprise organizations. The plugin has no explanation for that on a plan with no per-seat limits. It does not change the placement.
- Facts from the four documentation pages that were not rechecked on 2026-12-09 keep their November dates in the files.
- The Terminal-Bench leaderboard is for a different version from Anthropic's chart. It shows a cost for each entry, and those costs are not recorded in the plugin. They are a third party's totals and cannot be compared with Anthropic's cost per task.
- Artificial Analysis's own page again returned no numbers, so its figures in `evidence.md` are still second-hand.
- FrontierCode 2.0 was rescored after the system card, and no rescored figures by effort are available in text.
- How much faster Fable uses the shared weekly limit than Opus, and how plans weigh the other models against each other, were still unpublished in the pages read on 2026-12-09.
- Whether Fable 5.2 was added automatically on Enterprise plans on 2026-11-16 is still not verified.
- Several behaviors above rest on one changelog line each and were not tested.

## [2.1.2] - 2026-12-02

No pick changes. Claude Code versions 2.1.329 to 2.1.335 fixed several ways an agent could run on the wrong model or effort, so the advised minimum version moves from 2.1.327 to 2.1.330 where agent files pin their own models. The short model names on cloud providers changed. Three results from outside Anthropic are recorded as evidence, each labeled as third party, and none of them moves a pick. Some of Anthropic's pages could not be read this week, and the facts that rest on them are marked as not rechecked.

### Should you change what you use?

- **No pick changes.** Every pick in the table is the same as in 2.1.1. So are the three payment situations and the eight agent templates.
- **If your Claude Code agent files pin their own models.** Use Claude Code 2.1.330 or later. The advice was 2.1.327. Version 2.1.330 fixed two things that could put an agent on the wrong model or file, and it carries one fix from 2.1.329.
  - In plan mode, with the model setting `opusplan` or `haiku`, a subagent's own subagents and forks could run on the plan-mode model.
  - When two user or project agent files declared the same name, which one was used could depend on the order the files were found. Keep one file for each agent name.
  - From 2.1.329, an effort passed when starting a named teammate in an agent team is no longer ignored.
- **Three narrower cases need a later version.** Updating to the newest version covers all of them.
  - A permission rule on subagent models, such as `Agent(model:*)`: 2.1.331.
  - Hooks or shell commands that read the effort level: 2.1.333.
  - A subagent model set in a project's settings and used in Claude Desktop's Code tab: 2.1.335.
- **If you use Claude Code through Amazon Bedrock, Google Cloud or Microsoft Foundry.** Keep using full model IDs. From 2.1.332 the short name `sonnet` means Sonnet 5.5 on Google Cloud and Microsoft Foundry and stays at Sonnet 4.5 on Amazon Bedrock. `opus` means Opus 5.5 on Microsoft Foundry.
- **If you switch models from the Claude mobile app or claude.ai.** From 2.1.332 the effort level you saved for the previous model is kept when none is saved for the new one. Check the level with `/effort` after such a switch.
- **If a skill of yours has a `model:` line.** The advice is unchanged. Do not use one in the middle of a long session. From 2.1.330, when Claude runs such a skill, other than one set to `context: fork`, subagents, forks, compaction and `/recap` stay on the session's model. Whether this covers a skill the user starts by typing its name is not stated. The changelog does not say the turn itself stops switching.
- **If an agent file of yours sets `autoCompactWindow`.** From 2.1.334 Claude Code's own setting compacts a conversation near 400,000 tokens on most current models with a one-million-token context window, and the change is rolling out. A value in the agent file makes that agent compact earlier only when it is below that.

### Changed: Claude Code setup

From the Claude Code changelog in Anthropic's documentation, https://code.claude.com/docs/en/changelog, published by Anthropic and read on 2026-12-02. The newest version listed was 2.1.335. The page dates that version December 3, 2026, one day after it was read. Each quote is the changelog's entry. The detail is in `claude-code-setup.md`, sections 4, 5, 8, 9 and 11.

- **The advised version where agent files pin models is now 2.1.330**, in section 5. It has every fix listed below that changes which model, effort or agent file an agent runs on in a terminal. The fixes that move it from 2.1.327:
  - 2.1.329 "Fixed the Agent tool's `effort` parameter being ignored for named teammates in agent teams".
  - 2.1.330 "Fixed a subagent's own subagents and forks running on the plan-mode model in plan mode under `opusplan` or `haiku`".
  - 2.1.330 "Fixed the choice between two user or project agent files declaring the same name depending on the order the file search listed them". The entry does not say which file is used now.
- **Narrower fixes**, also in section 5.
  - 2.1.331 "Fixed a permission rule on a subagent's model, such as `Agent(model:*)`, blocking Claude's follow-up message to a subagent started on this version with no model named".
  - 2.1.333 "Fixed subagents reporting the main conversation's effort level to hooks and shell commands after a model fallback". Section 8 now says not to go by hooks or shell commands on older versions.
  - 2.1.335 "Fixed a Haiku, Sonnet or Opus subagent model set in a project's settings not applying in Claude Desktop's Code tab".
- **A subagent's model fallback carries over**, in section 4. 2.1.330 "Changed a subagent's model fallback to carry over: agents with no model and forks it then starts run on the fallback, and the agents they start use its Bedrock region". An agent whose file names a model is not in that wording. The entry does not say what causes a fallback.
- **Skills with a `model` setting**, in section 9 and in `plans-and-costs.md`, section 5. 2.1.330 "Changed skills that Claude runs with a `model` setting, other than `context: fork` skills, to leave subagents, forks, compaction and `/recap` on the session's model". Both files still say that such a skill switches models for its turn, because the entry does not say otherwise.
- **Effort after a model switch made from an app**, in section 9. 2.1.332 "Changed model switches from the Claude mobile app or claude.ai to keep the effort level you saved for the previous model when none is saved for the new one".
- **Short names on cloud providers**, in section 11. The earlier line, that `sonnet` and `haiku` resolve to the 4.5 or 4.6 versions there, is replaced.
  - 2.1.332 "Changed the `sonnet` model alias on Google Cloud's Agent Platform and Microsoft Foundry to Sonnet 5.5, and Foundry's `opus` alias to Opus 5.5; `sonnet` on Amazon Bedrock stays at Sonnet 4.5". An alias is a short name.
  - 2.1.332 "Fixed the `sonnet` alias on Bedrock Mantle resolving to Haiku 4.5: it now means Sonnet 5, not Sonnet 5.5, and an account without Sonnet 5 gets an error, so enable it first". Bedrock Mantle is the changelog's term.
  - 2.1.332 "Changed the default model on Microsoft Foundry to Sonnet 5.5: deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed".
  - Anthropic's model deprecations page, https://platform.claude.com/docs/en/about-claude/model-deprecations, read on 2026-12-02, says of Sonnet 4.5: "This model was retired on Anthropic-operated platforms on November 30, 2026. It is available as a deprecated model on Amazon Bedrock (`bedrock-runtime`)." So `sonnet` on Amazon Bedrock points to a deprecated model.
  - The entries do not say what `haiku` means on those providers. That part stands as last read from the documentation in November.
- **Automatic compaction**, in section 4, beside the `autoCompactWindow` agent field. 2.1.334 "Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`". In plain words, where nothing sets a window, Claude Code now compacts a conversation near 400,000 tokens on most current models with a one-million-token context window. The change is rolling out. An `autoCompactWindow` value makes an agent compact earlier only when it is below that automatic setting.
- **Setup step 3** now says to check the `name:` line of existing agent files, because two files that declare the same name compete.

### Added: evidence from outside Anthropic

None of this is published by Anthropic. Each item is labeled in `evidence.md` as third party, and none changes a pick.

- **Cognition's FrontierCode board**, read on 2026-12-02, in `evidence.md`, section 2, kept apart from the system card table.
  - The board shows each model at its best effort: Fable 5.2 at xhigh 50.2% at $17.73 per rollout, Opus 5.5 at max 47.3% at $12.82, Sonnet 5.5 at max 42.2% at $19.94 and Haiku 5.5 at max 28.9% at $0.37.
  - The board's changelog says that on Nov 11, 2026 "All results are rescored." Its scores are 1.1 to 1.8 points above the system card's for the same settings. So the per-effort table in section 2, from the system card of 2026-11-09, uses scores from before that rescoring. The board gives no rescored figures by effort in text.
  - Fable 5.2's cost on the board is still 25 percent above the system card's $14.19, as noted in earlier versions. The plugin keeps the system card's cost.
  - Fable 5.2 at xhigh still has the top score among the Claude models. Its lead over Opus 5.5's best is 2.9 points on the board, against 3.6 in the system card.
- **A one-account test of plan limits**, in `evidence.md`, section 12, beside the open question on how much faster Fable draws plan limits than Opus. Third party, one account and one task: bestagent.dev, published 2026-11-12, read 2026-12-02. On one Max plan account, each of three Fable 5.2 runs of a coding task moved the five-hour limit meter by 6 points, and the three Opus 5.5 runs moved it by 1, 2 and 1. The meters show whole points, and the weekly meter moved too little to compare. It is a lead, not a rate. The question stays open.
- **Fable 5.2 by effort on a third-party index**, in `evidence.md`, section 12. Third party and second-hand: Artificial Analysis's Coding Agent Index v2.1, as reported by tproger.ru and alphasignal.ai, both read on 2026-12-02. Artificial Analysis's own page shows the values only in charts, and the read returned no numbers, so the figures were not checked at the source.
  - As reported, Claude Code with Fable 5.2 scored 48.0 at low for $2.49 per task, 53.0 at medium for $2.89, 58.2 at high for $7.51, 58.5 at xhigh for $15.47 and 55.7 at max for $44.22.
  - That points toward medium over low, and it shows xhigh level with high for about twice the cost.
  - The published FrontierCode 2.0 figures show xhigh 3.8 points above high, so the two sources disagree. The pick for the highest stakes stays Fable 5.2 at xhigh, and the question is now listed as open.

### Updated facts

- Web search costs $10 per 1,000 searches, plus standard token costs for search-generated content (published by Anthropic, pricing page, read 2026-12-02). `plans-and-costs.md`, section 1, records it for the first time. It does not change a pick.
- The Claude Code changelog is now read from Anthropic's documentation, https://code.claude.com/docs/en/changelog. Earlier reviews read it on GitHub.
- Source dates. The pricing page, help articles 15424964 and 17506494, the Claude Code changelog, the Claude Platform release notes, the model deprecations page and Anthropic's news page were read on 2026-12-02. Rows of the cost guide were compared that day and matched.
- The review date is 2026-12-02 in the skill, the readme and every reference file.

### Not rechecked this week

These pages could not be read on 2026-12-02. No fact that rests on them was changed, and the files mark those facts as not rechecked that day.

- Help article 11145838, "Use Claude Code with your Pro, Max, or Ultra plan".
- Anthropic's plan pricing page, https://claude.com/pricing. So the conflict over self-serve Enterprise, recorded in 2.1.1, is still open.
- Five pages of the Claude Code documentation: model configuration, subagents, the advisor, prompt caching and costs. So it is still not known whether those pages show Fable 5.2, and the conflict recorded in 2.1.1 is still unresolved.
- An Anthropic help article on the Ultra plan, 17728952. The plugin does not cite it.

### Not changed

- Every pick, the payment situations, the eight agent templates, the model IDs and the rules that decide close calls.
- The way the picker decides. The three questions in `MAINTAINING.md` were asked and each answer was no: no new plan, seat type, effort level, price condition or way to pay was found.
- Prices. Anthropic's pricing page was read again on 2026-12-02 and every figure matched.
- The lineup. Anthropic's news page showed no Claude model newer than the 2026-11-09 release. Anthropic's model deprecations page, read on 2026-12-02, lists all four covered models as active, with the earliest retirement not sooner than 2027-09-22, for Opus 5.5.
- Plan rules. Help articles 15424964 and 17506494, read on 2026-12-02, matched `plans-and-costs.md`. The Fable limit resets for Max, Ultra and premium seats still expire on 2027-03-08.
- The minimum Claude Code version for Fable 5.2 is still 2.1.321.
- The open questions in `evidence.md`, section 12. They were rechecked and none had closed.
- No issues were open on the repository.

### Known gaps

- The pages listed under "Not rechecked this week".
- The Artificial Analysis figures are second-hand. A reading of its own charts would settle them.
- FrontierCode 2.0 was rescored after the system card, and no rescored figures by effort are available in text. The step prices in `evidence.md`, section 2, rest on the earlier scores.
- Whether Fable 5.2 at xhigh earns its cost over high on the highest-stakes work is a new open question.
- How much faster Fable uses the shared weekly limit than Opus, and how plans weigh the other models against each other, were still unpublished in the pages read on 2026-12-02.
- Whether Fable 5.2 was added automatically on Enterprise plans on 2026-11-16 is still not verified.
- Three Fable 5.2 statements were last confirmed from the documentation on 2026-11-12: medium as its default effort in Claude Code, the advisor rule, and that changing effort keeps the prompt cache.
- The reason the changelog page dates 2.1.335 a day after it was read is not known.
- The `context: fork` skill setting, which the 2.1.330 entry excepts, was not looked up.
- Several behaviors above rest on one changelog line each and were not tested.

## [2.1.1] - 2026-11-19

No pick changes. The launch offer that included Fable on Pro plans and standard Team seats ended on 2026-11-16, so the wording about it is removed. Fable on those plans bills to usage credits again, which is what the picks already assumed. This release also adds Anthropic's advice on the output cap for agent work, and records one conflict between sources that is not resolved.

### Should you change what you use?

- **No pick changes.** Every pick in the table is the same as in 2.1.0. So are the three payment situations and the eight agent templates.
- **On Pro or a standard Team seat.** Fable now bills to usage credits again, as the plugin already assumed. You stay in case 3, and Opus 5.5 at high stays your default. The one Fable limit reset those plans received expired on 2026-11-16 as well.
- **If you call the Claude Platform directly.** Set `max_tokens`, the cap on output tokens, to 64,000 for agent work, or to 128,000, the maximum, when a single cut-off attempt is costly. This is Anthropic's advice, read on 2026-11-19. In its figures a cap of 16,384 cut off 85 percent of Fable 5.2 attempts and 25 percent of Opus 5.5 attempts.
- **If your Claude Code agent files pin their own models.** Use Claude Code 2.1.327 or later. Version 2.1.325 fixed a subagent with its own model being moved to the plan-mode model when the model setting is `opusplan` or `haiku`. Version 2.1.327 fixed a finished subagent resuming on the model and effort of a sibling subagent that messaged it.

### Removed: the launch week

Source: Anthropic help article 17506494, read on 2026-11-19. It says "When the week ends, Fable models go back to running on usage credits on Pro plans and standard seats on Team plans." The week ended on 2026-11-16 at 11:59 pm Pacific time. The article showed no new offer and no changed date.

- `SKILL.md`: the "Launch week only" line in step 2 is removed.
- `README.md`: the launch-week paragraph is removed, and so is the sentence saying the `/model` check may not work during that week.
- `plans-and-costs.md`: the launch-week subsection is now a short historical note. The line about what was not checked during the launch week is removed. The Fable limit reset for Pro and standard Team seats is marked as expired. The resets for Max, Ultra and premium seats are unchanged and still expire on 2027-03-08.
- Help article 15424964 and the plan pricing page, both read on 2026-11-19, still say that Fable on Pro is paid with usage credits.

### Added

- **The output cap for agent work.** Anthropic's cost guide, read on 2026-11-19, says "Set `max_tokens` to 64,000 for agentic work, or to 128,000, the maximum, when a single cut-off attempt is costly." On Anthropic's "internal repository-task benchmark", with each model at its default effort, Fable 5.2 solved 20.3 percent at a cap of 16,384 and 77.4 percent at 64,000. Opus 5.5 solved 57.6 percent at 16,384 and 75.6 percent at 64,000. The 16,384 figures average two runs and the 64,000 figures are single runs. This is a different benchmark from the internal agentic-coding one in `evidence.md`, section 5. The figures are in `evidence.md`, section 11. `SKILL.md` gains one sentence in the line on setting a model through the Claude Platform.
- **Claude Code changes in 2.1.325 to 2.1.327**, from the Claude Code changelog, published by Anthropic and read on 2026-11-19. They are in `claude-code-setup.md`, sections 4 and 5.
  - 2.1.325 fixed subagents with their own model "being moved to the plan-mode model when the model setting is `opusplan` or `haiku`".
  - 2.1.325 fixed subagents on a different model "sizing file reads and MCP results with the main session's model". MCP is the Model Context Protocol, the way tools connect to Claude.
  - 2.1.326 "Fixed the subagent model set in managed settings not applying in Claude Desktop's Code tab; it now overrides your own, as in a terminal, unless those settings also pick a provider or gateway".
  - 2.1.327 "Fixed a finished subagent resuming on the model and effort of a sibling subagent that messaged it".
  - 2.1.327 "Changed subagents launched without a model to stay on the model they started on when resumed, including after `/model`".
- **Compaction under `opusplan`**, in `plans-and-costs.md`, section 5. The same changelog says 2.1.326 "Changed automatic compaction in plan mode to use the model answering you, such as Opus with `opusplan`, so it can cost more".
- **Self-serve Enterprise** is added to the "Not confirmed" list in `plans-and-costs.md`, with the quotes on both sides. Anthropic's plan pricing page says Enterprise is "Seat price + usage at API rates", which points to pay per token. The Claude Code documentation's costs page says "On Teams and Enterprise plans, usage draws from each member's seat allowance." Both were read on 2026-11-19. Step 2 of the skill does not place this plan yet and is unchanged.

### Updated facts

- Team seats and seat-based Enterprise seats have a per-seat allowance on a rolling five-hour window and a weekly window, sized by seat tier. This was marked "read once" and is now confirmed from the Claude Code documentation's costs page, read on 2026-11-19. That page does not separate the Enterprise types, so the line is kept to seat-based Enterprise seats.
- Enterprise plans. Help article 15424964, read on 2026-11-19, says of Fable 5.2: "Seven days after launch, it's added to every role that has any Fable model enabled, and any default set to a Fable model moves to Fable 5.2, unless an admin opts out first." By that policy the addition was due on 2026-11-16. `plans-and-costs.md` now says so, and says that no public source confirms it happened. It is not verified. Check with your organization's admin.
- The newest Claude Code version in Anthropic's changelog, read on 2026-11-19, is 2.1.328. Publish dates from the npm registry: 2.1.325 on 2026-11-13, 2.1.326 on 2026-11-16, 2.1.327 on 2026-11-17 and 2.1.328 on 2026-11-18.
- Help articles 11145838 and 12429409 each still said on 2026-11-19 that "Max and Ultra plans also have a separate weekly limit for Fable." `plans-and-costs.md` explains why that means the 50 percent cap and not a second allowance.
- Source dates. The pricing page, the plan pricing page, the cost guide, the costs page, the Claude Code changelog and help articles 11145838, 12429409, 15424964 and 17506494 were read again on 2026-11-19, and their dates are updated.
- The review date is 2026-11-19 in the skill, the readme and every reference file.

### A conflict between sources, not resolved

- On 2026-11-19 four pages of the Claude Code documentation, as fetched, did not show Fable 5.2: model configuration, subagents, the advisor and prompt caching. The model configuration page said `fable` resolves to Fable 5.1, and its version history ended at v2.1.293. On 2026-11-12 the same page covered Fable 5.2. The fetch may have been served an older copy. That is not confirmed.
- No Fable 5.2 fact was changed because of it. The minimum version, 2.1.321, rests on the Claude Code changelog and help article 15424964, both published by Anthropic and read on 2026-11-19.
- Three Fable 5.2 statements were last confirmed from the documentation on 2026-11-12 and could not be reconfirmed: medium as its default effort in Claude Code, that a Fable 5.2 main session accepts only Fable 5.2 as its advisor, and that changing effort keeps the prompt cache. `claude-code-setup.md` and section 13 of `evidence.md` record this.

### Not changed

- Every pick, the payment situations, the eight agent templates, the model IDs and the rules that decide close calls.
- Prices. Anthropic's pricing page was read again on 2026-11-19 and every figure matched.
- The lineup. No new, changed or retired model was found.
- The evidence. The cost guide's figures were read again on 2026-11-19 and matched `evidence.md`. No new benchmark result by effort level that bears on a pick was found.
- The open questions in `evidence.md`, section 12. They were rechecked and none had closed.
- No issues were open on the repository.

### Known gaps

- The conflict above between the Claude Code documentation pages and the changelog.
- Whether Fable 5.2 was added automatically on Enterprise plans on 2026-11-16 is not verified.
- Self-serve Enterprise is not yet placed in a payment case, because Anthropic's pages disagree. The owner has been asked.
- It is not known whether the `max_tokens` advice was already on the cost guide when it was read on 2026-11-12.
- How much faster Fable uses the shared weekly limit than Opus, and how plans weigh the other models against each other, were still unpublished on 2026-11-19.

## [2.1.0] - 2026-11-12

No pick changes. The one thing to check is that your own agent files set an `effort:` line, as the last bullet below explains. This release adds a large set of figures that Anthropic published, records honestly where they support the picks and where they do not, and updates how Claude Code chooses effort for subagents.

### Should you change what you use?

- **No.** Every pick in the table is the same as in 2.0.1, and so are the eight agent templates.
- **If you pay per token, know that the building default is a close call.** Fable 5.2 at medium and Opus 5.5 at high are level in score and cost on two coding benchmarks. Two others point different ways. Claude now names Opus 5.5 at high as the close alternative when it gives that pick.
- **If you want to spend less on building, Anthropic's own advice is now more specific.** It is to start on Opus 5.5 at medium and rerun only the failures at high. On Anthropic's figures that costs less than running everything at high, where tests reliably show a failure. The plugin still picks high, and now says that this goes beyond Anthropic's advice and why.
- **If your agent files set no `effort:` line, add one.** From Claude Code 2.1.317 an agent on a different model from the session runs at that model's saved effort level or its default, which may not be the level you want. The templates in this plugin already set it.

### Added: Anthropic's cost guide

Anthropic's page "Optimizing for cost and intelligence" was read on 2026-11-12. It publishes scores and costs by effort level for the current models on several benchmarks. `evidence.md` has a new section 5 with the tables, each figure labeled with its source, its unit and whether it is a single run.

- On Anthropic's subset of SWE-bench Pro, Opus 5.5 solved 92.8% of tasks at medium for $0.21 per task, 95.3% at high for $0.29, and 96.7% at xhigh for $0.74 (a single run). Fable 5.2 at high solved 96.3% for $1.39 per solved task. Anthropic's reading is that Opus 5.5 at xhigh is level with Fable 5.2 at high for a little over half the cost.
- On Anthropic's internal agentic-coding benchmark, Fable 5.2 at medium scored 88.9% for $1.34 per attempt (a single run) and Opus 5.5 at high scored 88.4% for $1.38.
- On a research benchmark, DeepResearch Bench II, Sonnet 5.5 at high was the cheapest setting run. Opus 5.5 at medium scored 2.4 points higher for 1.5 times the cost. Fable 5.2 scored no higher than either.
- Haiku 5.5 at medium now has published cost figures.
- Running at a lower effort and rerunning only the failures at high cost less than everything at high on the SWE-bench Pro subset. This is Anthropic's calculation from its runs, not a separate run.

### Reviewed and left unchanged

Each pick was checked against the new figures, using the rule that a pick changes only when another choice beats it at the same cost or matches it for less.

- **Fable 5.2 at medium for building when you pay per token.** Not changed. The new figures back it on one benchmark and point the other way on cost on another, where Fable 5.2 at medium was not run. Its evidence is now rated "moderate, and close".
- **Fable 5.2 at high as the step up when you pay per token.** Not changed. Its evidence is now rated moderate, down from strong. Against Opus 5.5 at xhigh the two are close.
- **Opus 5.5 at high for building, review and coordination.** Not changed. High scored above medium on all five benchmarks that show both, by about 2 to 7 points for about 20 to 65 percent more cost per task. The gain on the three published benchmarks is about 2 points.
- **Fable 5.2 at xhigh for the highest stakes.** Not changed. One caveat is recorded: on the research benchmark Fable 5.2 scored no higher than Opus 5.5.
- **Sonnet 5.5 and Haiku 5.5 picks.** Not changed. The new figures support Sonnet 5.5 at high for research and Haiku 5.5 at medium for narrow work. They also show Sonnet 5.5 at medium failing much more often than high on open-ended coding, so that pick stays limited to scoped changes with a check.

Five open questions are added to `evidence.md` for these, and two older ones are marked as partly answered.

### Changed in the skill

- The paragraph on why the profiles differ now gives the new evidence for and against the pay-per-token default, and tells Claude to name Opus 5.5 at high as the close alternative.
- A new paragraph says where the building picks go beyond Anthropic's advice, which names Opus 5.5 at medium as the starting point, and describes Anthropic's approach for people who prefer it.
- The delegation section notes the 2.1.317 change to subagent effort.

### Updated facts

- Claude Code, in `claude-code-setup.md`, from the Claude Code changelog read on 2026-11-12:
  - From 2.1.317, a subagent or teammate on a different model from the main conversation uses that model's saved effort level or its default, not the session's level. This answers a gap the previous version listed as not stated.
  - From 2.1.316, the `CLAUDE_CODE_SUBAGENT_EFFORT` environment variable sets the effort subagents run at when nothing else names one. Its exact place in the order is not confirmed.
  - The documentation pages had not caught up with either change on 2026-11-12, so the changelog is the only source for them.
- Also in `claude-code-setup.md`: effort levels are saved per model. By default 20 subagents can run at once, and subagents can nest three layers deep. A saved Fable 5.1 choice moves on Ultra as well as Pro and Max. The advisor note now cites Anthropic's published figures.
- Plans, in `plans-and-costs.md`, from Anthropic's help pages read on 2026-11-12:
  - Usage credits bought on or after 2026-12-07 generally expire after 12 months.
  - A wrap-up allowance lets Claude Code finish the step in progress when the five-hour limit is reached. It is rolling out gradually.
  - Claude Code now calls the five-hour window the "5-hour limit".
  - The launch offer on Pro and standard Team seats is unchanged and still ends on 2026-11-16.
- Prices were read again and every figure matched. The 128,000-token output limit is now sourced to Anthropic and applies to all four models.
- `reading-cost-charts.md`: it now carries a review date like the other reference files. Three cautions added, on cost per task against cost per solved task, on benchmarks near their ceiling and on single runs. The price-per-point thresholds now carry a note that they do not transfer to benchmarks where a task costs cents.
- `MAINTAINING.md`: the expected answer to the pay-per-token test question now names Opus 5.5 at high as the close alternative.

### Not changed

- Every pick, the payment situations, the eight agent templates, the model IDs and the prices.
- The rules that decide close calls.

### Known gaps

- Fable 5.2 at medium has no published figure on the SWE-bench Pro subset, and its figure on the internal agentic-coding benchmark is a single run. So the pay-per-token building default cannot be settled from published evidence.
- Whether to make "start lower and rerun the failures at high" a rule is undecided. The saving is published for one benchmark only.
- How much faster Fable uses the shared weekly limit than Opus, and how plans weigh the other models against each other, were still unpublished on 2026-11-12.
- The exact order between `CLAUDE_CODE_SUBAGENT_EFFORT` and a model's saved effort level was not tested.

## [2.0.1] - 2026-11-09

No pick changes, so there is nothing to do differently. This release explains how to use the plugin in a multi-agent build and shortens the readme.

### Added

- The readme's "How to use it" section now has two parts, "In a conversation" and "In a multi-agent build". The second has two lines of sample wording for a project's instructions: one to decide as agents are started, and one to give every work package an agent role in the plan.
- The skill has a matching section, "Planning a multi-agent build", so Claude assigns roles in the plan, starts agents by role, checks the agent files against the current picks at the start of each phase, and confirms what ran from the transcript.
- A test question for a planned build in `MAINTAINING.md`.

### Changed

- The readme heading "The picks at a glance" is now "The current picks at a glance".
- The word "vendor" is replaced by "Anthropic" wherever it appeared.
- The readme is shorter. The file listing is removed and the update instructions are condensed.
- The `NOTICE` file adds one sentence: "That is all that we ask."
- The readme's rule on review now says "by a different model when you can", to match the picks table, where work built on Opus 5.5 is reviewed by a fresh Opus 5.5 agent.
- The readme's agent setup section is now its own page, [`docs/agent-setup.md`](docs/agent-setup.md), rewritten in plainer language with examples of how to ask for an agent. The readme keeps a short section near the end that links to it. The agent files and the setup steps are unchanged.

## [2.0.0] - 2026-11-09

One pick changes for people whose plan includes Fable. The way the picker sorts people by how they pay has changed as well.

### Should you change what you use?

- **On Max, Ultra, and premium seats on Team and on legacy seat-based Enterprise plans: yes, for substantial building.** The default for substantial building and coding with tests moves from Fable 5.2 at medium to Opus 5.5 at high. When that falls short, follow the usual order. If it skipped checks or stopped early, raise effort to xhigh. If it had the context, clearly tried and was still wrong, move to Fable 5.2 at high. The highest-stakes pick stays Fable 5.2 at xhigh. If you installed the `builder` agent file, change it to `claude-opus-5-5` with effort `high`.
- **Review on those plans.** Work built on Opus 5.5 is now reviewed by a fresh Opus 5.5 agent, so the author and the reviewer are the same model. Lean harder on tests. Highest-stakes work built on Fable is still audited on Opus 5.5 at xhigh.
- **If you pay per token: no change.** Fable 5.2 at medium stays the default for substantial building, with high as the step up.
- **On Pro and standard Team seats: no change to the picks.** Opus 5.5 at high stays the default. Expect Fable to bill to usage credits after 2026-11-16. Until 11:59 pm Pacific time that day, Fable is included for up to 50 percent of your weekly limit as a launch offer. Usage credits bill per token at standard API rates. If you choose to pay for Fable that way, the pay-per-token picks apply to that work.
- **How to tell which case you are in.** Open the `/model` picker in Claude Code. "Requires usage credits" on the Fable row means Fable is not included in your plan. No such label, together with a Fable bar on your usage page, means it is included. The one exception is Pro and standard Team seats during the launch week, so go by your plan name that week.

Why the pick changed. Earlier versions said Max and Ultra had a separate weekly Fable allowance and that Fable work did not draw down the general limit. Anthropic's help page says otherwise. Fable can use up to 50 percent of your weekly limit. It draws on the same weekly limit as the other models and uses it faster, and Anthropic does not publish how much faster. Anthropic's own advice is to start most work on Opus 5.5. So plans that include Fable now spend it where it matters most, on the highest-stakes work, and on building work where Opus 5.5 clearly tried and was still wrong. For people who pay per token the cost is in dollars, and there Fable 5.2 at medium costs about the same per task as Opus 5.5 at high on Anthropic's charts (a chart reading). This is the plugin owner's choice.

The plan facts above are from Anthropic's help pages, and the `/model` label is from the Claude Code documentation. They were read on 2026-11-09 and checked a second time the same day. The sources are in `plans-and-costs.md`.

### Changed: the payment situations and their picks

Before, two sets of picks:

1. A plan with its own weekly Fable allowance (Max and Ultra). Fable picks.
2. Pay per token. Fable picks.
3. A plan where Fable shares the weekly limit or bills to usage credits (Pro and standard Team), or the allowance is spent, or Fable is not offered. Opus picks.

Now, three sets of picks:

1. Fable is included in the plan's weekly limit: Max, Ultra, premium seats on Team, and premium seats on legacy seat-based Enterprise plans. Included picks: Fable 5.2 at xhigh for the highest stakes, Opus 5.5 at high for substantial building, and the Opus picks for everything else. When Opus 5.5 at high falls short on building work, xhigh comes first, then Fable 5.2 at high.
2. Pay per token: a key from the Claude Console, a cloud provider, or a usage-based Enterprise plan. Fable picks, unchanged.
3. Fable bills to usage credits: Pro, standard Team seats, and standard seats on legacy seat-based Enterprise plans. Also when the Fable share is spent, or Fable is not offered (zero data retention, or an Enterprise admin has not enabled it). Opus picks, unchanged.

The Free plan is outside the lineup. It has no Opus, no Fable and no Claude Code (Anthropic's plan pricing page, read 2026-11-09).

The change appears in steps 2 and 3 of the skill, `plans-and-costs.md`, `evidence.md`, `claude-code-setup.md`, the two builder agent templates, and the matching sections of the readme.

### Changed: the builder agent templates

- `builder` now ships as `claude-opus-5-5` at high, and `builder-critical` as `claude-opus-5-5` at xhigh. Before, both shipped on Fable 5.2.
- The reason is that these picks never bill Fable to usage credits on any plan. A file copied by hand on Pro could bill Fable to usage credits, and through `claude -p` it would do so without asking.
- The upgrades are in a comment at the top of each file: `builder-critical` to `claude-fable-5-2` at xhigh for cases 1 and 2, and `builder` to `claude-fable-5-2` at medium for case 2. Setup still asks which case applies and makes these changes.
- If you copied the builder files by hand on Pro or a standard seat, set them to `claude-opus-5-5`.

### Corrected

- Every statement that Fable work does not draw down the general limit, or sits in a separate pool, in the skill, `plans-and-costs.md`, `evidence.md`, `reading-cost-charts.md` and the readme. The advice to spread work across two limits is removed.
- A subagent with no effort of its own takes the session's effort level only when it runs on the session's own model. On another model that level does not apply. Earlier versions said it always took the session's level.

### Updated facts

- Plan limits in `plans-and-costs.md`: the launch-week end date, the size of the Fable share, what a Fable limit reset clears, how many resets each plan gets and when they expire. These replace items that were listed as not confirmed. Usage credits bill at standard API rates.
- Claude Code in `claude-code-setup.md`: Fable 5.2 needs version 2.1.321. From that version `fable` means Fable 5.2 and `best` means the same model as `opus`. An effort can be passed on the call that starts an agent (2.1.292). The `autoCompactWindow` agent field (2.1.296). The advisor rule for Fable 5.2. `/model` shows "Requires usage credits". Fable through `claude -p` bills usage credits without asking, and so does an Agent SDK application that does not show the consent prompt. A request that a Fable model's safety checks flag is run again on an older Opus model and the session stays there, which breaks the prompt cache.
- Changing effort keeps the prompt cache on Fable 5.2. The notes that the documentation had not been updated for Fable 5.2 are removed where it now has been.
- `evidence.md`: three open questions closed, one added, and the new sources listed with the dates they were read.
- `MAINTAINING.md`: the expected answers to the Max and Pro test questions, and a new test question for pay per token.

### Not changed

- The picks for people who pay per token, and for plans where Fable bills to usage credits or is not offered.
- Every pick on the rows that are the same for everyone: coordination, scoped changes, research, everyday questions, summarizing and lookup.
- The six agent templates other than the two builders. The model IDs and the prices.
- The rules that decide close calls, apart from rule 10. It now says to judge by the weekly limit, which every model draws on, and to check the Fable bar before moving work to Fable on an included plan.

### Known gaps

- How much faster Fable uses the shared weekly limit than Opus is not published. So the plugin can state what Fable work costs in dollars per task, and cannot state what it costs in plan allowance.
- How plans weigh Opus, Sonnet and Haiku against each other inside the weekly limit is still not published.
- What the `/model` picker and the usage page show on Pro and standard Team during the launch week was not checked.

## [1.0.2] - 2026-11-09

Documentation only. The guidance is unchanged.

### Changed

- The readme now says the best model choices are reevaluated every week, and explains the three ways to get the latest version.
- `MAINTAINING.md` describes the weekly check.
- The `NOTICE` file now asks that it be kept with any copy or adaptation.

## [1.0.1] - 2026-11-09

License change only. The guidance is unchanged, so there is nothing to do differently.

### Changed

- The plugin is now released under the Apache License, Version 2.0, in place of the earlier proprietary license. Anyone may use, change and share it.
- Added a `NOTICE` file. It must be kept with any copy that is passed on or built upon.

## [1.0.0] - 2026-11-09

First release. Guidance reviewed against Anthropic's sources on 2026-11-09, the day Claude Fable 5.2 was released.

### Models covered

- Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5.

### The lineup

- Fable 5.2 at xhigh for the highest-stakes work.
- Fable 5.2 at medium as the default for substantial building, with high as the step up, for people with a Fable allowance or who pay per token.
- Opus 5.5 at high as the default without Fable, and for independent review and coordination. Opus 5.5 at xhigh for audits.
- Sonnet 5.5 at medium for scoped, fully specified work. Sonnet 5.5 at high for research with sources.
- Haiku 5.5 at medium for summarizing, classifying and extracting at volume. Haiku 5.5 at low for read-only search.

### Included

- One skill, `model-picker`, with four reference files: the evidence, plans and costs, Claude Code setup, and the method for reading cost charts.
- Eight agent templates for Claude Code, installed into a project or user folder only on request.

### Known gaps

- No per-effort cost table for Haiku 5.5, because Anthropic's charts for it carry no labeled values.
- The size of the weekly Fable allowance, and how plans weigh models against each other, are not published.
- The Claude Code documentation had not yet been updated for Fable 5.2 at the review date.
