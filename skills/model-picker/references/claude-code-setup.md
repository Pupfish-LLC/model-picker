# Setting models and effort in Claude Code

Last reviewed 2026-12-02 against the Claude Code changelog and help article 15424964. Four documentation pages this file draws on (model configuration, subagents, the advisor and prompt caching) could not be read that day, so nothing here was rechecked against them on 2026-12-02. The notes below explain. Version numbers below are the minimum Claude Code version for that feature.

The 2026-12-02 review. Read that day:

- The Claude Code changelog in the documentation, https://code.claude.com/docs/en/changelog, published by Anthropic. Earlier reviews read the changelog on GitHub. The newest version listed was 2.1.335. The page dates that version December 3, 2026, one day after the day it was read. The reason for the later date is not known. The versions added since the last review, with the page's dates, are 2.1.329 (November 19), 2.1.330 (November 20), 2.1.331 (November 23), 2.1.332 (November 25), 2.1.333 (November 30), 2.1.334 (December 1) and 2.1.335 (December 3). The changelog is the source for the changes from those versions in sections 4, 5, 8, 9 and 11. None of those entries mentions Fable. None changes the short names for people signed in to Anthropic directly, the effort defaults, the 2.1.321 minimum for Fable 5.2 or the agent file fields.
- Help article 15424964, https://support.claude.com/en/articles/15424964, published by Anthropic. It still gave 2.1.321 as the minimum version for Fable 5.2.

Not rechecked on 2026-12-02. The model configuration, subagents, advisor and prompt caching pages of the documentation could not be read that day. So the conflict described below is still unresolved, and it is still not known whether those pages show Fable 5.2. Every fact below that rests on them stands as last read, on the dates the notes below give. The three Fable 5.2 statements listed below as last confirmed on 2026-11-12 were not reconfirmed on 2026-12-02 either. The environment variables page keeps its 2026-11-12 date.

The 2026-11-19 review. Read that day:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, published by Anthropic. The newest version listed was 2.1.328. Publish dates from the npm registry, read the same day: 2.1.325 on 2026-11-13, 2.1.326 on 2026-11-16, 2.1.327 on 2026-11-17 and 2.1.328 on 2026-11-18. The changelog is the source for the changes in 2.1.325, 2.1.326 and 2.1.327 (sections 4 and 5).
- Help article 15424964, "Claude Fable models on your plan", https://support.claude.com/en/articles/15424964, published by Anthropic.

A conflict between sources that is not resolved. On 2026-11-19 the model configuration, subagents, advisor and prompt caching pages of the documentation, as fetched, did not show Fable 5.2. The model configuration page said `fable` resolves to Fable 5.1 and "Fable 5.1 requires Claude Code v2.1.257 or later", and its version history ended at v2.1.293. On 2026-11-12 the same page covered Fable 5.2. The fetch may have been served an older copy of the pages. That is not confirmed. No Fable 5.2 fact in this file was changed because of it. Where each one stands:

- Resting on the changelog and the help article, both read on 2026-11-19 and again on 2026-12-02: Fable 5.2 needs 2.1.321 or later. The changelog's 2.1.321 entry begins "Added Claude Fable 5.2 (`claude-fable-5-2`), now the default Fable model". The help article says "Fable 5.2 requires version 2.1.321 or later". This file takes "the default Fable model" to mean that `fable` resolves to Fable 5.2, which the documentation stated on 2026-11-12.
- Last confirmed from the documentation on 2026-11-12, and not reconfirmed on 2026-11-19: medium as the Claude Code default effort for Fable 5.2 (sections 4 and 9), the rule that a Fable 5.2 main session accepts only Fable 5.2 as its advisor (section 10), and that changing effort keeps the prompt cache on Fable 5.2 (`plans-and-costs.md`, section 5). The same holds for the details of the `fable` short name in section 9: the gateway exception and which accounts a saved Fable 5.1 choice moves on.
- Every other fact below that comes from those four pages stands as last read on 2026-11-09 or 2026-11-12. That includes the lines that say "at the review date".

Facts added at the 2026-11-12 review come from these sources, each read that day:

- The Claude Code changelog on GitHub, https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, published by Anthropic. The newest version listed was 2.1.323. It is the source for the effort an agent on another model runs at (2.1.317), the `CLAUDE_CODE_SUBAGENT_EFFORT` variable (2.1.316) and the header fix in 2.1.323.
- Subagents, https://code.claude.com/docs/en/sub-agents, and environment variables, https://code.claude.com/docs/en/env-vars: the limits on running and nested subagents.
- Model configuration, https://code.claude.com/docs/en/model-config: how effort levels are saved per model, and which plans a saved Fable 5.1 choice moves on.

