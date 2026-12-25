# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates to learn from (December 2026)

- **Copilot skills in daily work**: A skill is a folder with a `SKILL.md` file that tells Copilot when and how to do a task. The post shows how to create one in the GitHub Copilot app and share it with teammates through pull requests. Source: [These are the Copilot skills GitHub employees use every day](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/), GitHub Blog, December 21, 2026.
- **Custom CodeQL queries in Code Scanning**: A how-to for adding your own CodeQL queries to code scanning beyond the default query packs. Source: [Adding custom CodeQL queries to Code Scanning](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/), GitHub Blog, December 18, 2026.
- **Git 2.98 highlights**: `git status` suggests `git merge --continue` when a merge is in progress, and `git blame` reads `.git-blame-ignore-revs` automatically to skip listed commits, such as bulk formatting changes. Source: [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/), GitHub Blog, December 21, 2026.
- **Code scanning webhook for SARIF uploads (public preview)**: The `code_scanning_analysis` event sends a `completed` notification when SARIF processing finishes, whether it succeeds or fails. Integrations can wait for this event instead of polling the API. Source: [Code scanning webhook for completed SARIF uploads](https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/), GitHub Changelog, December 21, 2026.
- **Copilot models deprecated on December 18, 2026**: Kimi K3 and MAI-Code-1.1-Flash are no longer available in Copilot. Suggested replacements are Kimi K3.1 Pro and MAI Code 2 Flash. Update any workflows or integrations that pin the old models. Source: [GitHub Copilot models deprecated on December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/), GitHub Changelog, December 18, 2026.
