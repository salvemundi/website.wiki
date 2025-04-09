# 🛠️ Task and Issue Management Guidelines

These rules define how developers should create, manage, and resolve tasks/issues in Git repositories. Following these guidelines helps keep our projects organized, transparent, and efficient.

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

------hier moeten we het nog ff over hebben???⬇️
- **Assign a Priority**  
  Use labels or tags to mark priority (`low`, `medium`, `high`, `critical`).

---

## 2. 🗂️ Assigning and Ownership

- **Assign Yourself When You Start**  
  This signals ownership and prevents duplicated work.

- **Unassign When You Stop**  
  If you stop working on an issue, unassign yourself and leave a comment on status. When you want to continue working on the issue later in time, keep yourself assigned and in the status `in progress`

- **One Assignee Per Issue**  
  If multiple people work on it, split into subtasks or clearly define roles in comments.

---

## 3. 🔄 Workflow & States

Use and respect issue states:

- `Open`: New or in progress
- `in progress`: working on it
- `In Review`: Undergoing code review
- `needs documentation`: only needs documentation
- `Blocked`: Waiting on something else
- `Closed`: Completed and merged

Update the status as progress is made.

---

## 4. 🔗 Referencing in Commits & PRs

- **Reference Issues in Commits and branches**  
  Include issue numbers in commit messages:  
  `(#34)Fix: prevent crash on null user `

- **Close Automatically with PRs**  
  Use keywords to auto-close:  
  `Fixes #42`, `Closes #108`, etc.

---

## 5. 💬 Communication & Comments

- **Leave Contextual Comments**  
  Explain what you did or what’s needed. Treat issues as documentation.

- **Use Checklists for Larger Tasks**  
  Helps track subtasks and progress:

  ```markdown
  - [x] Design database schema
  - [ ] Implement API
  - [ ] Add tests
    ```
