# Step: 04-outcome

## Description
Deliver the final generated command to the user for execution or execution approval.

## Purpose
- Present the resulting command clearly.
- Provide any necessary caveats or explanations regarding the command's behavior.

## Pre-stage Checkpoint
### Version Control
- Check `git status` to ensure working tree is clean.

## Workflow
### Process
- Output the command string within a markdown code block.
- Explain what the command will do when executed.
- Wait for the user to execute the command or provide further instructions.

### Output Format
A markdown response containing the final `bash` code block.
Default Root Directory: None
Sub-directory placement: None

## Post-stage Checkpoint
### Progress Tracking
Update `.agents/skills-diary/gws-core/[<instance-name>]/checklist.md` by marking Phase 4 as completed.
### Version Control
- `git add .`
- `git commit -m "chore: progress outcome phase"`
### Human in the Loop (HITL)
Wait for explicit user feedback and approval before transitioning to the next mode.
### Auto pilot
Continue immediately to the next stage in the sequence.
