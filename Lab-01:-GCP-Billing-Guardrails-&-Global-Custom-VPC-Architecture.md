## Objective
Establish cost-governance controls and deploy a production-aligned, custom-mode **Global VPC** spanning `asia-south1` (Mumbai) and `us-central1` (Iowa) with private-only compute instances accessed exclusively via **Identity-Aware Proxy (IAP)**.

## Key Architectural Takeaway (Azure/OCI vs. GCP)
Unlike Azure VNets or OCI VCNs—which are strictly regional and require VNet Peering, ExpressRoute/FastConnect, or DRGs to route across regions—a **GCP VPC is global** while subnets are regional. Two private VMs in different continents communicate directly over Google's private backbone with zero peering overhead.

## Architecture Diagram

```mermaid
flowchart LR
    Admin["Cloud Engineer (Browser / CLI)"] -->|"TCP 22 via IAP (35.235.240.0/20)"| IAP["Identity-Aware Proxy (IAP)"]

    subgraph Project["GCP Project: gcp-lab-network-01"]
        Budget["Billing Budget Alert ($160 Cap / 25-50-75-90%)"]

        subgraph VPC["Global Custom VPC: global-prod-vpc (Global Dynamic Routing)"]
            subgraph Mumbai["Region: asia-south1 (Mumbai)"]
                Sub1["Subnet: sub-mumbai-app (10.10.1.0/24)"]
                VM1["VM: vm-mumbai (e2-micro, No Public IP, Tag: ssh-iap)"]
                Sub1 --- VM1
            end

            subgraph Iowa["Region: us-central1 (Iowa)"]
                Sub2["Subnet: sub-iowa-db (10.10.2.0/24)"]
                VM2["VM: vm-iowa (e2-micro, No Public IP, Tag: ssh-iap)"]
                Sub2 --- VM2
            end

            VM1 <-->|"Private Backbone (ICMP / TCP 80,443 - Zero Peering)"| VM2
        end
    end

    IAP -->|"Tag-Matched Ingress"| VM1
```

# Lab: Billing Guardrails & Global Custom VPC

> **Goal:** Protect your $200 credits on Day 1 and experience GCP's biggest architectural difference from Azure/OCI—a single **Global VPC** spanning two continents (`asia-south1` Mumbai and `us-central1` Iowa) with **zero peering required**.  
> **Estimated Cost:** `$0.00` *(stays inside Free Tier / zero-cost networking)*

---

## Step 1: Create a Clean Project & Set Credit Guardrails

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Click the **Project Selector** dropdown at the top-left → **New Project**:
   - **Project name:** `gcp-lab-network-01`
   - **Billing account:** Select your `$200` credits billing account → **Create** → switch into the new project.

<img width="1127" height="502" alt="image" src="https://github.com/user-attachments/assets/a5d1c60b-243e-4a42-8c86-c4132510ed35" />

3. Open the left navigation menu (`☰`) → **Billing** → **Budgets & alerts** → **Create Budget**:
   - **Name:** `200-credit-guardrail`
   - **Time range:** `Monthly` → **Projects:** `Select All` → **Next**
   - **Budget type:** `Specified amount` → **Target amount:** `160` *(leaves a $40 safety buffer)* → **Next**
   - **Threshold rules:** Set `25%`, `50%`, `75%`, and `90%` on **Actual spend**, check **Email alerts to billing admins and users** → **Finish**.

---

## Step 2: Enable Compute API & Build a Global Custom VPC

1. Go to `☰` → **APIs & Services** → **Library** → search **Compute Engine API** → click **Enable**.

<img width="1821" height="552" alt="image" src="https://github.com/user-attachments/assets/df03f4ac-2fc1-451e-9b4c-343b59a09b61" />

<img width="1372" height="368" alt="image" src="https://github.com/user-attachments/assets/51238334-1a9a-491f-b1af-f49ef3b0f84b" />

2. Go to `☰` → **VPC network** → **VPC networks**.
   > **Architectural Note:** Notice the `default` VPC (auto-mode) that GCP creates—**never use auto-mode in production** because its `10.128.0.0/9` ranges collide with on-prem and Azure CIDRs.
3. Click **Create VPC network** and configure the following:
   - **Name:** `global-prod-vpc`
   - **Subnet creation mode:** `Custom`
   - **Dynamic routing mode:** `Global` *(lets a single Cloud Router advertise routes across regions later, unlike Azure/OCI regional routers)*

| Subnet Name | Region | IPv4 Range | Private Google Access | Flow Logs |
| :--- | :--- | :--- | :--- | :--- |
| `sub-mumbai-app` | `asia-south1` *(Mumbai)* | `10.10.1.0/24` | `On` | `On` *(50% sampling)* |
| `sub-iowa-db` | `us-central1` *(Iowa)* | `10.10.2.0/24` | `On` | `On` |

4. Scroll to the bottom and click **Equivalent Command Line** before hitting **Create**—inspect the `gcloud compute networks create` command so you map the UI clicks to CLI flags, then click **Create**.

---

## Step 3: Create Least-Privilege Firewall Rules (Tag-Based)

Go to **VPC network** → **Firewall** → **Create Firewall Rule** and create the following two rules:

| Rule Name | Direction / Action | Targets | Source IPv4 Ranges | Protocols & Ports | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `allow-iap-ssh` | `Ingress` / `Allow` | Specified target tags: `ssh-iap` | `35.235.240.0/20` | `TCP: 22` | Allows SSH via Google Identity-Aware Proxy without assigning public IPs to VMs |
| `allow-internal-icmp-http` | `Ingress` / `Allow` | All instances in the network | `10.10.1.0/24`, `10.10.2.0/24` | `TCP: 80, 443`, `ICMP` | Enables private cross-subnet web traffic and connectivity checks |

---

## Step 4: Verify Cross-Region Routing (Zero Peering Needed)

1. Go to **Compute Engine** → **VM instances** → **Create Instance** and deploy two private-only VMs:

| Instance Name | Zone | Machine Type | Network / Subnet | Network Tags | External IPv4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vm-mumbai` | `asia-south1-a` | `e2-micro` | `global-prod-vpc` / `sub-mumbai-app` | `ssh-iap` | `None` *(private-only)* |
| `vm-iowa` | `us-central1-a` | `e2-micro` | `global-prod-vpc` / `sub-iowa-db` | `ssh-iap` | `None` *(private-only)* |

2. Click **SSH** next to `vm-mumbai` *(connects securely over IAP with zero public IP)* and run:
   ```bash
   ping -c 4 <PRIVATE_IP_OF_VM_IOWA>
   ```
3. You will see low-latency private ICMP replies across continents over Google's global backbone with **zero VNet peering or DRG attachments**.

---

## Step 5: Clean Up (Protect Your Credits)

- **Delete:** Both `vm-mumbai` and `vm-iowa` under **Compute Engine** → **VM instances** once the `ping` succeeds.
- **Keep:** `global-prod-vpc` and your billing budget *(they cost `$0/month`)*.