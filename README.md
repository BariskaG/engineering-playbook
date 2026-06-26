# Engineering Playbook

> **Purpose**: Centralized knowledge base and persistent context for a Senior .NET Backend Engineer's professional growth and ChatGPT Scheduled Tasks automation.
> **Last Updated**: 2023-10-27
> **Maintained By**: Owner (Senior .NET Backend Engineer)

## Purpose of Repository

This repository serves as a persistent, AI-readable knowledge base designed to orchestrate the career development and daily operations of a Senior .NET Backend Engineer. It acts as the "long-term memory" for AI assistants, specifically ChatGPT Scheduled Tasks, ensuring that every interaction is grounded in the owner's professional profile, current goals, and established technical standards.

By maintaining this playbook in Git, the owner ensures version-controlled history of their career progress, technical insights, and learning journey.

## Folder Overview

- **[context/](./context/)**: The primary entry point for AI assistants. Contains the global system context and behavioral rules.
- **[bootstrap/](./bootstrap/)**: Resources for rebuilding the system and setting up ChatGPT Scheduled Tasks.
- **[profile/](./profile/)**: Detailed professional profile, career goals, and communication preferences.
- **[learning/](./learning/)**: Active learning roadmap, current modules, and weekly study plans.
- **[knowledge/](./knowledge/)**: Structured technical indexes for .NET, Azure, AI, and Architecture.
- **[jobs/](./jobs/)**: Career preferences, target roles, and location requirements.
- **[news/](./news/)**: Curation of technology interests and industry focus areas.
- **[projects/](./projects/)**: Tracking of active technical projects and milestones.
- **[quizzes/](./quizzes/)**: History of knowledge assessments, strengths, and areas for improvement.
- **[journal/](./journal/)**: Weekly wins and professional achievements.

## How ChatGPT Scheduled Tasks Use This Repository

ChatGPT Scheduled Tasks are configured to access this repository (typically via its public URL) to perform the following:

1.  **Initialize Context**: The AI reads `context/ai-context.md` first to understand its identity, the owner's profile, and the rules of engagement.
2.  **State Management**: The AI checks `learning/current-module.md` and `projects/active-projects.md` to identify what to focus on during a given session.
3.  **Knowledge Retrieval**: The AI uses the `knowledge/` indexes to provide answers consistent with the owner's tech stack and architectural preferences.
4.  **Scheduled Execution**: On a weekly or daily basis, the AI can suggest plans (using `learning/weekly-plan.md`) or review progress (updating `journal/wins.md` or `quizzes/history.md`).

## How to Maintain It

-   **Atomic Commits**: Update files as soon as progress is made (e.g., finishing a learning sub-topic or completing a project milestone).
-   **Weekly Review**: Every Friday, update the `journal/wins.md` and review the `learning/weekly-plan.md`.
-   **Metadata Updates**: Ensure the "Last Updated" field in the metadata section of each file is updated during significant changes.
-   **Single Source of Truth**: Keep behavior and rules in `context/ai-context.md` and data in their respective folders.

## How to Extend It

To add new sections:
1.  Create a new folder with a descriptive name.
2.  Add a `README.md` to that folder explaining its purpose.
3.  Update the root `README.md` (this file) to include the new folder in the overview.
4.  If the extension requires new AI behavior, update `context/ai-context.md` accordingly.
