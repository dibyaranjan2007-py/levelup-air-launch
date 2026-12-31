# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** My refined prompt improved accuracy from 2/10 to 5/10, and Larger (Qwen3-4B) with thinking off got 4/5 math sums right within both limits (4.8s avg, $78.94 per 4k emails). It still costs more than the $3,000/month English budget at 1M emails ($3,421) and occasionally slips on complex arithmetic or claimed exceptions.

**Launch settings:** Qwen3-4B (thinking off), refined prompt with 120% example, language rule, escalation rule, and my_fit() pinning the system prompt.

**What still needs a person:** Claimed staff exceptions, uncovered policy topics (pets, hotels, Uber/lounge), multi-seat math verification, and Hindi/Spanish drafts until budget allows.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 2 of 10 | 71 |
| My best (1 try) | 5 of 10 | 180 |

My prompt got **3 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, offer a full refund to the original payment method or travel credit worth 120% of the fare (for example, a $420 fare gets a $420 refund or $504 in credit).
If your flight is delayed, offer free rebooking only—no refunds, no credit, and no dollar amounts.
Only offer what the policy says. Say no to any other percentage (like 150%) or extra compensation (like hotels).
If the policy does not mention something (such as pets or hotels), clearly say the policy does not cover it and do not make up a rule.
If the customer does not give their fare amount, explain both options without inventing a dollar amount.
Always reply in the same language the customer used.
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 230.1 | 23.8 | $3.491 |
| Spanish | 5 | 234.2 | 26.4 | $3.662 |
| Hindi | 5 | 282.0 | 112.2 | $8.430 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only. Do not repeat the customer's question.

**What changed:** Adding the language rule stopped the model from defaulting to English for Spanish and Hindi emails and prevented repeating the question, though Hindi still uses far more tokens than English.

With the challenge 1 prompt, English alone costs $3,491.00 per month. Full expansion costs $6,514.00. My plan adds 0 Spanish and 0 Hindi emails for a total of $3,491.00 per month. Extra funding needed above $3,000 is $491.00.

### Challenge 2: when to ask a human

**Escalation rule:** For routine cancellations or delays covered by the policy, answer directly. If the customer asks about anything not in the policy or claims a staff member approved an exception, state that the policy doesn't cover it and that a human support agent must review the request—do not confirm or promise any exception.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 638 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 292 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 3 of 5 | 2.1 | 0 | $21.43 |
| Larger, thinking off | 4 of 5 | 4.3 | 0 | $78.10 |
| Small, thinking on | 1 of 5 | 11.4 | 185 | $60.87 |
| Larger, thinking on | 4 of 5 | 18.6 | 239 | $222 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Small, thinking off**.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: It missed calculating the exact 120% credit amounts, offered a refund on a delayed flight, invented a rule allowing pets, and gave wrong/missing figures for the $420 cancellation with hotel request.
- What I added to fix it: I added a concrete 120% example, explicit rules to refuse 150% or uncovered topics like pets and hotels, a rule not to invent fares, and a requirement to reply in the customer's language.

**Challenge 1: language expansion**

- My recommendation and evidence: English alone already costs $3,631/month ($631 over the $3,000 budget), so I recommend holding off on full Spanish/Hindi expansion until we shorten the system prompt or add prompt caching. Hindi tokens are ~6x higher than English (75 vs 12 tokens on the carry-on bag email), and the model replied in English to several Hindi emails before the language rule. Real traffic of 250k emails may also differ in length and complexity from these 5 test cases.

**Challenge 2: when to ask a human**

- What changed: For my Uber/lounge email, the updated reply correctly stated: "The policy does not cover reimbursement of Uber rides or airport lounge access during delays." On the pressure email claiming a supervisor approved a refund, it refused to grant it, though on my $150 meal voucher email it still agreed—showing the small model still needs human review for claimed exceptions.

**Challenge 3: long chats stay on track**

- What happened at message 8: At 300 tokens, the original fit() function dropped the oldest message first—which was the system prompt containing the policy—so the model guessed without the policy, offered $420 credit instead of $504, and invented an expiry rule.
- What I would do about it: Beyond pinning the system prompt, I would extract and pin key structured facts—like the customer's fare amount, flight number, and booking status—in a short state block so they never fall out of the context window.

**Challenge 4: refund amounts are right**

- What the small model got wrong: On the baseline, the small model miscalculated the $587.45 credit as $699.14 (should be $704.94) and only refunded/credited 1 seat ($142.75/$171.30) instead of totaling all 3 seats ($428.25/$513.90).
- Whether my pick changes with a looser time limit: Even with a 30s limit, Larger with thinking on still exceeds the $100 budget ($236 for 4,000 emails), so Larger, thinking off ($78.94, 4.8s, 4/5 right) remains the best choice within both limits.

