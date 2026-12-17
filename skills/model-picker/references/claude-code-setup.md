# Setting models and effort in Claude Code

Last reviewed 2026-12-17 against the Claude Code changelog, three pages of the Claude Code documentation (model configuration, subagents and prompt caching) and, for the first time, three of Anthropic's help articles on why Claude switches models. The advisor page was last read on 2026-12-15, in part. The four documentation pages could not be read on 2026-12-02 and could be read again on 2026-12-09. The notes below say what was read from each source and when. Version numbers below are the minimum Claude Code version for that feature.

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

A fact from those four pages that carries none of the dates 2026-12-09, 2026-12-15 and 2026-12-17 below was not rechecked on those days. It keeps the date beside it or in the older notes.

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

Three more, found on 2026-12-15 in the raw text of the model configuration and prompt caching pages. Version 2.1.347 was published one day before they were read, and 2.1.345 five days before. All three still stood when the pages were read again on 2026-12-17.

- The prompt caching page says changing effort breaks the cache on Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway. The changelog's entry for 2.1.347 says that with newer models it is kept (section 11).
- The model configuration page says `ultrathink` cannot raise a turn on those three. The same changelog entry says it now runs its turn at xhigh there (section 9).
- The model configuration page describes the fallback after a safety flag for two kinds of content, and the word cryptanalysis is not in its text. The changelog's entry for 2.1.345 adds a switch for that third kind. Two of Anthropic's help articles, read 2026-12-17, describe it, and three describe two more kinds (section 9).

One more, found on 2026-12-17. The subagents page and the environment variables page give the default limit on subagents running at once as "at least 20". The changelog's entry for 2.1.349 gives it as 64, or 32 on a machine with little memory (section 4). Version 2.1.349 was published one day before the pages were read.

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
10. The advisor
11. Notes for cloud providers

## 1. The short version

- Set both the model and the effort in an agent file, using the full model ID. Short names such as `opus` move to a new version with each release, sometimes late, so a full ID is the only way to know what will run.
- Always set the effort. An agent on a different model from the main session does not take the session's effort level. From 2.1.317 it runs at that model's saved effort level or its default, which may not be the level the pick calls for.
- When an agent file sets them, do not pass a model or an effort on the call that starts the agent. Both override the file, and the model argument accepts only short names.
- Check for settings that override every agent before trusting the files.
- Prove what ran from the transcript, not from what the agent says about itself.

## 2. Setup procedure

Follow these steps when the user asks to set up or fix agent models.

1. **Choose the profile** (Included, Fable or Opus) as in the main skill file. Ask if it is not clear, because writing Fable into agent files on a plan or seat that does not include Fable bills to usage credits. In an interactive session Claude Code can ask first. Through `claude -p` it never asks, and in an application built on the Agent SDK it depends on the application (section 9).
2. **Choose where the files go.** Ask the user.
   - `.claude/agents/` in the project: applies to this project and is shared with everyone who works in it.
   - `~/.claude/agents/` in the user's home folder: applies to all their projects.
3. **Look before writing.** List any agent files already there, with the `name:` each one declares. Two files that declare the same name compete (section 4). Never overwrite one without showing the user the difference and getting a yes. If an existing agent already does a role well, only adjust its `model:` and `effort:` lines.
4. **Check for overrides** (section 5). Report any that are set and what they do. Do not change the user's settings without asking.
5. **Copy the templates** the user wants from `assets/agent-templates/` into the chosen folder. The files ship with picks that never bill Fable to usage credits. For the Fable profile (case 2), upgrade both builder files as shown in section 3. For the Included profile (case 1), upgrade `builder-critical.md` only. For the Opus profile (case 3), change nothing. Adjust the body text to the project if the user wants, and keep it short.
6. **Tell the user when it takes effect** (section 7). A new agents folder needs a restart.
7. **Verify** (section 8). Start one trivial task on each new agent and read the model and effort from its transcript. Report what ran, not what was configured.

The user does not need every template. A project with no multi-agent build may only want `Explore` and `general-purpose`, so that quick searches stop running on the session's expensive model.

## 3. The agent templates

In `assets/agent-templates/`:

