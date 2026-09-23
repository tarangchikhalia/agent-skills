---
name: to-spec
description: "Turn the current conversation into a spec and create a markdown document in the project directory. No interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already.

2. Identify the single highest boundary (seam) where you can isolate the code. Prioritize your approach using these rules:

- Use existing boundaries first: Inject your tests or mocks into established interfaces or entry points. Do not create new ones unless absolutely necessary.
- Aim as high as possible: Choose a boundary closest to the user entry point or top-level application logic (e.g., the API or controller layer) rather than deep infrastructure or database helpers.
- Minimize total boundaries: Keep the code simple. Aim for exactly one primary testing boundary for the feature to prevent architectural clutter.

Check with the user that these seams match their expectations.

3. Write the spec using the template below, then create the document called <feature_name>_spec.md file in the /docs directory if exist or in the current project directory.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Requirements

What are the functional and non functional requirements for this problem

## Use cases

A numbered list of use cases. Each use case should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of use cases should cover all aspects of the feature.

## Solution

Description of the solution of the problem

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
