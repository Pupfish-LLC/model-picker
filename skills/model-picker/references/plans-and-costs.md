# Plans, prices and token costs

Last reviewed 2026-12-21, the day Anthropic released Opus 5.6 and Sonnet 5.6. Read that day: Anthropic's pricing page, its plan pricing page, the release post, help articles 11145838, 15424964 and 11647753, three help articles read for the first time (on the holiday promotion, on data retention for Covered Models and on the removal of Sonnet 4.6 from the model lists), and the Claude Code documentation pages on model configuration, prompt caching, fast mode, zero data retention and errors. What that reading adds is marked 2026-12-21: the 5.6 prices (section 1), the 5.6 models on plans, Opus 5.6's data retention requirement and a temporary holiday promotion (section 3), fast mode and Opus 5.6 (section 4), and the close of the open point on effort and the cache on cloud providers (section 5). Not read again that day: help articles 11845131, 12429409, 17506494 and 11049741, the three help articles on why Claude switches models, and Anthropic's pages on Enterprise Frontier Safeguards. Every other source keeps the date given beside it. Plan rules and prices change often. When the answer matters, tell the user to check their own usage page and Anthropic's pricing page.

## Contents

1. Prices per million tokens
2. Price per token against cost per task
3. Plan limits
4. Usage credits and fast mode
5. The prompt cache
6. Token overhead of agents
7. How a user can measure their own usage

## 1. Prices per million tokens

List prices in US dollars, from Anthropic's pricing page, https://platform.claude.com/docs/en/about-claude/pricing. Read again on 2026-11-12, 2026-11-19, 2026-12-02, 2026-12-09, 2026-12-15, 2026-12-17 and 2026-12-21. Every figure for the earlier models matched each time. The Opus 5.6 and Sonnet 5.6 rows were added on 2026-12-21.

| Model | Input | Output | Cache write, 5 minutes | Cache write, 1 hour | Cache read | Batch input | Batch output |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fable 5.2 (`claude-fable-5-2`) | $8 | $40 | $10 | $16 | $0.20 | $4 | $20 |
| Opus 5.6 (`claude-opus-5-6`) | $4 | $20 | $5 | $8 | $0.20 | $2 | $10 |
| Opus 5.5 (`claude-opus-5-5`) | $4 | $20 | $5 | $8 | $0.20 | $2 | $10 |
| Sonnet 5.6 (`claude-sonnet-5-6`) | $2 | $10 | $2.50 | $4 | $0.10 | $1 | $5 |
| Sonnet 5.5 (`claude-sonnet-5-5`) | $2 | $10 | $2.50 | $4 | $0.10 | $1 | $5 |
| Haiku 5.5 (`claude-haiku-5-5`), prompts up to 100,000 tokens | $0.10 | $0.50 | $0.125 | $0.20 | $0.01 | $0.05 | $0.25 |
| Haiku 5.5, prompts over 100,000 tokens | $0.50 | $2.50 | $0.625 | $1 | $0.05 | $0.25 | $1.25 |
| Fable 5.1 (`claude-fable-5-1`), for comparison | $10 | $50 | $12.50 | $20 | $0.25 | $5 | $25 |

Notes:

