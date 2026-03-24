# git

Git is an open-source distributed version control system that helps teams track and manage code changes, collaborate seamlessly, and work on projects of any size. It keeps a history of every change, allowing you to revisit or restore previous versions, and makes it easy to fix mistakes without losing progress.

## What Is Git Version Control?

In software development, tracking changes, managing code versions, and collaborating smoothly are essential, and **Version Control Systems (VCS)** make this possible. Git is the most widely used VCS, helping developers work efficiently on personal projects or large team-based codebases.

**Tracks every change made to your project.**
**Maintains multiple versions without manual file copies.**
**Enables smooth collaboration across individuals and teams.**

## Version Control

Before starting to discuss Git, it is important to understand the concept of version control. In simple terms, version control is a system that tracks changes made to files over time. It allows developers to:

- **Save and track changes**: Every modification made to the codebase is recorded.
- **Revert to previous versions**: If something breaks or a feature doesn’t work as expected, you can revert to a stable version.
- **Collaborate**: Multiple developers can work on the same project without overwriting each other’s work.
- **Branching and Merging**: Developers can create branches for different features, work on them independently, and merge them back to the main codebase when ready.

## Introduction to GitHub and Its Workflow

GitHub is a web-based platform that hosts Git repositories and provides tools for version control, collaboration, and project management, helping teams work efficiently on projects of any size.

**Version Control**: Uses Git to track code changes and maintain complete history for easy rollback.
**Collaboration**: Supports team workflows with code reviews, discussions, and pull requests.
**Project Management**: Offers issues, pull requests, and project boards to track tasks, bugs, and enhancements.

## Key Features of GitHub

GitHub provides core features that support version control, collaboration, and automation throughout the development lifecycle.

- **Repositories**: Store project files and complete version history for new or existing projects.
- **Branching**: Develop features or fixes in parallel without impacting the main branch.
- **Pull Requests**: Propose changes, enable code reviews, and merge updates into the main branch.
- **Issues**: Track bugs, tasks, and enhancements with labels, assignments, and links to PRs.
- **Actions**: Automate testing and deployment with CI/CD workflows.

## GitHub Repository

A GitHub repository works like a project folder on the web, used to store, organize, and manage project files and code.

- Stores and organizes project files for different projects.
- Allows users to add, edit, and delete files.
- Public repositories let others report issues or suggest fixes via pull requests.

## Cloning Repositories

This is done to keep a copy of the repository on your desktop, and the changes you make in the Desktop files will also be reflected on the GitHub page.

## COMMIT

A commit is like a save point in the project.

It records a snapshot of files at a certain time, with a message describing what changed.

One can always go back to a previous commit if need to.

Here are some key commands for commits:

```bash
git commit -m \"message\" - Commit staged changes with a message
git commit -a -m \"message\" - Commit all tracked changes (skip staging)
git log - See commit history
```

## push — Upload to Remote (GitHub)

Send your commits from local computer → GitHub.

**Command**
```bash
git push origin main
```

**Visual**
Your Laptop  ───push──▶  GitHub

commits exist only locally until you push.

## pull — Download Latest Changes

Get updates from GitHub to your computer.

**Command**
```bash
git pull origin main
```

**Visual**
GitHub ───pull──▶ Your Laptop

Before starting work so you don’t overwrite teammates’ code.

**Pull** = sync your project with remote version.

## branch — Work Separately

A branch is an independent copy of your project timeline.
You can experiment safely.

**Example**
main → stable code
login-feature → new work

**Commands**
```bash
git branch feature-login     # create branch
git checkout feature-login   # switch branch
```

(or modern)

```bash
git switch -c feature-login
```

**Visual**
main ────────●──────●
              \
               ●──●  feature-login

**Branch** = parallel universe for coding.

## merge — Combine Branches

Bring changes from one branch into another.

**Command**
```bash
git merge feature-login
```

(run inside main branch)

**Visual**
Before:
main ─────●
           \
            ●──● feature

After merge:
main ─────●────●

**Real Use**

After finishing a feature:

merge into main
project updates

**Merge** = combine finished work.

## Pull Request (PR) — Request to Merge (Team Workflow)

A pull request is: Requesting the team member to review first and then merge

**Workflow**
1. Create branch
2. Push branch
3. Open Pull Request on GitHub
4. Team reviews
5. Merge approved

**Visual Workflow**
Create branch
     ↓
Commit changes
     ↓
Push branch
     ↓
Open Pull Request
     ↓
Review
     ↓
Merge

**Pull Request** = permission request to merge code.

## Merge Conflict

A merge conflict happens when Git doesn’t know which change is correct while combining branches.
Two people (or two branches) changed the same part of the same file differently.

## When Merge Conflicts Happen

Most common cases:

- Same file edited in two branches
- Same line modified differently
- One branch deletes file, other edits it
