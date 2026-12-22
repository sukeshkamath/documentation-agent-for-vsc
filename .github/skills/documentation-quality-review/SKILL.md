---
name: documentation-quality-review
description: Use when independently validating technical documentation for correctness, completeness, traceability, and operational usefulness.
---

# Documentation quality review

## Review dimensions

### Accuracy
Compare statements with implementation. Check identifiers, execution sequence,
parameters, dependencies, input/output contracts, and model behavior.

### Completeness
Check whether the page covers purpose, scope, architecture, workflow, data lineage,
configuration, dependencies, failure handling, operations, limitations, and owners
where applicable.

### Traceability
Material claims should point to a repository-relative file and, where possible,
a line, function, class, task, or YAML resource.

### Consistency
Check naming, terminology, acronyms, table names, environment labels, and diagram
content across the page and repository.

### Usability
A reader should understand what the workflow does, what it depends on, how it
runs, what it produces, and what to do when it fails.

### Security
Check for secrets, tokens, private endpoints, personal data, or sensitive client
details. Do not reproduce sensitive values in the report.

## Review method
1. Read the document.
2. Extract material claims.
3. Find source evidence for each claim.
4. Record unsupported or conflicting claims.
5. Identify missing topics and questions.
6. Assign severity using the Documentation Auditor's severity definitions.
7. Produce a concise, actionable report.

Do not silently fix the document during an audit. The authoring agent or human
owner should make changes after reviewing findings.
