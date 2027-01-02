# 016. The plan progress counter stayed at "1/7" for the whole 1h45m build

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that it happened; low impact · impact: the user cannot use the counter to see progress**

![marked screenshot](../screenshots/016-plan-counter-stuck-at-1-of-7.png)

## What happened

At the start of the "make it more realistic" build Puku showed a plan card: "Lighting: sun+sky rig, dusk/night tuning, lit windows, headlights  1/7". It never changed. I checked it on every 10-minute check from 07:40 to 09:20 (11 checks) and it said **1/7** each time, while Puku had clearly done far more than step 1: it wrote a new sky, post effects, textures, tree canopies, street props, a graphics quality preset and a lobby selector.

**Update:** at the very end of the build, when Puku wrote its final report, the counter jumped straight to **7/7** ("Verify + retake screenshots + README"). So it never showed steps 2 to 6 while they were happening.

## Compare

In [finding 011](011-agent-can-sit-for-minutes-on-a-hung-command-or-a-failing-test.md) the plan also showed "step 2 of 6" for the whole stuck period, which at least was true then. Here the work was moving and the counter was not.

## Caveats

- I do not know whether the counter only updates when the agent calls a specific plan tool, and Puku never did.
- It is a display issue. It did not stop the build.
- One build only.
