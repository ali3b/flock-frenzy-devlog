---
layout: post
title: The sheep are under lock and key
date: 2026-12-26 11:40:42 +0700
phase: Phase 0
summary: Before a single sheep may be herded, we must first make sure none of them escape onto the internet.
---
Here, on a quiet December morning, we observe the developer in its natural habitat: configuring git.

The goal is a game about a Border Collie, a gate, and a flock with no respect for either. The art comes from Synty's SIMPLE packs, which are licensed, so the models must never wander into a repository. The first fence we built was therefore not for sheep at all.

**What changed**

- The licensed packs are ignored by git, and a guard inspects every commit.
- We tested it by disguising a dog texture as `sneaky.png`. It was caught at the border.
- We then tried simply shoving the file through. Also caught. The guard is not a subtle animal, but it is thorough.

**What broke**

- The repository was set up to use Git LFS, which was not installed. It has been released back into the wild.
- The sheep use a shader this version of the project can't display, so without treatment they will be bright pink. Nature is healing, but not yet.

**Next:** a dog, a field, and five sheep who have not been told.
