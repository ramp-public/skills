---
name: ramp-edit-spend-program-workflow
area: Procurement
supported_surfaces: [mcp]
description: Inspect how a Ramp spend program routes approvals, including conditions, approvers, and reusable blocks, or draft changes to an existing program workflow. This configures routing; it does not approve individual requests or publish changes.
---

# Review or draft spend program approval workflows

Use the authenticated Ramp MCP connector. Include a short `rationale` for each call. If a required tool is unavailable or Ramp denies access, do not guess the routing or work around the restriction.

1. Read active routing with `ramp_get_blank_canvas_workflow_graph` and `view: "published"`. Select by the spend program UUID and whether the request concerns initial approval or a change request. If you already have a workflow template UUID, use the template selector instead. If there is no dedicated workflow, report that; do not substitute another program's routing.
2. Explain the matching conditions, approvers, and fallback path from the published graph. If the answer depends on a reusable block, use `ramp_get_blank_canvas_workflow_block_graph` with the parent `template_id` as `workflow_template_id` and the graph's `Block node ID` as `block_node_id`. A read request ends here; do not change anything.
3. For edits, read again with `view: "editor"`. This view may include unpublished changes. If the editor graph differs from the published graph, distinguish them in the proposal and preserve any other draft changes. If it is a shared company policy, or the change needs a new workflow, a change inside a reusable block, or integration configuration not available through MCP, direct the user to the Ramp editor. For conditional edits, use `ramp_get_blank_canvas_condition_fields` with the graph's `template_id`. Use the returned paths, values, and operators; preserve the existing routing outside the requested changes. Use only approver references you can verify.
4. Show the current and proposed routing, including thresholds, approvers, and what happens when no branch matches. Say that this saves an unpublished draft and get explicit confirmation. If the user declines, do not call the edit tool; use their reason, if given, to revise the proposal.
5. Call `ramp_apply_blank_canvas_workflow_edits` with the editor graph's `template_id`, its `revision` as `expected_revision`, and just the confirmed operations. If the workflow changed, read the editor view again and ask for confirmation on the revised proposal. Report any `not_applied_operations` separately. When the edit returns an `autosave_template_id`, read it back using the template selector and `view: "editor"`. Check that the returned template ID matches the autosave before summarizing what actually changed. The user reviews and publishes the draft in Ramp.
