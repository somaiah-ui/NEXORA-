# NEXORA · World Lab

What happens to a traffic queue if a blocked road reopens six minutes earlier? NEXORA lets you pause at a turning point, change one decision and see both timelines advance on the same clock.

**[Launch NEXORA](https://royal-grass-49ff.aaryansomaiah26.workers.dev/)** · [Explore the walkthrough](#a-traffic-experiment) · Built by [Aaryan Somaiah PP](https://github.com/somaiah-ui)

![NEXORA's globe, scenario input and location controls](media/world-lab.jpg)

## A traffic experiment

The highway scenario removes 65% of normal capacity for 12 minutes. At minute five, split the timeline and reopen the road at minute six. Both futures inherit the same queue and arrivals. In this illustrative run, by minute eight the original queue reaches **316 vehicles**, while the branch has **143**. A third baseline shows what would happen if the road stayed open throughout.

![The same checkpoint with two different road-clearance times](media/traffic-comparison.jpg)

## What you can explore

| Mode | What it does |
| --- | --- |
| Traffic and coffee sandboxes | Simulate queueing or single-product pricing, compare a no-event baseline, and vary an uncertain input. These run without keys. |
| Coffee sales backtest | Fit demand on the earliest 70% of daily records, then score later sales against a weekday benchmark in cups per day. |
| Custom timelines | Choose a country or region, describe a change, and follow conditional outcomes. Connect one model key to generate a timeline and compare it with a no-event baseline. |
| Deep Research | Add a CSV profile or optional Tavily search. Inspect source excerpts, alternative explanations, assumptions to vary and missing measurements. |

## Connect a model

Open **Connect API keys** below the scenario box. Choose Gemini, OpenAI or Anthropic, enter your key and select a model. For an OpenAI-compatible service, enter its HTTPS API base URL, exact chat model ID and key. The endpoint must support Chat Completions and allow requests from your browser.

One model key enables custom timelines and Deep Research. You can connect up to four keys in total and switch the active model. Add Tavily if you want the simulation to retrieve web evidence. Keys stay in page memory and connecting or running a model can use your provider quota.

## How it works

JavaScript runs the numerical models and renders the globe and tabletop scenes in Canvas. The dashboard-upload edition contacts providers directly from the browser. The browser saves worlds locally. Connecting a provider uses the visitor’s quota. Deep Research sends the selected scenario and, when supplied, column names and summary statistics to the model. The coffee backtest runs locally.

The numerical models use declared assumptions. A location sets the scope for research; selecting a place does not automatically calibrate local demand or road capacity. A matched quotation establishes that text appeared in a retrieved excerpt. The validity of a conclusion still depends on source quality and the scenario assumptions.
