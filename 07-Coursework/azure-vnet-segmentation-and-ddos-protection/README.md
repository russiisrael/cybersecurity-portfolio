# Azure Virtual Network Segmentation & DDoS Protection

**Tools & Technologies:** `Microsoft Azure` `Azure Virtual Network (VNet)` `Azure DDoS Protection` `Azure Resource Manager`

## Overview
In this lab, I configured network segmentation and perimeter defense in Microsoft Azure by deploying a DDoS Protection Plan and building an isolated Virtual Network (`VNet1`). I carved out a dedicated private subnet (`Production`) with default outbound internet access disabled and attached the DDoS protection plan directly to the virtual network to mitigate volumetric and protocol-layer attacks.

## Environment & Scope
* **Network Segment / Platform:** Microsoft Azure (`Challenge Labs 05` / `East US 2`)
* **Target Systems:**
  * `VNet1` (`10.0.0.0/24`) — Primary virtual network hosting segmented cloud workloads
  * `Production` (`10.0.0.0/24`) — Private subnet with default outbound access disabled
  * `VNetDDoSPlan` — Azure DDoS Network Protection plan linked to `VNet1`

![01 - Environment Overview](images/01-environment-overview.png)

---

## Security Controls

### 1. DDoS Protection Plan Deployment (`VNetDDoSPlan`)
* Provisioned a standard Azure DDoS Protection plan (`VNetDDoSPlan`) within the `AZ900RGlod63601921` resource group in `East US 2`.
* Confirmed deployment completion so the plan could be attached across virtual network resources in the subscription.

![02 - DDoS Protection Plan Deployment](images/02-ddos-plan-deployment.png)

### 2. Virtual Network & Private Subnet Segmentation (`VNet1`)
* **Finding / Objective:** Establish an isolated IPv4 address space and prevent virtual machines in the production tier from having unrestricted default outbound internet access.
* **Action Taken:**
  * Created `VNet1` in `East US 2` with a `10.0.0.0/24` IPv4 address space.
  * Configured the `Production` subnet (`10.0.0.0/24`) and enabled the **Private subnet** setting to block default outbound internet access unless explicitly routed through a NAT gateway or firewall.

![03 - Private Subnet Configuration](images/03-private-subnet-config.png)

### 3. Enabling DDoS Network Protection on `VNet1` (`VNet1`)
* **Finding / Objective:** Protect public-facing IP resources inside `VNet1` against distributed denial-of-service attacks.
* **Action Taken:**
  * Navigated to **Settings > DDoS protection** inside the `VNet1` blade, switched **DDoS Network Protection** to **Enable**, and bound `VNetDDoSPlan` to the virtual network.

![04 - VNet DDoS Protection Enabled](images/04-vnet-ddos-enabled.png)

---

## Verification & Outcome
* Verified under the `AZ900RGlod63601921` resource group and Azure portal dashboard that both `VNet1` and `VNetDDoSPlan` deployed cleanly in `East US 2`.
* Confirmed on the `VNet1 | DDoS protection` blade that `VNetDDoSPlan` was actively linked and saved, securing the `10.0.0.0/24` private subnet environment.