Where the documentation lags the changelog. On 2026-11-12 the model configuration and subagents pages still said only that the session's effort level "doesn't apply" to an agent on another model, and the environment variables page had no entry for `CLAUDE_CODE_SUBAGENT_EFFORT`. For those two facts the changelog is the only source, and it is one line each. On that date the pages covered Fable 5.2.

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

From 2.1.330 a subagent's model fallback carries over to what that subagent starts. The changelog entry, read 2026-12-02: "Changed a subagent's model fallback to carry over: agents with no model and forks it then starts run on the fallback, and the agents they start use its Bedrock region". By that wording, once a subagent has fallen back to another model, the agents it then starts that name no model, and its forks, run on the fallback model. On Amazon Bedrock the agents they start also use the fallback's region. An agent whose file names a model is not in that wording. The entry does not say what causes a fallback, or how this ranks against `CLAUDE_CODE_SUBAGENT_MODEL`. Not tested.

Effort, first match wins:

1. The `CLAUDE_CODE_EFFORT_LEVEL` environment variable.
2. An `effort` passed on the call that starts the agent (2.1.292). It applies to subagents that are not forks. A fork is a subagent that inherits the whole conversation instead of starting fresh. Before 2.1.329 it was ignored for named teammates in an agent team (section 5).
3. The `effort:` line in the agent file. It overrides the session's effort level.
4. With none of these, the fallbacks below apply. Their order against each other is not confirmed.
   - The `CLAUDE_CODE_SUBAGENT_EFFORT` environment variable (2.1.316). In the changelog's words it sets "the effort level subagents run at when nothing else names one, instead of inheriting the session's".
   - An agent on the main conversation's model runs at the level picked in the session or set with `--effort`.
   - An agent on another model does not take the session's level. From 2.1.317 it uses "that model's saved effort level or its default, instead of the session's effort level" (changelog). The same line covers teammates in an agent team.

- What a saved effort level is. Claude Code saves a level for each model, under the `modelSettings` key in the user settings file, when one is confirmed with `/effort` or in the `/model` picker (model configuration documentation). The changelog does not define "its default". The documentation gives medium as the Claude Code default for Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 (for Fable 5.2, last confirmed on 2026-11-12, see the note at the top).
- So an agent file with no `effort:` line can run at a level the user once saved for that model in another session. Do not rely on it. The documentation's advice still holds: "To pick a subagent's level, set `effort` in its definition." Set `effort` in the file and verify from the transcript (section 8).
- Not confirmed: whether `CLAUDE_CODE_SUBAGENT_EFFORT` is used before or after the model's saved level, and whether it applies to an agent on the session's own model. The changelog's wording, "when nothing else names one", suggests it comes last. It has not been tested.
- Versions of this file before 2.0.0 said an agent with no effort of its own takes the session's level. That holds only for an agent on the session's own model. Before 2.1.317 the documentation did not say which level an agent on another model ran at.
- If a model does not support a level, Claude Code uses the highest supported level at or below it.

Agents started by other agents use their own agent file's model and effort (observed).

Two limits apply to a multi-agent build (subagents documentation, read 2026-11-12). By default at most 20 subagents can run at once in a session. Starting another fails until one finishes, and the `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` environment variable changes the number (2.1.217). Sessions with ultracode on are exempt. Ultracode is a Claude Code setting that turns on a workflow mode that starts more agents (section 5). By default a subagent can start subagents of its own, up to three layers below the main conversation. The `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` environment variable changes that, and `1` turns nesting off. There is no limit on the total number of subagents in a session.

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
| `availableModels` and related allowlist settings | A blocked model is swapped for a permitted one |
| `maxEffortLevel` (managed settings) | Caps the effort level |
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

So where agent files pin models, 2.1.330 or later is advised. At the last review it was 2.1.327. Version 2.1.330 has every fix above that changes which model, effort or agent file an agent runs on in a terminal. The later fixes are narrower:

- With a permission rule on subagent models, 2.1.331.
- Where hooks or shell commands read the effort level, 2.1.333.
- With a subagent model set in a project's settings and work done in Claude Desktop's Code tab, 2.1.335.

Someone affected only by the first plan-mode fix needs 2.1.325.

## 6. The built-in helper agents

Claude Code has built-in agents that it uses without being asked. By default they follow the session, so a quick search in an expensive session is expensive.

