
# Azure Data Factory Best Practices

## 1. Architecture & Pipeline Design

* **Metadata-Driven Architecture (Control Tables):** Use a **Metadata Control Table** (or Watermark Table) rather than a "Data Access Layer table" to dynamically drive pipelines. Include columns for `LoadType` (Full vs. Incremental), `WatermarkColumn`, `LastWatermarkValue`, and `IsActive` flags so you can toggle tables on or off without modifying pipeline code.
* **Prefer ELT over ETL for Heavy Transformations:** Keep ADF focused on orchestration and data movement (Copy Activity). Push heavy joins, aggregations, and business logic down to the target compute engine (e.g., Azure SQL, Snowflake, Databricks, or Synapse) using Stored Procedures or Notebooks rather than paying high vCore costs for Mapping Data Flows—unless you specifically need low-code visual transformations.
* **Idempotency & Safe Retries:** Design pipelines so they can be re-run safely after a failure without duplicating data. Use staging tables with `MERGE` (upsert) statements, or delete the target slice/partition before reloading.
* **Standardized Naming Conventions:** Enforce strict prefixes across all factory objects (e.g., `pl_` for pipelines, `ds_` for datasets, `ls_` for linked services, `tr_` for triggers, `ir_` for integration runtimes) so monitoring logs and ARM templates remain readable at scale.

## 2. Performance, Concurrency & Cost Optimization

* **Data Integration Units (DIU):** Setting DIU to **Auto** is a solid baseline, as ADF dynamically calculates optimal resources based on source/sink types and file patterns. *Caveat:* In high-concurrency scenarios or strict cost-control environments, Auto can occasionally over-provision (up to 256 DIUs) and spike costs. For predictable, recurring workloads, benchmark and set an explicit DIU cap (e.g., 4, 8, or 16) for better cost predictability.
* **Parallelism in `ForEach` Loops:** Disabling **Sequential** is essential for throughput, but always explicitly set the **Batch Count** (max 50). Leaving it unbounded against a single relational database can exhaust connection pools, cause deadlocks, or trigger DTU/vCore throttling on the source or sink.
* **API Batching & Throttling:** Split large payloads into smaller batches to prevent HTTP `413` (Payload Too Large) and timeout errors. Additionally, configure the Web Activity's **Retry** and **Retry Interval** policies, and add a slight `Wait` activity inside the loop if the third-party API enforces strict rate limits (HTTP `429 Too Many Requests`).

## 3. Security & Infrastructure

* **Credential Management:** Use **Azure Key Vault** for secrets, but eliminate credentials altogether wherever supported by authenticating ADF directly via **System-Assigned or User-Assigned Managed Identities** (Entra ID / RBAC). Reserve Key Vault strictly for legacy systems or third-party API keys that do not support Entra ID.
* **Self-Hosted Integration Runtime (SHIR) High Availability:** When moving data from on-premises or private VNet sources, never rely on a single SHIR node. Configure a multi-node cluster (up to 4 nodes) for high availability and load balancing, and enable auto-update during off-peak hours.

## 4. DevOps & CI/CD

* **CI/CD Best Practices:** Connect ADF to a Git repository (Azure Repos or GitHub) and deploy via Azure DevOps using the **`adf_publish` branch** (ARM templates) or the **`@microsoft/azure-data-factory-utilities` npm package** to validate and generate ARM templates dynamically during the build stage. Always parameterize environment-specific values (linked service URLs, Key Vault names, storage accounts) via `arm-template-parameters-definition.json`.

## 5. Observability & Monitoring

* **Observability & Logging:** Maintain an **ETL Metrics / Audit Table** for custom business-level reporting (row counts read/written, duration, custom error messages). Pair this with **Azure Monitor Diagnostic Settings** routed to a **Log Analytics Workspace** to capture infrastructure-level telemetry (DIU consumption, queue times, activity-level failures) automatically.