- Opus 5.6 is priced the same as Opus 5.5 on every line, and Sonnet 5.6 the same as Sonnet 5.5. What changed is the cost per task (section 2).
- Each Sonnet model is half of the Opus models on every line. Fable 5.2 is twice the Opus models on input and output, and the same on cache reads.
- Haiku 5.5 is the only model with a price step. A request whose prompt is over 100,000 tokens, counting cached tokens, is charged the higher rates. So a fortieth of Opus's price becomes an eighth on long contexts. Keep Haiku agents short.
- The other current models include the full one-million-token context at standard prices.
- Fast mode: Fable 5.2 at $16 and $80, Opus 5.5 at $8 and $40. Not available with batch. The page lists Opus 5.6 at $8 and $40 as well, and says: "For Claude Opus 5.6, these prices apply on Claude Models on Google Cloud (Anthropic managed)." On the Anthropic API fast mode is not generally available for Opus 5.6 (section 4). The page lists no fast mode for either Sonnet model.
- Batch is half price on input and output.
- US-only inference costs 1.1 times on every line.
- All six covered models have a one-million-token context window and a maximum output of 128,000 tokens (published by Anthropic, models overview, https://platform.claude.com/docs/en/about-claude/models/overview, read 2026-11-12 and again 2026-12-15 and 2026-12-17 for the earlier four, and 2026-12-21 for Opus 5.6 and Sonnet 5.6).
- Web search costs $10 per 1,000 searches, plus standard token costs for search-generated content (published by Anthropic, the same pricing page, read 2026-12-02). This file had not recorded it before. It does not change a pick.
- Models outside the lineup that a safety fallback in Claude Code can move a session to (`claude-code-setup.md`, section 9). The same pricing page, read 2026-12-15 and 2026-12-17, lists Opus 5 and Opus 4.8 at $5 input, $25 output and $0.50 for cache reads, each above Opus 5.5's price. It lists Sonnet 5 at $2 input and $10 output, the same as Sonnet 5.5, and $0.20 for cache reads, twice Sonnet 5.5's. Fable 5.1 is in the table. They are not picks, and this file had not recorded these prices before. From 2026-12-21 a flagged request on Opus 5.6 can also move to Opus 5.5, and one on Sonnet 5.6 to Sonnet 5.5, at the same price per token. A cybersecurity or biology flag on Opus 5.6 moves it to Opus 4.8 or Opus 5, which cost more.

## 2. Price per token against cost per task

- A model that costs twice as much per token can cost less per task if it needs fewer tokens or fewer attempts. Fable 5.2 at high costs about half of Opus 5.5 at max per task on FrontierCode 2.0, despite twice the price per token.
- Agent work is mostly cache reads. Fable 5.2 and Opus 5.5 charge the same for those, and Sonnet 5.5 half. Token counts worked out from dollar figures are rough for this reason.
- Fable 5.2 against Fable 5.1 per task on FrontierCode 2.0: cheaper at low and medium, more expensive from high up, despite the lower price per token.
- Each benchmark has its own cost scale. Opus 5.5 at high costs about $2.4 per task on FrontierCode 2.0, about $3.9 per attempt on Terminal-Bench 4.0, $1.38 per attempt on Anthropic's internal agentic-coding benchmark and $0.29 per task on its SWE-bench Pro subset. Only compare costs within one chart or table.
- Anthropic's cost guide (read 2026-11-12 and again 2026-11-19) prices the 5.5 models and Fable 5.2 per task on several benchmarks. It has no figures for the 5.6 models yet. On its SWE-bench Pro subset, Opus 5.5 at xhigh scored level with Fable 5.2 at high for a little over half the cost per solved task. On its internal agentic-coding benchmark, Fable 5.2 at medium and Opus 5.5 at high cost about the same per attempt and scored about the same. The tables are in `evidence.md`, section 5.
- Anthropic's advice in that guide: "Price every candidate in cost per completed task on your own traffic". Where a test can show a failure, running at a lower effort and rerunning only the failures at high cost less than running everything at high on one benchmark.
- The 5.6 models show the gap between price per token and cost per task again. They are priced the same as the 5.5 models and cost a different amount per task (added 2026-12-21, figures in `evidence.md`, section 15).
  - On FrontierCode 2.0 Opus 5.6 cost less per task than Opus 5.5 at medium, high and xhigh, by about 20 to 40 percent, and about the same at max, $12.68 against $12.87. At medium it cost about $1.35 per task against about $1.70, and scored about 25 points higher. Published by Anthropic: "At default effort, Opus 5.6 outperforms Opus 5.5 at a similar or lower cost per task." At low it costs more than Opus 5.5 at low, $1.28 against about $0.75, for a score about 41 points higher.
  - On FrontierCode 2.0 Sonnet 5.6 cost more per task than Sonnet 5.5 at low and medium, and less at xhigh and max: $1.61 against about $2.31, and $3.79 against about $14.51, on Anthropic's figures. At high the two sources for Sonnet 5.5's cost disagree on which model cost more. Published by Anthropic: at medium on FrontierCode 2.0, $0.59 against $0.37, and "around 10% more at default levels in Claude Code".
  - Opus 5.6's cost rises about ten times from low to max on FrontierCode 2.0 while its score stays within 2 points. On that model, effort is mostly a cost setting for coding.
  - Opus 5.6 at medium cost about half as much per task as Fable 5.2 at medium on two coding boards, at half the price per token.

## 3. Plan limits

On a subscription the real currency is the plan's allowance, not dollars.

Unless a line says otherwise, the facts in sections 3 and 4 were read on 2026-11-09 and read a second time the same day to check them. A fact that was read only once says so. Help articles 11145838, 12429409, 15424964 and 17506494 were read again on 2026-11-12, when nothing recorded here had changed. What that reading added is marked 2026-11-12. They were read again on 2026-11-19. What that reading changed is marked 2026-11-19.

The 2026-12-02 review. Articles 15424964 and 17506494 were read again and matched what is recorded here. Article 11145838 and the plan pricing page could not be read that day.

The 2026-12-09 review. Articles 11145838, 12429409, 15424964 and 17506494 and the plan pricing page, https://claude.com/pricing, were read again and were consistent with what is recorded here. What that reading added or changed is marked 2026-12-09. The main change is that self-serve Enterprise now has a place. It is under "Where Fable is included, and where it bills to usage credits" below.

The 2026-12-15 review. The same four articles, article 11845131 and the plan pricing page were read again and were consistent with what is recorded here. That reading added one fact, the line on monthly API credits for Team plans in section 4.

The 2026-12-17 review. The same five articles and the plan pricing page were read again and were consistent with what is recorded here. That reading adds one group of seats to those that get no Fable limit resets. Other pages read that day correct the line on zero data retention under "Where Fable is not offered" and add an open point on Opus and Sonnet limit messages under "Not confirmed". None of this changes the three payment situations.

The 2026-12-21 review. Articles 11145838 and 15424964, article 11647753 and the plan pricing page were read again and were consistent with what is recorded here. Articles 11845131, 12429409 and 17506494 were not read again. No page read says that Opus 5.6 or Sonnet 5.6 counts toward plan limits differently from the 5.5 models. What that day added is in two new parts below, "Opus 5.6 and Sonnet 5.6 on plans" and "The holiday promotion". The three payment situations are unchanged as the way to tell how someone pays. From version 3.0.0 situations 1 and 2 have the same picks, because Opus 5.6 at medium is the building default in both.

### Limits by plan

Source: Anthropic help article 11145838, "Use Claude Code with your Pro, Max, or Ultra plan", https://support.claude.com/en/articles/11145838. It could not be read on 2026-12-02. It was read again on 2026-12-09, 2026-12-15, 2026-12-17 and 2026-12-21, and each time it was consistent with this table. The Fable share is from article 15424964, below.

| Plan | Limits |
| --- | --- |
| Pro | A five-hour limit and a weekly limit |
| Max | A five-hour limit and a weekly limit. Fable can use up to 50 percent of the weekly limit |
| Ultra | A weekly limit. Fable can use up to 50 percent of it. Verified Ultra accounts have no five-hour limit |

- These limits are shared between the Claude apps and Claude Code.
- The name. From version 2.1.312 Claude Code's messages call the five-hour window the "5-hour limit" in place of the "session limit" (Claude Code changelog, read 2026-11-12). The help article still says "five-hour session limit". They are the same limit.
- The wrap-up allowance (help article 11145838, read 2026-11-12). If the five-hour limit is reached while Claude Code is partway through a response, it may keep working briefly to finish the step in progress, and shows a notice that the usage limit is reached and it is wrapping up. The allowance is small and capped, and the usage counts toward the weekly limit. It does not cover a new message. On Pro it applies up to once per weekly period. On Max it can apply each time the five-hour limit is reached. Anthropic says it is rolling out gradually, so an account may not have it yet. It does not change any pick.
- Team seats and seat-based Enterprise seats have a per-seat allowance on a rolling five-hour window and a weekly window, sized by seat tier (Claude Code documentation, costs, https://code.claude.com/docs/en/costs, published by Anthropic. Read once on 2026-11-09, confirmed on 2026-11-19 and read again on 2026-12-09 and 2026-12-15). The costs page then said "Teams and Enterprise plans" and did not separate the Enterprise types, so this line is kept to seat-based Enterprise seats. On 2026-12-17 the page, in its section "When a developer asks about a limit", still described the session and weekly limits as "a seat-based usage window on a subscription plan, shared across all models". It no longer gave the length of the windows or the sizing by seat tier, and it points to help article 11845131 for the limits on each plan. That article names no five-hour or weekly window. So the sizing by seat tier stands as last read on 2026-12-15. Help article 11647753, https://support.claude.com/en/articles/11647753, read 2026-12-17, says of paid plans in general that they have "a session limit that resets every five hours, and weekly limits that reset once every week". Usage-based Enterprise plans have no per-seat limits (help article 11845131, below).
- The Auto model router on Claude Enterprise, an opt-in beta that Anthropic announced on 2026-12-14. Once an admin turns it on, Auto is the default in the Claude apps' model picker, and Claude "reads the first message of each new chat to choose the model (Claude Haiku 5.5, Sonnet 5.5, or Opus 5.5) and effort level". Fable is not among the three. Turning it on "overrides any model and effort limits you've set for Haiku 5.5, Sonnet 5.5, and Opus 5.5 in the unified Claude experience", which is the article's name for chat and Cowork together. The router has no charge of its own: "each chat session is billed at the standard rate for the model Auto picks". The article does not mention Claude Code. It changes no pick here and is not a payment situation (published by Anthropic, https://claude.com/resources/articles/auto-model-router, read 2026-12-15).
- The Free plan is outside this lineup. It has no Opus, no Fable, no Claude Code and no usage credits (Anthropic's plan pricing page, https://claude.com/pricing, read 2026-11-09 and again 2026-12-21). From 2026-12-21 its default model is Sonnet 5.6 (the release post, quoted under "Opus 5.6 and Sonnet 5.6 on plans" below).

### Where Fable is included, and where it bills to usage credits

Source: Anthropic help article 15424964, "Claude Fable models on your plan", https://support.claude.com/en/articles/15424964. Read again on 2026-12-02, 2026-12-09, 2026-12-15, 2026-12-17 and 2026-12-21. Each time it was consistent with the table below.

| Plan or seat | How Fable is paid for |
| --- | --- |
| Max, Ultra, premium seats on Team plans, premium seats on legacy seat-based Enterprise plans | Included in the plan. Fable draws from the plan's regular weekly limit and uses it faster than other Claude models. Up to 50 percent of the weekly limit can go to Fable at no extra cost. After that, the choice is to keep using Fable with usage credits or to switch to another model |
| Pro, standard seats on Team plans, standard seats on legacy seat-based Enterprise plans | Not included in the plan's usage limits. Fable bills to usage credits. Standard Enterprise seats can use Fable only if the organization has enabled usage credits |
| Usage-based Enterprise plans, and the Claude Platform | Billed at standard API rates |

- Self-serve Enterprise is a usage-based Enterprise plan. So it belongs in the last row of the table and in situation 2, pay per token. Help article 15424964, the source for the table, does not name it. Another help article does. This was closed on 2026-12-09. From 2026-11-19 this file listed it as not confirmed, because two of Anthropic's pages seemed to disagree.
  - What settles it. Help article 11845131, "Use Claude Code with your Team or Enterprise plan", https://support.claude.com/en/articles/11845131, published by Anthropic and read 2026-12-09, names it: "If your organization is on a usage-based Enterprise plan (including self-serve Enterprise)". It says of those plans that "there are no per-seat usage limits" and that "usage is based on consumption and billed at API rates".
  - The plan pricing page, https://claude.com/pricing, agrees. As read again on 2026-12-09, 2026-12-15 and 2026-12-17, Enterprise is $20 per seat per month, billed annually, with a 20-seat minimum, plus usage at API rates. On 2026-11-19 its Enterprise card read "Seat price + usage at API rates".
  - The sentence that was on the other side. The Claude Code documentation's costs page said "On Teams and Enterprise plans, usage draws from each member's seat allowance." It still said so on 2026-12-09 and 2026-12-15, and it did not separate the Enterprise types. On 2026-12-17 the page as fetched no longer had the sentence. For "usage limits and billing on each plan" it now points to help article 11845131, the article this file goes by.
  - One loose end. The costs page also says the `/usage-credits` command is available "In self-serve Enterprise organizations". This file has no explanation for that on a plan with no per-seat limits. It does not change the placement, because usage credits bill at standard API rates as well (section 4).
  - This places one plan inside an existing situation. The three payment situations are unchanged.
  - Fable 5.2 on any Enterprise plan still has to be enabled by an admin (below). Where it is not, situation 3 applies.
- The Fable share is a cap inside the weekly limit. It is not a separate pool. In Anthropic's words: "your use of other models draws from the same usage limits and you can never use more than your weekly limit."
- The clearest proof is the worked example in help article 17506494 (below): someone who has used 80 percent of the weekly limit, 50 on Fable and 30 on other models, is back at 30 percent after a Fable limit reset.
- So on an included plan, every piece of Fable work uses up the same weekly limit that Opus, Sonnet and Haiku work draws on, and uses it faster.
- From 2.0.0 to 2.1.4 this was why included plans had picks of their own, the Included profile: building defaulted to Opus 5.5 at high, to spare the weekly limit, while people who pay per token defaulted to Fable 5.2 at medium. From 3.0.0 both default to Opus 5.6 at medium. It is not a Fable model, so it does not count toward the Fable share, and on the coding benchmarks it costs less per task than either (section 2). So situations 1 and 2 share the Fable profile. Fable 5.2 is kept for the highest-stakes work, at xhigh, and, at high, for building work where Opus 5.6 clearly tried and was still wrong. The fact above still matters when moving work to Fable: check the Fable bar first (rule 10 in the skill).
- Help articles 11145838 and 12429409 still say that Max and Ultra have "a separate weekly limit for Fable" (both still did on 2026-11-12). Both were read again on 2026-11-19, and each still said "Max and Ultra plans also have a separate weekly limit for Fable." That fits the facts above if it means the 50 percent cap, which the usage page shows as its own bar. It does not mean a second pool of usage.
- The plan pricing page agrees (read 2026-11-09). It lists Fable on Max and Ultra as "50% of weekly limits". On Pro it says "Fable, paid with usage credits" on the plan card and "Usage credits" in the comparison table.
- Confirmed again on 2026-11-19. Help article 15424964 says of Pro plans and standard Team seats: "Fable models aren't included in your plan's usage limits. You can use them with usage credits". The plan pricing page still shows Pro as "Fable, paid with usage credits".
- Versions of this plugin before 2.0.0 treated the Fable limit on Max and Ultra as a separate weekly limit and advised spreading work across the two. The help article says otherwise.

### Fable limit resets

Source: Anthropic help article 17506494, "Claude Fable 5.2 launch offers", https://support.claude.com/en/articles/17506494. Read on 2026-11-09 and checked a second time that day. Read again on 2026-11-12, 2026-11-19, 2026-12-02, 2026-12-09, 2026-12-15 and 2026-12-17. On the last three dates it was consistent with the counts, the eligibility rule and the expiry date below.

- A reset gives back the usage spent on Fable models against the weekly limit. Usage on other models stays.
- It also refills the whole five-hour window, on accounts that have one.
- Max, Ultra and premium seats get 1 reset if subscribed for under 6 months, 2 for 6 to 12 months, and 3 for over 12 months. These resets expire on 2027-03-08 at 11:59 pm Pacific time.
- Only accounts with paid billing in place before 2026-11-09 at 10:00 am Pacific time get resets.
- Standard seats on legacy seat-based Enterprise plans, self-serve Enterprise plans and usage-based Enterprise plans are not eligible for resets, and HIPAA-ready Enterprise plans cannot use them (the same article, read 2026-12-17. Before 3.0.0 this line left out the standard seats). HIPAA is the United States health privacy law.

### Where Fable is not offered

- Under zero data retention, an arrangement where Anthropic does not keep an organization's prompts and responses, Fable 5.2 is not available by default. It needs 30-day data retention (Claude Platform release notes, https://platform.claude.com/docs/en/release-notes/overview, entry for 2026-11-09, read 2026-12-17). Anthropic's data retention page, https://platform.claude.com/docs/en/manage-claude/api-and-data-retention, read 2026-12-17, calls the older arrangement Legacy ZDR, where ZDR is short for zero data retention. It gives three routes to Fable 5.2 for an organization that has zero data retention. Versions of this file before 3.0.0 said only "unless expressly authorized by Anthropic" and named no route. The skill and the readme said flatly that Fable was not offered.
  - Enterprise Frontier Safeguards (EFS), a zero data retention arrangement in beta for eligible organizations. The same release notes date its launch to 2026-11-23. Anthropic keeps no prompts or responses, and encrypted copies go to storage in the organization's own cloud account. The page lists Fable 5.2 among the models that need 30-day retention, which it calls Covered Models, and says: "With Enterprise Frontier Safeguards, eligible organizations can use these models under Enterprise Frontier Safeguards ZDR." An Anthropic article dated 2026-12-17, on companies offering EFS to their own customers, https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards, read that day, also names Fable 5.2.
  - An exemption under Legacy ZDR. The page: "An organization that already has Legacy ZDR can apply for a data retention exemption to use supported Covered Models under it for internal use." Help article 15425695, "Covered Models", https://support.claude.com/en/articles/15425695, read 2026-12-17, describes an option for eligible customers "to use Legacy ZDR with Fable 5.2, Fable 5.1, and Fable 5 for their own internal business applications". It says the arrangement "is available for a limited time and is intended to be a transition to EFS".
  - 30-day retention for one workspace. The page: "Organizations with a Legacy ZDR arrangement can use Covered Models in a workspace by enabling 30-day retention for that workspace." The setting covers that workspace's requests to every model, and the organization's other workspaces keep Legacy ZDR.
  - Cost and scope, from the EFS overview, https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview, read 2026-12-17. "Anthropic doesn't charge for EFS, and EFS doesn't change model behavior, API pricing, or rate limits." The organization pays its cloud provider for the storage. EFS covers requests to the Messages API, the Claude Platform's main way to send a request, and on the Claude Platform it applies to a whole workspace. It must not be used for protected health information.
  - The page describes these routes for the Claude Platform and cloud providers, where usage is billed per token. So an organization that can use Fable 5.2 by any of them is in situation 2. Claude Code on Claude Enterprise has a separate zero data retention offering (next point). Where a seat-based organization can use Fable under it, its seats decide: premium seats are in situation 1 and standard seats in situation 3. No source read says whether any such organization can. Where Fable cannot be used, situation 3 applies. This places these arrangements inside existing situations. The three payment situations are unchanged.
  - Not stated: whether Claude Code can be used under EFS. The Claude Code documentation's page on zero data retention, https://code.claude.com/docs/en/zero-data-retention, read 2026-12-17, describes a separate offering for Claude Enterprise and does not mention EFS. It says that whether such an organization can use Fable models "is governed by the Covered Models policies rather than by Claude Code". So do not tell a user that EFS works in Claude Code.
- On Enterprise plans, Fable 5.2 stays off until an admin enables it. Help article 15424964, read 2026-11-19, states the policy: "Seven days after launch, it's added to every role that has any Fable model enabled, and any default set to a Fable model moves to Fable 5.2, unless an admin opts out first." By that policy the addition was due on 2026-11-16. No public source confirms that it happened, so this is not verified. The article, read again on 2026-12-02, 2026-12-09, 2026-12-15 and 2026-12-17, states the same policy and still does not say that it happened. Whether Fable 5.2 is on in a given organization should be checked with its admin.
- Where an organization cannot use Fable, the Fable row in the `/model` picker is grayed out with a note. Where a model allowlist or an organization restriction excludes it, the row is missing (Claude Code model configuration documentation).

### Opus 5.6 and Sonnet 5.6 on plans

Added on 2026-12-21. Published by Anthropic unless a line says otherwise.

- Where they are offered. The release post, https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6: "On the Claude apps, both models are available on all paid plans and surfaces, and free users have access to Sonnet 5.6 by default." It also says of Sonnet 5.6: "We've made it the new default model on our Free plan on claude.ai". Which model a paid plan starts on in the apps was not read. In Claude Code the default is Opus 5.6 on Pro, Max, Ultra and Team plans (`claude-code-setup.md`, section 9).
- Limits. Help article 11145838, read 2026-12-21, still names a five-hour limit, a weekly limit and, on Max and Ultra, the limit for Fable. It names no limit for a 5.6 model. The Claude Code errors page still lists the Opus and Sonnet limit messages and says those limits "each apply only to requests to that model family". By that wording Opus 5.5 and Opus 5.6 would share an Opus limit, but no page says so (see "Not confirmed" below).
- Not published: how fast a 5.6 model draws on the weekly limit against its 5.5 version. Anthropic's general statement, in help article 11647753, is that usage depends on "which Claude model you're chatting with, and the effort level you've selected". On FrontierCode 2.0 Opus 5.6 cost less per task than Opus 5.5 from medium to xhigh and more at low, and Sonnet 5.6 cost more than Sonnet 5.5 at low and medium and less at xhigh and max (section 2). Whether plan limits follow the same pattern is not known.
- Enterprise plans. The Claude Code changelog for 2.1.354: "On Enterprise plans, Opus 5.6 and Sonnet 5.6 are off at first, and an admin can turn them on. `opus`, `sonnet` and saved 5.5 picks then use them; the default stays on Opus 5.5 for now". Until an admin turns them on, the picks there are the 5.5 ones: Opus 5.5 at high for building, Sonnet 5.5 at medium for scoped changes and everyday work, and Sonnet 5.5 at high for research. Once they are on, `opus`, `sonnet` and saved 5.5 picks give the 5.6 models. Only a member who is on the default, which stays Opus 5.5, has to choose Opus 5.6 in `/model`. Where building stays on Opus 5.5, its last step up on the Opus profile is xhigh, and the reviewer is the same model as the author, so tests carry more of the weight.
- Opus 5.6 requires data retention. This is new for an Opus model.
  - The page on what is new in Opus 5.6, https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6: "Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention (ZDR). On the Claude API, a request that doesn't meet this requirement returns a 400 error." And: "Claude Opus 5.5 has no such requirement."
  - Help article 15425996, "Data retention practices for Covered Models", https://support.claude.com/en/articles/15425996, names Opus 5.6 as a Covered Model, the term Anthropic uses for models that need retention. It says consumer plans, which it lists as Free, Pro, Max and Ultra, "are unaffected by this update, since we already retain inputs and outputs on these surfaces". It says the policy "only applies to organizations" that use zero data retention, in the Claude Console, in Claude Code on Claude Enterprise, or through a cloud provider. For those: "To keep data retention off, use Claude Opus 5.5 instead."
  - The Claude Code documentation's page on zero data retention, https://code.claude.com/docs/en/zero-data-retention: Opus 5.6 "requires data retention unless Anthropic confirms that your organization is eligible to use it under ZDR for your own internal use and you accept any required terms". If Claude Code shows a message that the organization or workspace must have data retention enabled, the page says to run `/model claude-opus-5-5`.
  - Sonnet 5.6 is not named as a Covered Model on any page read, and the same Claude Code page says of the models other than Fable and Opus 5.6: "Other models remain available under ZDR."
  - What it means for the picks. This is not a payment situation. It decides whether the building pick can be used at all. Where an organization has zero data retention and Anthropic has not confirmed it for Opus 5.6, build on Opus 5.5 at high. The Sonnet 5.6 picks are not affected.
- When the 5.5 models leave the model lists. Not published. Both are active on the Claude Platform, with retirement not before 2027-09-22 for Opus 5.5 and 2027-09-28 for Sonnet 5.5 (model deprecations page, read 2026-12-21). One signal the other way: Anthropic's plan pricing page, https://claude.com/pricing, read the same day, lists Opus 5.5 and Sonnet 5.5 under the heading "Legacy models", with the older models, and only Fable 5.2, Opus 5.6, Sonnet 5.6 and Haiku 5.5 under "Latest models". The release post: "Opus 5.5 and Sonnet 5.5 remain available with their existing classifiers". One precedent says a model can leave the lists on consumer plans well before that. Help article 18537562, https://support.claude.com/en/articles/18537562, read 2026-12-21, says Sonnet 4.6 was removed from the model selector in the apps on 2026-12-08, and from the model list in Claude Code on Pro, Max and Ultra plans on 2026-12-17. The deprecations page gives 2027-02-17 as the earliest date for its retirement on the Claude Platform. The article says it stays available on Team and Enterprise plans and on the Claude Platform. The Claude Code documentation says such a model can still be started by its full ID, with `claude --model claude-sonnet-4-6` as its example.

### The holiday promotion, 2026-12-21 to 2027-01-03

Temporary. Remove this part at the first review after 2027-01-03. Source: help article 19096155, "Holiday 2026 usage promotion", https://support.claude.com/en/articles/19096155, published by Anthropic and read 2026-12-21.

- What it is. "From December 21, 2026 at 11am PT to January 3, 2027 at 4pm PT, your usage goes twice as far on Pro, Max, Ultra, Team and seat-based Enterprise plans." PT is Pacific time. In the article's words, "what you use counts half as much toward your five-hour and weekly limits".
- Who gets it. People on Pro, Max or Ultra whose account was created before 2026-12-21 at 10am Pacific time, and people with a seat on a Team or seat-based Enterprise plan whose organization was created before then. Not included: Free plans, usage-based Enterprise plans, Enterprise organizations set up for HIPAA, the United States health privacy law, and Enterprise plans for government agencies, public schools and public universities.
- Where it applies. "Everywhere your plan's limits apply, including Claude on web, desktop and mobile, and Claude Code. It doesn't apply to the API, usage credits or other credits." It does not apply through Amazon Bedrock, Claude Platform on AWS, Google Cloud or Microsoft Foundry.
- Fable. "On Max, Ultra and premium seats on Team and seat-based Enterprise plans, Fable use counts half too. On Pro and standard seats, Fable still runs on usage credits, which this offer doesn't cover."
- One limit reset. Plans that started before 2026-12-21 at 10am Pacific time also get one reset, to use by 2026-12-24 at 11:59pm Pacific time. It "clears your five-hour and weekly usage, Fable's included". This is separate from the Fable limit resets below.
- What it changes for the picks. Nothing. It reaches situation 1 and the plans in situation 3, and not situation 2, and it ends on 2027-01-03. No pick depends on it.
- What to watch for. Until it ends, a reading of how much of the weekly limit a piece of work used is half what the same work will use afterwards. Do not carry a figure measured during the promotion past it. This matters to anyone comparing the 5.5 and 5.6 models on their own plan in these two weeks. Rule 10 in the skill still applies: with usage counting half, more people will finish the week under their cap and can step the default up one level.

### Not confirmed

- How plans weigh models against each other inside the weekly limit. Anthropic says only that Fable models use the limit "faster than other Claude models".
- How much faster Fable draws the weekly limit than Opus. The charts give Fable's cost in dollars per task. What the same work costs in plan allowance is not published.
- Both were still unpublished in the pages read on 2026-12-21, as they were on 2026-11-19, 2026-12-02, 2026-12-09, 2026-12-15 and 2026-12-17.
- How fast Opus 5.6 and Sonnet 5.6 draw the weekly limit against Opus 5.5 and Sonnet 5.5. Added on 2026-12-21. Not published.
- Whether any plan has a limit of its own for Opus or for Sonnet. Two kinds of Anthropic page do not line up, and no source read settles it. Added on 2026-12-17.
  - The Claude Code documentation's page on errors, https://code.claude.com/docs/en/errors, read 2026-12-17, lists the messages "You've hit your Opus limit" and "You've hit your Sonnet limit" beside those for the session limit, which is the five-hour limit, and the weekly limit. It says: "The session and weekly limits are shared across all models, so switching models doesn't restore access. The Opus and Sonnet limits each apply only to requests to that model family, so switching to a model outside the family with `/model` keeps you working." Elsewhere the same page speaks of "a per-model weekly limit such as the Opus limit", in the entry for a setting that needs Claude Code 2.1.336 or later, so the wording is not old. The costs page, https://code.claude.com/docs/en/costs, read the same day, names the same two messages and says that after one of them, switching to a model outside that family "does keep the developer working".
  - The help articles name no Opus or Sonnet limit. "How do usage and length limits work?", https://support.claude.com/en/articles/11647753, read 2026-12-17: "Weekly limits apply across all models, and some plans also have a separate weekly limit for Fable." "What is the Max plan?", https://support.claude.com/en/articles/11049741, read 2026-12-17: "Max plans have a five-hour limit, a weekly usage limit that applies across all models, and a separate weekly limit for Fable." Article 11647753 also says "we may limit your usage with weekly and monthly caps or model and feature usage", which leaves room for such a limit without naming one.
  - Which plans have an Opus or a Sonnet limit, if any, and how large it is, is not published. Rule 10 in the skill stands: judge by the weekly limit, which every model draws on.
  - What to do if one of the two messages appears. Switch to a model outside that family with `/model`, as the errors page says. That is a model switch, so the next request rereads the whole conversation with no cache discount (section 5). After the session limit or weekly limit message, switching models does not help.

Closed on 2026-12-09: which payment situation self-serve Enterprise falls in. It is situation 2, pay per token. The sources are under "Where Fable is included, and where it bills to usage credits" above.

Observed once (Ultra plan, 2026-11-09): the usage page showed "Weekly, all models" and "Weekly, Fable" as two bars that reset together. About 38,000 tokens of Fable work moved neither bar by a whole percent. Read together with the help article, the Fable bar tracks Fable's capped share of the one weekly limit. It is not a second allowance.

Practical advice:

- To learn what Fable costs on a given plan, read both bars before and after the first real piece of Fable work. Fable work counts against the weekly limit as well as against its own cap.
- Do not plan as if heavy building on Fable left the weekly limit free for other work. Fable work, and coordination, review and helper work on other models, all draw on the same limit, and Fable draws it faster.
- A weekly allowance unused at the reset is lost. If the weekly limit is heading to end the week well under its cap, step the default up one level. Before moving work to Fable on an included plan, check the Fable bar as well, because Fable stops being included at 50 percent of the weekly limit.
- If the weekly limit is running out early because of Fable work and a Fable limit reset is available, use it before stepping the important work down. A reset gives back only the Fable usage.

## 4. Usage credits and fast mode

- Usage credits bill at standard API rates, which are the per-token prices in section 1 (Anthropic help article 12429409, "Manage usage credits for paid Claude plans", https://support.claude.com/en/articles/12429409, read on 2026-11-09, 2026-11-12, 2026-11-19, 2026-12-09, 2026-12-15 and 2026-12-17).
- With usage credits switched on, work continues past a plan limit and is billed that way. Switch them off unless that is wanted.
- Usage credits bought on or after 2026-12-07 generally expire 12 months after the purchase date, and unused credits are then removed from the balance. Credits bought before that date do not expire. That date has passed, so credits bought now generally carry an expiry date. Expiry dates differ in some jurisdictions and are shown on the Usage page in Settings (help article 12429409, read 2026-11-12, 2026-12-09, 2026-12-15 and 2026-12-17).
- Where Fable bills to usage credits (section 3), the `/model` picker in Claude Code shows "Requires usage credits" on the Fable row. In an interactive session Claude Code can also show a consent prompt (Claude Code model configuration documentation).
- A user who sees either is on the Opus profile unless they choose to pay. Someone who chooses to pay for Fable with usage credits pays per token for that work, so the Fable profile applies to it.
- Through `claude -p`, which runs one prompt without an interactive session, Claude Code never asks. It bills Fable to usage credits where the plan needs them. In an application built on the Agent SDK, Anthropic's kit for building agents in code, whether the consent prompt appears is up to that application. If it does not show the prompt, the same applies (same documentation).
- Monthly API credits included with Max, Ultra and Team plans cannot be used in Claude Code or the Claude apps, including for usage credits. For Max and Ultra the source is help article 11145838, read again 2026-12-15 and 2026-12-17. For Team plans it is help article 11845131, read 2026-12-15 and 2026-12-17: "Monthly API credits included with Team plans can't be used in Claude Code or the Claude apps, including for extra usage." Before 2.1.4 this file said it for Max and Ultra only.
- Fast mode costs about double and, on a subscription, draws on usage credits. Keep it off for agent work. From Claude Code 2.1.345 subscribers are told so. The Claude Code changelog, published by Anthropic and read 2026-12-15: "Added a notice for subscribers that fast mode draws from usage credits: at startup when it's on, and in `/fast`".
- Fast mode and Opus 5.6, added on 2026-12-21. The Claude Code documentation's page on fast mode, https://code.claude.com/docs/en/fast-mode, read that day: "On the Anthropic API, including subscription plans, fast mode isn't generally available for Opus 5.6. With fast mode on, Claude Code uses Opus 5.5 where it can".
  - New sessions in the terminal, in VS Code and in the Agent SDK "start on Opus 5.5 at fast mode pricing until you select Opus 5.6". So someone with fast mode on who expects the Opus 5.6 building pick gets Opus 5.5 at double the price.
  - Opus 5.6, once selected, "runs at standard speed, even though `/fast` shows **ON**". Background sessions do not switch to Opus 5.5.
  - After a flagged request moves a session from Opus 5.6 to a model that has fast mode, such as Opus 5, "later turns can then be billed at fast mode pricing" if fast mode is on.
  - Fast mode for Opus 5.6 is offered on Google Cloud's Agent Platform and on Claude Models on Google Cloud (Anthropic managed), from Claude Code 2.1.354. The release post says it "is coming soon to the native Claude Platform" and "runs at up to 2.5x the speed".
  - The advice is unchanged and now has one more reason behind it: keep fast mode off for agent work.
- If an `ANTHROPIC_API_KEY` environment variable is set, Claude Code uses it instead of the subscription and the work is billed per token.

## 5. The prompt cache

Claude Code resends the whole conversation on every request. The cache lets the unchanged part be reread at the cheap cache-read price. Anything that breaks the cache makes the next request reread everything at full price once.

Breaks the cache:

- **Switching models.** Each model has its own cache. This is why a long session should not change model midway.
- **An automatic fallback after a safety flag.** It is not limited to Fable. A request that the safety checks flag on a Fable model, Opus 5.6, Opus 5.5, Sonnet 5.6 or Sonnet 5.5 can be run again on an older model. For Opus 5.6 and Sonnet 5.6 the older model is the 5.5 version for two kinds of flag. The session then stays on the fallback model until the user runs `/model`. That is a model switch (Claude Code model configuration documentation, read 2026-12-09 and checked a second time that day, and read again as raw text on 2026-12-15 and 2026-12-17. That a fallback is a model switch is from the prompt caching documentation, read twice on 2026-11-09 and again on 2026-12-17). Which kinds of content are flagged, and which model each one falls back to, is in `claude-code-setup.md`, section 9. Versions of this file before 3.0.0 listed three kinds here. There are more, and one kind is blocked with no fallback.
  - What a flagged request costs. From Anthropic's three help articles on why Claude switched models, all read 2026-12-17: for Fable models, https://support.claude.com/en/articles/15363606, for Opus 5 and Opus 5.5, https://support.claude.com/en/articles/16049681, and for Sonnet 5.5, https://support.claude.com/en/articles/17161993. This file had not recorded it before.
    - A request refused before any output is billed when the flag is for biology, distillation or frontier LLM development. In the other categories it is not charged. The terms are explained in section 9 of that file.
    - A request blocked partway through a response is charged for what was used. In the articles' words, "the input tokens and those streamed before the block are charged at the rates of the model that produced them."
    - The fallback response is charged separately, at the fallback model's rates. The articles add: "We provide a credit to compensate for the cache miss of the fallback request". They do not say how the credit is given on a subscription, and they mention no credit for the switch back to the first model with `/model`.
  - The fallback model can cost more per token than the model it replaces. That holds for Fable 5.2 moved to Fable 5.1, and for Opus 5.6 or Opus 5.5 moved to Opus 5 or Opus 4.8 (prices in section 1).
  - The three articles were not read again on 2026-12-21, so whether they now cover the 5.6 models was not checked. The rule itself is stated by kind of flag, not by model, in the Claude Platform release notes, https://platform.claude.com/docs/en/release-notes/overview, entry for 2026-09-24, read 2026-12-21. Refusals before any output are billed when the category is `bio`, `frontier_llm` or `reasoning_extraction`, "at the rates of the model that ran it", and in other categories "are still not billed". "This change applies on all platforms."
- **Changing effort**, outside the cases listed under "Keeps the cache" below: on older models, under a configuration for HIPAA, the United States health privacy law, when `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` is set, and, on Claude Code before 2.1.347, on Amazon Bedrock, on Google Cloud's Agent Platform and through a Claude apps gateway (the documentation's term). The history of that last case is under "Changing effort on a cloud provider or a gateway" below.
- A skill or command whose front matter names a `model` different from the session's. It switches models for that turn.
  - From Claude Code 2.1.330 the switch reaches less far. The Claude Code changelog, published by Anthropic and read 2026-12-02, says that version "Changed skills that Claude runs with a `model` setting, other than `context: fork` skills, to leave subagents, forks, compaction and `/recap` on the session's model". So when Claude runs such a skill, other than a `context: fork` skill, those four no longer move to the skill's model. Whether this covers a skill the user starts by typing its name is not stated.
  - The entry does not say that the turn itself stops switching, so the line above stands for the turn. The entry names skills and does not mention commands.
- The `opusplan` setting, at every switch into and out of plan mode.
  - From 2.1.326 this can cost more. The Claude Code changelog, published by Anthropic and read 2026-11-19, says that version "Changed automatic compaction in plan mode to use the model answering you, such as Opus with `opusplan`, so it can cost more".
- Turning fast mode on or off, each time. Fast mode and standard speed keep separate caches. The first time fast mode is turned on in a conversation, the whole conversation so far is billed as a cache write at fast mode prices. Each later switch, in either direction, reads without the cache whatever the speed switched to has not cached. Speed changes that Claude Code makes on its own count too, such as the fall back to standard speed after a rate limit and the return to fast mode later. So turn fast mode on at the start of a session or not at all (Claude Code prompt caching documentation, read as raw text 2026-12-17). Versions of this file before 3.0.0 said only "once per conversation", which was wrong.
- Compacting the conversation, by design. The point at which Claude Code compacts on its own changed in 2.1.334 (`claude-code-setup.md`, section 4).
- A break longer than the cache lifetime.
- Moving between a 5.5 model and its 5.6 version. They are different models, each with its own cache. A session that coordinates on Opus 5.5 and is switched to Opus 5.6 to build rereads the whole conversation. Hand the building to an agent instead.

Keeps the cache:

- **Changing effort** on Fable 5.1 and later, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5. This covers Fable 5.2, Opus 5.6 and Sonnet 5.6. The Claude Code prompt caching page, https://code.claude.com/docs/en/prompt-caching, as read on 2026-12-21, says that on those models "your setup decides whether an effort change keeps the cache":
  - "An API key or a Claude subscription: by default, the cache stays intact and Claude Code applies the new level without asking".
  - "Amazon Bedrock, Google Cloud's Agent Platform, or a Claude apps gateway: keeping the cache requires Claude Code v2.1.347 or later".
  - "You set `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, or your organization has a HIPAA configuration: the next request has no cache hits".
  - The page was read twice on 2026-11-09, again on 2026-11-12 and 2026-12-09, and as raw text on 2026-12-15, 2026-12-17 and 2026-12-21. Before 2026-12-21 its list of models read "Fable 5.1 and later, Opus 5.5, Sonnet 5.5, and Haiku 5.5", and it said the cache was not kept on the three cloud setups.
- Turning the advisor on or off.
- Starting a subagent. It has its own separate cache.
- Loading a skill, entering plan mode, editing files.

Changing effort on a cloud provider or a gateway. Closed on 2026-12-21. For Amazon Bedrock, Google Cloud's Agent Platform and a Claude apps gateway, two sources published by Anthropic disagreed when they were read on 2026-12-15 and 2026-12-17, and this file recorded the point as open in version 2.1.4. They now agree.

- The Claude Code changelog, for version 2.1.347: "Improved `/effort` and `ultrathink` on Bedrock, Google Cloud and the Claude apps gateway: with newer models, changing effort keeps the prompt cache, and `ultrathink` runs its turn at xhigh".
- The prompt caching page, as read on 2026-12-21, now says the same in its own words: on those three, "keeping the cache requires Claude Code v2.1.347 or later". On 2026-12-15 and 2026-12-17 it still said that on those three "it works as on most models", which meant the cache was lost.
- So on those three an effort change breaks the cache before 2.1.347 and keeps it from 2.1.347, on the models listed above. Opus 5.6 and Sonnet 5.6 need 2.1.354 in any case.
- Still not stated: Microsoft Foundry. Neither the changelog entry nor the page's list names it, so check before relying on either behavior there.
- Still a way to lose the cache on those three: version 2.1.347 adds a beta header to their requests, and the changelog says a proxy that refuses it can be handled by setting `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`. By the page, an effort change has no cache hits when that variable is set. The quote, and a fix in 2.1.348 for proxies that refuse a new beta header, are in `claude-code-setup.md`, section 11.
- How to check. `/usage` shows a `Prompt cache (main)` line with the session's hit ratio and miss count (Claude Code 2.1.251 or later, the same page). The page also says that where a change would break a warm cache, "Claude Code asks you to confirm the change first".

Cache lifetime:

| Requests | Subscription, within plan usage | Usage credits, a key, or a cloud provider |
| --- | --- | --- |
| Main conversation | One hour | Five minutes |
| Everything else, which includes subagents | Five minutes, except a small set of helper requests that Anthropic controls on its servers, which get one hour | Five minutes |

- Source: Claude Code prompt caching documentation, read as raw text 2026-12-17. Before 3.0.0 the second row left out the exception. The page does not say which helper requests those are.
- To give a subagent a one-hour cache, set `experimental.cacheTtl: 1h` in its agent file, or the `subagentPromptCacheTtl` setting. A one-hour cache costs more to write, so it only pays for agents that pause for more than five minutes between turns.
- One fix in Claude Code 2.1.354, from its changelog, read 2026-12-21: "Fixed prompt cache misses after a restart in `claude -p` and Agent SDK sessions, caused by a hint about charts in the system prompt that came and went". So before 2.1.354 such a session could lose its cache at a restart.

Outside Claude Code. The lists above describe Claude Code. In an application that calls the Claude Platform directly, changing the top-level effort setting in the middle of a conversation does invalidate the cache. In Anthropic's test it cost 20 to 40 times what the same change cost when sent inside a message, a newer option that is in beta. So when comparing effort levels through the Claude Platform, run each level in a separate session (Anthropic's cost guide, https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence, read 2026-11-12 and again 2026-11-19).

## 6. Token overhead of agents

Observed once in Claude Code, November 2026:

- A helper agent that did not load project instruction files used about 5,000 to 10,000 tokens for a one-line task. An agent that loaded them used about 16,000 to 34,000.
- Seven trivial agent checks used about 97,000 tokens in all.

So starting an agent has a fixed cost. Do not start one for a lookup a single tool call can do.

From Anthropic's documentation:

- Agent teams use about seven times the tokens of a single session when teammates run in plan mode.
- A session open for hours uses more than its activity suggests, because the whole conversation is reread on every request. Clear between unrelated tasks.
- Auto mode's checks (Claude Code documentation, https://code.claude.com/docs/en/auto-mode-classifier-billing, read 2026-12-09). In auto mode, one of Claude Code's permission modes, a classifier checks actions such as shell commands before they run. Where the server does those checks, the page says they are part of the session's own model requests, "at no charge". Where the server's checks do not reach the session, most often because a gateway or proxy sits between Claude Code and Anthropic's API, Claude Code makes its own classifier requests, and those count toward token usage. Claude Code shows a notice when that happens. The page says the notice never appears on a Pro, Max, Ultra or Team plan. This moves no pick.
- Subagents behind a proxy. From the Claude Code changelog, not the documentation, read 2026-12-15, for version 2.1.345: "Improved costs behind an `ANTHROPIC_BASE_URL` proxy: status lines of subagents now use far fewer tokens". The entry gives no figure.

How the 5.6 models use tokens. From Anthropic's two prompting guides and the claude.dev post, read 2026-12-21.

- Sonnet 5.6 "works more thoroughly than Claude Sonnet 5.5 and can use more tokens on the same task". In Anthropic's testing it "pulled more tools into its context and cost around 10 percent more at default levels in Claude Code" (Sonnet 5.6 prompting guide).
- Opus 5.6 can read more than the task needs when it has search or document tools. For applications that call the Claude Platform directly, Anthropic gives a system prompt text that, in its testing, cut cost by 10 to 33 percent on document and research tasks and "slightly lowered scores on web research and workflow evaluations". Anthropic says its prompt texts are for such applications and need not be added to Claude Code (Opus 5.6 prompting guide).
- Opus 5.6 checks its work more. The claude.dev post of 2026-12-21: "Opus 5.6 does more checks than Opus 5.5 and waits for them to finish, so some tasks take longer." It suggests saying in the project's instructions how much testing is wanted.

## 7. How a user can measure their own usage

- In Claude Code, `/usage` shows the plan's limits and a breakdown of what used them, including the share from subagents, skills and plugins. Before Claude Code 2.1.354 its token totals could be two to three times too high. The changelog entry, read 2026-12-21: "Fixed `/usage` Stats showing token totals two to three times too high: each response now counts once, so your totals drop".
- Until 2027-01-03 a holiday promotion counts usage at half on most subscription plans (section 3). A reading taken during it does not hold afterwards.
- Read the weekly limit, and the Fable bar where there is one, before and after a representative piece of work.
- The measures worth tracking: tokens per accepted result, and how often a helper's output is used as is, fixed, or redone.
