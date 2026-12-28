---
name: leaving-pr-comments
description: Use when the user explicitly asks to leave a comment on GitHub. Never comment on a PR otherwise.
---

# Leaving PR Comments

Never comment on a PR unless the user explicitly asked for that comment. This
covers top-level comments, inline comments, reviews, and replies to bots or
people. A request to file, review, babysit, or merge a PR is not a request to
comment. Put what you would have posted in your report to the user.

Prefix every agent-authored comment left on the user's behalf with this GitHub
note callout:

```md
> [!NOTE]
> 🤖 **Responding on behalf of <user>**

Actual comment starts here.
```

Use the user's name or GitHub login.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Keep the attribution inside the note and the actual reply outside it. The
context line must start with the robot emoji. Do not add a horizontal rule,
Setext underline, heading, signature footer, or a second attribution.

Apply this format to top-level PR comments, inline review comments, replies to
bots or reviewers, and written explanations used before resolving or
dismissing feedback. Do not add it to PR descriptions, commit messages, or text
the user explicitly asked to post verbatim without attribution.

Write the comment itself in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown. After posting, verify that GitHub returned the comment or review URL.
When you reply to a review thread, resolve it only after the reply was posted.
