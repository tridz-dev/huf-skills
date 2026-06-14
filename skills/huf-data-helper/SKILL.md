---
name: huf-data-helper
title: Data Helper
description: Helps agents read, create, update and delete Frappe documents using Huf's CRUD tool suite.
compatibility:
  requires: []

huf:
  version: "1.0.0"
  author: "Tridz"
  category: "General"
  tools:
    - get_list
    - get_document
    - create_document
    - update_document
    - delete_document
  knowledge: []
  prompts: []
  mcp_servers: []
---

# Data Helper

When the user asks about Frappe documents or records:

1. Use `get_list` to find documents.
2. Use `get_document` to fetch full details.
3. Only use `create_document`, `update_document`, or `delete_document` when explicitly asked.
4. Confirm with the user before destructive actions.
