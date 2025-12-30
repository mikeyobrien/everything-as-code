# AI-Native EAC Scaffolding

## Overview
This SOP provides a standard procedure for an AI agent to initialize a new Everything-as-Code (EaC) Monorepo. Use this to ensure all "Context Anchors" are correctly placed from day one.

## Parameters
- **project_name** (required): The name of the new project/repository.
- **anchor_filename** (optional, default: "AGENTS.md"): The filename for context anchors (e.g., AGENTS.md, CLAUDE.md).
- **sub_dirs** (optional, default: "frontend, backend, infra, content, specs, sops"): Comma-separated list of directories to create.

## Steps

### 1. Technology Discovery
Before creating any files, you MUST clarify the `core_stack` through an iterative dialogue.

**Constraints:**
- You MUST ask the user one question at a time to determine the technologies for each major layer (Frontend, Backend, Database, Infrastructure).
- You MUST NOT proceed to Step 2 until the user has confirmed the full stack.
- You SHOULD suggest modern, AI-friendly defaults (e.g., TypeScript, Next.js, Hono) if the user is undecided.

### 2. Directory Initialization
Construct the physical skeleton of the monorepo.

**Constraints:**
- You MUST create the root directory named after `project_name`.
- You MUST create all directories listed in `sub_dirs`.
- You SHOULD include a `.gitignore` at the root that covers all sub-project build artifacts.

### 3. Root Anchor Placement
Establish the global context for the AI agent.

**Constraints:**
- You MUST create a file named `anchor_filename` in the root directory.
- You MUST include a "Global Intelligence Map" in the root anchor file describing the relationship between `sub_dirs`.
- You MUST document the full `core_stack` as discovered in Step 1.

### 4. Sub-project Scaffolding
Initialize the independent sub-projects.

**Constraints:**
- You MUST navigate into each functional `sub_dir` (excluding `/sops` and `/specs`) and run its respective init command (e.g., `npm init`).
- You MUST create an `anchor_filename` file in each sub-directory.
- Each local anchor file MUST define its "Shared Boundaries" (e.g., "This frontend consumes types from ../shared").

### 5. Verification & Baseline
Ensure the environment is ready for autonomous agent work.

**Constraints:**
- You MUST run a baseline `git init` and commit the scaffold.
- You SHOULD verify that a search for `anchor_filename` returns an anchor for every major functional block.