| Built-in | Model by default |
| --- | --- |
| `Explore` | The main session's model. If the main model is Fable on a subscription, it runs on the current Opus instead |
| `Plan` | The main session's model |
| `general-purpose` | `CLAUDE_CODE_SUBAGENT_MODEL` if set, otherwise the main session's model |

A user or project agent file with the same name replaces a built-in and keeps its own model. The documentation states this for `Explore`. It was observed to work for `general-purpose` as well.

The built-in `Explore` and `Plan` skip `CLAUDE.md` files. A replacement should set `omitClaudeMd: true` to keep that behavior.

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

Transcripts are deleted after 30 days by default.

`claude plugin validate <folder>` and `claude --debug` report agent files that were skipped because of a missing name or front matter that does not parse.

## 9. The main session

- `/model <name>` sets the model. `/effort <level>` sets the effort. Do both at the start of a session, because a later model switch rereads the whole conversation at full price.
- The `model` and `effortLevel` settings set defaults. `effortLevel` accepts low, medium, high and xhigh, not max. Max applies to the current session only.
- Claude Code saves an effort level for each model, under `modelSettings` in the user settings file. A top-level `effortLevel` in the user settings file does not apply to Opus 5.5 or to models released after it. Those start at their own default until a level is chosen for them with `/effort` or the `/model` picker. A top-level `effortLevel` in project, local or managed settings applies to every model (model configuration documentation, read 2026-11-12).
  - One exception to starting at the default, from 2.1.332. When the model is switched from the Claude mobile app or claude.ai and no effort level is saved for the new model, the level saved for the previous model is kept. The changelog entry, read 2026-12-02: "Changed model switches from the Claude mobile app or claude.ai to keep the effort level you saved for the previous model when none is saved for the new one". So after a switch made from one of those apps, the new model may not start at its own default. Check with `/effort`.
- Defaults at the review date: Opus 5.5 is the default model on Pro, Max, Team and Enterprise accounts. Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2 default to medium effort in Claude Code (for Fable 5.2, last confirmed on 2026-11-12, see the note at the top). No Fable model is the default on any plan.
- Do not put a `model:` line in the front matter of a skill used in the middle of a long session. It switches models for that turn and breaks the cache. Hand the work to an agent instead.
  - From 2.1.330 the switch reaches less far. The changelog entry, read 2026-12-02: "Changed skills that Claude runs with a `model` setting, other than `context: fork` skills, to leave subagents, forks, compaction and `/recap` on the session's model". So when Claude runs such a skill, other than a `context: fork` skill, subagents, forks, compaction and the `/recap` command stay on the session's model and do not move to the skill's. Whether this covers a skill the user starts by typing its name is not stated.
  - The entry does not say that the turn itself stops switching, so the advice above stands.
  - The entry excepts skills whose front matter sets `context: fork`. That setting was not looked up at this review.
