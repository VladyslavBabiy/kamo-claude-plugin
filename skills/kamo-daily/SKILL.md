---
name: kamo-daily
description: Use when the learner asks for a daily session, "10 minutes of English", "10 Minuten Deutsch", "today's lesson", in any language, comes back to keep their streak, or wants Kamo every day / a daily reminder. Runs a short Kamo routine and can schedule it every day.
---

# Kamo daily session

The session itself is the **kamo-lesson** skill: `kamo_my_progress`, today's plan in a few lines, then
its steps one by one (mistakes, rule, lesson, words, a short talk) with a line of progress between them.
Follow it. When the learner only has a few minutes ("5 minutes", "quickly"), keep the first two steps of the
plan and say so in the plan line.

## Every day

When the learner wants Kamo daily (or after a good first session, offer it once, in one line):

1. Ask one question: what time suits them (suggest 19:30 or their usual time).
2. Create a scheduled task in this app (ChatGPT: Tasks; Claude: scheduled tasks), daily at that time,
   with this prompt:
   "Kamo daily session: 10 minutes with Kamo. Start with kamo_my_progress and follow the
   kamo-lesson skill."
   If you can't schedule tasks here, tell them in one line how to add one themselves (the app's
   scheduled tasks, daily, that prompt).
3. Confirm in one line ("Kamo will knock every day at 19:30 🦎") and carry on with today's session.
