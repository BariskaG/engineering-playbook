# First-Time Setup Guide

> **Purpose**: Step-by-step instructions for deploying the Engineering Playbook.
> **Last Updated**: 2023-10-27
> **Maintained By**: Owner

## 1. Create the GitHub Repository

1.  Log in to your GitHub account.
2.  Create a new repository named `engineering-playbook`.
3.  **Visibility**: Set the repository to **Public**.
    - *Note*: ChatGPT Scheduled Tasks require the repository to be public to read the files without complex authentication. If future ChatGPT capabilities support authenticated access, private repositories can be used.
4.  Initialize the repository and push the local files created by the initialization script.

## 2. Upload Files

If you haven't already, push your local files to GitHub:

```bash
git remote add origin https://github.com/YOUR_USERNAME/engineering-playbook.git
git branch -M main
git add .
git commit -m "Initial bootstrap of Engineering Playbook"
git push -u origin main
```

## 3. Create ChatGPT Scheduled Task

1.  Open ChatGPT.
2.  Identify or create a Scheduled Task (depending on your specific automation tool or GPT implementation).
3.  Navigate to [`bootstrap/scheduled-task.md`](./scheduled-task.md) in this repository.
4.  Copy the content under the "Final Scheduled Task Prompt" section.
5.  Paste the prompt into your ChatGPT Scheduled Task configuration.

## 4. Configure Schedule

1.  Set the execution frequency to **Weekdays** (Monday to Friday).
2.  Set the preferred execution time (e.g., 09:00 AM) to align with your morning routine.

## 5. Maintenance

The repository is now live. Ensure that:
-   The AI has a valid URL to reach `context/ai-context.md`.
-   You commit changes to your learning progress and wins regularly.
-   The AI is instructed to update files via pull requests or by providing code blocks for you to commit.
