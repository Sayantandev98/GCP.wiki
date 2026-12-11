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