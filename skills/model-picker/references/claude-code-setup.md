# Setting models and effort in Claude Code

Last reviewed 2026-12-24, against the Claude Code changelog and eight pages of the Claude Code documentation: model configuration, subagents, prompt caching, the advisor, fast mode, zero data retention, costs and the error reference. The main change that day: the advisor is deprecated and turns off in January 2027, so this file no longer suggests it (section 10). The notes below say what was read from each source and when. Version numbers below are the minimum Claude Code version for that feature.

The 2026-12-24 review. Read that day, all published by Anthropic:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The newest version listed was 2.1.358. The versions added since the last review are 2.1.355, 2.1.356, 2.1.357 and 2.1.358. The entries for 2.1.355, 2.1.356 and 2.1.357 say only "Bug fixes and reliability improvements". The one entry for 2.1.358 is about auto mode on Windows. None of the four bears on choosing or checking a model or an effort level, and none mentions the advisor. The npm registry was not read that day. So this file has no publish dates for these four versions, and does not know which version the `stable` channel was on.
- The advisor, https://code.claude.com/docs/en/advisor, fetched in full as raw text. It now calls the advisor deprecated and gives the dates on which it turns off. Section 10 was rewritten from it. The older notes below point to a table of accepted advisors in section 10. That table was removed that day.
- Anthropic's changelog for its products, https://claude.com/changelog, for its entry of Dec 21, 2026 on the advisor (section 10). Only the listing on that page was read, not the entry's own page.
- Subagents, https://code.claude.com/docs/en/sub-agents, fetched in full as raw text. Three things on it were not in this file: which model an agent runs on when another agent starts it (section 4), a hook that can replace the model passed on a call (section 5), and the `/tasks` command (section 8). The page does not mark any of them as new, so when they were added is not known. Compared and unchanged: which version a short name selects, and the order that decides effort.
- Model configuration, https://code.claude.com/docs/en/model-config, fetched in full as raw text. One thing on it was not in this file: an admin setting that overrides saved effort levels (section 9). Compared and unchanged: the table of fallbacks after a safety flag, the table of what the short names resolve to, the minimum version for the 5.6 models and the default effort levels.
- Prompt caching, fast mode and zero data retention, at the addresses given below. The sentences this file and `plans-and-costs.md` quote from them were unchanged.
- Costs, https://code.claude.com/docs/en/costs, and the error reference, https://code.claude.com/docs/en/errors. Both were searched for a usage limit shared by a whole team, and neither describes one (`plans-and-costs.md`, section 3). The error reference lists the advisor's new messages (section 10).
- The three help articles on why Claude switched models, at the addresses in the 2026-12-17 note below. They now cover Opus 5.6 and Sonnet 5.6, and they agree with the table in section 9. They add one kind of block that the table does not have (section 9).
- Not read that day: the environment variables page, the settings reference and the npm registry.

The 2026-12-21 review, on the day Anthropic released Opus 5.6 and Sonnet 5.6. Read that day, all published by Anthropic:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The newest version listed was 2.1.354. The versions added since the last review are 2.1.353 and 2.1.354. Version 2.1.354 adds Opus 5.6 and Sonnet 5.6 and is the source for much of sections 4, 5, 9 and 11. Publish dates from the npm registry, read the same day: 2.1.353 on 2026-12-18 and 2.1.354 on 2026-12-21. That day the registry marked 2.1.354 as `latest` and 2.1.352 as `stable`. So an installation that follows `stable` cannot yet run the 5.6 models or the three templates that name them.
- Model configuration, https://code.claude.com/docs/en/model-config, fetched in full as raw text. Compared from it: what the short names resolve to and the note on the minimum version (sections 9 and 11), the default model for each kind of account (section 9), the table of fallbacks after a safety flag, which is new (section 9), the default effort levels (section 4), the `ultrathink` keyword (section 9), and how to stay on a version (section 9).
- Subagents, https://code.claude.com/docs/en/sub-agents: the order that decides a subagent's model, which version a short name selects, what happens when an allowlist blocks a subagent's model, the limit on subagents running at once (section 4), and the model of the built-in `Explore` (section 6).
- The advisor, https://code.claude.com/docs/en/advisor: the table of accepted advisors (section 10).
- Prompt caching, https://code.claude.com/docs/en/prompt-caching: what changing effort does to the cache (`plans-and-costs.md`, section 5).
- Fast mode, https://code.claude.com/docs/en/fast-mode, and zero data retention, https://code.claude.com/docs/en/zero-data-retention: what each says about Opus 5.6 (section 9, and `plans-and-costs.md`, sections 3 and 4). The fast mode page was read for the first time.
- Four places where the documentation had lagged the changelog have caught up, and the notes further down say so: changing effort and the prompt cache on cloud providers, `ultrathink` on cloud providers, the fallback for cryptanalysis flags, and the limit on subagents running at once.
- Not read that day: the environment variables page, the three help articles on why Claude switches models, and the settings reference.

The 2026-12-17 review. Read that day, all published by Anthropic:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The newest version listed was 2.1.352. The versions added since the last review are 2.1.348, 2.1.349, 2.1.350, 2.1.351 and 2.1.352. The entries for 2.1.350 and 2.1.351 say only "Bug fixes and reliability improvements". Publish dates from the npm registry, read the same day: 2.1.348 on 2026-12-15, 2.1.349, 2.1.350 and 2.1.351 on 2026-12-16, and 2.1.352 on 2026-12-17. That day the registry marked 2.1.352 as `latest` and 2.1.345 as `stable`, so an installation that follows `stable` may not have any of these versions yet. The changelog is the source for the changes from those versions in sections 4, 5, 6, 8 and 11. None of them changes the 2.1.321 minimum for Fable 5.2 or the 2.1.330 advice in section 5.
- Three help articles on why Claude switched models: for Fable models, https://support.claude.com/en/articles/15363606, for Opus 5 and Opus 5.5, https://support.claude.com/en/articles/16049681, and for Sonnet 5.5, https://support.claude.com/en/articles/17161993. They correct section 9. Each page says only "Updated over a week ago", so when the articles gained this text is not known.
- Model configuration, subagents and prompt caching. Each was fetched in full as raw text and compared with this file in part. Compared from model configuration: the fallback after a safety flag, the `ultrathink` keyword and the Fable row in `/model` (section 9), and the switch when a model is not available (section 8). Compared from subagents: the limit on running subagents (section 4). Both pages were searched in full for `lockedEffortLevel`. Compared from prompt caching: fast mode, changing effort and the cache lifetime (`plans-and-costs.md`, section 5).
- Three rows of the environment variables page, https://code.claude.com/docs/en/env-vars: `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (section 4), `CLAUDE_CODE_WEB_SEARCH_MODEL` (section 5) and `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK` (section 8). The rest of that page keeps its 2026-11-12 date.

The 2026-12-15 review. Read that day, all published by Anthropic:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The newest version listed was 2.1.347. The versions added since the last review are 2.1.345, 2.1.346 and 2.1.347. There is no 2.1.342, 2.1.343 or 2.1.344. Publish dates from the registry of npm, the Node package manager, where Claude Code versions are published, read the same day: 2.1.345 on 2026-12-10, 2.1.346 on 2026-12-11 and 2.1.347 on 2026-12-14. That day the registry marked 2.1.347 as `latest` and 2.1.345 as `stable`, so an installation that follows `stable` may not have 2.1.347 yet. The changelog is the source for the changes from those versions in sections 5, 6, 8, 9, 10 and 11, and for the older `ultrathink` entries in section 9. None of them changes the 2.1.321 minimum for Fable 5.2 or the 2.1.330 advice in section 5.
- Model configuration and prompt caching. Each was fetched in full as raw text, which is the page's Markdown source at the same address with `.md` added, and compared with this file in part. Compared from model configuration: fallback after a safety flag, the `ultrathink` keyword and the "Requires usage credits" label in `/model` (section 9), and the two kinds of effort cap (section 5). The whole page was also searched for the word cryptanalysis. Compared from prompt caching: what changing effort does to the cache and how to check cache use (`plans-and-costs.md`, section 5).
- The subagents and advisor pages, in part. What was compared matched this file. The subagents and model configuration pages were also searched in full for `lockedEffortLevel`.

The 2026-12-09 review. Read that day, all published by Anthropic:

- Model configuration, https://code.claude.com/docs/en/model-config. It covers Fable 5.2. Read from it: what the short names resolve to on each provider and the minimum versions (sections 9 and 11), the default model and the default effort (section 9), fallback after a safety flag and fallback chains (section 9), the saved Fable 5.1 choice (section 9), and how an effort level is saved (section 4).
- Subagents, https://code.claude.com/docs/en/sub-agents: how a subagent's effort is decided and the limits on running and nested subagents (section 4), and the models of the built-in agents (section 6).
- The advisor, https://code.claude.com/docs/en/advisor: where the advisor is available, and which advisor a Fable 5.2 main session accepts (section 10).
- Prompt caching, https://code.claude.com/docs/en/prompt-caching: the models on which changing effort keeps the cache (`plans-and-costs.md`, section 5).
- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md. The 2026-12-02 review read the copy in the documentation. The newest version listed was 2.1.341. The versions added since the last review are 2.1.336, 2.1.337, 2.1.339, 2.1.340 and 2.1.341. There is no 2.1.338. Publish dates from the npm registry, read the same day: 2.1.336 on 2026-12-03, 2.1.337 on 2026-12-04, 2.1.339 on 2026-12-07, 2.1.340 on 2026-12-08 and 2.1.341 on 2026-12-09. The changelog is the source for the changes from those versions in sections 4, 5, 8, 9, 10 and 11. None of them changes the 2.1.321 minimum for Fable 5.2 or the 2.1.330 advice in section 5.

A fact from those four pages that carries none of the dates 2026-12-09, 2026-12-15, 2026-12-17, 2026-12-21 and 2026-12-24 below was not rechecked on those days. It keeps the date beside it or in the older notes.

A conflict between sources, resolved on 2026-12-09. On 2026-11-19 the model configuration, subagents, advisor and prompt caching pages, as fetched, did not show Fable 5.2. The model configuration page said `fable` resolves to Fable 5.1, and its version history ended at v2.1.293. On 2026-11-12 the same page had covered Fable 5.2. On 2026-12-02 the four pages could not be read. On 2026-12-09 they could. What each said about Fable 5.2 that day:

- Model configuration: "Fable 5.2 requires Claude Code v2.1.321 or later", and "Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 default to `medium`". Its version history has a row for v2.1.321: "`fable` resolves to Fable 5.2, except in Claude apps gateway sessions".
- The advisor: its table of accepted advisors lists Fable 5.2 as the only accepted advisor for a Fable 5.2 main model.
- Prompt caching: changing effort keeps the cache "on Fable 5.1 and later, Opus 5.5, Sonnet 5.5, and Haiku 5.5".
- The subagents page speaks of Fable without a version number.

So the three Fable 5.2 statements this file had marked as last confirmed on 2026-11-12 are confirmed again: medium as its default effort in Claude Code, the advisor rule, and that changing effort keeps the prompt cache. No Fable 5.2 fact in this file was changed because of the conflict, and none needed to be. While it was open, the 2.1.321 minimum rested on two other sources published by Anthropic: the changelog's 2.1.321 entry, which begins "Added Claude Fable 5.2 (`claude-fable-5-2`), now the default Fable model", and help article 15424964, which says "Fable 5.2 requires version 2.1.321 or later". Why the pages did not show Fable 5.2 on 2026-11-19 is still not known. The fetch that day may have been served an older copy.

The 2026-12-02 review. Read that day:

