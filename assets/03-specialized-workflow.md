# Step: 03-specialized-workflow

## Description
Synthesize the user's intent and the contextual API requirements into a fully formulated, executable `gws` bash command.

## Purpose
- Construct an accurate and structurally sound bash command.
- Ensure complex JSON payloads are properly formatted and escaped.
- Validate that all mandatory parameters determined in Context Setup are present.

## Pre-stage Checkpoint
### Version Control
- Check `git status` to ensure working tree is clean.

## Workflow
### Process
- Begin drafting the bash command starting with the `gws` executable.
- Append the selected mode and specific endpoint action.
- Serialize the user's provided data into properly escaped JSON for the `--json` or `--params` flags.
- Review the complete command string to prevent syntax errors.

### Output Format
A precise, well-formatted string representing the constructed bash command.
Default Root Directory: None
Sub-directory placement: None

## Post-stage Checkpoint
### Progress Tracking
Update `.agents/skills-diary/gws-core/[<instance-name>]/checklist.md` by marking Phase 3 as completed.
### Version Control
- `git add .`
- `git commit -m "chore: progress specialized-workflow phase"`
### Human in the Loop (HITL)
Wait for explicit user feedback and approval before transitioning to the next mode.
### Auto pilot
Continue immediately to the next stage in the sequence.
