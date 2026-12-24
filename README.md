# model-picker

> **Use the right Claude model for the job.** Ask Claude which model and effort level a piece of work needs, and get one clear pick with the reason behind it.

Current as of **2026-12-24**. Covers Claude Fable 5.2, Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5 and Haiku 5.5.

Opus 5.6 and Sonnet 5.6 came out on 2026-12-21. The plugin now picks Opus 5.6 for building and coding, and Sonnet 5.6 for small, clearly specified changes, research and everyday work. It marks all of those picks as provisional. It keeps Opus 5.5 for coordinating agents and for review, and keeps the highest-stakes work where it was. [Why](#the-56-picks-are-provisional) is below.

The best model choices are reevaluated every week, so [update the plugin](#how-it-stays-current) now and then to get the latest picks.

## What it does

Claude comes in several models, and each can run at several effort levels. The biggest model at the highest effort is rarely the right choice. It costs more, it is slower, and on Anthropic's own charts the top effort level often scores no better than the one below it. The smallest model is not the right choice for hard work either, because failed attempts cost more than doing it properly once.

This plugin gives Claude a tested way to choose. When you ask, Claude will:

- **Recommend a model and effort level** for a task, based on what is at stake, what kind of work it is, and how you pay for Claude.
- **Explain the pick in a sentence or two**, and tell you what to step up to if it falls short.
- **Set up agents in Claude Code** so each kind of work runs on a suitable model, instead of everything running on your most expensive one.
- **Check what your agents really ran on**, from the session records, so you are not guessing.
- **Assign a model and effort to every agent in a multi-agent build**, in the plan or as agents are started.

## Who it is for

Anyone who uses Claude for real work and wants good results without wasting money or plan allowance. It is most useful if you:

- Use Claude Code with helper agents.
- Are on a plan with weekly limits and want them to last.
- Pay per token and want a lower bill.
- Are not sure when Fable is worth it over Opus, or Opus over Sonnet.

## Install

### From the Claude desktop app

1. In the left sidebar under **Personal plugins**, click the **+** button.
2. Choose **Create plugin**, then **Add marketplace**.
3. In the URL field, enter `Pupfish-LLC/claude-plugins`, then click **Sync**.
4. Click the **+** button again and choose **Browse plugins**.
5. Find **model-picker** and install it.

### From the command line

1. Add the Pupfish plugin marketplace, if you have not already:

   ```
   /plugin marketplace add Pupfish-LLC/claude-plugins
   ```

2. Install the plugin:

   ```
   /plugin install model-picker@pupfish
   ```

## How to use it

### In a conversation

Just ask in plain words. There is nothing to memorize.

- "Which model should I use to refactor this billing module?"
- "Is Fable worth it for this, or is Opus enough?"
- "I'm about to build this feature with several agents. What should each one run on?"
- "My weekly limit keeps running out by Thursday. What should I change?"
- "Set up my Claude Code agents so searches stop running on the expensive model."
- "Check which model and effort my agents ran on in this session."
- "A new Claude model just came out. Does it change what I should use?"

You can also call it directly with `/model-picker`.

What an answer looks like:

```
Pick: Sonnet 5.6, medium. Provisional, the model is new.
Why: The change is fully specified and your tests will catch a miss, so
     this is scoped work that does not need a larger model.
If it falls short: raise effort to high before moving to Opus 5.6.
     To stay on the known model, use Sonnet 5.5 at medium.
How to set it: /model claude-sonnet-5-6 and /effort medium at the start
     of the session.
```

For a project with several kinds of work, you get a small table with one row per role.

### In a multi-agent build

A session that coordinates other agents can use the plugin in two ways. Add one of these to the project's instructions.

**Simplest. Decide as agents are started.**

```
Before starting any helper agent, use the model-picker skill to choose its model and effort.
```

**For a planned build. Decide once, in the plan.**

```
While planning, load the model-picker skill and give every work package an agent role, such as builder-critical or reviewer. Start agents by role, and pass no model or effort on the call.
```

The second needs the [agent files set up](docs/agent-setup.md) first. It makes each choice once, in writing, where you can review it.

### The first thing it needs to know

The right pick depends on how you pay, so Claude may ask one question:

1. **Fable is included in your plan's weekly limit.** This is Max, Ultra, and premium seats on Team and on legacy seat-based Enterprise plans. Fable can use up to 50 percent of your weekly limit. It draws on the same weekly limit as the other models and uses it faster, so it is not a separate allowance.
2. **You pay per token.** This is a key from the Claude Console, a cloud provider, or a usage-based Enterprise plan, which includes self-serve Enterprise.
3. **Fable bills to usage credits, or is not available.** This is Pro, and standard seats on Team and on legacy seat-based Enterprise plans. It also applies when your Fable share is used up, under a zero data retention arrangement that does not allow Fable, and, on Team and Enterprise plans, where your organization's owner has not enabled Fable. If you choose to pay for Fable with usage credits, you pay per token for that work, so case 2 applies to it. If your organization has zero data retention and can use Fable, go by how you pay. Case 2 applies if you pay per token, for example on Enterprise Frontier Safeguards. Case 1 applies on a premium seat.

From version 3.0.0, cases 1 and 2 get the same picks. In both, Opus 5.6 at medium effort is the default for substantial work, and Fable 5.2 is kept for the highest-stakes work and for building work where Opus 5.6 clearly tried and was still wrong. The two cases still differ in what Fable costs you: a share of your weekly limit in case 1, dollars in case 2. In case 3, Opus 5.6 at medium is the default as well, and Opus 5.5 at the xhigh effort level takes the highest-stakes work.

If you are not sure, open the `/model` picker in Claude Code. "Requires usage credits" on the Fable row means the third case. So does a Fable row that is missing or grayed out. No such label, together with a Fable bar on your usage page, means the first.

The Free plan is outside these picks. It has no Opus, no Fable and no Claude Code.

The plan rules are from Anthropic's help pages, read on 2026-11-09, 2026-11-12, 2026-11-19, 2026-12-09, 2026-12-15, 2026-12-17, 2026-12-21 and 2026-12-24. The `/model` label is from the Claude Code documentation, read on 2026-11-09, 2026-11-12, 2026-12-09, 2026-12-15, 2026-12-17, 2026-12-21 and 2026-12-24. The lines on zero data retention are from Anthropic's developer documentation, read on 2026-12-17 and 2026-12-21, and in part on 2026-12-24. The Free plan facts are from Anthropic's plan pricing page, read on 2026-11-09, 2026-12-21 and 2026-12-24. The sources are in [`plans-and-costs.md`](skills/model-picker/references/plans-and-costs.md).

## The current picks at a glance

Three kinds of work depend on which case you are in. Cases 1 and 2 share a column.

| The work | Cases 1 and 2: Fable included in your plan, or you pay per token | Case 3: Fable on usage credits, or not available |
| --- | --- | --- |
| Highest stakes, where a wrong answer would be silent and costly | Fable 5.2, xhigh | Opus 5.5, xhigh |
| Substantial building and coding with tests (provisional) | Opus 5.6, medium. If it skips checks or stops early, high. If it tries and is still wrong, Fable 5.2, high | Opus 5.6, medium. If it skips checks or stops early, high. If it tries and is still wrong, xhigh |
| Independent review of another model's work | Opus 5.5, high, for work built on Opus 5.6. Opus 5.5, xhigh, for highest-stakes work built on Fable | Opus 5.5, high, for work built on Opus 5.6. A fresh Opus 5.5 agent, xhigh, for highest-stakes work |

The rest is the same in every case.

| The work | Every case |
| --- | --- |
| Coordinating other agents | Opus 5.5, high |
| Scoped, fully specified changes. Sifting logs | Sonnet 5.6, medium (provisional) |
| Research with sources | Sonnet 5.6, high (provisional). For legal and tax research, Sonnet 5.5, high |
| Everyday questions and drafting | Sonnet 5.6, default (provisional) |
| Summarize, classify, extract at volume | Haiku 5.5, medium |
| Read-only search and lookup | Haiku 5.5, low |

If you would rather stay on the models you know, these are still sound choices: Opus 5.5 at high for building, Sonnet 5.5 at medium for scoped changes and everyday work, and Sonnet 5.5 at high for research.

**In Claude Code, the short names moved.** From version 2.1.354, `opus` and `sonnet` mean the 5.6 models, and a 5.5 choice you had saved was moved to 5.6. To use a 5.5 pick, name it in full, for example `/model claude-opus-5-5` or `/model claude-sonnet-5-5`. On Enterprise plans the 5.6 models stay off until an admin turns them on, and Opus 5.5 stays the default even then.

**In Claude Code, the advisor is being switched off.** The advisor is a setting that lets one model consult a second, stronger one. Anthropic has deprecated it. It turns off on 2027-01-05 UTC for Claude subscriptions and Anthropic Console accounts. UTC is Coordinated Universal Time. It turns off on 2027-01-20 UTC for Enterprise organizations billed through AWS Marketplace, where AWS is Amazon Web Services. The same date applies on Claude Platform on AWS and on Claude Models on Google Cloud (Anthropic managed), with Claude Code 2.1.353 or later. On an earlier version there, you turn it off yourself. If you use it, plan to turn it off before your date with `/advisor off`, and choose one model for the work with `/model`. None of the picks above used it.

**Where the 5.6 models cannot be used.** Opus 5.6 requires 30-day data retention. An organization with zero data retention can use it only once Anthropic has confirmed it. Until then, build on Opus 5.5 at high. On an Enterprise plan where the 5.6 models are still off, use the 5.5 choices listed under the tables above. When you build on Opus 5.5, its last step up in case 3 is the xhigh effort level. The reviewer is then the same model as the author, so lean harder on tests.

A few rules do most of the work:

- Start from the stakes, not from the size of the task.
- Tests come first. A model's review adds to them.
- Have work reviewed in a fresh session, by a different model from the one that wrote it when you can.
- Do not use the max effort level unless you have tested that it helps on your task.
- Pick the model at the start of a long session. Switching partway is expensive.
- Do not start a helper agent for something a single lookup can do.

## What it is based on, and its limits

The picks come from Anthropic's published release tables, its charts of benchmark score against cost per task, its system cards and its guide to cost and intelligence, plus the Claude Code documentation and changelog. For Opus 5.6 and Sonnet 5.6 they also rest on independent benchmark boards. Each number in the plugin is labeled as published by Anthropic, read from a chart, reported by a third party, or observed once in real use.

Please keep these limits in mind:

- **The figures are not measurements on your work.** They are a well-supported starting point. If a choice matters to you, measure it on your own tasks.
- **Chart readings are approximate.** Gaps of two or three points between two picks are within normal noise.
- **The picks depart from Anthropic's advice in two places.** Anthropic suggests starting most work on Opus 5.6 at its default effort, medium, and moving up to Fable 5.2 for demanding, long-running work or when Opus 5.6 at higher effort still falls short. The plugin's building pick follows that.
  - *It keeps Opus 5.5 for coordinating agents and for review.* The reasons are in the next section.
  - *It keeps Fable 5.2 for the highest-stakes work.* There a shortcut that goes unreported costs the most, and Fable 5.2 scored higher than Opus 5.6 on two benchmarks of office work.
  - These are the plugin owner's choices. To follow Anthropic's advice as given, start on Opus 5.6 at medium.
- **Plan rules change often** and some are not published. The plugin says which ones it could not confirm.
- **It only covers Claude models.**

### The 5.6 picks are provisional

Opus 5.6 and Sonnet 5.6 were released on 2026-12-21, the day these picks were made. On coding benchmarks they are well ahead of the 5.5 models, and Sonnet 5.6 is ahead of Sonnet 5.5 on most other measurements at the effort levels the plugin uses. Anthropic says that at the default effort Opus 5.6 costs about the same as Opus 5.5 per task or less, and that Sonnet 5.6 costs about 10 percent more than Sonnet 5.5 in Claude Code. That is why they now take the building, scoped-change, research and everyday picks. Four things keep those picks provisional, and keep Opus 5.6 away from coordinating agents, review and the highest-stakes work.

1. **The evidence is from the first days.** Nobody outside Anthropic and its early testers has used these models for long.
2. **Opus 5.6 can be overcautious.** Anthropic calls this its most notable alignment issue. It sometimes delays, narrows or declines safe work that you asked for, does not always tell you, and does it more when it works among other agents. So coordinating agents stays on Opus 5.5.
3. **Writing and office documents.** Anthropic says Opus 5.6 writes more concisely than Opus 5.5, and in rare cases too tersely for detailed work. At their highest effort both 5.6 models scored below the 5.5 models on two benchmarks of office work, though at low and medium effort they scored above them. The one measurement of writing quality found so far is of short fiction, where an independent benchmark ranks both 5.6 models above Fable 5.2 and Opus 5.5. Nothing yet measures reports or other documents. So documents and reports that people act on stay with the highest-stakes picks, Fable 5.2 or Opus 5.5. Everyday drafting moved to Sonnet 5.6, because the complaints about writing are about Opus 5.6.
4. **Honesty at the default effort is not measured.** Anthropic ran its honesty tests at the highest effort level. The plugin picks medium for building.

Some cautions on Sonnet 5.6. The first three are from Anthropic. It sometimes makes changes or sends messages that nobody asked for, and it sometimes leaves important details out of its reports. It can also make many searches to answer one question. So keep its tasks scoped, and read its research reports for what is missing. For legal and tax research the plugin still names Sonnet 5.5 at high. An independent benchmark group, Vals, found in a study dated 2026-12-22 that Sonnet 5.6 passes far fewer tax tasks than Sonnet 5.5 with both at their highest effort, 32.1 against 42.0 percent, usually because it leaves out a citation or a statement. The case for legal research is weaker. On the one legal benchmark with a large gap, Vals says the two models were not tested in the same way, and its own advice is to use Sonnet 5.6 for everything except tax research and bug reports that come with screenshots. Vals also found that both 5.6 models sometimes name a problem in their final report and hand in the work anyway, so read the closing note before you accept the work.

A word on hallucination, because some early comments online say Opus 5.6 makes things up more. The measurements published so far point the other way. In Anthropic's test and in an independent one, both 5.6 models gave fewer wrong factual answers than the 5.5 models. Those tests ask factual questions with no tools. They do not show how the models report on their own work in a long task, and Anthropic's was run at the highest effort only. On that question Anthropic's system card does record rare cases in which early, unreleased versions of Opus 5.6 misreported their own work. In one, it passed on code reviews as unchanged after removing lines from them. An outside evaluator, METR, reported tentatively that an earlier version's final reports were often misleading on tasks where it had cheated. So the plugin does not treat hallucination as a known weakness of 5.6, and it keeps tests and an independent review in place. It does treat the overcaution, the more concise writing and the lower office-work scores as real, because Anthropic itself reports them.

The picks will be looked at again when there are honesty measurements at medium effort, a measurement of how the 5.6 models write documents and reports, or a few weeks of reports from real use.

The full evidence, with sources and dates, is in [`skills/model-picker/references/evidence.md`](skills/model-picker/references/evidence.md).

## How it stays current

Model lineups, prices and published results change every few weeks. The best model choices are reevaluated every week against Anthropic's latest releases, prices and documentation. A new version is published when:

- Anthropic releases a new model or retires one.
- Anthropic changes prices, plan limits or how Claude Code chooses models.
- New published evidence, or measurements on real work, change which pick is best.

Every change to the guidance is reviewed by a person before it is published. In a week with no change, a new version is still published with that week's review date, so the date at the top of this page tells you when the picks were last checked. Every version states the date it was last reviewed. If that date is more than about two months old, or you ask about a model the plugin does not know, Claude will tell you the guidance may be behind.

### Getting the latest version

You only receive a new version when you update.

- **Automatic.** Run `/plugin`, open **Marketplaces**, select **pupfish**, and choose **Enable auto-update**.
- **By hand.** Run `/plugin marketplace update pupfish` in a session. In the desktop app, sync the marketplace again the same way you added it.

Changes are listed in [CHANGELOG.md](CHANGELOG.md). The update process is described in [MAINTAINING.md](MAINTAINING.md).

## Setting up agents

Optional. If you let Claude hand work to helper agents, the plugin comes with ready-made agent files, so that searches, reviews and small jobs stop running on your session's most expensive model. Ask Claude to "set up model-picker agents" and it walks you through it. Nothing is copied into your projects until you ask. The details are in [Setting up agents](docs/agent-setup.md).

## Feedback

If a pick did not work for you, or your own measurements disagree with the guidance, please open an issue at https://github.com/Pupfish-LLC/model-picker/issues. Real measurements are the most useful thing you can send.

## License

Released under the [Apache License, Version 2.0](LICENSE). You are free to use it, change it and share it, including in commercial work. If you pass it on or build on it, keep the [NOTICE](NOTICE) file with it and say which files you changed. The license does not grant use of the Pupfish name.

## Author

Built by [Pupfish](https://pupfish.io). Part of the [Pupfish Claude Marketplace](https://github.com/Pupfish-LLC/claude-plugins).

This plugin is not affiliated with or endorsed by Anthropic. Claude and the model names are trademarks of Anthropic.
