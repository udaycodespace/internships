<p align="center">
  <img src="assets/internships-banner.svg" width="100%" alt="Internships, one repo, lost commits">
</p>

> [!NOTE]
> **Status: 🚧 In progress.** The structure is settled, but the content is being rewritten with what I know now. Target: **2027**.

## What This Is

Everything from my onsite and remote internships in one place: notes, assignments, practice and projects. It started as dozens of tiny repos and I merged them into this one.

## The Backstory

I used to have 50-60 repos, all tiny. A small standalone repo never felt like a *real* repo to me. I kept noticing every small detail that was missing, and it bugged me until I decided to fix it by merging everything into one.

```mermaid
sequenceDiagram
    autonumber
    actor Me
    participant Mini as 50-60 Mini Repos
    participant OCD as My OCD
    participant Big as This Repo
    participant History as Commit History

    Me->>Mini: Create a repo for every small thing
    Mini-->>Me: Feels scattered, not like real repos
    OCD->>Me: "Merge them all. One clean repo."
    Me->>Big: Move everything in
    Big-x History: Original commits don't carry over
    Note over History: ~300-400 commits from 2025, gone
    Big-->>Me: Clean, organized, and history-less
    Me->>Me: Worth it? Ask my OCD
```

> [!CAUTION]
> The mini repos were merged by copying files over, not by preserving history, so the **~300-400 commits from 2025 are gone** for good. The work is intact but the timeline isn't. Lesson learned: if you merge repos, do it with `git subtree` or `git filter-repo` and keep the history.

## What's Inside

| Folder | What's in it |
| --- | --- |
| `onsite/` | Notes, assignments and projects from the onsite internship |
| `remote/` | Notes, assignments and projects from the remote internships |
| `artifacts/` | Certificates and previews, including Full Stack MERN and SmartBridge |

## The Best Work Isn't Here

The projects I'm proudest of live in their own standalone repos, because they deserve their own history:

- **LearnHub**
- **CampusVentHub**

This repo is for the *journey*. Those repos are for the *result*.

## Status

- [x] Merge every mini repo into one
- [x] Reorganize into `onsite/`, `remote/` and `artifacts/`
- [x] Move the best projects out as standalone repos
- [ ] Rewrite the notes with my current knowledge
- [ ] Improve the old assignments and projects
- [ ] Add the missing certificates and previews
- [ ] Write the real README for each internship

I'm not finding much time right now, so this is slow. It will get done.
