# 🧭 Way of Working — Git Workflow Guidelines

This page defines the rules and conventions for working with Git in this project. It includes everything from task management to branching and commit formats. Follow these rules to keep our work consistent and efficient.

---

## 📚 Table of Contents

- [🧭 Way of Working — Git Workflow Guidelines](#-way-of-working--git-workflow-guidelines)
  - [📚 Table of Contents](#-table-of-contents)
  - [1. ✅ Creating Issues](#1--creating-issues)
  - [2. 🗂️ Assigning and Ownership](#2-️-assigning-and-ownership)
  - [3. 🔄 Workflow \& States](#3--workflow--states)
  - [4. 🔗 Referencing in Commits \& PRs](#4--referencing-in-commits--prs)
  - [5. 💬 Communication \& Comments](#5--communication--comments)
  - [6. 📦 **Branching Strategy**](#6--branching-strategy)
  - [7. 📋 **Workflow Rules**](#7--workflow-rules)
  - [8. 💾 **Commit Format**](#8--commit-format)
  - [9. 🌍 **Code Format Rules**](#9--code-format-rules)

---

## 1. ✅ Creating Issues

- **Use Templates**  
  Always use the provided issue templates (e.g., Bug, Feature, Refactor) to ensure consistency.

- **One Topic per Issue**  
  Don’t mix unrelated concerns in one issue. Keep things atomic.

- **Use Clear, Actionable Titles**  
  Example: `Fix crash on login when password is empty` instead of `Login issue`.

- **Write a Descriptive Body**  
  - Explain **what** the problem/request is.
  - Include **reproduction steps**, if it’s a bug.
  - Add **acceptance criteria**, if it's a feature/task.

- **Label Appropriately**  
  Use labels like `bug`, `enhancement`, `urgent`, or `needs discussion`.

- **Assign a Priority** *(to be discussed)*  
  Use labels or tags to mark priority (`low`, `medium`, `high`, `critical`).

---

## 2. 🗂️ Assigning and Ownership

- **Assign Yourself When You Start**  
  This signals ownership and prevents duplicated work.

- **Unassign When You Stop**  
  If you stop working on an issue, unassign yourself and leave a comment on status. If you plan to come back to it soon, keep it `in progress`.

- **One Assignee Per Issue**  
  If multiple people work on it, split into subtasks or clearly define roles in comments.

---

## 3. 🔄 Workflow & States

Use and respect issue states:

- `Open`: New or unclaimed
- `in progress`: Actively being worked on
- `needs documentation`: Feature is done, only documentation left
- `In Review`: Undergoing code review
- `Blocked`: Waiting on something else
- `Closed`: Completed and merged

Update the status as you work through a task.

---

## 4. 🔗 Referencing in Commits & PRs

- **Reference Issues in Branches and Commits**  
  Always include the issue number in commit messages:  
  `(#7)Fix: unknown user error on login page`

- **Close Automatically with PRs**  
  Use GitHub keywords to auto-close issues:  
  `Fixes #7`, `Closes #42`, etc.

---

## 5. 💬 Communication & Comments

- **Leave Contextual Comments**  
  Describe changes or raise concerns in the issue itself.

- **Use Checklists for Larger Tasks**  
  Track subtasks and their progress:

  ```markdown
  - [x] Design database schema
  - [ ] Implement API
  - [ ] Add tests

## 6. 📦 **Branching Strategy**

Branches should follow the format:

    <prefix>/<issue-id>-<short-description>

**🔹 Prefix Options:**
- `feature/` – New features
- `fix/` – Bug fixes
- `refactor/` – Internal code improvements
- `chore/` – Maintenance or setup (e.g., config updates, deps)
- `hotfix/` – Urgent fixes to production
- `test/` – Experimental/testing code

**🔹 Issue ID:**
This links the branch to the related issue (e.g., 123).

**🔹 Short Description:**
Keep it short (2–3 words) and descriptive. Use kebab-case (lowercase with hyphens), no capital letters.

**🧪 Examples:**
- `feature/123-login-page`
- `fix/345-navbar-crash`
- `refactor/401-auth-handler-cleanup`
- `chore/110-update-eslint-config`
- `hotfix/999-prod-crash`

## 7. 📋 **Workflow Rules**

- Always use the issue tracker and to-do tables to organize your work.
- When starting a task, move it to **in progress** to claim it.
- When finished with the functionality, move it to **needs documentation**.
- Only after documentation is done, move the task to **needs review**.

## 8. 💾 **Commit Format**

All commits should follow this format:

    (#<issue-id>)<short-description>

**🔹 Issue ID:**
Prefix the related issue number with `#` (e.g., `#42`).

**🔹 Short Description:**
Clearly explain what the commit does. A longer description (body) is optional but recommended for context.

**✅ Example:**
    
    (#7)fixed unknown user error in login page

## 9. 🌍 **Code Format Rules**

- Use English for all code and comments.
- Use PascalCase for naming things like classes and components.
  - Examples: `MyFeature`, `UserLogin`, `MainHeader`

Stick to these rules and we all move faster. If something needs tweaking, propose the change — nothing here is set in stone.