- The Claude Code changelog in the documentation, https://code.claude.com/docs/en/changelog, published by Anthropic. Earlier reviews read the changelog on GitHub. The newest version listed was 2.1.335. The page dates that version December 3, 2026, one day after the day it was read. The reason for the later date is not known. The versions added since the last review, with the page's dates, are 2.1.329 (November 19), 2.1.330 (November 20), 2.1.331 (November 23), 2.1.332 (November 25), 2.1.333 (November 30), 2.1.334 (December 1) and 2.1.335 (December 3). The changelog is the source for the changes from those versions in sections 4, 5, 8, 9 and 11. None of those entries mentions Fable. None changes the short names for people signed in to Anthropic directly, the effort defaults, the 2.1.321 minimum for Fable 5.2 or the agent file fields.
- Help article 15424964, https://support.claude.com/en/articles/15424964, published by Anthropic. It still gave 2.1.321 as the minimum version for Fable 5.2.

The environment variables page keeps its 2026-11-12 date.

The 2026-11-19 review. Read that day:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, published by Anthropic. The newest version listed was 2.1.328. Publish dates from the npm registry, read the same day: 2.1.325 on 2026-11-13, 2.1.326 on 2026-11-16, 2.1.327 on 2026-11-17 and 2.1.328 on 2026-11-18. The changelog is the source for the changes in 2.1.325, 2.1.326 and 2.1.327 (sections 4 and 5).
- Help article 15424964, "Claude Fable models on your plan", https://support.claude.com/en/articles/15424964, published by Anthropic.

Facts added at the 2026-11-12 review come from these sources, each read that day:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, published by Anthropic. The newest version listed was 2.1.323. It is the source for the effort an agent on another model runs at (2.1.317), the `CLAUDE_CODE_SUBAGENT_EFFORT` variable (2.1.316) and the header fix in 2.1.323.
- Subagents, https://code.claude.com/docs/en/sub-agents, and environment variables, https://code.claude.com/docs/en/env-vars: the limits on running and nested subagents.
- Model configuration, https://code.claude.com/docs/en/model-config: how effort levels are saved per model, and which plans a saved Fable 5.1 choice moves on.

Where the documentation lags the changelog. On 2026-11-12 the model configuration and subagents pages still said only that the session's effort level "doesn't apply" to an agent on another model, and the environment variables page had no entry for `CLAUDE_CODE_SUBAGENT_EFFORT`. On that date the pages covered Fable 5.2. How this stood on 2026-12-09:

- The subagents page now gives `CLAUDE_CODE_SUBAGENT_EFFORT` a place in its order (section 4).
- Both pages still say only that the session's level "doesn't apply" to an agent on another model. For the level such an agent does run at, the changelog's one line for 2.1.317 is still the only source.
- Neither page mentions `lockedEffortLevel`, which the changelog added in 2.1.340 (section 5). The changelog's one line is the only source for it. Neither page mentioned it on 2026-12-15 or on 2026-12-17.

Three more, found on 2026-12-15 in the raw text of the model configuration and prompt caching pages. Version 2.1.347 was published one day before they were read, and 2.1.345 five days before. All three still stood when the pages were read again on 2026-12-17. All three were gone on 2026-12-21: each page now agrees with the changelog.

- The prompt caching page says changing effort breaks the cache on Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway. The changelog's entry for 2.1.347 says that with newer models it is kept (section 11).
- The model configuration page says `ultrathink` cannot raise a turn on those three. The same changelog entry says it now runs its turn at xhigh there (section 9).
- The model configuration page describes the fallback after a safety flag for two kinds of content, and the word cryptanalysis is not in its text. The changelog's entry for 2.1.345 adds a switch for that third kind. Two of Anthropic's help articles, read 2026-12-17, describe it, and three describe two more kinds (section 9).

One more, found on 2026-12-17. The subagents page and the environment variables page give the default limit on subagents running at once as "at least 20". The changelog's entry for 2.1.349 gives it as 64, or 32 on a machine with little memory (section 4). Version 2.1.349 was published one day before the pages were read. On 2026-12-21 the subagents page gave the changelog's figures.

Facts from the 2026-11-09 review were read that day and checked a second time the same day. They come from four pages of the Claude Code documentation:

- Model configuration, https://code.claude.com/docs/en/model-config: minimum versions, short names, the subagent effort rule, `/model` and usage credits, automatic fallback.
- Subagents, https://code.claude.com/docs/en/sub-agents: the `effort` argument on the call that starts an agent, its limit to subagents that are not forks, and `autoCompactWindow`.
- The advisor, https://code.claude.com/docs/en/advisor: which advisor a Fable main session accepts.
- Prompt caching, https://code.claude.com/docs/en/prompt-caching: what changing effort and a fallback do to the cache.

## Contents

1. The short version
2. Setup procedure
3. The agent templates
4. How an agent's model and effort are decided
5. Settings that silently override agent files
6. The built-in helper agents
7. When changes take effect
8. Verify from the transcript
9. The main session
10. The advisor, which is deprecated
11. Notes for cloud providers

## 1. The short version

- Set both the model and the effort in an agent file, using the full model ID. Short names such as `opus` move to a new version with each release, so a full ID is the only way to know what will run. From 2.1.354 `opus` and `sonnet` mean Opus 5.6 and Sonnet 5.6. The plugin's review, audit and coordination picks are Opus 5.5, and only a full ID names it.
- The three templates that name a 5.6 model, `builder`, `general-purpose` and `researcher`, need Claude Code 2.1.354 or later.
- Always set the effort. An agent on a different model from the main session does not take the session's effort level. From 2.1.317 it runs at that model's saved effort level or its default, which may not be the level the pick calls for.
- When an agent file sets them, do not pass a model or an effort on the call that starts the agent. Both override the file, and the model argument accepts only short names.
- Check for settings that override every agent before trusting the files.
- Prove what ran from the transcript, not from what the agent says about itself.
- Do not set up the advisor, a second model that the main model consults. It is deprecated and turns off from 2027-01-05 (section 10).

## 2. Setup procedure

Follow these steps when the user asks to set up or fix agent models.

1. **Choose the profile** (Fable or Opus) as in the main skill file. Ask if it is not clear, because writing Fable into agent files on a plan or seat that does not include Fable bills to usage credits. In an interactive session Claude Code can ask first. Through `claude -p` it never asks, and in an application built on the Agent SDK it depends on the application (section 9).
   - **Check that the 5.6 models can be used.** Run `claude --version`. `builder`, `general-purpose` and `researcher` need 2.1.354 or later. Ask whether the organization has zero data retention, or is on an Enterprise plan. Opus 5.6 requires 30-day data retention unless Anthropic has confirmed the organization for it, and on Enterprise plans both 5.6 models are off until an admin turns them on, with Opus 5.5 still the default after that (section 9). Where Opus 5.6 cannot be used, set `builder` to `claude-opus-5-5` at high. Its last step up on the Opus profile is then xhigh, and `reviewer` is the same model as the author, so lean harder on tests. Where Sonnet 5.6 cannot be used, set `general-purpose` to `claude-sonnet-5-5` at medium and `researcher` to `claude-sonnet-5-5` at high. A user who prefers the models they know can choose the same three settings. For a project whose research is legal or tax research, set `researcher` to `claude-sonnet-5-5` at high (`evidence.md`, section 9).
2. **Choose where the files go.** Ask the user.
   - `.claude/agents/` in the project: applies to this project and is shared with everyone who works in it.
   - `~/.claude/agents/` in the user's home folder: applies to all their projects.
3. **Look before writing.** List any agent files already there, with the `name:` each one declares. Two files that declare the same name compete (section 4). Never overwrite one without showing the user the difference and getting a yes. If an existing agent already does a role well, only adjust its `model:` and `effort:` lines. Files copied from a version of the plugin before 3.0.0 have `builder` on `claude-opus-5-5` at high, and `general-purpose` and `researcher` on `claude-sonnet-5-5`. A copy that was upgraded for people who pay per token has `builder` on `claude-fable-5-2` at medium. Show that difference, say that the 5.6 picks are provisional, and let the user choose.
4. **Check for overrides** (section 5). Report any that are set and what they do. Do not change the user's settings without asking.
5. **Copy the templates** the user wants from `assets/agent-templates/` into the chosen folder. The files ship with picks that never bill Fable to usage credits. For the Fable profile (cases 1 and 2), upgrade `builder-critical.md` as shown in section 3. For the Opus profile (case 3), change nothing. Adjust the body text to the project if the user wants, and keep it short.
6. **Tell the user when it takes effect** (section 7). A new agents folder needs a restart.
7. **Verify** (section 8). Start one trivial task on each new agent and read the model and effort from its transcript. Report what ran, not what was configured.

The user does not need every template. A project with no multi-agent build may only want `Explore` and `general-purpose`, so that quick searches stop running on the session's expensive model.

## 3. The agent templates

In `assets/agent-templates/`:

| File | Agent name | As shipped, which is the Opus profile (case 3) | Fable profile (cases 1 and 2) | Role |
| --- | --- | --- | --- | --- |
| `builder-critical.md` | `builder-critical` | `claude-opus-5-5`, xhigh | `claude-fable-5-2`, xhigh | Work where a silent wrong answer would be costly |
| `builder.md` | `builder` | `claude-opus-5-6`, medium. Provisional | same | Every other substantial piece of building |
| `auditor.md` | `auditor` | `claude-opus-5-5`, xhigh | same | Fresh review of `builder-critical` work. Read-only |
| `reviewer.md` | `reviewer` | `claude-opus-5-5`, high | same | Fresh review of `builder` work. Read-only |
| `general-purpose.md` | `general-purpose` | `claude-sonnet-5-6`, medium. Provisional | same | One fully specified change, or sifting a log. Replaces the built-in |
| `researcher.md` | `researcher` | `claude-sonnet-5-6`, high. Provisional | same | Sourced findings from files and the web |
| `summarizer.md` | `summarizer` | `claude-haiku-5-5`, medium | same | Summarize, classify, extract |
| `Explore.md` | `Explore` | `claude-haiku-5-5`, low | same | Read-only search. Replaces the built-in |

What changed in 3.0.0. `builder` moved from `claude-opus-5-5` at high to `claude-opus-5-6` at medium. `general-purpose` and `researcher` moved from `claude-sonnet-5-5` to `claude-sonnet-5-6`, each at the effort it had. All three picks are provisional (`evidence.md`, section 14). The comments at the top of `researcher.md` carry Anthropic's caution that Sonnet 5.6 can leave details out of its reports and make many searches for one question, and name `claude-sonnet-5-5` at high for legal and tax research. Before 3.0.0 the table had three profiles, and the profile for people who pay per token put `builder` on `claude-fable-5-2` at medium. That setting was dropped (`evidence.md`, section 10). The other five templates keep their model and effort.

The templates ship with the Opus profile, whose picks never bill Fable to usage credits on any plan. The reason is that a file copied by hand on Pro could otherwise bill Fable to usage credits, and through `claude -p` it would do so without asking. For the Fable profile, edit only `builder-critical.md`. For the Opus profile, edit nothing. The comments at the top of the files give the settings.

When `builder` on `claude-opus-5-6` at medium falls short, follow the order in the main skill file.

- If it skipped checks or stopped early, raise effort to high.
- If it stalled, narrowed the task or declined work that was asked for, more effort will not help. Look for an objection from another agent, or a rule the model wrote for itself in memory, instruction files or the code. Remove what does not belong, and say plainly what is wanted. This is Opus 5.6's overcaution, which Anthropic documents (`evidence.md`, section 14).
- If it had the context, clearly tried and was still wrong, move to `claude-fable-5-2` at high on the Fable profile, or raise effort to xhigh on the Opus profile.

The reviewer and the author. With `builder` on Opus 5.6 and `reviewer` on Opus 5.5, building work is reviewed by a different model on both profiles. On the Fable profile the same holds for `builder-critical` on Fable 5.2 and `auditor` on Opus 5.5. On the Opus profile, `builder-critical` and `auditor` are both Opus 5.5. A fresh agent still helps there, because it never saw the work being written, but it shares the author's blind spots. Lean harder on tests. A user who keeps `builder` on Opus 5.5 has the same model as author and reviewer for building work too.

