# AI Agent SOP Format Specification

Standard Operating Procedures (SOPs) for AI agents are structured markdown files that ensure clarity, parameter safety, and strict adherence to organizational constraints. They enable reusable, shareable workflows executed consistently across different AI systems.

## 1. File Format & Naming
- **File Extension**: All Agent SOPs MUST use the `.sop.md` extension.
- **Naming**: SOP files SHOULD use kebab-case naming (e.g., `git-workflow.sop.md`).

## 2. Core Structure (Required Sections)

An Agent SOP consists of four required sections in this order:

### 1. Title
Format: `# SOP Name`

### 2. Overview
A concise description of what the SOP accomplishes and when it should be used.

### 3. Parameters
Parameters define the input required by the agent.
- **Format**: `- **param_name** (required|optional[, default: "value"]): Description`.
- **Naming**: Parameter names MUST use `snake_case` with lowercase letters and underscores.
- **Acquisition Constraints**: 
    - You MUST ask for all required parameters upfront in a single prompt rather than one at a time for efficiency.
    - You MUST support multiple input methods (Direct text, File path, URL).
    - You MUST confirm successful acquisition of all parameters before proceeding.

### 4. Steps
Steps are sequential instructions for the agent.
- **Hierarchy**: Use `### [Step Number]. [Step Name]` headers.
- **Step Content**: Each step MUST include a descriptive name, natural language explanation, and a Constraints block.

## 3. Constraint System (RFC 2119)

Every step MUST have a **Constraints:** block using standardized keywords:

- **MUST / REQUIRED**: Absolute requirement.
- **MUST NOT / SHALL NOT**: Absolute prohibition. Always provide context/reason: `- You MUST NOT [action] because [reason]`.
- **SHOULD / RECOMMENDED**: Strong recommendation with possible exceptions.
- **SHOULD NOT / NOT RECOMMENDED**: Strong discouragement.
- **MAY / OPTIONAL**: Truly optional behavior.

### Format:
```markdown
**Constraints:**
- You MUST [specific requirement]
- You MUST NOT [prohibited action] because [reason]
- You SHOULD [recommended behavior]
- You MAY [optional behavior]
```

## 4. Optional Sections

### Examples
Provide concrete usage examples with `Example Input` and `Example Output` subheaders.

### Troubleshooting
Identify common issues and provide clear resolution steps.

---

## 5. Technical Constraints & Best Practices

- **Interactive Elements**: If a step requires user input, the agent MUST pause and wait for a response.
- **Atomic Steps**: Keep steps focused and avoid overly complex conditional logic within a single step.
- **Outcome Focused**: Each step should have a clear, measurable outcome.
- **Persistence**: Agents SHOULD save intermediate state (e.g., assessment logs, findings) to consistent locations defined as file paths.
- **Context Maintenance**: Remind users to add project directories to context (e.g., `/context add {path}`) when structural changes occur.
