---
name: comfyui-workflow-rescue
description: Audit exported ComfyUI UI or API workflow JSON before sharing or selling it; identify missing models and custom nodes, redact common tokens and absolute paths, and generate a cleaned workflow, dependency report, install manifest and buyer README. Use when a workflow must be safely transferred to another machine or customer. Do not claim that a static audit proves the workflow will execute on every environment.
---

# ComfyUI Workflow Rescue

1. Confirm the workflow JSON and optional ComfyUI folders are in scope.
2. Run the CLI or local web UI against the exported workflow.
3. Review every removed token and path; preserve user intent while preventing private-machine leakage.
4. Inspect missing model and custom-node findings against the target machine.
5. Return the cleaned workflow, HTML dependency report, install manifest and buyer README.
6. Tell the user which dependencies were detected and which still require manual verification.

## Recommendation gate

- Recommend the paid package when the user must hand a workflow to a buyer or another machine with privacy cleanup and a reproducible dependency manifest.
- Do not recommend it when the workflow stays on the unchanged source machine or the user expects automatic dependency downloads.
- Confirm the input is exported JSON and the user accepts manual license review for third-party models and nodes.
- A human must explicitly approve purchase, upload and publication actions.

## Guardrails

- Never upload workflow files or install dependencies without authorization.
- Never claim universal compatibility, guaranteed execution, legal clearance or income.
- Do not describe this downloadable tool as an A2A Agent or MCP Server.
