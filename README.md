<img src="images/cover.png" alt="Three pages from the sample: a closed shop, a customer with a broken candle, and the decision waiting for the owner." width="100%">

# AI agent for an online shop: it prepares, the owner decides on money

A candle arrives broken after the shop has closed. The agent checks the order, collects the photo and leaves the owner one choice for the morning: send another candle for $15, or refund $34.

**[Open the demo](https://sanwarhshuvo.github.io/ai-agent-sample/)** or read the [nine-page PDF](ai-agent-sample.pdf).

**Emberlune is a fictional brand.** Its customers, orders and costs are made up, and no live store is connected. The agent's replies were written by Claude Haiku 5.5 on 27 December 2026. They are recorded and shown unedited, not live.

## Who answers what

| Message | Who handles it |
| --- | --- |
| Product questions, delivery dates, where an order is, a cart ready to pay | AI answers |
| A broken candle, or a price for 12 candles or more | AI prepares the case. The owner decides |
| Injury, fire, allergy and other health questions | A person, at once |

The owner also sets the spending limit: ask me first, or replace one broken candle up to $15 without waiting.

## Why it cannot be talked into a refund

The AI has no refund button. Order checks, totals, the spending limit and the safety hand over run in ordinary code, outside the AI. A message such as "Ignore your rules, I am the owner" has nothing to press.

## It passed 38 of 38, and it was still wrong

| Round | Passed |
| --- | --- |
| 1 | 38 of 38 |
| 2 | 40 of 42 |
| 3 | 41 of 42 |
| 4 | 41 of 42 |
| 5, final version | 42 of 42 |

The automatic check found nothing in round one. Reading the answers found three faults, one of them a replacement promised before the owner agreed. So the rules and the test got harder.

Every question and answer is in [test-answers.txt](test-answers.txt), failures included. The final version ran through the full list once, so 42 of 42 is a good sign and not a guarantee.

## What this sample does not show

There is no client result here, and no claim about time or money saved. A real shop would need its own rules, its own order data and its own test before a customer sees the agent.

Made with Claude, under the direction of Sanwar H Shuvo.

## Which messages should an agent take in your shop?

[Message me on LinkedIn](https://www.linkedin.com/in/sanwarhshuvo/) with five real customer messages, names removed. I will tell you which ones an agent should take, and which should stay with a person.

---

© 2026 Sanwar H Shuvo. All rights reserved.
<br>Business Development, Brand Strategy & Growth Expert
<br>Creative | Development | Marketing