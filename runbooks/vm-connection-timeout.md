# Runbook: Cannot Connect to Azure VM (RDP / SSH Timeout)

## 1. Symptom
An engineer or user tries to connect to an Azure Virtual Machine via RDP (Windows, Port 3389) or SSH (Linux, Port 22) and receives a **Connection Timed Out** error.

## 2. Step-by-Step Diagnosis

### Step A: Check VM Power State
* **Check:** Is the VM actually running, or is it stopped/deallocated?
* **Command:** `az vm get-instance-view --name <vm-name> --resource-group <rg-name> --query instanceView.statuses[1]`
* **Fix:** If stopped, start the VM (`az vm start`).

### Step B: Check Network Security Group (NSG) Rules
* **Check:** Does the subnet or network interface NSG allow inbound traffic on Port 22 (SSH) or Port 3389 (RDP) from the user's IP address?
* **Common Cause:** A default `DenyAllInbound` rule is blocking traffic, or the user's home/office IP changed.
* **Fix:** Add an inbound allow rule restricted strictly to the user's current public IP (never leave `0.0.0.0/0` open to the whole internet).

### Step C: Check Inside the VM OS (Boot Diagnostics)
* **Check:** View **Boot Diagnostics** screenshot and serial log in Azure to see if the OS crashed, froze during updates, or has its internal Windows/Linux firewall blocking the port.
* **Fix:** Restart the VM or use the **Serial Console** / **Run Command** feature to reset the internal firewall.

## 3. Verification
* Test connectivity from the user's machine (`Test-NetConnection -ComputerName <IP> -Port 3389` or `ssh user@<IP>`).
* Confirm login succeeds and close the incident ticket.
