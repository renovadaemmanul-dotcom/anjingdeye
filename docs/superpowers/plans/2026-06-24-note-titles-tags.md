# Note Titles and Tags Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make every body-stage deliverable include five same-topic titles, one recommended title, and ten relevant tags.

**Architecture:** Keep the behavior in the body-stage reference because it is only needed after a topic and account are selected. Store generated titles and tags in the existing `body.md` so each note remains a self-contained Obsidian asset.

**Tech Stack:** Markdown, YAML, PowerShell validation.

---

### Task 1: Define the body-stage contract

**Files:**
- Modify: `xiaohongshu-product-note-builder/references/note-body.md`
- Create: `xiaohongshu-product-note-builder/CHANGELOG.md`

- [x] Run a baseline check proving the old reference lacks five-title and ten-tag requirements.
- [x] Add title directions, recommendation rules, tag rules, output headings and self-check items.
- [x] Record the behavior change in the changelog.

### Task 2: Update the active T01 draft

**Files:**
- Modify: `xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/notes/T01/body.md`
- Modify: `MEMORY.md`

- [x] Replace the draft正文 with the user's supplied version without rewriting it.
- [x] Add five title directions with the user title marked as the recommendation.
- [x] Add exactly ten relevant tags.
- [x] Keep the draft gate and update project memory.
- [x] Run Skill, Markdown structure, title-count and tag-count checks.
