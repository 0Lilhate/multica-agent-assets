---
name: hermes-assignment-intake
description: Accept an assigned Multica issue into its configured Hermes Workflow. Use for the initial issue assignment and linked retry or rerun.
---

# Hermes assignment intake

1. Read the `Hermes intake` block in your agent instructions for `python`, `bridge`, `project`, `profiles_root`, and `graph`. If a value is missing, report which one is missing and stop.
2. Run the bridge once from the current Multica task workdir. Substitute the configured values as separate arguments.

   ```text
   <python> <bridge> accept --project <project> --profiles-root <profiles_root> --graph <graph>
   ```

3. Return only the bridge receipt or its error and end the turn. The bridge verifies the assignment and handles reuse of an existing workflow. Leave execution, gate questions, attachments, and issue updates to the accepted workflow and host reconciliation.
