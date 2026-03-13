# Azure Table Storage - Mass Migration Pipeline

## Architecture Overview

This solution dynamically migrates Azure Table Storage data across hundreds of storage accounts using a Self-Hosted Integration Runtime (SHIR).

It specifically bypasses three major Azure Data Factory (ADF) legacy bugs that cause standard pipelines to fail:

1. **The SHIR MSI Block:** Azure Table connectors do not support System-Assigned Managed Identities (MSI) over a SHIR. This pipeline dynamically fetches Just-In-Time (JIT) Account Keys via the ARM Control Plane to authenticate.

2. **The Double-Encoding Death Trap:** Bypasses legacy SAS token URL-encoding corruption by using primitive Account Keys instead of SAS query strings.

3. **The SecureString Dictionary Bug:** Passes keys as primitive strings between pipeline layers, applying `secureInput` and `secureOutput` policies to hide them from logs. This prevents ADF from misinterpreting nested `SecureString` parameters as inaccessible JSON Dictionary objects.

## Deployment Instructions

**CRITICAL:** Do NOT use the ADF visual designer to create these objects. The UI cannot natively render dynamic `SecureString` injections and will silently wipe your configurations.

Create new objects in ADF, click the `{ }` (Advanced Code Editor) button, paste the corresponding JSON from this repository, and click **Apply**.

### 1. Prerequisites

Before deploying the pipeline JSON files, you must have the foundation explicitly locked down. If any of these are missing, the pipeline will fail:

* **Identity & IAM (RBAC)**

  * The Azure Data Factory must have a **System Assigned Managed Identity** enabled.

  * This Managed Identity must be granted the **Storage Account Contributor** role (or *Storage Account Key Operator Service Role*) on all Source and Destination storage accounts. *Why? The Orchestrator relies on the ARM Control Plane (`/listKeys`) to dynamically fetch Account Keys. "Reader" or "Storage Table Data Contributor" is not enough for the Control Plane.*

* **Networking & Compute**

  * A **Self-Hosted Integration Runtime (SHIR)** must be deployed on a VM inside your Virtual Network.

  * If your storage accounts have Public Access disabled, you must have **Private Endpoints** configured specifically for the `table` sub-resource.

  * The SHIR VM must have DNS resolution (via Private DNS Zones or custom internal DNS) to route `[account].table.core.windows.net` to those internal Private IPs.

* **Control Configuration**

  * A CSV file named `accounts.csv` must be uploaded to a Blob Storage container that your ADF can read.

  * The CSV must contain exactly two headers: `SourceResourceId,DestResourceId` (do not add spaces after the comma).

### 2. Deployment Order

1. Deploy **LS_TableStorage_Dynamic.json** (Replace `YOUR_SHIR_NAME_HERE` with your actual SHIR name).

2. Deploy **DS_Dynamic_AzureTable.json**.

3. Deploy **DR_TableStorage_Child.json**.

4. Deploy **DR_TableStorage_Orchestrator.json**.

Execute the Orchestrator to start the mass migration.

### Sample Configuration (accounts.csv)

```csv
SourceResourceId,DestResourceId
/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-prod/providers/Microsoft.Storage/storageAccounts/sourceaccount01,/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-dr/providers/Microsoft.Storage/storageAccounts/destaccount01
```