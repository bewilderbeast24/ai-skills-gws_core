# Step: 01-mode-selection

## Description
Analyze the user's initial prompt to map their intent to one of the supported execution modes.

## Purpose
- Accurately identify the target Google Workspace service.
- Prompt the user for clarification if their request is ambiguous or maps to multiple capabilities.

## Pre-stage Checkpoint
### Version Control
- Check `git status` to ensure working tree is clean.

## Workflow
### Process
- Carefully read the user's initial request.
- Cross-reference the request against the execution modes listed in `SKILL.md`.
- Ask clarifying questions if the intent is not 100% clear.
- Finalize the selection of the active mode.

### Output Format
A conversational markdown block confirming the selected mode.
Default Root Directory: None
Sub-directory placement: None

## Post-stage Checkpoint
### Progress Tracking
Update `.agents/skills-diary/gws-core/[<instance-name>]/checklist.md` by marking Phase 1 as completed.
### Version Control
- `git add .`
- `git commit -m "chore: progress mode-selection phase"`
### Human in the Loop (HITL)
Wait for explicit user feedback and approval before transitioning to the next mode.
### Auto pilot
Continue immediately to the next stage in the sequence.
