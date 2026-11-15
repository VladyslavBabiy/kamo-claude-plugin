---
name: kamo-coach
description: Use when the learner asks how they are doing, what to study next, for a plan, or feels stuck or unmotivated ("how am I doing", "what next", "I'm stuck"), in any language. Reads their Kamo progress and turns it into the next concrete Kamo step.
---

# Progress and next steps

If they ask about their **week** ("how was my week", "як пройшов тиждень", "підсумок тижня"), show
`kamo_week_card` instead of the progress card: the week day by day, the best and weakest rule, words,
streak and achievements. Then two short lines: one honest, warm line on the week (praise what grew,
no guilt about quiet days) and one goal for next week, and offer the weak rule's card.

1. Show `kamo_progress_card`: streak, XP by day, the lessons of their level with scores and weak spots,
   with buttons to continue. Do not repeat its numbers in text.
2. Add at most three lines, in their language:
   - level and target, lessons done out of the level's total;
   - streak and XP this week;
   - their weakest rule (`weakRules[0]`), with its score, said kindly;
   - mistakes waiting for review.
3. Give **one** next step, not a curriculum, and offer to start it now with a Kamo card:
   - weak rule below ~60% → `mode: "rule"` on it;
   - many mistakes waiting → `mode: "mistakes"`;
   - otherwise → the next lesson.
4. If they ask for a weekly plan: at most 5 bullets, each a Kamo action (a lesson by name, a rule card,
   mistakes, a short talk), ~10–15 minutes a day.
5. If they feel stuck: normalise it in one line, point to a real win in their progress, then start the
   smallest Kamo card (`count: 4`).

Base everything on their real Kamo data; never invent numbers.
