---
name: gws-core
description: Use when you need to manage Google Workspace core capabilities (Drive, Sheets, Gmail, Calendar). This uses the Google Workspace CLI (gws).
---

# `gws-core`

## Skill Overview
Manage Google Workspace core capabilities (Drive, Sheets, Gmail, Calendar) using the Google Workspace CLI (gws). This skill operates as a selection workflow, requiring the agent to interactively determine the specific Google Workspace capability the user intends to utilize before proceeding with generating a `gws` CLI command.

## Workflow Sequence
| Stage | Description | Workflow Asset | Input | Output |
| :--- | :--- | :--- | :--- | :--- |
| **1. Mode Selection** | Analyze the user request to determine the target capability. | [01-mode-selection.md](assets/01-mode-selection.md) | User Request | Selected Mode |
| **2. Context Setup** | Load requisite documentation and establish operational context. | [02-context-setup.md](assets/02-context-setup.md) | Selected Mode | Context |
| **3. Specialized Workflow** | Formulate the specific `gws` command for the chosen mode. | [03-specialized-workflow.md](assets/03-specialized-workflow.md) | Context | Results |
| **4. Outcome** | Deliver the final executable command to the user. | [04-outcome.md](assets/04-outcome.md) | Results | Final Output |

## Pre-stage Checkpoint
### Human in the Loop (HITL) Execution
By default, the agent must wait for user confirmation after completing the Mode Selection phase and must present the final generated command for explicit user approval before considering the workflow complete.
### Autopilot Execution
If the user explicitly requests autopilot mode, the agent is permitted to execute all stages sequentially without pausing for intermediary confirmations.

## Core Operation Flow
1. Refer to [01-mode-selection.md](assets/01-mode-selection.md) to deduce which specific service mode the user wants to engage with.
2. Load relevant context and parameter formatting guidelines using [02-context-setup.md](assets/02-context-setup.md).
3. Execute the command generation workflow using [03-specialized-workflow.md](assets/03-specialized-workflow.md).
4. Provide the final output using [04-outcome.md](assets/04-outcome.md).

### Execution: Mode Drive
Manage files, folders, permissions, and shared drives in Google Drive. Ensure that operations initiated under this mode strictly adhere to the endpoint constraints associated with it.

### Execution: Mode Sheets
Read, write, and format data inside Google Sheets spreadsheets. Ensure that operations initiated under this mode strictly adhere to the endpoint constraints associated with it.

### Execution: Mode Gmail
Send emails, manage labels, and query the user's Gmail inbox. Ensure that operations initiated under this mode strictly adhere to the endpoint constraints associated with it.

### Execution: Mode Calendar
Manage calendar events, schedules, and resource bookings. Ensure that operations initiated under this mode strictly adhere to the endpoint constraints associated with it.

## Additional Instructions
When constructing `gws` CLI commands, always be mindful of JSON payload formatting. Use the `--json` parameter for complex objects and ensure proper escaping of double quotes when writing bash scripts.

## Handover & Confirmation
Ensure the generated CLI command is logically sound and adheres to the intended mode's API requirements. Handover by providing the code block.
```text
gws-core/
    SKILL.md
    assets/
        01-mode-selection.md
        02-context-setup.md
        03-specialized-workflow.md
        04-outcome.md
        schema.json
    references/
        checklist.md
    scripts/
        .gitkeep
```
