![User story and AC writer](docs/cover.svg)

# User story and acceptance criteria writer

A Claude skill for business analysts, product owners and anyone who writes tickets. Give it a vague request, a customer email or meeting notes, and it gives back user stories with acceptance criteria a tester can tick off.

## The problem it solves

Requests rarely arrive ready to build. They come as "can you add a button" or three ideas mixed into one email. Turning that into good stories takes time, and it is easy to:

- write "As a user" instead of naming who actually needs it,
- describe the button they asked for instead of the need behind it,
- write acceptance criteria nobody can test ("should be fast"),
- quietly add scope nobody asked for.

This skill follows the steps a senior BA would: find the need, ask only the questions that block writing (with a recommended answer for each), split the work into small usable stories, then check each one before handing it over.

## What you get

For each request:

- a short summary of what is being asked and why,
- assumptions, listed rather than hidden,
- open questions, each with a recommended answer,
- stories in "As a ..., I want ..., so that ..." format, in build order,
- acceptance criteria as a checklist, covering errors, permissions, limits and empty states,
- what is out of scope, and ideas kept separate as suggestions.

See a full before and after in [examples/class-booking-cancellation.md](examples/class-booking-cancellation.md).

## Install

### Claude Code

Copy the `skills/user-story-ac-writer` folder into your personal skills folder:

- Windows: `C:\Users\<you>\.claude\skills\`
- Mac or Linux: `~/.claude/skills/`

Then ask Claude something like "write user stories from this email" and paste the email.

### Claude.ai or the Claude desktop app

Zip the `user-story-ac-writer` folder, then upload it under **Settings**, **Capabilities**, **Skills**.

## Make it yours

Open `SKILL.md` and edit the **Settings you can change** section at the top:

- change the story format to your team's,
- switch acceptance criteria to Gherkin (Given / When / Then) if your testers prefer it.

## Licence

MIT. Use it, change it, share it.
