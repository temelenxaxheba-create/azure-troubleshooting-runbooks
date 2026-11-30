# Runbook: Azure Storage Account Access Denied (HTTP 403)

## 1. Symptom
An application or user tries to read or upload a file to Azure Blob Storage and receives an **`AuthorizationFailure` or `HTTP 403 Forbidden`** error.

## 2. Step-by-Step Diagnosis

### Step A: Check Identity & RBAC Permissions
* **Check:** Does the user or app's Managed Identity have the proper Role-Based Access Control (RBAC) role?
* **Common Mistake:** Assigning the `Contributor` role (which only allows managing the storage account settings, **not** reading data inside it) instead of `Storage Blob Data Reader` or `Storage Blob Data Contributor`.
* **Fix:** Assign the correct `Storage Blob Data` role under **Access Control (IAM)**.

### Step B: Check Storage Firewall & Virtual Networks
* **Check:** Under **Networking**, is public network access disabled or restricted to selected Virtual Networks/IPs?
* **Fix:** Add the client's outbound IP address or allow the application's subnet via a Service Endpoint / Private Endpoint.

### Step C: Check Shared Access Signature (SAS) Token Expiry
* **Check:** If the app uses a SAS URL, has the expiration timestamp passed, or was the underlying storage key rotated?
* **Fix:** Generate a new short-lived SAS token or migrate the app to use Entra ID (Managed Identity).

## 3. Verification
* Re-run the file upload or read request and confirm an `HTTP 200` / `201` response.
