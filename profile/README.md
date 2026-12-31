# Turn busywork into AI bots you own

Say a job once to your AI agent. [twok](https://twok.ai) makes it a bot that does it again without you: on a schedule, after another job, or when you ask.

- **On your computer.** A laptop, a Mac mini, a Linux server or your own cloud. Free, no account.
- **AI only where it is needed.** Plain code does the steps that need no thinking, for $0. You choose the AI for the rest.
- **You can read every step.** Set a job to ask first, and nothing is written before your yes.

```sh
curl -fsSL https://twok.ai/install.sh | sh
```

Or paste this into Claude Code, Codex, Cursor or any other agent: `set up twok - https://twok.ai/llms.txt`

## The pull request reviewer

[![twok pull request review](review.png)](https://twok.ai/use-cases/pull-request-review)

Six AI readers look for bugs in a pull request, each with its own question. Two checks drop the weak ones. [How it works, and how it was measured next to other tools](https://twok.ai/use-cases/pull-request-review).

[See it on a real pull request](https://github.com/alexandre-sarfati/supacrm/pull/9): we removed a lock on purpose, and the bot found it. It runs from [one workflow file](https://github.com/alexandre-sarfati/supacrm/blob/main/.github/workflows/twok-review.yml).

```sh
curl -fsSL https://twok.ai/install.sh | sh -s -- add review-pull-requests
```

**Did we comment on your pull request?** A person approved that comment before it was posted. If it is wrong, or you do not want more, reply to it: a person reads the answers.

[Website](https://twok.ai) · [Docs](https://twok.ai/docs)