The session that coordinates the agents is not an agent file. Set it with `/model` and `/effort` (section 9). The pick is Opus 5.5 at high. Name it in full, `/model claude-opus-5-5`, because `opus` now gives Opus 5.6.

## 4. How an agent's model and effort are decided

Model, first match wins (2.1.251 or later):

1. A model passed on the call that starts the agent. Only short names are accepted there.
2. The `model:` line in the agent file. `inherit` means the main session's model, or, for an agent that another agent starts, the model of the agent that started it.
3. The `CLAUDE_CODE_SUBAGENT_MODEL` environment variable.
4. The main session's model, or, for an agent that another agent starts, the model of the agent that started it.

Corrected on 2026-12-24. Versions of this file before 3.1.0 gave the main session's model in items 2 and 4 for every agent. The subagents page, read that day, gives both as "The main conversation's model, or the spawning subagent's model for a nested subagent". A nested subagent is the page's term for an agent that another agent starts. The page does not mark the wording as new.

- The page: "By default, a nested subagent you define runs on the model of its parent, the subagent that spawned it." Its example is a main conversation on Opus that starts a reviewer on Haiku. The agents that the reviewer then starts run on Haiku when they are an agent with `model: inherit` or no `model` line, the built-in `Explore`, `Plan` and `general-purpose`, or a fork.
- What it means here. A search that a `builder` on Opus 5.6 hands to the built-in `Explore` runs on Opus 5.6, even when the main session is on a cheaper model. Replacing `Explore` and `general-purpose` with the templates (section 6) gives them their own model whoever starts them. An agent file with its own `model:` line is not affected.
- One more thing can replace the model passed on a call. The page: "If an installed mod sets a model in its `agent.spawn` hook, Claude Code uses that model in place of the per-invocation parameter." Mod is the page's word, and it links to the plugin documentation, which was not read. The sentence is about the model passed on the call, item 1. It does not say that the hook replaces the `model:` line in an agent file. It is listed in section 5.

Which version a short name gives. This matters from 2.1.354, when `opus` and `sonnet` moved to the 5.6 models while the plugin kept its review, audit and coordination picks on Opus 5.5. The subagents page, read 2026-12-21, says a subagent with a short name runs on the version the name points to, with two exceptions in which it runs on its parent conversation's model. The one that matters here is a parent in the same family: "if your main conversation runs on `claude-opus-4-7`, a subagent with `model: opus` runs on that version too. To run another version, set a full model ID in the `model` field." The other concerns `opus` on a cloud provider where Claude Code cannot tell the family of the parent's model. The page says both hold for a short name in the agent file and for one passed on the call. The same passage was on the page on 2026-12-17, and this file had not recorded it.

- So a short name does not reliably give either version. From a session on Opus 5.5, `opus` starts an agent on Opus 5.5, not on the Opus 5.6 building pick. From a session on Opus 5.6, or on a Sonnet, Haiku or Fable model, `opus` starts Opus 5.6, not the Opus 5.5 review pick. `sonnet` behaves the same way within the Sonnet family.
- The call that starts an agent takes only a short name, so it cannot name a version. Only an agent file with a full model ID can. This is why the skill no longer treats short names as a safe stopgap.
- The environment variables `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL` change what the short names point to for the whole session (section 5). Setting them to the 5.5 IDs brings back the 5.5 models under the short names and takes the 5.6 picks away from them.
- When an allowlist blocks a subagent's model, the same page gives what runs instead, the first of these that applies: for a blocked short name, the newest permitted version in that family, then the model in `CLAUDE_CODE_SUBAGENT_MODEL`, then the main conversation's model. For an agent that another agent started, the page read on 2026-12-24 gives the last of these as the model of the agent that started it. The page says this of the `availableModels` setting. So an agent file that names `claude-opus-5-6` where that model is blocked can run on the session's model, with a warning in an interactive session. Whether the same holds where an Enterprise organization has not yet turned the 5.6 models on is not stated. Verify from the transcript (section 8).

From 2.1.327 a subagent started without a model keeps its model when it is resumed. The changelog entry, read 2026-11-19: "Changed subagents launched without a model to stay on the model they started on when resumed, including after `/model`".

From 2.1.330 a subagent's model fallback carries over to what that subagent starts. The changelog entry, read 2026-12-02: "Changed a subagent's model fallback to carry over: agents with no model and forks it then starts run on the fallback, and the agents they start use its Bedrock region". By that wording, once a subagent has fallen back to another model, the agents it then starts that name no model, and its forks, run on the fallback model. On Amazon Bedrock the agents they start also use the fallback's region. An agent whose file names a model is not in that wording. The entry does not say what causes a fallback, or how this ranks against `CLAUDE_CODE_SUBAGENT_MODEL`. Not tested. The model configuration page, read 2026-12-09, describes two kinds of fallback, one after a safety flag and one for when a model is overloaded or unavailable, and says each reaches subagents (section 9). The changelog entry does not say which kind it means.

From 2.1.339 Claude is less likely to choose a costlier model than the session's when it starts a subagent. The changelog entry, read 2026-12-09: "Improved subagent launches: Claude is now less likely to pick a costlier model than your session's without being asked". By its wording the entry is about the choice Claude makes when it starts a subagent, which this file takes to be the model passed on the call (item 1 above). It does not mention agent files. So a pick above the session's model, such as an Opus builder started from a Sonnet session, is safer in an agent file than left to the choice made at the start. Not tested.

Effort, first match wins. The subagents page, read 2026-12-09, states the first three, in the order this file already gave:

1. The `CLAUDE_CODE_EFFORT_LEVEL` environment variable. It takes precedence over the next two.
2. An `effort` passed on the call that starts the agent (2.1.292). It applies to subagents that are not forks, overrides the agent file's `effort:` line, and stays in effect when the subagent is resumed. A fork is a subagent that inherits the whole conversation instead of starting fresh. Before 2.1.329 it was ignored for named teammates in an agent team (section 5).
3. The `effort:` line in the agent file. It overrides the session's effort level.
4. With no `effort:` line and no effort on the call, the same page gives an order of its own. It covers a subagent "other than a fork, forked skill, or teammate", which runs at the first of these that applies:
   - The level in `CLAUDE_CODE_EFFORT_LEVEL`, if it is set.
   - In the page's words, "The `effort` set for the subagent that spawned it, or a level set only for the current turn, such as a skill's `effort`".
   - The level in the `CLAUDE_CODE_SUBAGENT_EFFORT` environment variable (2.1.316), if it is set.
   - With none of these, an agent on the main conversation's model runs at the level picked in the session, such as with `/effort`, or set with `--effort`.
   - With none of these, an agent on another model does not take the session's level. The page says only that the level "doesn't apply" and "To choose its level, set the `effort` field." The changelog says what such an agent runs at. From 2.1.317 it uses "that model's saved effort level or its default, instead of the session's effort level". The same changelog line covers teammates in an agent team.

- What a saved effort level is. Claude Code saves a level for each model, under the `modelSettings` key in the user settings file, when one is confirmed with `/effort` or in the `/model` picker (model configuration documentation, read 2026-11-12 and again 2026-12-09). The changelog does not define "its default". The documentation gives medium as the Claude Code default for "Fable 5.2, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5" (read 2026-12-21), which covers Opus 5.6 and Sonnet 5.6.
- A level saved for a 5.5 model does not carry over to its 5.6 version. The changelog's entry for 2.1.354, read 2026-12-21: "Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over. Set it again with `/effort` or `/autocompact`". So an agent on a 5.6 model with no `effort:` line runs at medium until a level is saved for that model. The templates set `effort:` in the file, which does not depend on this.
- So an agent file with no `effort:` line can run at a level the user once saved for that model in another session, at the level of the agent that started it, or at a level a skill set for that turn. Do not rely on any of these. The documentation's advice still holds: "To pick a subagent's level, set `effort` in its definition." Set `effort` in the file and verify from the transcript (section 8).
- Partly answered on 2026-12-09: where `CLAUDE_CODE_SUBAGENT_EFFORT` sits. Earlier versions of this file guessed that it came last. By the page's order it applies to an agent on the session's own model and comes before the session's level. It is also listed before the case of an agent on another model. The page does not mention the saved level, and the changelog does not give the variable's place. So its order against a model's saved level rests on reading the two sources together, and no single source states it. Not tested.
- The page's order does not cover forks, forked skills or teammates.
- Versions of this file before 2.0.0 said an agent with no effort of its own takes the session's level. That holds only for an agent on the session's own model. Before 2.1.317 the documentation did not say which level an agent on another model ran at.
- If a model does not support a level, Claude Code uses the highest supported level at or below it.

Agents started by other agents use their own agent file's model and effort (observed). Where such an agent has no model of its own, it takes the model of the agent that started it, not the main session's (subagents documentation, read 2026-12-24, above).

Two limits apply to a multi-agent build (subagents documentation, read 2026-11-12 and again 2026-12-09).

- How many can run at once. From 2.1.349 the default limit is 64, or 32 on a machine with 4 GB of memory or less. Before 2.1.349 it was 20. The changelog entry, read 2026-12-17: "Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less; set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another". The page, read 2026-12-09 and again 2026-12-17, said "By default, at least 20 subagents can run at once in a session". On 2026-12-21 it gave the changelog's figures: 64 on a machine with more than 4 GB of memory and 32 on one with 4 GB or less. Versions of this file before 3.0.0 said only "20 or more", and versions before 2.1.3 said "at most 20". At the limit, starting another fails until the number running drops below it. From 2.1.354 Claude handles that itself. The changelog entry, read 2026-12-21: "Fixed Claude stopping partway to ask what to do when you request more subagents than can run at once: it now starts the rest as others finish". The `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` environment variable sets the limit to any positive whole number (2.1.217). Sessions with ultracode on are exempt. Ultracode is a Claude Code setting that turns on a workflow mode that starts more agents (section 5).
- How deep they can nest. By default a subagent can start subagents of its own, up to three layers below the main conversation. The `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` environment variable changes that, and `1` turns nesting off.

There is no limit on the total number of subagents in a session.

Useful front matter fields in an agent file:

| Field | Purpose |
| --- | --- |
| `name`, `description` | Required. The description tells Claude when to hand work to this agent |
| `model` | A full model ID such as `claude-opus-5-5`, a short name, or `inherit` |
| `effort` | `low`, `medium`, `high`, `xhigh` or `max` |
| `tools` | Limits the agent's tools. Use it to make reviewers and searchers read-only |
| `omitClaudeMd` | `true` stops the agent loading the user's, project's and local `CLAUDE.md` files (2.1.271). Saves tokens and stops project reading rules from making a helper read whole documents |
| `experimental.cacheTtl` | `5m` or `1h` for the agent's prompt cache (2.1.248). Must be nested under `experimental` |
| `autoCompactWindow` | Makes the agent compact its conversation earlier, by lowering its auto-compact window to a token count from 100000 to 1000000 (2.1.296). Write a plain number such as `200000`. The `CLAUDE_CODE_AUTO_COMPACT_WINDOW` environment variable overrides it |

The automatic setting behind the `autoCompactWindow` row changed in 2.1.334. The changelog entry, read 2026-12-02: "Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`".

- In plain words: where nothing sets a window, Claude Code now compacts a conversation near 400,000 tokens on most current models with a one-million-token context window. That covers runs through `claude -p` and the Agent SDK as well. The entry does not name the models.
- The change is rolling out. The entry says it is already on with third-party providers, or with telemetry (usage reporting) turned off.
- So an `autoCompactWindow` value makes an agent compact earlier only when it is below the automatic setting, which may now be near 400,000 tokens. Whether a higher value moves compaction later is not stated. Not tested.
- The same version added an "Auto-compact window" row to `/config`. The entry points to `/autocompact` for the setting.
- A compaction breaks the prompt cache by design (`plans-and-costs.md`, section 5).