| File | Agent name | Opus profile (as shipped) | Included profile | Fable profile | Role |
| --- | --- | --- | --- | --- | --- |
| `builder-critical.md` | `builder-critical` | `claude-opus-5-5`, xhigh | `claude-fable-5-2`, xhigh | `claude-fable-5-2`, xhigh | Work where a silent wrong answer would be costly |
| `builder.md` | `builder` | `claude-opus-5-5`, high | same | `claude-fable-5-2`, medium | Every other substantial piece of building |
| `auditor.md` | `auditor` | `claude-opus-5-5`, xhigh | same | same | Fresh review of `builder-critical` work. Read-only |
| `reviewer.md` | `reviewer` | `claude-opus-5-5`, high | same | same | Fresh review of `builder` work. Read-only |
| `general-purpose.md` | `general-purpose` | `claude-sonnet-5-5`, medium | same | same | One fully specified change, or sifting a log. Replaces the built-in |
| `researcher.md` | `researcher` | `claude-sonnet-5-5`, high | same | same | Sourced findings from files and the web |
| `summarizer.md` | `summarizer` | `claude-haiku-5-5`, medium | same | same | Summarize, classify, extract |
| `Explore.md` | `Explore` | `claude-haiku-5-5`, low | same | same | Read-only search. Replaces the built-in |

The templates ship with the Opus profile, whose picks never bill Fable to usage credits on any plan. The reason is that a file copied by hand on Pro could otherwise bill Fable to usage credits, and through `claude -p` it would do so without asking. For the Fable profile, edit `builder-critical.md` and `builder.md`. For the Included profile, edit only `builder-critical.md`. For the Opus profile, edit nothing. The comments at the top of the two files give the settings.

On the Included profile, when `builder` on `claude-opus-5-5` at high falls short, follow the order in the main skill file. If it skipped checks or stopped early, raise effort to xhigh. If it had the context, clearly tried and was still wrong, move to `claude-fable-5-2` at high.

On the Opus profile, and for `builder` work on the Included profile, the reviewer and the author are the same model. A fresh agent still helps, because it never saw the work being written, but it shares the author's blind spots. Lean harder on tests.

The session that coordinates the agents is not an agent file. Set it with `/model` and `/effort` (section 9). The pick is Opus 5.5 at high.

## 4. How an agent's model and effort are decided

Model, first match wins (2.1.251 or later):

1. A model passed on the call that starts the agent. Only short names are accepted there.
2. The `model:` line in the agent file. `inherit` means the main session's model.
3. The `CLAUDE_CODE_SUBAGENT_MODEL` environment variable.
4. The main session's model.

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

- What a saved effort level is. Claude Code saves a level for each model, under the `modelSettings` key in the user settings file, when one is confirmed with `/effort` or in the `/model` picker (model configuration documentation, read 2026-11-12 and again 2026-12-09). The changelog does not define "its default". The documentation gives medium as the Claude Code default for Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 (read 2026-12-09).
- So an agent file with no `effort:` line can run at a level the user once saved for that model in another session, at the level of the agent that started it, or at a level a skill set for that turn. Do not rely on any of these. The documentation's advice still holds: "To pick a subagent's level, set `effort` in its definition." Set `effort` in the file and verify from the transcript (section 8).
- Partly answered on 2026-12-09: where `CLAUDE_CODE_SUBAGENT_EFFORT` sits. Earlier versions of this file guessed that it came last. By the page's order it applies to an agent on the session's own model and comes before the session's level. It is also listed before the case of an agent on another model. The page does not mention the saved level, and the changelog does not give the variable's place. So its order against a model's saved level rests on reading the two sources together, and no single source states it. Not tested.
- The page's order does not cover forks, forked skills or teammates.
- Versions of this file before 2.0.0 said an agent with no effort of its own takes the session's level. That holds only for an agent on the session's own model. Before 2.1.317 the documentation did not say which level an agent on another model ran at.
- If a model does not support a level, Claude Code uses the highest supported level at or below it.

Agents started by other agents use their own agent file's model and effort (observed).

Two limits apply to a multi-agent build (subagents documentation, read 2026-11-12 and again 2026-12-09).

