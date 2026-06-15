---
name: create-prd
description: Create a Product Requirement Document (PRD) based on the discussion with the user.
---

Use the `gather-info` skill to collect all the information about the user's requirement. If the `gather-info` is already called,
use the information collected to created the product requirement Document.

Refer the `referecense/prd-template.md` file to format the document.

Important: Do not implement. Only create the PRD document.

The output file is a markdown file created in the current directory. The filename should be `prd-[feature-name].md` (kebab-case)

Example:

# PRD: Task Priority System

## Introduction

Add priority levels to tasks so users can focus on what matters most. Tasks can be marked as high, medium, or low priority, with visual indicators and filtering to help users manage their workload effectively.

## Goals

- Allow assigning priority (high/medium/low) to any task
- Provide clear visual differentiation between priority levels
- Enable filtering and sorting by priority
- Default new tasks to medium priority

## User Stories

- User should see task priority at a glance
- User should change a task's priority when editing it.
- User can change the task's priority.
- User can filter tasks based on priority.

## Functional Requirements

- FR-1: Add `priority` field to tasks table ('high' | 'medium' | 'low', default 'medium')
- FR-2: Display colored priority badge on each task card
- FR-3: Include priority selector in task edit modal
- FR-4: Add priority filter dropdown to task list header
- FR-5: Sort by priority within each status column (high to medium to low)

## Non-Goals

- No priority-based notifications or reminders
- No automatic priority assignment based on due date
- No priority inheritance for subtasks

## Technical Considerations

- Reuse existing badge component with color variants
- Filter state managed via URL search params
- Priority stored in database, not computed

## Success Metrics

- Users can change priority in under 2 clicks
- High-priority tasks immediately visible at top of lists
- No regression in task list performance

## Open Questions

- Should priority affect task ordering within a column?
- Should we add keyboard shortcuts for priority changes?
