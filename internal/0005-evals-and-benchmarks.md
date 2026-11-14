# RFC 0005: Evals and Benchmarks
- **Status:** Draft
- **Author(s):** Sissi Zhen, Aanya Singh
- **Created:** November 14th, 2026
- **Updated:** November 14th, 2026
- **Affects:** the repositories this RFC changes, for example `cmugpt-agent`
## Overview
A 2-3 sentence summary of the proposal.
## Motivation
Why are we doing this? What problem does it solve? Link to issues, incidents, or user feedback where they exist.

- evals and benchmark provides information on model performance with GPUs
- RFC 0006 need evals and benchmarks to run.

## Goals
What are we trying to achieve?

- create evals and benchmarks to measure the quality, speed, capacity of sl-chat
- allow different loads for testing (normal and bulk load). Separate the loads for sl-chat and sl-code (the latter needs more context).


## Non-Goals
What is explicitly out of scope?

## Detailed Design
The core of the RFC. Explain the design in enough detail that:
- Its interaction with each affected service is clear
- It's reasonably clear how to implement
- Corner cases are discussed
For changes to a contract between services, state the deploy order and how older and newer versions interoperate during a rollout. Include request and response examples, diagrams, or data models where helpful.

### Answer quality
`sl-code`
- promptfoo
- standard benchmarks

**Why sl-code doesn't have synthetic prompts**: No clear acceptance criteria can be defined in terms of code quality.

`sl-chat`
- promptfoo
- standard benchmarks
- synthetic prompt inputs to mock real user questions + spot check 30-50 questions


### Load testing
k6 against the gateway, simulating all apps at once
Tests limits, fallback and 429s end to end
More setup; needs realistic traffic shapes


## Alternatives Considered
What other approaches were considered, and why weren't they chosen?

guidellm or vllm bench serve against a single worker for load testing. It doesn't test the gateway or fallback.


## Open Questions
What parts of the design still need to be figured out?
## Implementation Phases
If this is a large change, how should it be broken down? Note which repository each phase lands in.
