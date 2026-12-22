# Technical documentation

This directory contains repository-backed technical documentation intended to
be reviewed and, where appropriate, copied into Confluence.

## Documentation rules
- Source code and configuration are the evidence for implementation behavior.
- Label unknowns and assumptions explicitly.
- Include repository-relative source references.
- Do not include credentials, tokens, or sensitive client information.
- Obtain human approval before publishing to Confluence.

## Suggested page organization
Create one page per independently understandable workflow or platform component.
Avoid one enormous page covering unrelated pipelines.

## Confluence publishing
This repository does not connect directly to Confluence. After review:
1. Open the generated Markdown file.
2. Copy the content into the appropriate Confluence page.
3. Check tables, code blocks, and Mermaid diagram rendering.
4. Verify links and access permissions.
5. Have the page owner approve and publish.
6. Record the Confluence page URL in the repository if your team permits it.
