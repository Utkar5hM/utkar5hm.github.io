---
title: Undo the last commit without losing work
date: '2026-12-03'
description: "Take a commit back and keep its changes."
note_type: trick
---

Keep the changes staged:

```bash
git reset --soft HEAD~1
```

Keep the changes in your files, but unstaged:

```bash
git reset HEAD~1
```

If you already pushed the commit to a shared branch, add a new commit that reverses it instead of rewriting history:

```bash
git revert HEAD
```
