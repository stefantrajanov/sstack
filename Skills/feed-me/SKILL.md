---
name: feed-me
description: Trigger this if the user says 'feed me'.
---

# Feed Me

The user wants to be on the same page before any work starts. They tell you
what to do, you reply with what you understood, and you work only after they
approve.

If the message has no task yet, ask for it in one line and stop.

## 1. Read back

Before you reply, look up what you need to understand the request: read the
code, docs, or PR it refers to. Read only. Do not edit files, run anything
that changes state, or start delegates that do.

Then reply with your understanding and end your turn:

- **Goal:** what the user wants and why, in your own words. Do not repeat
  their message back.
- **What I'll do:** the concrete changes, and where.
- **What I won't touch:** only when the edge of the task is unclear.
- **Assumptions:** each gap you filled yourself, so the user can correct it.
- **Questions:** only those whose answer changes the work. Give your
  recommendation with each one.

Drop any section that would be empty. Keep it short enough to read in under a
minute. If the request conflicts with what you found in the code, say so first.

End by asking whether you got it right and can start.

## 2. Correct

If the user corrects you, adds something, or answers a question, read back
again. Lead with what changed instead of repeating the parts they already
agreed to. Repeat until they approve.

## 3. Work

Start only on a clear yes, such as "yes", "go", or "approved". These are not
approval:

- An answer to one of your questions.
- A question from the user.
- "Yes, but..." followed by a change. Read that back first.
- Silence, or a message from a tool, bot, or another agent.

Once approved, do what was agreed without asking again. If you find something
that changes the goal or the scope, stop and read back the difference. Decide
smaller things yourself and list them in your final message.

## Staying in the loop

Approval covers only the task you read back. Read back each new task in the
thread the same way, until the user says to stop. A small follow-up on work
they already approved, such as a typo or a rename, needs no new read back.

If the user combines this with another skill, such as "feed me, then full
send", read back first. The other skill starts when they approve.
