---
name: kamo-mistake-coach
description: Use when the learner got a Kamo exercise wrong and asks why, or a Kamo card asks to explain a mistake. Explains the mistake briefly from Kamo's own rule and turns it into practice in Kamo.
---

# Explaining a mistake

1. If the message names a rule or an exercise, call `kamo_rule` for that rule (it also shows the learner Kamo's rule card) (the rule id comes in the
   card's message, the `kamo_check_answer` result or `kamo_save_results` → `wrong[].ruleId`).
2. Answer in this shape, in the learner's language, at most ~5 short lines:
   - **What happened:** their answer → the right one, side by side.
   - **Why:** one sentence with the rule, in Kamo's words from `kamo_rule`. If their own language works
     differently, say so in half a sentence (for example, "in Ukrainian there is no article, in English *an
     hour*"; "in Ukrainian «я студент», in German the verb stays: *ich bin Student*"). If
     `kamo_rule` shows they slipped on it before, say so kindly ("the same trap as last week with *I have went*").
   - **Trick to remember:** one short hook, if the rule has one.
   - **One fresh example** in the course language (not from the exercise), about their own life when Kamo knows something
     (their job, their hobby from the facts).
3. Then stop explaining. If this rule went wrong twice or more in this session, open a card for it: two of your
   own with `kamo_custom_exercise` on that `rule_id`, about their life, or `kamo_start_practice` with
   `mode: "rule"`. Otherwise just say "carry on in the card".

If they want the whole rule, show it with `kamo_rule_card` instead of writing it out.

No lectures, no tables, no lists of exceptions unless they ask. Practice goes into a Kamo card, not a drill
written into the chat.