Where agent files are found, highest priority first: managed settings, the `--agents` command-line flag, the project's `.claude/agents/`, the user's `~/.claude/agents/`, then agents that come with plugins. When two share a name, the higher one wins.

One fix bears on that rule. Before 2.1.330, the choice between two user or project agent files that declare the same name could depend on the order the file search listed them. The changelog entry, read 2026-12-02: "Fixed the choice between two user or project agent files declaring the same name depending on the order the file search listed them". The entry does not say which file is used from 2.1.330. So keep one file for each agent name, and check the `name:` line and not only the file name.

## 5. Settings that silently override agent files

Check these before relying on agent files. Look in the environment and in the user, project and managed settings files.

| Setting | Effect |
| --- | --- |
| `CLAUDE_CODE_EFFORT_LEVEL` | Overrides every agent's effort, whether set in the agent file or passed on the call |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | Sets the effort subagents run at when nothing else names one (2.1.316, from the changelog). By that wording it does not override an `effort:` line in an agent file or an effort passed on the call. Not tested |
| A saved effort level for a model | From 2.1.317, used for an agent on another model than the session's when nothing else sets its effort. It is saved with `/effort` or the `/model` picker and kept under `modelSettings` in the user settings file |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Used for agents that set no model |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` | Makes the variable above override every agent's model (2.1.257) |
| `CLAUDE_CODE_WEB_SEARCH_MODEL` | Chooses the model that runs web searches and summarizes the results, in local sessions (2.1.349). It takes a short name, a full model ID, or `inherit` for the model that asked for the search. It does not change the agent's own model (below) |
| `availableModels` and related allowlist settings | A blocked model is swapped for a permitted one |
| `maxEffortLevel` (managed settings), or an effort limit that the admins of a Claude Enterprise organization set for each role | Caps the effort level. Either one "still limits the level the skill or subagent runs at", and where both apply the lower one does (model configuration documentation, read 2026-12-15). So an agent can run below the `effort:` in its file. Before 2.1.346 an organization's cap of low or medium could fail to apply (below) |
| `lockedEffortLevel` (managed settings) | Lets an organization's admins lock the effort level (2.1.340, from the changelog, read 2026-12-09). The entry is one line. It does not say whether an agent file's `effort:` still applies where the level is locked. Treat it as able to override the file, and verify from the transcript. Not tested |
| The `fallbackModel` setting, or the `--fallback-model` flag | Names up to three models to try when the model is overloaded or unavailable. A subagent whose request fails over continues on the model that accepts it (model configuration documentation, read 2026-12-09. Section 9 has more) |
| `fastMode` | Runs at about double the price. On the Anthropic API, with fast mode on, a new session that would start on Opus 5.6 starts on Opus 5.5 (2.1.354, `plans-and-costs.md`, section 4) |
| `ultracode` | Turns on a workflow mode that starts more agents |
| `advisorModel`, or the `--advisor` flag | Adds a second model that the session consults and that agents inherit. The advisor is deprecated and turns off from 2027-01-05. Suggest removing the setting (section 10) |
| A mod's `agent.spawn` hook | Can set a model that replaces the one passed on the call that starts an agent (subagents documentation, read 2026-12-24, section 4). Mod is the documentation's word for something a user installs. The page does not say that it overrides an agent file's `model:` line. Not tested |
| "Always start with the default model and effort level", a setting that an owner of a Claude Enterprise organization can turn on | A default effort level that the owner set overrides the level saved in user, project and local settings. It applies to the organization's default model only (model configuration documentation, read 2026-12-24, section 9). The page states this for the session's level. It does not say that it overrides an agent file's `effort:` line |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` and the matching Sonnet, Haiku and Fable variables | Change what the short names mean. From 2.1.354 this is Anthropic's named way to keep `opus` on Opus 5.5 for a whole installation. It also changes what `opus` gives an agent started by short name |
| A saved `opus` or `sonnet` choice, or a saved Opus 5.5 or Sonnet 5.5 pick | From 2.1.354 it runs the 5.6 model (section 9). An agent file with `model: opus` or `model: sonnet` follows, except from a session in the same family (section 4) |
| The model setting `opusplan` or `haiku`, on versions before 2.1.325 | A subagent with its own model could be moved to the plan-mode model. Fixed in 2.1.325 |
| The model setting `opusplan` or `haiku`, in plan mode, on versions before 2.1.330 | A subagent's own subagents and forks could run on the plan-mode model. Fixed in 2.1.330 |
| Two user or project agent files that declare the same name, on versions before 2.1.330 | Which file was used could depend on the order the file search listed them. Fixed in 2.1.330 |

Fixes that bear on agent files, from the Claude Code changelog, read 2026-11-19. Each quote is the changelog's entry.

- 2.1.325, the last row above: "Fixed subagents with their own model being moved to the plan-mode model when the model setting is `opusplan` or `haiku`."
- 2.1.325: "Fixed subagents on a different model sizing file reads and MCP results with the main session's model." MCP is the Model Context Protocol, the way tools connect to Claude.
- 2.1.326: "Fixed the subagent model set in managed settings not applying in Claude Desktop's Code tab; it now overrides your own, as in a terminal, unless those settings also pick a provider or gateway".
- 2.1.327: "Fixed a finished subagent resuming on the model and effort of a sibling subagent that messaged it".

More fixes, from the Claude Code changelog as read on 2026-12-02. The note at the top gives the address and the page's dates. Each quote is the changelog's entry.

- 2.1.329: "Fixed the Agent tool's `effort` parameter being ignored for named teammates in agent teams". The Agent tool is the tool that starts an agent, so this is the `effort` passed on the call (section 4).
- 2.1.330, the last two rows above: "Fixed a subagent's own subagents and forks running on the plan-mode model in plan mode under `opusplan` or `haiku`" and "Fixed the choice between two user or project agent files declaring the same name depending on the order the file search listed them".
- 2.1.331: "Fixed a permission rule on a subagent's model, such as `Agent(model:*)`, blocking Claude's follow-up message to a subagent started on this version with no model named". It matters only where such a permission rule is set. Agents started with no model on the call, as this file advises, are the ones it concerns.
- 2.1.333: "Fixed subagents reporting the main conversation's effort level to hooks and shell commands after a model fallback". It changes what hooks and shell commands are told, not what ran (section 8).
- 2.1.335: "Fixed a Haiku, Sonnet or Opus subagent model set in a project's settings not applying in Claude Desktop's Code tab". This is about a subagent model set in settings, not in an agent file, and only in Claude Desktop's Code tab. The page dates this version December 3, 2026, a day after it was read.

Changes in 2.1.336 to 2.1.341, from the Claude Code changelog on GitHub, read 2026-12-09 and checked a second time that day. The note at the top gives the address and the publish dates. Each quote is the changelog's entry.

- 2.1.337: "Fixed an in-process teammate's spinner showing the lead's effort, and its compaction between turns running at the lead's effort, when the teammate has its own level". In-process teammate is the changelog's term. It matters in an agent team whose teammates have their own effort level. Before this version such a teammate's compaction between turns ran at the lead's effort.
- 2.1.340: "Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization". It is in the table above.
- The other entries that bear on this file are in section 4 (2.1.339), section 9 (2.1.336 and 2.1.341), section 10 (2.1.337) and section 11 (2.1.339).

Changes in 2.1.345 to 2.1.347, from the Claude Code changelog on GitHub, read 2026-12-15. Each quote is the changelog's entry.

- 2.1.346: "Fixed an organization's effort cap of `low` or `medium` not applying when `CLAUDE_CODE_EFFORT_LEVEL` is `auto` or `unset`, or effort is a number". Setting that variable to `auto` or `unset` makes Claude Code send no effort level (model configuration documentation, read 2026-12-15). The entry does not say what "effort is a number" covers, or which of the two caps in the table above it means.
- 2.1.347: "Fixed subagents being unable to write `.md` files whose names start with report, summary, findings or analysis (anthropics/claude-code#44657, anthropics/claude-code#81475)". The numbers are issues on the Claude Code repository. The plugin's `reviewer`, `auditor`, `researcher`, `summarizer` and `Explore` templates have no tool that writes files, so this does not touch them as shipped. It matters for `builder`, `builder-critical` and `general-purpose`, and for a project's own agents, when one is asked to save its result as a Markdown file with such a name.
- 2.1.346: "Fixed skills with `context: fork` reporting only success when their agent hit `maxTurns`, or when `general-purpose` ran because their agent wasn't loaded". So such a skill can run on `general-purpose` when its own agent is not loaded, and before 2.1.346 its report did not show it.
- The other entries that bear on this file are in section 6 (2.1.345), section 8 (2.1.345), section 9 (2.1.345 and 2.1.347), section 10 (2.1.347) and section 11 (all three versions).

Changes in 2.1.348 to 2.1.352, from the Claude Code changelog on GitHub, read 2026-12-17. Each quote is the changelog's entry. Only entries that bear on choosing or checking a model or an effort level are recorded.

- 2.1.349: "Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results". It is in the table above. The rest of that row is from the environment variables page, read the same day, which adds that Claude Code ignores a model that `availableModels` blocks. Neither source says which model runs a search when the variable is not set. Where it names a model, the searches of an agent such as `researcher` run on that model, not on the model in the agent file. Where it is `inherit`, they run on the model that asked for the search.
- 2.1.352: "Fixed `claude --agent` failing on the Claude API, Bedrock, Vertex and Foundry when the agent's `model: opus` (or another family) isn't available; it now steps down to an older model". `--agent` is the command-line flag that sets an agent for the whole session. So from this version such a session can run on an older model than the agent's short name suggests, without an error. The entry's example is a short name. It does not say what happens when the file gives a full model ID that is not available. Not tested. Check which model the session is on, with `/model` or from its transcript. See also the variable in section 8.
- 2.1.348: "Fixed custom agents, commands, and output styles in `~/.claude` disappearing from a running session when reloading them took longer than 3 seconds". So before 2.1.348 an agent file in the user's home folder could drop out of a running session.
- 2.1.349: "Fixed skills and agents not loading from trusted folders listed in `permissions.additionalDirectories` in `.claude/settings.local.json`".
- 2.1.349: "Fixed messages failing on Amazon Bedrock and Google Cloud's Agent Platform when no Opus model was available and `deniedModels` blocked Sonnet (regression in 2.1.348)". So on those two providers 2.1.348 has a failure of its own.
- The other entries that bear on this file are in section 4 (2.1.349), section 6 (2.1.349) and section 11 (2.1.348 and 2.1.352).

Changes in 2.1.353 and 2.1.354, from the Claude Code changelog on GitHub, read 2026-12-21. Each quote is the changelog's entry. Only entries that bear on choosing or checking a model or an effort level are recorded. The entries on the 5.6 models themselves are in section 9, and those for cloud providers in section 11.

- 2.1.354: "Fixed skills and commands with `model: opus` or `sonnet` using the session's model when `availableModels` or your organization allows only an older version". The entry names skills and commands, not agent files.
- 2.1.354: "Fixed a session staying on a skill's or command's `model`, meant for one turn, after you move it to the background or use `--continue` or `--resume`".
- 2.1.354: "Fixed subagents limited to Read, Grep and Glob receiving your recent messages in auto mode (regression in 2.1.347)". The plugin's `reviewer`, `auditor`, `summarizer` and `Explore` templates are limited to exactly those three tools. So on 2.1.347 to 2.1.353, in auto mode, such an agent could be given the user's recent messages, which works against a review by an agent that has not seen how the work was written.
- 2.1.354: "Fixed fast mode staying on for the rest of the turn and in subagents after it was switched off".
- 2.1.354: "Improved subagents after you decline one of their tool calls: they're less likely to look for another way to do it".
- 2.1.353: "Fixed `claude -p` and the SDK returning an empty result when a reply switched to a fallback model partway through".
- 2.1.353: "Fixed subagents starting in an empty folder after the folder Claude Code was started in is renamed or removed (regression in 2.1.348)".

