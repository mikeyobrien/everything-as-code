# Agent SOPs (Standard Operating Procedures)

This directory contains machine-executable Standard Operating Procedures (SOPs) for AI agents, following the [strands-agents/agent-sop](https://github.com/strands-agents/agent-sop) specification.

## Overview

SOPs in this directory provide a structured way for AI agents to perform complex, multi-step tasks with consistency and reliability. They use RFC 2119 keywords (MUST, SHOULD, MAY) to define strict constraints and recommended practices.

## Directory Structure

- `.sops/`: Core SOP files (ending in `.sop.md`).
- `.sops/rules/`: Persistent rules and formatting specifications.

## Usage

Agents should read these SOPs when tasked with specific workflows. 
- **PDD**: Use for transforming ideas into design and implementation plans.
- **Code Assist**: Use for TDD-based implementation.
- **Agent SOP Format**: Follow when authoring or executing SOPs.

## References

- [Agent SOP Specification](https://github.com/strands-agents/agent-sop)
- [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)
