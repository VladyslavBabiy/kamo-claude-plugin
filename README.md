# Kamo — learn a language with your Kamo course in Claude

Kamo teaches English, German, Spanish and Polish to Ukrainian, Polish, Czech and Slovak speakers, from A1 up. This plugin brings
your Kamo course into Claude: Kamo leads a short daily lesson from your own course, opens interactive exercise
cards, explains grammar from the course's own rules, talks with you in the language you learn, at your level, and saves your XP,
streak and progress to your Kamo account, the same as in the Kamo app.

## What you need

A free Kamo account. Install Kamo from the [App Store](https://apps.apple.com/app/id6826158483) or
[Google Play](https://play.google.com/store/apps/details?id=school.kamo.app) and sign in with Google or Apple.
When you first use the plugin, Claude asks you to connect Kamo: a Kamo page opens at mcp.kamo.school, where you
sign in the same way as in the app (or approve a code in the app: Profile → Connect an AI).

## What it includes

- **The Kamo connector** (`.mcp.json`): the remote MCP server at `https://mcp.kamo.school/mcp`, with OAuth
  sign-in. It gives Claude your level, progress and today's plan, opens exercise, word, rule, flashcard, comic and
  progress cards, grades your answers on Kamo's server and saves the results to your account.
- **Skills** that tell Claude how to teach the way Kamo does:
  - `kamo-lesson` — today's plan, step by step, with a line of progress between the steps;
  - `kamo-tutor` — what to do for each kind of request, and how Kamo teaches (practice in Kamo cards, grammar
    from Kamo's rules, switching between your courses);
  - `kamo-talk` — a conversation in the language you learn, at your level: a warm-up, one weak topic in small steps, free talk,
    quiet corrections;
  - `kamo-roleplay` — scenes such as a job interview or a café, with a debrief at the end;
  - `kamo-mistake-coach`, `kamo-coach`, `kamo-daily`, `kamo-start`.

## Your data

The plugin runs no code on your computer. Claude sends Kamo's tools only what each tool needs (for example the
answer you chose in a card), and Kamo's server reads and writes your Kamo progress and a few short notes Kamo keeps
about your learning (facts you share, events to ask about later, mistakes to bring back). The conversation itself
is never sent to Kamo. Details, and how to disconnect and delete the data, are in the
[privacy policy](https://kamo.school/en/privacy) and on [kamo.school/en/ai](https://kamo.school/en/ai).

## Support

Write to [support@kamo.school](mailto:support@kamo.school).