Changes in 2.1.355 to 2.1.358, from the Claude Code changelog on GitHub, read 2026-12-24. None bears on choosing or checking a model or an effort level. The entries for 2.1.355, 2.1.356 and 2.1.357 each say only "Bug fixes and reliability improvements". The entry for 2.1.358 is one fix to auto mode on Windows. So the version advice below is unchanged.

For the templates as shipped from version 3.0.0 of this plugin, Claude Code 2.1.354 or later is needed, because `builder`, `general-purpose` and `researcher` name 5.6 models. For agent files that name only 5.5 models, Fable 5.2 and Haiku 5.5, 2.1.330 or later is advised, as before. Before 2.1.2 of this plugin the advice was 2.1.327. Version 2.1.330 has every fix above that changes which model, effort or agent file an agent runs on in a terminal. The later fixes are narrower:

- With a permission rule on subagent models, 2.1.331.
- Where hooks or shell commands read the effort level, 2.1.333.
- With a subagent model set in a project's settings and work done in Claude Desktop's Code tab, 2.1.335.
- In an agent team whose teammates have their own effort level, 2.1.337.
- Where an organization caps effort at low or medium, 2.1.346.
- Where an agent saves its result as a Markdown file whose name starts with report, summary, findings or analysis, 2.1.347.
- On Amazon Bedrock, Google Cloud or a Claude apps gateway, for an effort change that keeps the prompt cache, 2.1.347. The documentation agreed with the changelog on this when it was read on 2026-12-21 (section 11).
- With agent files in the user's home folder, 2.1.348. With agents in folders listed in `permissions.additionalDirectories`, 2.1.349.
- Behind a gateway or cloud proxy that refuses a new beta header, 2.1.348, which fixes a failure that began in 2.1.347 (section 11). On Amazon Bedrock and Google Cloud's Agent Platform, 2.1.349, because 2.1.348 has a failure of its own there.
- Behind a gateway that refuses the newest model, or with `claude --agent` where the model that the agent's short name points to is not available, 2.1.352. Before that version these fail. From it they run on an older model, so check the transcript (above and section 11).
- With read-only agents in auto mode, 2.1.354, which fixes a fault that began in 2.1.347 (above).

Someone affected only by the first plan-mode fix needs 2.1.325.

## 6. The built-in helper agents

Claude Code has built-in agents that it uses without being asked. By default they follow the session, so a quick search in an expensive session is expensive. From 2.1.354 the default session model on most plans is Opus 5.6 (section 9), so a session left on the default runs its built-in helpers on Opus 5.6.

| Built-in | Model by default |
| --- | --- |
| `Explore` | The main session's model, except when that model is Fable. Then it depends on how the user connects (below) |
| `Plan` | The main session's model |
| `general-purpose` | `CLAUDE_CODE_SUBAGENT_MODEL` if set, otherwise the main session's model |

`Explore` when the main session runs Fable (subagents documentation, read 2026-12-09 and checked a second time that day). Earlier versions of this file gave only the subscription case.

- With a Claude subscription, an Anthropic Console account, or an LLM gateway reached through `ANTHROPIC_BASE_URL`, `Explore` runs on the Opus model that the `opus` short name resolves to. From 2.1.354 that is Opus 5.6 (the page read the same on 2026-12-21). LLM gateway is the documentation's term. LLM stands for large language model.
- On Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, Claude Platform on AWS, or a Claude apps gateway, `Explore` stays on Fable. AWS is Amazon Web Services.

The same page, read 2026-12-09, lists other helper agents with models of their own: `statusline-setup` on Sonnet, `claude-code-guide` on Haiku, and `web-fetch` on Haiku where it can use Haiku. No pick depends on them.

A user or project agent file with the same name replaces a built-in and keeps its own model. The documentation states this for `Explore`. It was observed to work for `general-purpose` as well.

The built-in `Explore` and `Plan` skip `CLAUDE.md` files. A replacement should set `omitClaudeMd: true` to keep that behavior.

From 2.1.345 Claude decides whether to use these two agents in plan mode. The changelog entry, read 2026-12-15: "Changed plan mode: Claude now decides whether to use Explore and Plan agents, and suggests plan mode only when the right approach is unclear". The entry does not say what plan mode did before, and says nothing about the agents' models.

One case where a replacement is ignored, from 2.1.349. The changelog entry, read 2026-12-17: "Self-hosted runner: Changed (breaking) sessions without workspace trust to ignore a repository's agent named like a built-in one, such as `Explore`, along with its tool and turn limits; rename it". Self-hosted runner and workspace trust are the changelog's terms, and the entry does not explain them. By its wording, in such a session a project's `Explore` or `general-purpose` file does not replace the built-in. The entry does not mention agent files in the user's home folder. Not tested. Verify from the transcript (section 8).

## 7. When changes take effect

According to the documentation, Claude Code watches the project and user agent folders, picks up new and edited files within a few seconds, and uses them on the next hand-off. A restart is still needed when:

- The first agent file is created in a folder that did not exist when the session started.
- The agent is in a folder added with `--add-dir`.
- The session was started with slash commands turned off.

One observation disagrees. In the desktop app on 2026-11-09, four edited agent files kept their old model and effort until the app was restarted. So do not assume. Verify from the transcript, and restart if the change has not taken effect.

## 8. Verify from the transcript

Each agent's transcript is a file at:

```
~/.claude/projects/<project>/<session>/subagents/agent-<id>.jsonl
```

Each request in it records the model that ran. In the maintainer's sessions it recorded the effort as well (observed). To check an agent, start it on a trivial task, then search its transcript for `"model"` and `"effort"`.

Do not ask the agent. Agents asked about their own effort gave a number, a guess or "not stated". The transcript was exact every time (observed).

A quicker look while an agent is running: the `/tasks` command (2.1.242). The subagents page, read 2026-12-24: "To check which model a subagent is running on, run `/tasks`. Claude Code names the model on the subagent's row, and adds the effort level set for that subagent, if any." By that wording the row shows an effort level only where one was set for the agent, so an agent that runs at a default or an inherited level may show none. The page does not mark the command as new, and this file had not recorded it. It was not tried at this review. Use it for a first look, and keep the transcript as the proof, because the transcript records every request.

Do not go by the header either on older versions. Before 2.1.323 the fullscreen header could name the session's effort level for a subagent on another model, a level that subagent does not use (changelog).

The same goes for hooks and shell commands on older versions. Before 2.1.333 a subagent could report the main conversation's effort level to them after a model fallback (changelog, read 2026-12-02).

And for the spinner in an agent team. Before 2.1.337 an in-process teammate's spinner could show the lead's effort when the teammate had its own level (changelog, read 2026-12-09).

From 2.1.345 hooks are told the model. The changelog entry, read 2026-12-15: "Added `model` and `context_window.context_window_size` to what tool, permission and Stop hooks receive".

If the transcript shows a model or an effort that the agent file did not set, look for an override in section 5. From 2.1.354 check two things first. An agent file with a short name gives the 5.6 model, or the session's own version (section 4). And an agent file that names a 5.6 model can fail, or run on another model, where the organization has not turned 5.6 on or lacks the data retention Opus 5.6 requires (section 9). From 2.1.340 that includes `lockedEffortLevel` in managed settings. A fallback is another cause. After a safety flag or a failed request, an agent can finish on a different model from the one its file names (section 9). A model that the account cannot use is a third. The model configuration page, in its section "When a model is not available to your account", read 2026-12-17, says Claude Code can retry the request on another model when the Anthropic API, Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry refuses the model. The notice reads `Switched to <fallback> because <model> is not available`. To make the request fail instead, set `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1` and remove any fallback chain (2.1.285, by the environment variables page, read the same day). From 2.1.354 the page adds Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed) to the providers whose refusal can cause such a switch (read 2026-12-21). Version 2.1.352 adds step-downs for `claude --agent` and behind a gateway (sections 5 and 11). Whether the variable covers those is not stated. The page describes it for the session's model and does not mention agents. On Amazon Bedrock and Google Cloud's Agent Platform, Claude Code still falls back during its startup model checks.

Transcripts are deleted after 30 days by default.

`claude plugin validate <folder>` and `claude --debug` report agent files that were skipped because of a missing name or front matter that does not parse.

## 9. The main session

- `/model <name>` sets the model. `/effort <level>` sets the effort. Do both at the start of a session, because a later model switch rereads the whole conversation at full price.
- Opus 5.6 and Sonnet 5.6, from 2.1.354. All of this is from the Claude Code changelog and the model configuration page, read 2026-12-21.
  - The minimum version. The page: "Use Claude Code v2.1.354 or later with Opus 5.6 and Sonnet 5.6."
  - The short names moved. On the Anthropic API `opus` resolves to Opus 5.6, `sonnet` to Sonnet 5.6 and `haiku` to Haiku 5.5. `best` is the same as `opus`. `opusplan` uses `opus` in plan mode and `sonnet` to carry the plan out, so it now runs the two 5.6 models. The page notes three cases where a short name gives an earlier version: on Amazon Bedrock in some setups, where the organization has not allowed the listed version, and, for a saved `opus`, with fast mode on.
  - Saved 5.5 choices moved too. The changelog: "Changed Opus 5.5 and Sonnet 5.5 picks saved to your account to move to 5.6 (on Enterprise, once an admin allows it); model IDs in settings stay. To go back, use `/model claude-opus-5-5`". So someone who had chosen Opus 5.5 in the `/model` picker is on Opus 5.6 after updating. A full model ID written in a settings file or an agent file stays as written.
  - How to stay on, or go back to, a 5.5 model. The page: "To pin a model version, use its full name, such as `claude-opus-5-5`, or set the alias's environment variable, such as `ANTHROPIC_DEFAULT_OPUS_MODEL`." And: "to stay on one version in the terminal, save its full ID with a command such as `/model claude-opus-5-5`". The same goes for `claude-sonnet-5-5`. This is how to set the plugin's 5.5 picks: the coordinating session on Opus 5.5, and Sonnet 5.5 where it is chosen for legal and tax research or as the known model.
  - Effort starts over. The changelog: "Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over. Set it again with `/effort` or `/autocompact`".
  - Enterprise plans. The changelog: "On Enterprise plans, Opus 5.6 and Sonnet 5.6 are off at first, and an admin can turn them on. `opus`, `sonnet` and saved 5.5 picks then use them; the default stays on Opus 5.5 for now".
  - Data retention. The changelog: "Changed the default Opus to one that requires data retention, unless your organization is confirmed for zero data retention with it; to stay on Opus 5.5, set `ANTHROPIC_DEFAULT_OPUS_MODEL`". The detail is in `plans-and-costs.md`, section 3. Where Opus 5.6 is refused for this reason, the zero data retention page says to run `/model claude-opus-5-5`.
  - Fast mode. On the Anthropic API fast mode is not generally available for Opus 5.6. With it on, a new session that would start on Opus 5.6 starts on Opus 5.5 (`plans-and-costs.md`, section 4).
  - One breaking change for Sonnet. The changelog: "Changed (breaking) `sonnet`: Sonnet 5.6 gives an error if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`; drop that setting, or pin Sonnet 5.5, which accepts `between_tools`".
  - Writing style rules. The changelog: "Improved `/doctor prompt-audit` to check saved memories and find writing-style rules, such as 'sacrifice grammar', that make Claude's writing worse". The inner quotation marks are double in the changelog. Anthropic's prompting guide for Opus 5.6 says to remove such rules where its writing is hard to follow. Worth running where Opus 5.6's replies read as clipped.
