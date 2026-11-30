# Runbook: Custom Domain Not Resolving (DNS Error)

## 1. Symptom
Users try to visit a company website hosted on Azure (e.g., `app.example.co.za`) and receive a **`DNS_PROBE_FINISHED_NXDOMAIN`** or **"Server IP address could not be found"** error in their browser.

## 2. Step-by-Step Diagnosis

### Step A: Verify Name Servers at the Domain Registrar
* **Check:** Does the domain registrar (e.g., GoDaddy, Afrihost, Domains.co.za) point to the exact 4 Azure DNS Name Servers (`://azure-dns.com`, etc.)?
* **Common Cause:** The DNS zone was created in Azure, but the registrar is still using old default name servers.
* **Fix:** Copy all 4 name server addresses from the Azure DNS Zone overview and update them at the domain registrar.

### Step B: Check the DNS Record Type and IP Address
* **Check:** Inside the Azure DNS Zone, is there an **A Record** (for IPv4 addresses) or **CNAME Record** (for domain aliases) matching the exact subdomain (`www` vs `@`)?
* **Common Cause:** A typo in the server's public IP address, or creating `www` when users are typing the root domain (`example.co.za`).
* **Fix:** Correct the IP address or add the missing `@` / `www` record.

### Step C: Check DNS Propagation & Cache
* **Check:** Was the record updated only a few minutes ago?
* **Fix:** Run `nslookup app.example.co.za 8.8.8.8` to test against Google's public DNS, or wait for the **TTL (Time To Live)** timer (usually 5 to 60 minutes) to expire.

## 3. Verification
* Run `nslookup app.example.co.za` and confirm it returns the Azure server's public IP address.
* Open the URL in a private/incognito browser window and confirm the site loads.
