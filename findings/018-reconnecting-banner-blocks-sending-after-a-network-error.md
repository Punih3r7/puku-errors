# 018. After a network error, "Puku is reconnecting" blocks sending for several minutes; the send button and the banner's Retry do nothing, only Enter worked

**Puku Editor 1.110.29 · DeepSeek-Flash Auto · confidence: high that it happened (three screenshots, timestamps) · impact: the user cannot send a message to the agent for minutes**

![marked screenshot](../screenshots/018-reconnecting-banner-blocks-send.png)

## What happened (2027-01-02, Days Gone build)

1. 11:11: Puku showed "Couldn't reach the model. A network error stopped the request after retries" ([finding 015](015-network-error-stops-the-agent-and-needs-a-manual-retry.md), second occurrence). I pressed **Try again**. It resumed and ran its test.
2. 11:24: the test was stuck on a screenshot stall. I typed a steering message into the chat box and pressed Enter. The chat showed "Interrupted" and then, under the box, the red banner **"Puku is reconnecting. Retry Send when this session is ready."** My text stayed in the box, unsent.
3. 11:25 to 11:27: I clicked the purple **send button** twice, about 40 seconds apart, and clicked the word **Retry** in the banner once. Nothing happened each time. The banner stayed.
4. 11:28: I clicked into the box and pressed **Enter**. The message was sent at once and Puku started working ("Command group failed", "Thinking it through"). The banner was gone.

So the banner was up for about **4 minutes**, during which the only working way to send was the keyboard Enter.

## What I checked

`github.com` returned 200 and a ping took 62 ms at 11:11. I did not re-check at 11:25. In the same minutes the agent was idle (its background test had already finished, the chat said "The background task finished successfully"), so it was not busy.

## Related

- [Finding 010](010-reconnecting-banner-stays-up-while-the-agent-works.md): the same banner stayed up 14+ minutes while the agent worked. Here it blocked sending while the agent was idle.
- [Finding 015](015-network-error-stops-the-agent-and-needs-a-manual-retry.md): the network error that came just before.

## Caveats

- One occurrence. The cause of the banner (my network, Puku's connection or the model service) is not known.
- I tried send (twice), Retry (once), Enter (once). I do not know if the banner would have cleared on its own at about the same time.
- The marked screenshot is from minute 3, taken before the last two attempts.