- The `model` and `effortLevel` settings set defaults. `effortLevel` accepts low, medium, high and xhigh, not max. Max applies to the current session only.
- Claude Code saves an effort level for each model, under `modelSettings` in the user settings file. A top-level `effortLevel` in the user settings file does not apply to Opus 5.5 or to models released after it. Those start at their own default until a level is chosen for them with `/effort` or the `/model` picker. A top-level `effortLevel` in project, local or managed settings applies to every model (model configuration documentation, read 2026-11-12).
  - An admin setting can override a saved level. On a Claude Enterprise plan an admin can set a default model for Claude Code members, which the page calls the organization default model, and a default effort level for it. The model configuration page, read 2026-12-24: "If an Owner turns on the **Always start with the default model and effort level** setting, any default level they set overrides the level in user, project, and local settings. That level applies to the organization default model only." So on such a plan a level saved with `/effort` may not be the level a new session starts at. By the page's order, `CLAUDE_CODE_EFFORT_LEVEL`, a level picked in the session and `--effort` still come first. Check with `/effort`. The page does not mark the sentence as new, and this file had not recorded it.
  - One exception to starting at the default, from 2.1.332. When the model is switched from the Claude mobile app or claude.ai and no effort level is saved for the new model, the level saved for the previous model is kept. The changelog entry, read 2026-12-02: "Changed model switches from the Claude mobile app or claude.ai to keep the effort level you saved for the previous model when none is saved for the new one". So after a switch made from one of those apps, the new model may not start at its own default. Check with `/effort`.
- `ultrathink`, a way to raise effort for one turn. It is not new, and this file had not recorded it. Typed in a prompt, the word asks for deeper reasoning on that turn "without changing your session effort setting". In the terminal prompt (2.1.311), in VS Code's chat box and in a local session in the desktop app's Code tab (both 2.1.316) it also runs that turn at xhigh, on Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 and Fable 5.1. On 2026-12-21 the page gave the models as "Opus 5.5 or later, Sonnet 5.5 or later, Haiku 5.5, or Fable 5.1 or later", which covers the 5.6 models. By the page's troubleshooting list, the word cannot raise a turn while `CLAUDE_CODE_EFFORT_LEVEL` or an effort cap is below xhigh. Setting `CLAUDE_CODE_DISABLE_ULTRATHINK` to `1` turns the word off (2.1.316). Source: model configuration documentation, read as raw text 2026-12-15. The changelog's entry for 2.1.311, read the same day, gives the same level for the terminal "on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 through Anthropic's API".
  - On Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway the word raises a turn from 2.1.347. The two sources disagreed on this when they were read on 2026-12-15 and 2026-12-17, and agree now. The page, read 2026-12-21, speaks of the word being unable to raise a turn "before Claude Code v2.1.347" on those three. The changelog's entry for 2.1.347 says that with newer models it "runs its turn at xhigh" (section 11).
  - It is for the person typing. It does not replace the `effort:` line in an agent file. Neither source says what the word does in an agent file or in the prompt that starts an agent, or whether a turn raised this way counts as "a level set only for the current turn" in the order in section 4. The page still did not say on 2026-12-17. Not tested.
- Defaults (model configuration documentation, read 2026-12-21). Opus 5.6 is the default model on Pro, Max, Ultra and Team plans and on the Anthropic API. On Enterprise plans it is Opus 5.5, and the page adds: "To select Opus 5.6, your organization must allow it". With a token from `claude setup-token` on a machine with no saved login, such as an automated build runner, it is Sonnet 5.6. Up to 2.1.353 the default was Opus 5.5 on all of these plans. The defaults on other providers are in section 11. The default effort is medium for "Fable 5.2, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5". No Fable model is the default on any plan or provider.
- Do not put a `model:` line in the front matter of a skill used in the middle of a long session. It switches models for that turn and breaks the cache. Hand the work to an agent instead.
  - From 2.1.330 the switch reaches less far. The changelog entry, read 2026-12-02: "Changed skills that Claude runs with a `model` setting, other than `context: fork` skills, to leave subagents, forks, compaction and `/recap` on the session's model". So when Claude runs such a skill, other than a `context: fork` skill, subagents, forks, compaction and the `/recap` command stay on the session's model and do not move to the skill's. Whether this covers a skill the user starts by typing its name is not stated.
  - The entry does not say that the turn itself stops switching, so the advice above stands.
  - The entry excepts skills whose front matter sets `context: fork`. That setting was not looked up at this review.
