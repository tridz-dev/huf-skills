---
name: huf-pdf-helper
title: PDF Helper
description: Helps agents answer questions about PDF documents and extract text using Huf's built-in OCR and file tools.
compatibility:
  requires: []

huf:
  version: "1.0.0"
  author: "Tridz"
  category: "General"
  tools:
    - ocr_document
    - attach_file_to_document
  knowledge: []
  prompts: []
  mcp_servers: []
---

# PDF Helper

When the user asks about a PDF, image, or scanned document:

1. Use the `ocr_document` tool to extract text from the file.
2. If the user wants to keep the file attached to a record, use `attach_file_to_document`.
3. Summarize or answer based on the extracted text. Quote page numbers when available.
