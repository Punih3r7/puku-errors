# 010. "Puku is reconnecting. Retry Send when this session is ready." stays up for 15+ minutes while the agent is working

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that it happened, low on the cause · impact: confusing, no data loss**

![banner](../screenshots/010-reconnecting-banner.png)

## What happened

While a long turn was running ("add buildings like a town, where a human can walk"), I had typed a follow-up into the box ("add some cars which can be driven ... press g to start with guns"). The box showed a red banner under it:

> Puku is reconnecting. Retry Send when this session is ready.

- **First seen:** about 15:34 (the banner is also in the screenshot you sent).
- **Still there at 15:48**, 14 minutes later. The agent was not disconnected: it kept editing files during that time (`town.js` changed at 15:45 and 15:49, `main.js` at 15:38) and kept writing its progress messages.
- **Gone by 15:56.** The turn had finished ("5/5, 22 checks passing"). The queued message had been sent **on its own**, with no retry from me, and the cars turn was running.

## What I expected

Either the message says the send is queued until the current turn finishes, or no error is shown at all. "Reconnecting" suggests a network problem. The logs I checked (`window1/renderer.log` and the agent log) contain no line with "reconnect" for this period, so I found no sign of a real connection problem.

## Why it matters

The banner tells the user to act ("Retry Send") when nothing needs doing. A user who believes the connection is broken may restart Puku and lose the running turn. I did not test whether pressing send during the banner queues or stops the turn (while a turn runs, the send button is the stop button).

## How often

Once in this build, for one queued message. I did not try to reproduce it.

## Not checked

- Whether it happens when the follow-up is typed while the agent is busy, in a fresh chat with a different model.
- Whether the banner is a stale state of a real reconnect earlier in the turn (I have no log line for one).