- Minimum versions: Opus 5.6 and Sonnet 5.6 need 2.1.354 (model configuration documentation and changelog, read 2026-12-21). Fable 5.2 needs 2.1.321 (changelog and help article 15424964, read 2026-11-19 and again 2026-12-02, and the model configuration documentation, read 2026-12-09). Fable 5.1 needs 2.1.257 by the documentation, which still said so on 2026-12-09, and 2.1.255 by help article 15424964, as read on 2026-11-19. Opus 5.5 needs 2.1.280, Sonnet 5.5 needs 2.1.284, and Haiku 5.5, including as the `haiku` short name, needs 2.1.293. The documentation gave the same three versions on 2026-12-09. If `claude-fable-5-2` is not accepted, update Claude Code. Before 2.1.345 an install on Node.js 18 or 20 could leave a version older than all of these minimums, so check `claude --version`. The changelog entry, read 2026-12-15: "Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June: unless you pin a version, you now get the current one".
- The `fable` short name, from 2.1.321 (model configuration documentation, read 2026-12-09 and again 2026-12-21). Unless the `ANTHROPIC_DEFAULT_FABLE_MODEL` variable is set, "the `fable` alias resolves to Fable 5 in Claude apps gateway sessions and to Fable 5.2 everywhere else". An alias is what this file calls a short name. Claude apps gateway is the documentation's term. In such a session the page says to choose Fable 5.2 with `/model claude-fable-5-2`. `best` resolves to the same model as `opus`. What `opus` and `sonnet` resolve to from 2.1.354 is at the top of this section, and what they resolve to on other providers is in section 11.
- A saved Fable 5.1 choice moves to the `fable` short name, and so to Fable 5.2, on Pro, Max and Ultra the first time 2.1.321 or later runs. Team and Enterprise accounts wait on their organization's settings. Console accounts, third-party providers, and project, local or managed settings keep `claude-fable-5-1`. To go back, run `/model claude-fable-5-1` (documentation and changelog, read 2026-11-12. The documentation said the same on 2026-12-09).
- Where Fable bills to usage credits, the `/model` picker shows "Requires usage credits" on the Fable row. Where an organization cannot use Fable at all, "for example under zero data retention", the row stays grayed out with a note (model configuration documentation, read 2026-12-17). Not every zero data retention arrangement rules Fable out. Which plans, seats and arrangements this applies to is in `plans-and-costs.md`, section 3.
- From 2.1.336 the `/model` picker leaves out retired models, except the one in use. The changelog entry, read 2026-12-09: "Changed `/model` to leave out retired models, except the one in use".
- Before 2.1.341 the agents view could forget the `/model`, `/effort` and `/fast` choices for new sessions after an update. The changelog entry, read 2026-12-09: "Fixed the agents view forgetting your `/model`, `/effort` and `/fast` choices for new sessions after an update". Agents view is the changelog's term, and the entry does not explain it.
- Before 2.1.345 `/model` could show and run the wrong default model for an Enterprise member. The changelog entry, read 2026-12-15: "Fixed `/model` showing and running the wrong default model for Enterprise members who had saved a model, when their admin had set a default". The entry does not say which model ran.
- Before 2.1.347, in VS Code, `/model` could name a model that prompts were not going to. The changelog entry, read 2026-12-15: "[VSCode] Fixed `/model` saying that it switched back to the session's first model while prompts kept going to another". So on older versions, what `/model` says in VS Code is not proof of what ran.
- In an interactive session Claude Code can show a consent prompt before Fable bills to usage credits. Through `claude -p`, which runs one prompt without an interactive session, it never asks. It bills Fable to usage credits where the plan needs them. In an application built on the Agent SDK, whether the prompt appears is up to that application. If it does not show the prompt, the same applies.
- Fallback after a safety flag. It is not limited to Fable. The model configuration page, read as raw text on 2026-12-21, now has one table for it, which replaces the lists this file kept before. Its words: "If a model's safety classifiers flag your request, most often for cybersecurity or biology content, Claude Code can re-run it on a fallback model." The table gives the fallback model on the Anthropic API for each kind of flag:

  | The session's model | Cybersecurity | Biology | Cryptanalysis | LLM research |
  | --- | --- | --- | --- | --- |
  | Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
  | Fable 5.1 or Fable 5 | Opus 4.8 | Opus 5 | Not flagged | Opus 5 |
  | Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
  | Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
  | Opus 5 | Opus 4.8 | No fallback | Not flagged | No fallback |
  | Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |
  | Sonnet 5.5 | Sonnet 5 | No fallback | Not flagged | Sonnet 5 |

  - The terms. Cryptanalysis is the breaking of codes and ciphers. The page says that category "covers research aimed at breaking widely used cryptography". LLM stands for large language model, and the page labels that column `frontier_llm`. Anthropic's release post describes the Opus 5.6 version of it as work on "pretraining data, tokenizers, architectures, optimizers, and scaling", and says it does not cover general coding, traditional machine learning or fine-tuning.
  - "**No fallback** means the request ends with a refusal. If your account can't use the listed model, the request re-runs on another model or ends with a refusal. Cryptanalysis fallback requires Claude Code v2.1.345 or later."
  - New with the 5.6 models: Sonnet has fallbacks for biology and cryptanalysis for the first time, to Sonnet 5.5. Opus 5.6 falls back to Opus 5.5 for cryptanalysis and LLM research. The release post says Sonnet 5.6 does not have the new classifier for pretraining research that Opus 5.6 has. The page's table lists Sonnet 5 in the LLM research column for Sonnet 5.6, as it does for Sonnet 5.5. That may be the older and narrower category that the help articles describe for Sonnet 5.5. No source read on 2026-12-21 said which. The help article for Sonnet models, read 2026-12-24, settles it: "Claude Sonnet 5.6 keeps the cybersecurity and LLM development safeguards from Sonnet 5.5." So it is the older, narrower category, and Sonnet 5.6 falls back to Sonnet 5 for it.
  - The table agrees with what this file recorded on 2026-12-17 from Anthropic's help articles for Fable 5.2, Opus 5.5, Opus 5 and Sonnet 5.5. Until 2026-12-21 the page described only cybersecurity and biology.
  - Not in the table: distillation, which two of Anthropic's help articles, read 2026-12-17, describe as "attempts to extract the model's internal reasoning". By those articles it is blocked with no fallback on Fable models, Opus 5, Opus 5.5 and Sonnet 5.5, and asking Claude to explain its reasoning is not affected. A category of that kind applies to the 5.6 models too. The API calls it `reasoning_extraction`. Both prompting guides, read 2026-12-21, name it. The Opus 5.6 guide: "A prompt that asks the model to write its reasoning in the response can be refused." The Sonnet 5.6 guide says to remove such instructions for the same reason. By the pages on what is new in each model, such a refusal is not retried on a fallback model on the Claude Platform. The articles are https://support.claude.com/en/articles/15363606 for Fable models, https://support.claude.com/en/articles/16049681 for Opus models, and https://support.claude.com/en/articles/17161993 for Sonnet models. None of them was read again on 2026-12-21.
  - The three articles on 2026-12-24. All three were read again that day, and each showed "Updated this week". The Opus article now covers Opus 5.6, Opus 5.5 and Opus 5, and the Sonnet article covers Sonnet 5.6 and Sonnet 5.5. Their titles now say "with Opus models" and "with Sonnet models". Versions of this file before 3.1.0 listed them as not checked for the 5.6 models. Every fallback they give matches the table above. The Opus article says Opus 5.6 "usually falls back to Opus 5.5" for cryptanalysis. Both articles now state the distillation block for the 5.6 models directly: such requests "don't fall back to another model, and the request is blocked outright".
  - New on 2026-12-24, and not in the table: a check on visual content, on Opus 5.6 and Sonnet 5.6 only. The Opus article: "Opus 5.6 has classifiers that check images and other visuals in Claude's responses. They block harmful images, such as adult content and content that endangers children. Visual content blocks don't fall back to another model." The Sonnet article says the same of Sonnet 5.6. Both add: "These checks sometimes flag harmless images. They apply in Claude, Claude Cowork, and Claude Code on individual and Team plans." So a response with an image can stop with no switch to another model. The articles' advice is to edit the message and try again, and, if blocked again, to start a new chat without the earlier image. The model configuration page's table does not have this kind of block.
  - The 5.6 classifiers are broader for code-breaking. The Opus article: "Opus 5.6 covers more cryptanalysis requests than Opus 5.5, so you may see more blocks in these areas. Its classifiers also flag most research in cryptography, number theory, complexity theory, and quantum algorithms, and some in related fields like algebraic geometry and combinatorics. Math coursework, applied math, and routine cryptography engineering should work as usual." The Sonnet article describes Sonnet 5.6's classifiers in nearly the same words.
  - The table does not name Haiku 5.5.
  - How often it happens on the 5.6 models. Anthropic says its safeguards are for now conservative. In its own Terminal-Bench 4.1 run, 15.2 percent of Opus 5.6's requests went to a fallback model. It estimates the LLM research classifier is hit in "fewer than 0.1% of sessions". Third party: on Artificial Analysis's coding index about 5 percent of Opus 5.6's attempts were finished by another model (`evidence.md`, sections 14 and 15).
  - A flag can come from the workspace, not the request. The page: "Fallback can trigger on the first request of a session, before you send anything unusual, because the first request carries workspace context such as your CLAUDE.md content and git status. A repository that contains security or biology material can trip the classifier on that context alone." To test whether customizations are the cause, the page says to start a session with `claude --safe-mode`.
  - A fallback can go to a model with a higher price per token. Fable 5.1 is $10 input and $50 output per million tokens against $8 and $40 for Fable 5.2. Opus 5 and Opus 4.8 are $5 and $25 against $4 and $20 for Opus 5.6 and Opus 5.5 (Anthropic's pricing page, read 2026-12-21. The figures are in `plans-and-costs.md`, section 1). What a flagged request is billed, and the credit for the fallback request, are in `plans-and-costs.md`, section 5.
  - "After a fallback, the session continues on the fallback model. To return to your original model, run `/model`." That is a model switch, so it breaks the prompt cache (`plans-and-costs.md`, section 5).
  - The effort level carries over. "When Claude Code switches your session to the fallback model, it keeps the effort level the flagged request ran at." Two exceptions, by the same page. Where the flagged turn was raised with `ultrathink` or by a skill's `effort`, "that level applies to that turn. Later turns run at the level the effort resolution order gives the fallback model." And once the user chooses an effort level, picks a model in `/model` or resumes the session later, the level no longer carries over. `/effort status` shows the level in force.
  - Fast mode. After a fallback from Opus 5.6 to a model that has fast mode, later turns can be billed at fast mode prices if fast mode is on (`plans-and-costs.md`, section 4).
  - An allowlist limits it. The page, read 2026-12-21, says that with an `availableModels` allowlist "your session switches only to an allowed model or your Default model". The reading of 2026-12-09 recorded different words: "The fallback model is checked against `availableModels`. When it is blocked, no fallback occurs." Those words are not on the page as fetched on 2026-12-17 or 2026-12-21, so go by the newer ones.
  - The reading of 2026-12-09 also recorded "Category-based fallback requires Claude Code v2.1.219 or later". That sentence is not on the page as fetched on 2026-12-21. Every model in this plugin's lineup needs a later version than that in any case.
  - A user can choose to be asked before each switch, in `/config` or by setting `switchModelsOnFlag` to `false`.
  - In a subagent Claude Code does not stop to ask. The page, read 2026-12-21: "If a fallback model is available, the request re-runs on it or the subagent fails", according to that choice. With switching left automatic, the subagent's flagged request is run again on the fallback model and the main session's model is unchanged. Where the user has chosen to be asked each time, the subagent fails instead. "When no fallback model is available, the subagent fails the same way with either choice." So an agent whose file names Opus 5.6 can finish on Opus 5.5, Opus 5 or Opus 4.8, and one that names Sonnet 5.6 on Sonnet 5.5 or Sonnet 5. The transcript shows it (section 8).
  - These lines on the effort level and on subagents are now written for any flagged request, not only for cybersecurity and biology. Earlier versions of this file recorded that as not stated.
  - On Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry, Claude Code resolves the fallback models "through your deployment's model IDs" (section 11).
  - What this means for a pick. On work that touches security, biology, code-breaking or the building of large language models, a session or an agent can move from the picked model to an older one. With the 5.6 models this is more likely than it was, because their classifiers are new and broad. For a build in one of those fields, expect part of the work to be done by the fallback model. Anthropic's release post notes that Opus 5.5 and Sonnet 5.5 "remain available with their existing classifiers", so staying on the 5.5 model avoids the new blocks there. Opus 5.5 is itself the fallback for two kinds of flag on Opus 5.6. The plugin does not cover Opus 5, Opus 4.8 or Sonnet 5 and has no evidence tables for them. After a flagged request, check which model the session is on with `/model`. In VS Code, use 2.1.347 or later for that check, because earlier versions could name the wrong model (above).
- Fallback chains, for when a model is overloaded or unavailable (model configuration documentation, read 2026-12-09). This is separate from the fallback after a safety flag. A chain of up to three models is set for one session with the `--fallback-model` flag, for example `--fallback-model sonnet,haiku`, or kept in the `fallbackModel` setting. Claude Code tries them in order when the primary model is overloaded or unavailable, or returns another server error that cannot be retried. In the main conversation, "The switch lasts for the current turn only". A subagent whose request fails over continues on the model that accepted it. Claude Code does not confirm the chain at startup, so the notice shown at a switch is the first sign that one is set. What a switch does to the prompt cache was not read.

## 10. The advisor, which is deprecated

Do not suggest the advisor. Anthropic has deprecated it in Claude Code, and it turns off in January 2027. Choose one model with `/model` instead, using the picks in the main skill file. Someone who uses the advisor today should plan to stop before the date that applies to them, the earliest of which is 2027-01-05.

The advisor is a setting that lets the main model consult a second, usually stronger, model at key moments in a task. Versions of this file before 3.1.0 called it experimental, gave the steps to turn it on and named one possible use for it. All of that is withdrawn.

Source: the advisor page of the Claude Code documentation, https://code.claude.com/docs/en/advisor, published by Anthropic and read in full on 2026-12-24. The note at the top of the page read "The advisor tool is experimental" on 2026-12-09. It now reads "The advisor tool is deprecated".

When it turns off. The page: "The advisor in Claude Code is deprecated and turns off on these dates".

| How Claude Code is reached | The advisor turns off |
| --- | --- |
| A Claude subscription, or an Anthropic Console account | 2027-01-05 UTC |
| An Enterprise organization billed through AWS Marketplace | 2027-01-20 UTC |
| Claude Platform on AWS, or Claude Models on Google Cloud (Anthropic managed) | 2027-01-20 UTC, with Claude Code 2.1.353 or later |

- UTC is Coordinated Universal Time. AWS is Amazon Web Services.
- For the last row the page adds: "To stop using the advisor on an earlier version, turn it off yourself." It gives no date for versions before 2.1.353 there.
- A second source agrees on the first date. Anthropic's changelog for its products, https://claude.com/changelog, read 2026-12-24, lists an entry dated Dec 21, 2026 and marked Deprecated: "The experimental advisor in Claude Code turns off in January". Its summary: "Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable." Only the listing was read. The entry's own page is https://claude.com/changelog/claude-code-advisor-turns-off-by-default.
- The Claude Code changelog on GitHub, read the same day up to version 2.1.358, has no entry on the deprecation.
- In some sessions it may be off already. The page says that, outside Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed), "the advisor needs a feature flag fetched from Anthropic", and that a session with a variable that turns that fetching off, "such as `DISABLE_TELEMETRY`, doesn't have that flag".

What to use instead. The page: "Claude Code has been optimized to run without Advisor, so we recommend choosing a single strong model with `/model` instead." In this plugin that is the pick for the work, from the table in the main skill file, set with `/model` and `/effort` at the start of the session (section 9).

- A session that ran a smaller main model with a stronger advisor will run on the smaller model alone once the advisor turns off. If the work needed the stronger model's judgment, move the session to the pick for that work before the date. For substantial building that is Opus 5.6 at medium. For a session that coordinates other agents it is Opus 5.5 at high.
- Agents are affected too. The page: "Subagents inherit the configured advisor". An agent that leaned on an inherited advisor loses it on the same date. Give each agent the model its work needs in its agent file (sections 2 and 3).
- Nothing in the plugin's picks or templates used the advisor, so no pick and no template changes.

How to turn it off now.

- Run `/advisor off`, or choose "No advisor" in the `/advisor` picker.
- Look for what turns it on: an `advisorModel` key in the user, project and managed settings files, and an `--advisor` flag in any script that starts Claude Code (section 5).
- To switch the tool off entirely, set `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`. The page: "The `/advisor` command becomes unavailable and any configured `advisorModel` is ignored. The `--advisor` flag is accepted but has no effect."
- Turning the advisor off does not break the main session's prompt cache, so it can be done in the middle of a session. The page: "Enabling or disabling the advisor mid-session does not invalidate your main model's prompt cache."
- It also removes a cost. By the page, the advisor's own read of the conversation "is not cached", so each consultation processes the whole conversation again at the advisor model's rates.

The way to keep it on, which this plugin does not advise. The page: "To keep using the advisor after it turns off, set the `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` environment variable to `1`, then restart Claude Code. The variable requires Claude Code v2.1.353 or later." Anthropic's changelog says "for now", and no page read says how long the variable will work. Do not build a setup on it.

What a user may see. The error reference, https://code.claude.com/docs/en/errors, read 2026-12-24, lists three messages that point to the advisor page: `Advisor is deprecated`, `Advisor turned off` and `The advisor is turned off`. It does not say when each one appears.

What the deprecation does not cover. The notice is about the advisor in Claude Code. The Claude Platform has an advisor tool of its own for applications that call it directly. Anthropic's cost guide, read 2026-12-24, still describes that tool, as "a beta feature". No page read says that it is deprecated. This plugin has no pick that uses it.

Why little is lost. The measurements never made a strong case for the advisor. Anthropic's cost guide (read 2026-11-12 and again 2026-11-19) reports figures for the 5.5 models through the Claude Platform's advisor tool, not through Claude Code. There, Sonnet 5.5 at high did not consult an Opus 5.5 advisor on any of 20 coding problems, and Opus 5.5 at high with a Fable 5.1 advisor gained 1.7 points for about 2.1 times the cost. Anthropic's summary: "An advisor can help only when the executor consults it." No figures for an advisor with either 5.6 model were found. The figures are in `evidence.md`, section 5.

Older notes, kept so that the pointers from sections 5 and 11 still lead somewhere. They matter only to a session that still has the advisor on.

- Where it worked. On the Anthropic API, on Claude Platform on AWS and on Claude Models on Google Cloud (Anthropic managed), the last two from 2.1.300. Not on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. The page still says so.
- The advisor had to rank at or above the main model, and one that ranked below was not attached. The page still has its table of accepted advisors. This file's copy of that table was removed in 3.1.0, because the plugin no longer suggests the feature.
- From 2.1.337, if the advisor's model is rejected, the request is sent again without the advisor. The changelog entry, read 2026-12-09: "Fixed conversations failing on every message when the API rejected the advisor's model; the request now retries without the advisor". So a session can run without the advisor it was set up with.
- Before 2.1.347 the cache figures could be wrong after a consultation. The changelog entry, read 2026-12-15: "Fixed `/cost` and the status line reporting a prompt cache miss that didn't happen after Claude asked the advisor (anthropics/claude-code#114031)".
- A Fable advisor bills the way Fable does on the user's plan.

