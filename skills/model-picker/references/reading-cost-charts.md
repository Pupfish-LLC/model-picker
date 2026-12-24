# How to read a score against cost chart

Last reviewed 2026-12-24. The method did not change at that review. One of the common mistakes at the end was widened and one was added, from what that review ran into.

Anthropic publishes charts that plot a benchmark score against the cost per task for each model at each effort level. This is the method used to turn those charts into picks. Use it when a new model or a new chart appears, or when the user wants to see the reasoning.

## The method

1. **Read every point.** Record the model, the effort label, the cost and the score. Note which points are unlabeled and how you worked out their labels (the order of the points, a footnote, the caption, a figure in the table). Where a chart is drawn into the page as SVG, a text format for graphics, the points can be worked out from the line coordinates and the axis ticks in the page's source. Check the result against every point the text states. It is still a chart reading.

2. **Draw the best value line.** This is the highest score each dollar can buy, joining the points that nothing else beats. A point below the line is dominated. Some other point, or a mix of two neighboring points, scores more for the same cost.

3. **Price each step.** Divide the extra cost by the extra points for each step up in effort.
   - Under about $0.50 a point: a good buy.
   - Above about $2 a point: rarely worth it.
   - A step that lowers the score: never.
   - These thresholds were set on charts where a task costs dollars. On a benchmark where a task costs cents, every step looks cheap by them. There, compare how many times the cost rises with the points gained.

4. **Compare only within one chart.** Each benchmark has its own cost scale. To compare two models that never share a chart, go through a model that both charts show, and treat the result as rough.

5. **Match the benchmark to the work.**

   | Work | Benchmarks to look at |
   | --- | --- |
   | Code changes in a repository | FrontierCode, FrontierSWE |
   | Long command-line sessions | Terminal-Bench |
   | Knowledge work | AA-Briefcase, GDPval, Remote Labor Index |
   | Search | WANDR |
   | Computer use | OSWorld |

6. **Trust charts where they agree.** Where two charts disagree, the choice is a judgment call, and a measurement on real work decides it.

7. **Allow for noise.** A gap of two or three points is within the normal noise of these benchmarks. Do not build a rule on it alone.

8. **Convert to plan terms.** Dollars per task are a stand-in. On a subscription what matters is how fast the work draws on the weekly limit and how full that limit is. Fable draws on the same weekly limit as the other models and uses it faster, by an amount Anthropic has not published (see `plans-and-costs.md`, section 3).

## Placing a new model

A new model and effort pair earns a place in the lineup only when it is on the best value line and either beats the current pick at the same cost or matches it for less. Whatever it dominates is dropped, with the reason recorded.

Do not place a model from its name, its tier or the maker's adjectives. Place it from its points on a chart.

Charts are not the whole placement. Before a new model takes a pick, read what its maker and others report about how it behaves on that kind of work: what it gets wrong, what it leaves out, and what has not been measured. A model can lead on score against cost and still be held back from work where it has a documented weakness or no measurement. A pick made in a model's first days is marked provisional, with what would change it. The Opus 5.6 and Sonnet 5.6 picks of 2026-12-21 were made this way (`evidence.md`, section 14).

## Common mistakes

- Comparing Elo scores across release pages, or across readings of one page made on different days. Elo is relative to the pool of models on each page, and it shifts as models join the pool.
- Comparing scores across benchmark versions. A new version usually changes the tasks and the grading.
- Reading a release table as if every score were at the same effort. Tables usually show each model's highest effort, which is rarely the effort worth paying for.
- Treating an effort level as the same amount of work on two models. Anthropic says of Opus 5.6 and Opus 5.5 that "a level doesn't mean the same amount of thinking on each". Compare two models at the same cost, or each at the effort it would be run at, not only at the same label.
- Treating price per token as cost per task.
- Mixing cost per task with cost per solved task. The first counts every attempt. The second divides the spend by the tasks that passed, so it is higher, and the gap grows as the pass rate falls.
- Setting a leaderboard's total cost for a whole run beside a cost per task. Divide the total by the number of trials first, and compare the result only within that leaderboard.
- Reading much into a benchmark near its ceiling. When every strong model scores above 90 percent, the benchmark shows cost differences more clearly than differences in capability.
- Treating a single run as settled. Anthropic's tables say which points are one run.
- Treating a chart reading as exact. Log-scale axes make small reading errors large.
