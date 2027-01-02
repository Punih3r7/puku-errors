# 015. "Couldn't reach the model" stops a long build, with a manual "Try again" button

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that it happened; cause unknown · impact: the agent stops until a human clicks**

![marked screenshot](../screenshots/015-network-error-stops-the-agent-mid-build.png)

## What happened

During the "make it more realistic" build (a turn that had run about 1h45m), Puku stopped and showed: "Couldn't reach the model. A network error stopped the request after retries. Check your connection, then try again." with a **Try again** button. The last file it saved was at 09:05 and I found it stopped at 09:20, so it sat idle for up to 15 minutes until my 10-minute check.

## Checked on my side

At the moment I found it: `github.com` returned 200 and a ping to 1.1.1.1 took 5 ms. So my internet was up. I cannot tell whether the model service was down, rate limited, or whether Puku's own connection dropped.

## What I did

Pressed **Try again**. Puku resumed ("Thinking it through") and continued the build.

## What I expected

An automatic retry after a longer pause (the message says it already retried), or at least a notification that the work had stopped. Someone who leaves a long build running would come back to a stopped agent without knowing.

## Related

[Finding 010](010-reconnecting-banner-stays-up-while-the-agent-works.md) is the opposite problem: a "reconnecting" banner shown while the agent was working fine.

## Caveats

- One occurrence. I do not know how often it happens.
- The exact time of the error is not known, only the window (last save 09:05, found 09:20).
- I cannot see Puku's network log from the model side, so the cause is not known.

## Second occurrence (2027-01-02 11:11)

![second time](../screenshots/015b-second-network-error.png)

The same message appeared again, about 1h40m after the first, in a different chat turn (the "glitch fix" build, at plan step 10/10, during the final polish run). My network check at that moment: `github.com` returned 200 and a ping took 62 ms. I pressed **Try again** and Puku resumed. So it has now happened **twice in about 2 hours** of building, each time needing a person to click. The exact time of the error is not known, only that it was before 11:11.

## Third occurrence (2027-01-02 11:51), different message

![third time](../screenshots/015c-third-connection-error.png)

"The connection closed while receiving the model response." with the same **Try again** button, in the middle of the "Days Gone" build (plan step 1 of 9, Puku was writing its next step). Three failures in about 2h30m of building, each needing a person to click.

What I measured at that moment: this PC is on Wi-Fi only (`wlan0`), signal **-41 dBm** (strong), and a 10-packet ping to 1.1.1.1 lost **0 packets** (average 15 ms, worst 45 ms). So my local connection looked healthy. That makes the cause more likely to be on the path to the model service or Puku's own connection handling, but I cannot prove which. I still cannot see the model side.
