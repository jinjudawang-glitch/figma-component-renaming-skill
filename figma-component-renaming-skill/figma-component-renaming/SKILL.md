---
name: figma-component-renaming
description: Use when cleaning, renaming, or locally taking over messy Figma components so they can be reused as a stable AI- and dev-friendly component system; especially when names are mixed Chinese/English, variants are inconsistent, wrapper modules are read-only remote instances, or page samples must be turned into formal callable components.
---

# Figma Component Renaming

## Overview

Turn an existing Figma page, component area, or sample set into a cleaner component system that AI and developers can both understand. Focus on renaming, layer cleanup, local takeover of read-only sources, and stable calling boundaries rather than visual redesign.

## Core Rule

Do not invent new visual components first. Start from real sources, clean their naming and boundaries, and only then decide what belongs in the formal callable set.

## When To Use

Use this skill when:
- a Figma file has mixed Chinese/English component names
- component set names, variant values, or internal layers are too messy for AI calling
- a remote source is read-only but clearly needs to enter the formal component system
- page samples or composition samples must be converted into callable wrappers
- the team wants component names to align with code-style naming
- AI keeps inventing components because the Figma source language is unstable

Do not use this skill when:
- the task is pure visual polishing
- the task is only about token extraction
- the component already has a stable formal source and only needs content edits

## Naming Standard

### Component names
- Use `PascalCase`
- Name by responsibility, not page position
- Good: `DesktopWidgetPanel`, `HomeworkEntryCard`, `ResourceFeatureCard`
- Bad: `做作业`, `页面右侧卡片`, `Frame 2147`

### Variant values
- Use `Key=EnumValue`
- Keep enum values in English
- Good: `State=Completed`, `Task=PhotoQuestion`, `Stage=Primary`
- Bad: `状态=完成`, `拍照讲题`, `小学`

### Internal layers
- Use semantic English names
- Good: `Header`, `Content`, `ActionRow`, `StatusWrap`, `Label/Title`
- Bad: `文本`, `矩形`, `上面标题`, `Frame 123`

### Chinese usage boundary
- Chinese can stay in visible business copy
- Chinese can stay in notes and explanations
- Chinese should not be the primary component-calling language

## Workflow

### Step 1: Lock the source set
Work only from real assets:
- component library area
- page samples
- composition samples
- remote published sources
- local takeover copies

Never start from:
- screenshots alone
- freshly redrawn components
- speculative names

### Step 2: Classify before renaming
Classify each candidate as one of:
- formal parent component
- formal child component
- support component
- sample-only composition
- page-only structure

If classification is unclear, do not force it into the formal callable set yet.

### Step 3: Rename top-down
Rename in this order:
1. top-level component / component set name
2. variant keys and enum values
3. first-level internal structure
4. critical second-level structure
5. only then decide whether deeper nested instances must be locally taken over

Do not spend time renaming every visible text node if the shell structure is still unstable.

### Step 4: Decide on local takeover
When the source is read-only but clearly needed long-term:
- create a local editable copy
- rename the shell correctly
- clean variant names
- clean first-level and key second-level layers
- treat the local copy as the new formal source

### Step 5: Update calling boundaries
After renaming, update three layers:
- full asset pool
- formal callable whitelist
- sample-only / do-not-call set

This prevents AI from confusing:
- formal components
- support pieces
- page samples
- composition samples

### Step 6: Validate with a real page
Use the cleaned components to reproduce one real page structure.

Validation questions:
- can the page be built with real components only?
- can it be built without scaling?
- does AI stop inventing components?
- are remaining gaps real gaps or just whitelist omissions?

## Hard Rules

- Do not invent new components before exhausting real sources.
- Do not use screenshots as the source of truth for component naming.
- Do not mix parent-component and child-component plans in the same calling layer.
- Do not scale real components just to make a test pass.
- Do not treat page samples or composition samples as formal callable components unless they have been formally taken over.

## Fast Decision Table

| Situation | Action |
|---|---|
| Component name is messy but source is editable | Rename in place |
| Source is read-only and clearly needed | Make a local takeover copy |
| Sample appears stable but has no formal source yet | Keep as sample-only until verified |
| AI keeps inventing components | Tighten whitelist and naming |
| Page can almost be rebuilt but still misses a few areas | Record those as P1 gaps, do not fake them |

## Output Expectations

When using this skill, produce:
- a cleaned naming direction
- a formal / support / sample-only classification
- a clear statement of what was renamed versus what remains read-only
- a validation result from one real page reconstruction or structure test

## Reference

Use the bundled reference file for:
- rename examples
- takeover criteria
- whitelist wording
- common anti-patterns
