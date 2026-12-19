---
name: update
description: >
  Update the ostack plugin to the latest pushed version. Use for "update
  ostack", "mets à jour ostack", "mets à jour le plugin".
model: haiku
---

# Update ostack

Run both commands, in this order:

```bash
claude plugin marketplace update ostack
claude plugin update ostack@ostack
```

Show their output. If the second one says the plugin is already up to date,
say so. Tell the user to restart Claude Code for the update to apply.