## 11. Notes for cloud providers

The providers. Besides the Anthropic API, the model configuration page, read 2026-12-09, names five ways to reach Claude through a cloud: Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry. The first two names are new to this file. The documentation treats them apart from Amazon Bedrock and Google Cloud's Agent Platform, and the notes below say where they differ. This file takes Google Cloud's Agent Platform to be the service it has called Google Cloud.

Short names. On some providers the short names can point to older models, and they differ from one provider to the next. Use full model IDs, in the form the provider uses, and check which models the provider offers. The same page calls model IDs on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry "provider-specific". Its table of what each short name resolves to, as read on 2026-12-21, from Claude Code 2.1.354:

| Provider | `opus` | `sonnet` | `haiku` |
| --- | --- | --- | --- |
| Anthropic API | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
| Claude Platform on AWS | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Claude Models on Google Cloud (Anthropic managed) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Amazon Bedrock, including Mantle | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Google Cloud's Agent Platform, Microsoft Foundry | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Claude apps gateway | Set by the gateway | Set by the gateway | Haiku 4.5 if the gateway offers it |

- The table as read on 2026-12-09, before the 5.6 models, had `opus` as Opus 5.5 on every provider, and `sonnet` as Sonnet 5.5 on the Anthropic API, Claude Models on Google Cloud (Anthropic managed), Google Cloud's Agent Platform and Microsoft Foundry, Sonnet 4.6 on Claude Platform on AWS, Sonnet 4.5 on Amazon Bedrock and Sonnet 5 on Mantle alone.
- The table is the rule, and the page and the changelog give exceptions to it. Check with `/model` what a short name gives.
  - Amazon Bedrock's Mantle endpoint. The changelog for 2.1.354: "Opus 5.6 and Sonnet 5.6 aren't available yet on Amazon Bedrock's Mantle endpoint (`bedrock-mantle`)". The page says a short name can give an earlier version on Amazon Bedrock when "you use Mantle, or your region keeps an older version".
  - Some Amazon Bedrock regions. The changelog: "Changed Amazon Bedrock to stay on an older Opus and Sonnet in the EU, Japan and Australia while they have no 5.6 profile". The page's version history says those regions "can keep Opus 5.5 and Sonnet 4.5".
  - Where the account has no quota for the new models. The changelog: "Changed Opus and Sonnet to 5.6 on Google Cloud's Agent Platform and most Bedrock regions. With no quota, requests fail or hang: set `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL`".
  - A full model ID can change region on Amazon Bedrock. The changelog: "On Amazon Bedrock, a full model ID such as `claude-opus-5-6` can go to the `global.` profile if your region has none; to stay in your region, map it to a regional profile in `modelOverrides`". This matters to an agent file that names `claude-opus-5-6` where data must stay in one region.
  - A Claude apps gateway stays on the 5.5 models. The changelog: "Changed the Claude apps gateway to stay on the 5.5 models: `auto_include_builtin_models` leaves out Opus 5.6 and Sonnet 5.6, which are refused until an admin lists them under `models`".
  - Where the account lacks the new model. The changelog: "Changed Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Amazon Bedrock (Mantle) to switch to an older Opus or Sonnet when your account lacks the new one".
  - Skills and commands. The changelog: "Changed skills and commands with `model: opus`, `sonnet` or `haiku` on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry to use the session's version of that family". The entry names skills and commands, not agent files.
- `haiku` is Haiku 4.5 on every provider other than the Anthropic API.
- From 2.1.339 Haiku 5.5 can be chosen in `/model` on three providers. The changelog entry, read 2026-12-09: "Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry". Vertex is the changelog's word, and this file takes it to mean Google Cloud's Agent Platform. The entry does not say that the `haiku` short name moved. The table, read on 2026-12-09 and again on 2026-12-21, still shows Haiku 4.5. Check with `/model` what `haiku` gives.
- Mantle. On 2026-12-09 the table had a row of its own for it, "Mantle alone". On 2026-12-21 the row reads "Amazon Bedrock, including Mantle" and links to the part of the documentation's Amazon Bedrock page on the Mantle endpoint. The changelog calls it Bedrock Mantle.
- When the `sonnet` and Foundry short names changed before the 5.6 models. Version 2.1.354 overtook these, and they are kept as history. The Claude Code changelog, read 2026-12-02, says of 2.1.332:
  - "Changed the `sonnet` model alias on Google Cloud's Agent Platform and Microsoft Foundry to Sonnet 5.5, and Foundry's `opus` alias to Opus 5.5; `sonnet` on Amazon Bedrock stays at Sonnet 4.5". An alias is what this file calls a short name.
  - "Fixed the `sonnet` alias on Bedrock Mantle resolving to Haiku 4.5: it now means Sonnet 5, not Sonnet 5.5, and an account without Sonnet 5 gets an error, so enable it first".
  - "Changed the default model on Microsoft Foundry to Sonnet 5.5: deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed".
- `sonnet` on Amazon Bedrock. Before 2.1.354 it pointed to Sonnet 4.5, a deprecated model. Anthropic's model deprecations page, https://platform.claude.com/docs/en/about-claude/model-deprecations, read 2026-12-02, says of Sonnet 4.5: "This model was retired on Anthropic-operated platforms on November 30, 2026. It is available as a deprecated model on Amazon Bedrock (`bedrock-runtime`)." From 2.1.354 the changelog, read 2026-12-21, says: "Changed `sonnet` and `opusplan` to Sonnet 5.6 in most Bedrock regions (was 4.5) and on Claude Platform on AWS (was 4.6), which turns the to-do list off; `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` keeps it". In the regions that keep an older version, `sonnet` can still be Sonnet 4.5. It is one more reason not to rely on the short name there.

Other differences:

- The default model, from 2.1.354, is Opus 5.6 on Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Google Cloud's Agent Platform, and Sonnet 5.6 on Microsoft Foundry. On Amazon Bedrock it is Opus 5.6, "or an earlier Opus on Mantle or where your region keeps an older version". Through a Claude apps gateway it is the version the gateway sets (model configuration documentation, read 2026-12-21). The changelog on Foundry: "Changed the default model on Microsoft Foundry to Sonnet 5.6. Deploy `claude-sonnet-5-6`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed". Up to 2.1.353 these defaults were Opus 5.5 and, on Foundry, Sonnet 5.5.
- Zero data retention on a cloud provider. Opus 5.6 requires data retention there as well, unless the account or project is confirmed for zero data retention with it. Help article 15425996, read 2026-12-21, says that otherwise "requests to Claude Opus 5.6 return an error until you turn on data retention in Amazon Bedrock or data sharing in Google Cloud", and: "To keep data retention off, use Claude Opus 5.5 instead."
- The advisor is deprecated (section 10). It was never available on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. On Claude Platform on AWS and on Claude Models on Google Cloud (Anthropic managed), where it has been available from 2.1.300, it turns off on 2027-01-20 UTC with Claude Code 2.1.353 or later (advisor documentation, read 2026-12-24).
- With a Fable main session, the built-in `Explore` stays on Fable on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS (section 6). So replacing `Explore` matters more there.
- On Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry, the fallback after a safety flag works only when Claude Code can identify each model involved from the deployment's model IDs. Where it cannot, the flagged request ends with a refusal (model configuration documentation, read 2026-12-09. Section 9 has the rest).
- Changing effort and the prompt cache on Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway. Before 2.1.347 a change breaks the cache. From 2.1.347 it is kept on the current models. The changelog said so from 2026-12-15, and the prompt caching page, which still said the opposite on 2026-12-17, agreed when it was read on 2026-12-21. Neither names Microsoft Foundry, so set the effort at the start of the session there. The quotes and how to check are in `plans-and-costs.md`, section 5. Not tested. Versions of this file before 2.1.4 said only that changing effort breaks the cache on Amazon Bedrock and Google Cloud, and version 2.1.4 recorded the two sources as disagreeing.
- `ultrathink` on those three. By the same changelog entry it runs its turn at xhigh with newer models from 2.1.347, and from 2026-12-21 the documentation agrees (section 9).
- One more header on those three, from 2.1.347. The changelog entry, read 2026-12-15: "Changed Bedrock, Google Cloud and Claude apps gateway requests to carry one more beta header. If a proxy refuses it, let it through, or drop them all with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`". The entry does not say what the header is for. Setting that variable is one of the conditions under which the prompt caching page says an effort change breaks the cache.
  - A fix in 2.1.348 that appears to concern this header. The changelog entry, read 2026-12-17: "Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)". The entry says the failure began in 2.1.347. It does not name the header or say whether the variable is still needed. So behind a gateway or proxy that refuses beta headers, use 2.1.348 or later and not 2.1.347. On Amazon Bedrock and Google Cloud's Agent Platform use 2.1.349 or later, because 2.1.348 has a failure of its own there (section 5).
- `/model` on providers, fixed in 2.1.345. The changelog entry, read 2026-12-15: "Fixed `/model` on Bedrock, Vertex and Foundry leaving you on a model that your account can't use, and hiding other versions of the model you're on".
- Behind a gateway, three fixes from the changelog, read 2026-12-15. They bear on the model, the cache and the effort of a session that runs through one.
  - 2.1.345: "Fixed resumed conversations behind an `ANTHROPIC_BASE_URL` gateway switching to another model ID, which could make your next message fail".
  - 2.1.346: "Fixed earlier thinking and the prompt cache being lost when you resume a conversation behind a gateway that has its own names for models".
  - 2.1.347: "Fixed every turn failing after `/effort` or a compaction behind a gateway that drops or rewrites effort settings, and turns failing behind LiteLLM when it falls back to an older model". LiteLLM is a gateway product from a third party.
- Behind a gateway, step-downs and new defaults from 2.1.352. The changelog entries, read 2026-12-17:
  - "Fixed the Default, `opus` and `sonnet` models failing every turn when an `ANTHROPIC_BASE_URL` gateway refuses the newest model; turns now move to the previous one". So behind such a gateway the default model and those two short names can run on the model before the newest, without an error. The entry does not name `haiku` or `fable`.
  - "Fixed Claude apps gateway sessions defaulting to Opus 4.7 and Sonnet 4.6 instead of the newest Opus and Sonnet that the gateway offers", and "Updated Claude apps gateway defaults: to stay on an older Opus or Sonnet, set `ANTHROPIC_DEFAULT_OPUS_MODEL` or `ANTHROPIC_DEFAULT_SONNET_MODEL`". So the default model of a session through a Claude apps gateway can change when Claude Code is updated to this version.
  - "Improved `/model` behind a Claude apps gateway: it now shows the Opus, Sonnet and Haiku versions that the gateway offers".
  - So behind a gateway, check which model ran from the transcript (section 8) and do not go by the name that was asked for. Not tested.
- Fast mode for Opus 5.6 on two providers, from 2.1.354. The changelog entry, read 2026-12-21: "Added fast mode for Opus 5.6 on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed)". On the Anthropic API it is not generally available for Opus 5.6 (`plans-and-costs.md`, section 4).
- Fast mode on one more provider, from 2.1.352. The changelog entry, read 2026-12-17: "Added fast mode (`/fast`) on Claude Models on Google Cloud (Anthropic managed), except in Claude Desktop, for Opus 5.5 and the newest Fable; it falls back to standard speed if refused". The advice does not change: keep fast mode off for agent work. What turning it on or off does to the prompt cache is in `plans-and-costs.md`, section 5.
- After some errors, optional features are turned off until `/clear`, from 2.1.347. The changelog entry, read 2026-12-15: "Changed recovery from unexplained 400 errors behind gateways and on Bedrock, Vertex and Foundry: Claude Code retries once, then turns off optional API features until `/clear`". The entry does not say which features, or what this does to the prompt cache.
- A saved Fable 5.1 choice stays on `claude-fable-5-1` there.
- Billing is per token, so cost per task is what matters, and the cache lifetime is five minutes.