- How many can run at once. From 2.1.349 the default limit is 64, or 32 on a machine with 4 GB of memory or less. Before 2.1.349 it was 20. The changelog entry, read 2026-12-17: "Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less; set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another". The page, read 2026-12-09 and again 2026-12-17, says "By default, at least 20 subagents can run at once in a session", which fits both figures and gives neither. Versions of this file before 2.1.5 said only "20 or more", and versions before 2.1.3 said "at most 20". At the limit, starting another fails until the number running drops below it. The `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` environment variable sets the limit to any positive whole number (2.1.217). Sessions with ultracode on are exempt. Ultracode is a Claude Code setting that turns on a workflow mode that starts more agents (section 5).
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
| `fastMode` | Runs at about double the price |
| `ultracode` | Turns on a workflow mode that starts more agents |
| `advisorModel` | Adds a second model that agents inherit (section 10) |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` and the matching Sonnet, Haiku and Fable variables | Change what the short names mean |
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

So where agent files pin models, 2.1.330 or later is advised. That is unchanged at the 2026-12-17 review. Before 2.1.2 of this plugin the advice was 2.1.327. Version 2.1.330 has every fix above that changes which model, effort or agent file an agent runs on in a terminal. The later fixes are narrower:

- With a permission rule on subagent models, 2.1.331.
- Where hooks or shell commands read the effort level, 2.1.333.
- With a subagent model set in a project's settings and work done in Claude Desktop's Code tab, 2.1.335.
- In an agent team whose teammates have their own effort level, 2.1.337.
- Where an organization caps effort at low or medium, 2.1.346.
- Where an agent saves its result as a Markdown file whose name starts with report, summary, findings or analysis, 2.1.347.
- On Amazon Bedrock, Google Cloud or a Claude apps gateway, for an effort change that keeps the prompt cache by the changelog's account, which the documentation contradicts, 2.1.347 (section 11).
- With agent files in the user's home folder, 2.1.348. With agents in folders listed in `permissions.additionalDirectories`, 2.1.349.
- Behind a gateway or cloud proxy that refuses a new beta header, 2.1.348, which fixes a failure that began in 2.1.347 (section 11). On Amazon Bedrock and Google Cloud's Agent Platform, 2.1.349, because 2.1.348 has a failure of its own there.
- Behind a gateway that refuses the newest model, or with `claude --agent` where the model that the agent's short name points to is not available, 2.1.352. Before that version these fail. From it they run on an older model, so check the transcript (above and section 11).

Someone affected only by the first plan-mode fix needs 2.1.325.

## 6. The built-in helper agents

Claude Code has built-in agents that it uses without being asked. By default they follow the session, so a quick search in an expensive session is expensive.

| Built-in | Model by default |
| --- | --- |
| `Explore` | The main session's model, except when that model is Fable. Then it depends on how the user connects (below) |
| `Plan` | The main session's model |
| `general-purpose` | `CLAUDE_CODE_SUBAGENT_MODEL` if set, otherwise the main session's model |

`Explore` when the main session runs Fable (subagents documentation, read 2026-12-09 and checked a second time that day). Earlier versions of this file gave only the subscription case.

- With a Claude subscription, an Anthropic Console account, or an LLM gateway reached through `ANTHROPIC_BASE_URL`, `Explore` runs on the Opus model that the `opus` short name resolves to. LLM gateway is the documentation's term. LLM stands for large language model.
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

Do not go by the header either on older versions. Before 2.1.323 the fullscreen header could name the session's effort level for a subagent on another model, a level that subagent does not use (changelog).

The same goes for hooks and shell commands on older versions. Before 2.1.333 a subagent could report the main conversation's effort level to them after a model fallback (changelog, read 2026-12-02).

And for the spinner in an agent team. Before 2.1.337 an in-process teammate's spinner could show the lead's effort when the teammate had its own level (changelog, read 2026-12-09).

From 2.1.345 hooks are told the model. The changelog entry, read 2026-12-15: "Added `model` and `context_window.context_window_size` to what tool, permission and Stop hooks receive".

If the transcript shows a model or an effort that the agent file did not set, look for an override in section 5. From 2.1.340 that includes `lockedEffortLevel` in managed settings. A fallback is another cause. After a safety flag or a failed request, an agent can finish on a different model from the one its file names (section 9). A model that the account cannot use is a third. The model configuration page, in its section "When a model is not available to your account", read 2026-12-17, says Claude Code can retry the request on another model when the Anthropic API, Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry refuses the model. The notice reads `Switched to <fallback> because <model> is not available`. To make the request fail instead, set `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1` and remove any fallback chain (2.1.285, by the environment variables page, read the same day). Version 2.1.352 adds step-downs for `claude --agent` and behind a gateway (sections 5 and 11). Whether the variable covers those is not stated. The page describes it for the session's model and does not mention agents. On Amazon Bedrock and Google Cloud's Agent Platform, Claude Code still falls back during its startup model checks.

Transcripts are deleted after 30 days by default.

`claude plugin validate <folder>` and `claude --debug` report agent files that were skipped because of a missing name or front matter that does not parse.

## 9. The main session

- `/model <name>` sets the model. `/effort <level>` sets the effort. Do both at the start of a session, because a later model switch rereads the whole conversation at full price.
- The `model` and `effortLevel` settings set defaults. `effortLevel` accepts low, medium, high and xhigh, not max. Max applies to the current session only.
- Claude Code saves an effort level for each model, under `modelSettings` in the user settings file. A top-level `effortLevel` in the user settings file does not apply to Opus 5.5 or to models released after it. Those start at their own default until a level is chosen for them with `/effort` or the `/model` picker. A top-level `effortLevel` in project, local or managed settings applies to every model (model configuration documentation, read 2026-11-12).
  - One exception to starting at the default, from 2.1.332. When the model is switched from the Claude mobile app or claude.ai and no effort level is saved for the new model, the level saved for the previous model is kept. The changelog entry, read 2026-12-02: "Changed model switches from the Claude mobile app or claude.ai to keep the effort level you saved for the previous model when none is saved for the new one". So after a switch made from one of those apps, the new model may not start at its own default. Check with `/effort`.
- `ultrathink`, a way to raise effort for one turn. It is not new, and this file had not recorded it. Typed in a prompt, the word asks for deeper reasoning on that turn "without changing your session effort setting". In the terminal prompt (2.1.311), in VS Code's chat box and in a local session in the desktop app's Code tab (both 2.1.316) it also runs that turn at xhigh, on Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2 and Fable 5.1. By the page's troubleshooting list, the word cannot raise a turn while `CLAUDE_CODE_EFFORT_LEVEL` or an effort cap is below xhigh. Setting `CLAUDE_CODE_DISABLE_ULTRATHINK` to `1` turns the word off (2.1.316). Source: model configuration documentation, read as raw text 2026-12-15. The changelog's entry for 2.1.311, read the same day, gives the same level for the terminal "on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 through Anthropic's API".
  - On Amazon Bedrock, Google Cloud and a Claude apps gateway the two sources disagree. The page says the word cannot raise a turn there, and still said so on 2026-12-17. The changelog's entry for 2.1.347 says that with newer models it "runs its turn at xhigh" (section 11).
  - It is for the person typing. It does not replace the `effort:` line in an agent file. Neither source says what the word does in an agent file or in the prompt that starts an agent, or whether a turn raised this way counts as "a level set only for the current turn" in the order in section 4. The page still did not say on 2026-12-17. Not tested.
- Defaults (model configuration documentation, read 2026-12-09). Opus 5.5 is the default model on Pro, Max, Ultra, Team and Enterprise plans and on the Anthropic API. Earlier versions of this file left out Ultra and the Anthropic API. The defaults on other providers are in section 11. In the page's words, "Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 default to `medium`" effort. No Fable model is the default on any plan or provider.
- Do not put a `model:` line in the front matter of a skill used in the middle of a long session. It switches models for that turn and breaks the cache. Hand the work to an agent instead.
  - From 2.1.330 the switch reaches less far. The changelog entry, read 2026-12-02: "Changed skills that Claude runs with a `model` setting, other than `context: fork` skills, to leave subagents, forks, compaction and `/recap` on the session's model". So when Claude runs such a skill, other than a `context: fork` skill, subagents, forks, compaction and the `/recap` command stay on the session's model and do not move to the skill's. Whether this covers a skill the user starts by typing its name is not stated.
  - The entry does not say that the turn itself stops switching, so the advice above stands.
  - The entry excepts skills whose front matter sets `context: fork`. That setting was not looked up at this review.
- Minimum versions: Fable 5.2 needs 2.1.321 (changelog and help article 15424964, read 2026-11-19 and again 2026-12-02, and the model configuration documentation, read 2026-12-09). Fable 5.1 needs 2.1.257 by the documentation, which still said so on 2026-12-09, and 2.1.255 by help article 15424964, as read on 2026-11-19. Opus 5.5 needs 2.1.280, Sonnet 5.5 needs 2.1.284, and Haiku 5.5, including as the `haiku` short name, needs 2.1.293. The documentation gave the same three versions on 2026-12-09. If `claude-fable-5-2` is not accepted, update Claude Code. Before 2.1.345 an install on Node.js 18 or 20 could leave a version older than all of these minimums, so check `claude --version`. The changelog entry, read 2026-12-15: "Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June: unless you pin a version, you now get the current one".
- Short names from 2.1.321 (model configuration documentation, read 2026-12-09). Unless the `ANTHROPIC_DEFAULT_FABLE_MODEL` variable is set, "the `fable` alias resolves to Fable 5 in Claude apps gateway sessions and to Fable 5.2 everywhere else". An alias is what this file calls a short name. Claude apps gateway is the documentation's term. In such a session the page says to choose Fable 5.2 with `/model claude-fable-5-2`. `best` resolves to the same model as `opus`. What `opus`, `sonnet` and `haiku` resolve to on other providers is in section 11.
- A saved Fable 5.1 choice moves to the `fable` short name, and so to Fable 5.2, on Pro, Max and Ultra the first time 2.1.321 or later runs. Team and Enterprise accounts wait on their organization's settings. Console accounts, third-party providers, and project, local or managed settings keep `claude-fable-5-1`. To go back, run `/model claude-fable-5-1` (documentation and changelog, read 2026-11-12. The documentation said the same on 2026-12-09).
- Where Fable bills to usage credits, the `/model` picker shows "Requires usage credits" on the Fable row. Where an organization cannot use Fable at all, "for example under zero data retention", the row stays grayed out with a note (model configuration documentation, read 2026-12-17). Not every zero data retention arrangement rules Fable out. Which plans, seats and arrangements this applies to is in `plans-and-costs.md`, section 3.
- From 2.1.336 the `/model` picker leaves out retired models, except the one in use. The changelog entry, read 2026-12-09: "Changed `/model` to leave out retired models, except the one in use".
- Before 2.1.341 the agents view could forget the `/model`, `/effort` and `/fast` choices for new sessions after an update. The changelog entry, read 2026-12-09: "Fixed the agents view forgetting your `/model`, `/effort` and `/fast` choices for new sessions after an update". Agents view is the changelog's term, and the entry does not explain it.
- Before 2.1.345 `/model` could show and run the wrong default model for an Enterprise member. The changelog entry, read 2026-12-15: "Fixed `/model` showing and running the wrong default model for Enterprise members who had saved a model, when their admin had set a default". The entry does not say which model ran.
- Before 2.1.347, in VS Code, `/model` could name a model that prompts were not going to. The changelog entry, read 2026-12-15: "[VSCode] Fixed `/model` saying that it switched back to the session's first model while prompts kept going to another". So on older versions, what `/model` says in VS Code is not proof of what ran.
- In an interactive session Claude Code can show a consent prompt before Fable bills to usage credits. Through `claude -p`, which runs one prompt without an interactive session, it never asks. It bills Fable to usage credits where the plan needs them. In an application built on the Agent SDK, whether the prompt appears is up to that application. If it does not show the prompt, the same applies.
- Fallback after a safety flag. It is not limited to Fable. The model configuration page, read 2026-12-09 and checked a second time that day, says: "Fable models, Opus 5.5, Sonnet 5.5, and Opus 5 run with safety classifiers, which most often flag cybersecurity and biology content." Versions of this file before 2.1.3 described the fallback only for Fable models. It is not known whether the page changed or the earlier reading missed this. The page could not be read on 2026-12-02. This part of the page was read again as raw text on 2026-12-15 and 2026-12-17 and said the same. What happens to a flagged request, by that page:
  - On a Fable model or Opus 5.5, a request flagged for biology is run again on Opus 5, and one flagged for cybersecurity is run again on Opus 4.8.
  - On Sonnet 5.5, a request flagged for cybersecurity is run again on Sonnet 5. One flagged for biology ends with a refusal, "because Sonnet 5.5 has no biology fallback model".
  - On Opus 5, a request flagged for cybersecurity is run again on Opus 4.8. One flagged for biology ends with a refusal.
  - The quoted list does not name Haiku 5.5.
  - Three more kinds of flag, from Anthropic's help articles and not from the page. The articles, read 2026-12-17, are one each for Fable models, https://support.claude.com/en/articles/15363606, for Opus 5 and Opus 5.5, https://support.claude.com/en/articles/16049681, and for Sonnet 5.5, https://support.claude.com/en/articles/17161993. Each lists Claude Code among the places where automatic switching "works the same way". Versions of this file before 2.1.5 called the changelog the only source for the cryptanalysis switch. That was wrong, and the other two kinds were missing.
    - Cryptanalysis, the breaking of codes and ciphers. Fable 5.2 falls back to Fable 5.1, and Opus 5.5 to Opus 5. The Fable article marks the category "Fable 5.2 only" and says: "Cryptanalysis requests on Fable 5.2 fall back to Fable 5.1." The Opus article marks it "Opus 5.5 only, falls back to Opus 5". The Sonnet 5.5 article has no such category. The Claude Code changelog's entry for 2.1.345, read 2026-12-15, says the same: "Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5".
    - Frontier LLM development. LLM stands for large language model. The Fable article describes it as a "narrow set of frontier LLM development tasks, such as distributed training infrastructure, ML accelerator design, and kernel development for certain non-standard chips". ML stands for machine learning. Fable models and Opus 5.5 fall back to Opus 5, and Sonnet 5.5 falls back to Sonnet 5. Opus 5 does not fall back on it.
    - Distillation, which the Opus and Sonnet articles describe as "attempts to extract the model's internal reasoning". It is blocked with no fallback on Fable models, Opus 5, Opus 5.5 and Sonnet 5.5. By those two articles, asking Claude to explain its reasoning is not affected.
    - None of the three articles names Haiku 5.5.
    - The articles say the model picker stays on the fallback model after a switch. They also say automatic switching can be turned off, and that a flagged request then pauses the conversation instead of switching models. Both agree with the lines below. The page's raw text, read 2026-12-17, still gives its fallback models for "those two categories" and has none of the words cryptanalysis, frontier or distillation. So it is not stated whether the lines below on the effort level, `availableModels` and subagents hold for these kinds of flag. Not tested.
    - A fallback can go to a model with a higher price per token. Fable 5.1 is $10 input and $50 output per million tokens against $8 and $40 for Fable 5.2. Opus 5 is $5 and $25 against $4 and $20 for Opus 5.5 (Anthropic's pricing page, read 2026-12-15 and 2026-12-17. The figures are in `plans-and-costs.md`, section 1). What a flagged request is billed, and the credit for the fallback request, are in `plans-and-costs.md`, section 5.
  - "After a fallback, the session continues on the fallback model. To return to your original model, run `/model`." That is a model switch, so it breaks the prompt cache (`plans-and-costs.md`, section 5).
  - The effort level carries over. "When Claude Code switches your session to the fallback model, it keeps the effort level the flagged request ran at." One exception, by the same page, read 2026-12-15: where the flagged turn was raised with `ultrathink` or by a skill's `effort`, "that level applies to that turn. Later turns run at the level the effort resolution order gives the fallback model."
  - "The fallback model is checked against `availableModels`. When it is blocked, no fallback occurs." The request then ends with the refusal and the session's model is unchanged.
  - "Category-based fallback requires Claude Code v2.1.219 or later."
  - A user can choose to be asked before each switch, in `/config` or by setting `switchModelsOnFlag` to `false`.
  - In a subagent Claude Code does not stop to ask. By default, where a fallback model is available, the subagent's flagged request is run again on it, and the main session's model is unchanged. Where the user has chosen to be asked each time, the subagent fails instead. So an agent whose file names Opus 5.5 can finish on Opus 5 or Opus 4.8. The transcript shows it (section 8).
  - On Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry, Claude Code resolves the fallback models "through your deployment's model IDs" (section 11).
  - What this means for a pick. On work that touches security or biology material, a session or an agent can move from the picked model to an older one. The same holds for code-breaking material, where a Fable 5.2 session can finish on Fable 5.1 and an Opus 5.5 session on Opus 5, and for the narrow set of work on building large language models described above, where a Fable or Opus 5.5 session can finish on Opus 5 and a Sonnet 5.5 session on Sonnet 5. The plugin does not cover Opus 5, Opus 4.8 or Sonnet 5 and has no evidence tables for them. Their list prices, and Fable 5.1's, are in `plans-and-costs.md`, section 1, and an older model can cost more per token than the pick it replaces. After a flagged request, check which model the session is on with `/model`. In VS Code, use 2.1.347 or later for that check, because earlier versions could name the wrong model (above).
- Fallback chains, for when a model is overloaded or unavailable (model configuration documentation, read 2026-12-09). This is separate from the fallback after a safety flag. A chain of up to three models is set for one session with the `--fallback-model` flag, for example `--fallback-model sonnet,haiku`, or kept in the `fallbackModel` setting. Claude Code tries them in order when the primary model is overloaded or unavailable, or returns another server error that cannot be retried. In the main conversation, "The switch lasts for the current turn only". A subagent whose request fails over continues on the model that accepted it. Claude Code does not confirm the chain at startup, so the notice shown at a switch is the first sign that one is set. What a switch does to the prompt cache was not read.

## 10. The advisor

The advisor lets the main model consult a second, usually stronger, model at key moments. It suits long tasks where most turns are routine but the plan decides the outcome. It is a way to get stronger judgment without running the stronger model throughout.

- Turn it on with `/advisor opus`, the `advisorModel` setting, or `--advisor` at launch. Turn it off with `/advisor off`.
- Where it works (advisor documentation, read 2026-12-09 and checked a second time that day. The page was read in part on 2026-12-15, when these lines matched). Versions of this file before 2.1.3 said it works only when signed in to Anthropic directly, not through a cloud provider. The page is more specific.
  - "The advisor tool is experimental and requires the Anthropic API, Claude Platform on AWS, or Claude Models on Google Cloud (Anthropic managed)."
  - "On Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed), it requires Claude Code v2.1.300 or later."
  - "It isn't available on Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry."
  - It is "available to both subscription and API-billed accounts."
  - Through an LLM gateway it "depends on whether the gateway forwards the request intact to the Anthropic API."
- The advisor must rank at or above the main model. A Fable 5.2 main session accepts only Fable 5.2 as its advisor (the table of accepted advisors in the advisor documentation, read 2026-12-09). The rest of this line stands as read on 2026-11-09 and 2026-11-12. A Fable 5.1 main session accepts Fable 5.2 or Fable 5.1. Sonnet 5.5 accepts Fable, Opus 5 or later, or Sonnet 5.5. Opus 5.5 accepts Fable or Opus 5 or later. Haiku 5.5 accepts Fable, recent Opus, Sonnet 5 or later, or Haiku 5.5.
- From 2.1.337, if the advisor's model is rejected, the request is sent again without the advisor. The changelog entry, read 2026-12-09: "Fixed conversations failing on every message when the API rejected the advisor's model; the request now retries without the advisor". So a session can run without the advisor it was set up with.
- Each consultation rereads the whole conversation at the advisor's price with no cache discount.
- Subagents inherit the configured advisor.
- Turning it on or off does not break the main session's cache.
- Before 2.1.347 the cache figures could be wrong after a consultation. The changelog entry, read 2026-12-15: "Fixed `/cost` and the status line reporting a prompt cache miss that didn't happen after Claude asked the advisor (anthropics/claude-code#114031)". So on older versions a reported miss after the advisor ran may not be a real one.
- A Fable advisor bills the way Fable does on the user's plan.

A possible use on the Opus profile: Sonnet 5.5 as the main model with an Opus advisor for long routine builds. Test it before relying on it, and check that the main model consults the advisor at all. Anthropic's cost guide (read 2026-11-12 and again 2026-11-19) reports figures for the current models through the Claude Platform's advisor tool, not through Claude Code. There, Sonnet 5.5 at high did not consult an Opus 5.5 advisor on any of 20 coding problems, and Opus 5.5 at high with a Fable 5.1 advisor gained 1.7 points for about 2.1 times the cost. Anthropic's summary: "An advisor can help only when the executor consults it." The figures are in `evidence.md`, section 5.

## 11. Notes for cloud providers

The providers. Besides the Anthropic API, the model configuration page, read 2026-12-09, names five ways to reach Claude through a cloud: Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry. The first two names are new to this file. The documentation treats them apart from Amazon Bedrock and Google Cloud's Agent Platform, and the notes below say where they differ. This file takes Google Cloud's Agent Platform to be the service it has called Google Cloud.

Short names. On some providers the short names point to older models, and they differ from one provider to the next. Use full model IDs, in the form the provider uses, and check which models the provider offers. The same page calls model IDs on Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry "provider-specific". Its table of what each short name resolves to, as read on 2026-12-09:

| Provider | `opus` | `sonnet` | `haiku` |
| --- | --- | --- | --- |
| Anthropic API | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
| Claude Platform on AWS | Opus 5.5 | Sonnet 4.6 | Haiku 4.5 |
| Claude Models on Google Cloud (Anthropic managed) | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |
| Amazon Bedrock | Opus 5.5 | Sonnet 4.5 | Haiku 4.5 |
| Mantle alone | Opus 5.5 | Sonnet 5 | Haiku 4.5 |
| Google Cloud's Agent Platform, Microsoft Foundry | Opus 5.5 | Sonnet 5.5 | Haiku 4.5 |

- The table answers two gaps in earlier versions of this file, which did not know what `opus` meant on Amazon Bedrock or Google Cloud, or what `haiku` meant on any provider.
  - `opus` is Opus 5.5 on every provider. The page's version history dates that to 2.1.280 on Claude Platform on AWS, Amazon Bedrock and Google Cloud's Agent Platform, and to 2.1.332 on Microsoft Foundry. It gives no version for the other two rows.
  - `haiku` is Haiku 4.5 on every provider other than the Anthropic API.
- From 2.1.339 Haiku 5.5 can be chosen in `/model` on three providers. The changelog entry, read 2026-12-09: "Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry". Vertex is the changelog's word, and this file takes it to mean Google Cloud's Agent Platform. The entry does not say that the `haiku` short name moved. The table above, read two days after that version was published, still shows Haiku 4.5. The documentation can lag the changelog, so check with `/model` what `haiku` gives.
- Mantle. The table's row reads "Mantle alone" and links to the part of the documentation's Amazon Bedrock page on the Mantle endpoint. The changelog calls it Bedrock Mantle.
- When the `sonnet` and Foundry short names changed. The Claude Code changelog, read 2026-12-02, says of 2.1.332:
  - "Changed the `sonnet` model alias on Google Cloud's Agent Platform and Microsoft Foundry to Sonnet 5.5, and Foundry's `opus` alias to Opus 5.5; `sonnet` on Amazon Bedrock stays at Sonnet 4.5". An alias is what this file calls a short name.
  - "Fixed the `sonnet` alias on Bedrock Mantle resolving to Haiku 4.5: it now means Sonnet 5, not Sonnet 5.5, and an account without Sonnet 5 gets an error, so enable it first".
  - "Changed the default model on Microsoft Foundry to Sonnet 5.5: deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed".
- `sonnet` on Amazon Bedrock points to a deprecated model. Anthropic's model deprecations page, https://platform.claude.com/docs/en/about-claude/model-deprecations, read 2026-12-02, says of Sonnet 4.5: "This model was retired on Anthropic-operated platforms on November 30, 2026. It is available as a deprecated model on Amazon Bedrock (`bedrock-runtime`)." It is one more reason not to rely on the short name there.

Other differences:

- The default model is Opus 5.5 on Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Amazon Bedrock and Google Cloud's Agent Platform, and Sonnet 5.5 on Microsoft Foundry (model configuration documentation, read 2026-12-09).
- The advisor is not available on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. It is available on Claude Platform on AWS and on Claude Models on Google Cloud (Anthropic managed) from 2.1.300 (section 10).
- With a Fable main session, the built-in `Explore` stays on Fable on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS (section 6). So replacing `Explore` matters more there.
- On Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry, the fallback after a safety flag works only when Claude Code can identify each model involved from the deployment's model IDs. Where it cannot, the flagged request ends with a refusal (model configuration documentation, read 2026-12-09. Section 9 has the rest).
- Changing effort and the prompt cache on Amazon Bedrock, Google Cloud and a Claude apps gateway. Before 2.1.347 a change breaks the cache. From 2.1.347 the changelog says that with newer models the cache is kept, and the prompt caching page, read the same day, still says it is broken. Neither the changelog entry nor the page's passage on effort names Microsoft Foundry. So set the effort at the start of the session there, on any version. If it is changed on 2.1.347 or later, check the cache figures in `/usage` instead of assuming. The quotes, the open points and how to check are in `plans-and-costs.md`, section 5. Both sources were read on 2026-12-15 and again on 2026-12-17, when they still disagreed. Not tested. Versions of this file before 2.1.4 said only that changing effort breaks the cache on Amazon Bedrock and Google Cloud.
- `ultrathink` on those three. By the same changelog entry it runs its turn at xhigh with newer models from 2.1.347. The documentation says it cannot raise a turn there (section 9).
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
- Fast mode on one more provider, from 2.1.352. The changelog entry, read 2026-12-17: "Added fast mode (`/fast`) on Claude Models on Google Cloud (Anthropic managed), except in Claude Desktop, for Opus 5.5 and the newest Fable; it falls back to standard speed if refused". The advice does not change: keep fast mode off for agent work. What turning it on or off does to the prompt cache is in `plans-and-costs.md`, section 5.
- After some errors, optional features are turned off until `/clear`, from 2.1.347. The changelog entry, read 2026-12-15: "Changed recovery from unexplained 400 errors behind gateways and on Bedrock, Vertex and Foundry: Claude Code retries once, then turns off optional API features until `/clear`". The entry does not say which features, or what this does to the prompt cache.
- A saved Fable 5.1 choice stays on `claude-fable-5-1` there.
- Billing is per token, so cost per task is what matters, and the cache lifetime is five minutes.
