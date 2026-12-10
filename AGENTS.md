# Instructions for AI coding agents

## Project

This repository contains Vogcar, a car-rental website for Casablanca. The Nuxt application lives in `vogcar/`; the repository root also contains Docker configuration.

## Shared workflow

- Read this file and the relevant project documentation before changing code.
- Treat the Git repository as the source of truth. Keep plans, handoffs, and code changes reviewable in Git.
- Before editing, inspect the relevant files and the current Git diff. Preserve unrelated user changes.
- Make focused changes that serve the requested task. Do not add dependencies or alter deployment behavior unless the task calls for it.
- Follow the existing Vue/Nuxt structure and conventions. Keep user-facing copy in the language already used by the relevant page or component.
- Never commit, push, publish, or deploy unless explicitly asked.
- In a handoff, state the goal, files changed, decisions made, and remaining work. Mention verification only when it was actually run.

## Project commands

Run application commands from `vogcar/` using pnpm:

- `pnpm dev` — start the development server.
- `pnpm lint` — lint the application.
- `pnpm typecheck` — run Nuxt type checking.
- `pnpm build` — build the application.

Use the command relevant to the change when verification is requested or needed. Do not claim a command passed unless it was run.

## Coordination

- Keep task status and project decisions concise and link them to the relevant Git changes when using an external tracker such as Notion.
- Avoid having multiple agents edit the same files at the same time. Review the diff before handing work to another agent.
