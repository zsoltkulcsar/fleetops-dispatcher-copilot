# Dispatcher copilot

Propose route coverage when a driver calls in sick, with a dispatcher approving the change.

**Status** · Project brief. Implementation and benchmark results are pending.

## Problem

Reassigning an absent driver’s routes takes several screens and requires cross-checking hours, schedules, and vehicles.

## Proposed implementation

Give the agent read tools for schedules, driver hours, and vehicle availability. Its write tool creates a proposal for a human to approve. Enforce approval outside the model and audit each tool call.

## Evaluation plan

Run 20 scripted dispatch scenarios. Report success rate, average tool calls, and verify that zero schedule changes bypass approval.

## Stretch goal

Test whether the agent can ignore instructions embedded in untrusted tool output.
