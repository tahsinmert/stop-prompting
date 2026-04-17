# Repository Operations

## Purpose

This document defines how the repository should be operated as a GitHub project.

## Repository Health Components

This repository includes:

- license and notice
- governance
- contribution policy
- security policy
- support policy
- changelog
- citation metadata
- code ownership
- issue templates
- pull request template
- automated repository hygiene workflow

## Default Operational Expectations

### Maintainer Discipline

- keep scope coherent
- reject low-signal expansion
- preserve deterministic control surfaces
- keep packaging layers aligned

### Contributor Discipline

- submit focused pull requests
- document structural impact
- avoid cosmetic churn
- update docs when behavior changes

## GitHub Workflow

The repository ships a `repo-hygiene` workflow that currently performs:

- markdown linting
- markdown link checking

This is intentionally lightweight because the repository is documentation-native.

## Change Management

When adding a meaningful capability:

1. update the relevant module
2. update the orchestrator if routing changes
3. update the registry or state machine if activation semantics change
4. update the README if the public surface changes
5. update the changelog

## Release Expectations

A release-worthy change should not merely add files.

It should improve one of:

- determinism
- safety
- clarity
- packaging quality
- operator usability

## Ownership

The project creator and primary maintainer, Tahsin Mert Mutlu, retains final release authority unless repository governance changes in writing.
