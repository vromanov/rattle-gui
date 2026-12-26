# 1. What decides has no effects

## Question

A GUI program mixes its logic with calls of Windows. A proof can't cover Windows. Where is the border?

## Decision

`update` and `view` are pure functions: they read their arguments and change only what they were given. `shell` and
`lent` are the thin edge that calls Windows. Purity costs nothing: the state is passed on, never copied.

## Why

What is pure can be proved, and a test can feed it inputs without a window.

## Rejected

A framework where a widget calls Windows itself. A copy of the state for each step, only to look pure.
