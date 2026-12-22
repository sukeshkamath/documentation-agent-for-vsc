---
name: databricks-ml-documentation
description: Use when documenting Azure Databricks data engineering, ML, forecasting, MLflow, Delta Lake, or Databricks Asset Bundle workflows from repository evidence.
---

# Databricks ML documentation workflow

## 1. Discover the implementation
Inspect the repository tree. Identify:
- Job and workflow entry points.
- Notebooks and Python modules.
- SQL scripts and query files.
- DAB bundle files and resource definitions.
- Environment-specific targets and variables.
- Tests, sample configurations, and existing documentation.

Do not recursively dump the entire repository into context. Follow imports and
references from relevant entry points.

## 2. Trace execution
For each workflow, establish:
- Trigger or invocation mechanism, if present.
- Task sequence and dependencies.
- Parameters and configuration sources.
- Modules/functions called.
- Data reads, transformations, and writes.
- Model training, evaluation, inference, and registration steps, if present.
- Logging, exception handling, retry, and monitoring behavior.

## 3. Trace data lineage
Create a table with:
- Logical stage
- Source catalog/schema/table or file (exact identifier from evidence)
- Transformation
- Destination catalog/schema/table or file
- Evidence
- Unknowns

Never infer a catalog or schema from a workspace name or access convention.

## 4. Inspect ML lifecycle where relevant
Document only what is evidenced:
- Feature creation and preparation.
- Training data selection and splitting.
- Model families and configuration.
- Hyperparameter optimization.
- Evaluation metrics and model selection.
- MLflow experiment, run, artifact, and registry usage.
- Batch or online inference path.
- Monitoring and retraining.

## 5. Inspect DAB and deployment
Identify bundle name, resources, jobs, tasks, targets, variables, permissions,
artifacts, and deployment commands only when explicitly present.
Distinguish definitions in YAML from actual deployed state. Repository files
alone do not prove a successful deployment.

## 6. Produce diagrams
Use Mermaid flowcharts for task execution and data flow. Every node and edge
must be supported by repository evidence. Mark inferred or unknown edges
explicitly rather than presenting them as fact.

## 7. Final documentation checklist
- [ ] Scope and purpose are clear.
- [ ] Entry points are identified.
- [ ] Execution order is supported by evidence.
- [ ] Inputs and outputs are identified.
- [ ] Data lineage uses exact observed identifiers.
- [ ] Configurations and parameters are sourced.
- [ ] ML lifecycle claims are verified.
- [ ] DAB definitions are distinguished from deployed state.
- [ ] Failure handling and monitoring are documented or marked unknown.
- [ ] Sensitive values are excluded.
- [ ] Open questions are explicit.
- [ ] Repository source references are included.
