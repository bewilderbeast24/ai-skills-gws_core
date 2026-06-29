# Step: 02-context-setup

## Description
Load the necessary API references, endpoint documentation, and configuration context required to interact with the selected Google Workspace capability.

## Purpose
- Retrieve relevant CLI syntax documentation for the chosen mode.
- Identify mandatory JSON payloads or URL parameters required by the API.
- Ensure all prerequisites for the command generation are met.

## Pre-stage Checkpoint
### Version Control
- Check `git status` to ensure working tree is clean.

## Workflow
### Process
- Identify the required `gws` endpoint based on the selected mode.
- Review parameter formatting rules (e.g., usage of `--params` vs `--json`).
- Store the identified constraints in local context for the next phase.

### Output Format
An internal mental map or a brief scratchpad summary of the identified API requirements.
Default Root Directory: None
Sub-directory placement: None

## Post-stage Checkpoint
### Progress Tracking
Update `.agents/skills-diary/gws-core/[<instance-name>]/checklist.md` by marking Phase 2 as completed.
### Version Control
- `git add .`
- `git commit -m "chore: progress context-setup phase"`
### Human in the Loop (HITL)
Wait for explicit user feedback and approval before transitioning to the next mode.
### Auto pilot
Continue immediately to the next stage in the sequence.
