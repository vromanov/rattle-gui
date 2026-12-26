# 2. New code is Rattle only

## Question

A part that was fast enough in Rust could stay in Rust. In which language is the engine written?

## Decision

All of it in Rattle, with no Rust twins of the libraries.

## Why

Two bodies of one library drift apart, and only one of them carries the proofs.

## Rejected

Rust for the edge or for the hot loops, with Rattle beside it as a model.
