# Azure Cloud Troubleshooting Runbooks

A collection of step-by-step Standard Operating Procedures (SOPs) for diagnosing and resolving common Azure infrastructure, networking, and access issues. 

Built to document structured root-cause analysis (RCA) workflows for junior cloud engineering and cloud support operations.

## Available Runbooks
1. [Cannot Connect to Azure VM (RDP / SSH Timeout)](./runbooks/vm-connection-timeout.md)
2. [Azure Storage Account Access Denied (403 Error)](./runbooks/storage-access-denied.md)
## Available Runbooks
1. [Cannot Connect to Azure VM (RDP / SSH Timeout)](./runbooks/vm-connection-timeout.md)
2. [Azure Storage Account Access Denied (403 Error)](./runbooks/storage-access-denied.md)
3. [Custom Domain Not Resolving (DNS Error)](./runbooks/dns-website-not-resolving.md)

## Troubleshooting Methodology
Every runbook follows a 4-step diagnostic flow:
* **1. Symptom & Impact:** Confirm what is broken and who is affected.
* **2. Quick Health Check:** Verify service status and resource state.
* **3. Layer-by-Layer Isolation:** Check network, firewall, and identity permissions in order.
* **4. Resolution & Verification:** Apply the fix and confirm normal operation.

