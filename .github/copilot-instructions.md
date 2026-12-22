# Repository-wide Copilot instructions

## Project context
This repository may contain Azure Databricks workloads, Python, PySpark, SQL,
notebooks, Delta Lake, MLflow, and Databricks Asset Bundles (DAB).
Determine the actual technologies and conventions from the repository; do not
assume every component is present.

## Source-of-truth rules
- Treat executable source code, configuration, tests, and observed job definitions
  as the primary evidence for implementation behavior.
- Treat existing documentation as context, not proof that the implementation
  still behaves that way.
- Never invent table names, catalog names, schemas, job schedules, owners,
  permissions, model parameters, SLAs, or deployment behavior.
- Distinguish verified facts, reasonable interpretations, and information
  requiring confirmation.
- Cite repository-relative file paths and line numbers when available.
- If evidence is missing, write "Not verified from repository" and list the
  exact question that needs an owner response.

## Documentation conventions
- Write in concise, professional technical English.
- Explain business purpose before implementation detail.
- Prefer tables for parameters, inputs, outputs, dependencies, and operational
  responsibilities.
- Use Mermaid for architecture and execution-flow diagrams when useful.
- Expand acronyms on first use.
- Keep terminology, identifiers, and names consistent with the source.
- Do not expose credentials, tokens, secrets, personal data, or sensitive
  client information in generated documentation.

## Databricks review considerations
Where relevant, inspect:
- Notebook and Python entry points.
- Job/task definitions and task dependencies.
- DAB bundle YAML, targets, variables, and resource definitions.
- Catalog, schema, table, and volume references.
- Delta read/write operations and table lifecycle.
- Spark transformations, joins, partitioning, caching, and actions.
- Model training, inference, evaluation, and MLflow tracking/registration.
- Parameters, widgets, environment variables, and configuration files.
- Logging, retries, exception handling, and monitoring.

Do not claim a Databricks best practice is implemented unless the repository
provides evidence.

## Safe operating rules
- Do not modify production code while performing documentation work.
- Only create or edit files under docs/technical/ unless the user explicitly
  authorizes another documentation location.
- Do not run destructive commands, deploy jobs, alter catalogs, or publish to
  external systems.
- Ask before overwriting existing documentation.
- Before making changes, summarize the files you intend to create or modify.
- For uncertain or potentially sensitive information, flag it for human review.

## Deliverable quality
Every substantial document should include:
1. Purpose and scope
2. Verified architecture or workflow
3. Inputs and outputs
4. Dependencies and configuration
5. Operational considerations
6. Limitations, assumptions, and open questions
7. Source references
