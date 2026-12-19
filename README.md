# High Loper: making room for the run

**Public case study · Source code remains private · Last reviewed December 19, 2026.**

High Loper is a responsive barrel-racing logbook. I conceived the product, designed its identity and experience, and built it with AI-assisted development. My responsibilities span product decisions, interface design, implementation review, and releases.

## I built a logbook—and still reached for a spreadsheet

I wanted one place for horses, runs, care records, and the costs of competing. But at a race, I often went back to my Google Sheet. I needed to record a horse, time, and arena quickly. The rest could wait.

That gap changed the design problem. Having the right fields was not enough. The product needed to support the moment when I actually had time to use it.

This iteration draws on my own use as a barrel racer and product owner. It is not a formal customer research study.

## Capture first, complete later

The primary action stays **Log a run**. A short form captures horse, time, arena, and date. An optional leader’s time provides an estimated division using half-second splits through 5D; it is an estimate, not an official result.

An early direction put too much into the quick form. Race days, classes, stalls, and RV details belonged in the product, but bringing them into quick entry recreated the burden I was trying to remove.

I kept the quick form small and retained the existing full form as a separate path. The Overview calls that path **Add event details**; the quick form currently labels its handoff **Use full event form**. The handoff carries an unsaved draft forward. The release documentation also describes enriching the same record after saving; the screenshots here demonstrate only the unsaved path. The full workflow retains multiple classes and race days, carryovers, penalties, no-time results, notes, and costs.

![Local Quick Log with Lightning, December 18, 2026, Sample Arena, a 16.842-second time, and 16.222-second leader time producing a 2D estimate.](media/quick-log-sample.png)

*Step 1 — Actual app components rendered locally with fictitious sample data. Capture the essentials; optional leader time gives an estimated division. The handoff link reads “Use full event form.”*

![Full event form after the unsaved handoff, retaining Lightning, Sample Arena, December 18, 2026, 16.842 seconds and leader time 16.222, with event name and class still pending.](media/add-event-details-sample.png)

*Step 2 — The unsaved draft carries the horse, date, arena, and both times into the full form. Event name and class are still pending. No Save run or Add Event submission was performed. This demonstrates draft transfer, not saved-record enrichment or production behavior.*

## Make the overview useful for the account that exists

I kept the large recorded-time summary and moved performance above training goals. The overview adapts to actual account history, rather than filling an empty account with example records. A sample logbook remains a separate, optional experience.

Context matters when interpreting a time. Horse and event type scope the recorded best; arena filters help narrow performance analysis. I also wanted missing financial information to remain distinguishable from a real zero.

Shared tables and dropdowns carry these decisions across views. For example, showing the slowest time alongside the difference between fastest and slowest makes that calculation easier to inspect.

![Desktop sample logbook with a large recorded-time summary, performance chart, and recent runs using fictitious records.](media/sample-desktop.jpg)

*Archived review capture of the sample logbook, using fictitious records. It illustrates the summary and performance hierarchy, not a real account or an empty-state comparison.*

## Teach through the actual controls

The marketing sample needed to show what people could click. I directed a desktop tour that highlights real controls and lets the visitor change the chart. An early tooltip covered the result it was explaining; another advanced before the change could be inspected. The revised flow leaves the result visible before Continue.

On mobile, the guided treatment took too much space. The alternative is a compact, optional demo with inline hints and focused views. Desktop and mobile teach the same product with different amounts of guidance.

![Desktop tour with a highlighted chart arrow, selected May 17 result, and guidance below the chart with a Continue action.](media/tour-chart-feedback.jpg)

*Archived tour iteration. The selected result stays visible while the guidance sits below the chart. This is an interaction-detail capture, not proof of the exact current production layout.*

![Compact mobile sample showing inline chart guidance, chart navigation arrows, and an action to open the selected run.](media/sample-mobile.jpg)

*Archived mobile-width review capture, using fictitious records. Inline hints replace the desktop tour. This is not physical-device testing.*

## What I owned, and how I built it

I owned the domain requirements, brand, product direction, interaction decisions, and acceptance of the result. I used AI tools to assist implementation, debugging, and specialist reviews; those reviews were not an external human research or engineering team.

The application uses React and TypeScript with Cloudflare services. Working on a live product also meant preserving existing workflows, reviewing changes for data implications, maintaining release notes, and moving toward shared components instead of repeated one-off implementations.

## What changed—and what remains unmeasured

The releases documented through 1.7.2 support lightweight capture and a separate path to complete event details. In my own review, it felt fast enough that I wanted to use it at a race. That is qualitative self-use feedback, not evidence of improved adoption or a measured reduction in entry time.

The next useful evaluation would observe racers logging a run, completing it later, and finding it again. I would measure completion, duplicate records, errors, and time to capture before making performance claims.

The lesson I would carry forward: model the full domain, but ask for only the information the current moment needs.

## Explore

- Product: https://highloper.com
- Application: https://app.highloper.com
- Source code remains private. This showcase contains selected writing and sample-data screenshots.

**Evidence baseline:** local changelog through 1.7.2, archived sample-demo review captures, and a fresh local sample-data capture of the unsaved Quick Log handoff. Screenshots use fictitious sample records. No application source code is included. No production or physical-device test is claimed.

## Related showcase

[Portfolio case study](https://github.com/yennie-dee/portfolio-case-study)