- Minimum versions: Fable 5.2 needs 2.1.321 (changelog and help article 15424964, read 2026-11-19 and again 2026-12-02). Fable 5.1 needs 2.1.257 by the documentation and 2.1.255 by help article 15424964, and both still said so on 2026-11-19. Opus 5.5 needs 2.1.280, Sonnet 5.5 needs 2.1.284, and Haiku 5.5, including as the `haiku` short name, needs 2.1.293. If `claude-fable-5-2` is not accepted, update Claude Code.
- Short names from 2.1.321: `fable` resolves to Fable 5.2, except in sessions that go through a Claude apps gateway (the documentation's term). `best` resolves to the same model as `opus`.
- A saved Fable 5.1 choice moves to the `fable` short name, and so to Fable 5.2, on Pro, Max and Ultra the first time 2.1.321 or later runs. Team and Enterprise accounts wait on their organization's settings. Console accounts, third-party providers, and project, local or managed settings keep `claude-fable-5-1`. To go back, run `/model claude-fable-5-1` (documentation and changelog, read 2026-11-12).
- Where Fable bills to usage credits, the `/model` picker shows "Requires usage credits" on the Fable row. Under zero data retention the Fable row stays grayed out with a note. Which plans and seats this applies to is in `plans-and-costs.md`, section 3.
- In an interactive session Claude Code can show a consent prompt before Fable bills to usage credits. Through `claude -p`, which runs one prompt without an interactive session, it never asks. It bills Fable to usage credits where the plan needs them. In an application built on the Agent SDK, whether the prompt appears is up to that application. If it does not show the prompt, the same applies.
- A request that a Fable model's safety checks flag, most often on cybersecurity or biology, is run again on an older Opus model: Opus 5 for biology and Opus 4.8 for cybersecurity. The session then stays on that model until the user runs `/model`. That is a model switch, so it breaks the prompt cache.

## 10. The advisor

The advisor lets the main model consult a second, usually stronger, model at key moments. It suits long tasks where most turns are routine but the plan decides the outcome. It is a way to get stronger judgment without running the stronger model throughout.

- Turn it on with `/advisor opus`, the `advisorModel` setting, or `--advisor` at launch. Turn it off with `/advisor off`.
- It is experimental and works only when signed in to Anthropic directly, not through a cloud provider.
- The advisor must rank at or above the main model. A Fable 5.2 main session accepts only Fable 5.2 as its advisor (last confirmed on 2026-11-12, see the note at the top). A Fable 5.1 main session accepts Fable 5.2 or Fable 5.1. Sonnet 5.5 accepts Fable, Opus 5 or later, or Sonnet 5.5. Opus 5.5 accepts Fable or Opus 5 or later. Haiku 5.5 accepts Fable, recent Opus, Sonnet 5 or later, or Haiku 5.5.
- Each consultation rereads the whole conversation at the advisor's price with no cache discount.
- Subagents inherit the configured advisor.
- Turning it on or off does not break the main session's cache.
- A Fable advisor bills the way Fable does on the user's plan.

A possible use on the Opus profile: Sonnet 5.5 as the main model with an Opus advisor for long routine builds. Test it before relying on it, and check that the main model consults the advisor at all. Anthropic's cost guide (read 2026-11-12 and again 2026-11-19) reports figures for the current models through the Claude Platform's advisor tool, not through Claude Code. There, Sonnet 5.5 at high did not consult an Opus 5.5 advisor on any of 20 coding problems, and Opus 5.5 at high with a Fable 5.1 advisor gained 1.7 points for about 2.1 times the cost. Anthropic's summary: "An advisor can help only when the executor consults it." The figures are in `evidence.md`, section 5.

## 11. Notes for cloud providers

- On Amazon Bedrock, Google Cloud and Microsoft Foundry the short names can point to older models, and from 2.1.332 they differ from one provider to the next. Use full model IDs and check which models the provider offers.
  - The Claude Code changelog, read 2026-12-02, says of 2.1.332: "Changed the `sonnet` model alias on Google Cloud's Agent Platform and Microsoft Foundry to Sonnet 5.5, and Foundry's `opus` alias to Opus 5.5; `sonnet` on Amazon Bedrock stays at Sonnet 4.5". An alias is what this file calls a short name. This file takes Google Cloud's Agent Platform, the changelog's name, to be the service it has called Google Cloud.
  - The same version: "Fixed the `sonnet` alias on Bedrock Mantle resolving to Haiku 4.5: it now means Sonnet 5, not Sonnet 5.5, and an account without Sonnet 5 gets an error, so enable it first". Bedrock Mantle is the changelog's term, and the entry does not explain it.
  - The same version: "Changed the default model on Microsoft Foundry to Sonnet 5.5: deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed".
  - So on 2.1.332 or later, `sonnet` means Sonnet 5.5 on Google Cloud and Microsoft Foundry, Sonnet 4.5 on Amazon Bedrock and Sonnet 5 on Bedrock Mantle. `opus` means Opus 5.5 on Microsoft Foundry. The entries do not say what `opus` means on Amazon Bedrock or Google Cloud, or what `haiku` means on any of them.
  - Anthropic's model deprecations page, https://platform.claude.com/docs/en/about-claude/model-deprecations, read 2026-12-02, says of Sonnet 4.5: "This model was retired on Anthropic-operated platforms on November 30, 2026. It is available as a deprecated model on Amazon Bedrock (`bedrock-runtime`)." So `sonnet` on Amazon Bedrock points to a deprecated model. It is one more reason not to rely on the short name there.
  - Before 2.1.332, the documentation as last read on 2026-11-09 or 2026-11-12 showed `sonnet` and `haiku` resolving to the 4.5 or 4.6 versions on those providers. That page could not be read on 2026-12-02, so the `haiku` part stands as read then.
- The advisor is not available there.
- Changing effort breaks the cache on Amazon Bedrock and Google Cloud. Microsoft Foundry is not in the documentation's list, so check there.
- A saved Fable 5.1 choice stays on `claude-fable-5-1` there.
- Billing is per token, so cost per task is what matters, and the cache lifetime is five minutes.
