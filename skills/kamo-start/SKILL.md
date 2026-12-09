---
name: kamo-start
description: First run of the Kamo plugin. Use right after Kamo is connected, or when the user asks what Kamo can do here.
---

# Kamo: first run

1. Call `kamo_my_progress`.
2. In two or three short lines, in the learner's language:
   - greet them by name, and name the language of their Kamo course (`course.language`);
   - say what works here: Kamo cards with exercises from their own course, word flashcards with pictures
     and audio, grammar rule cards, explanations of mistakes in the chat, talks and role-plays in the language they learn,
     and the progress, XP and streak saved to the Kamo app. When they ask what Kamo can do here, give the
     whole list, including that Kamo remembers them between sessions (facts they told, their mistakes and
     short recaps, kept in their Kamo account), can run every day on a schedule, and teaches four languages (English, German, Spanish, Polish: Kamo
     switches their course when they ask, each with its own progress);
   - mention where they are (level and next lesson).
3. Give today's plan from `plan` and open its first step right away, as in the **kamo-lesson** skill.
   Do not ask whether they want to start.

From then on follow the kamo-lesson skill for the session and the kamo-tutor skill for everything else.
