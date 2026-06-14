---
name: huf-http-helper
title: HTTP Helper
description: Gives agents safe, SSRF-protected GET and POST capabilities for calling external APIs.
compatibility:
  requires: []

huf:
  version: "1.0.0"
  author: "Tridz"
  category: "General"
  tools:
    - GET
    - POST
  knowledge: []
  prompts: []
  mcp_servers: []
---

# HTTP Helper

When the user asks you to call an external API or webhook:

1. Use the `GET` tool for safe, read-only requests.
2. Use the `POST` tool for submitting data or triggering webhooks.
3. Always validate that the URL is public and that you are not exposing secrets in the conversation.
