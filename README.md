# Configuring Network Access to an Azure Virtual Machine

Hands-on Azure laboratory demonstrating virtual machine network access: reviewing a running Linux virtual machine and its networking configuration in the Azure portal, connecting to the VM over SSH, installing NGINX and publishing a custom web page, configuring network security group inbound rules for HTTP and SSH, and validating public access to the web page through the VM public IP address.

---

## 1. Architecture & Provisioned Resources

### Core Infrastructure Topology

| Resource Type | Resource Name | Specification / Tier | Region / Location |
| :--- | :--- | :--- | :--- |
| **Virtual Machine** | `MyVM` | Linux, Ubuntu 24.04 LTS, Standard B2s (2 vCPUs, 4 GiB memory), status Running | East US |
| **Virtual Network** | `vnet-eastus-1` | Address space `172.16.0.0/16` | East US |
| **Subnet** | `snet-eastus-1` | Address prefix `172.16.0.0/24` | East US |
| **Network Interface** | `myvm549` | Private IP `172.16.0.4` (dynamic), attached to `snet-eastus-1` | East US |
| **Public IP Address** | `MyVM-ip` | `172.172.176.239`, Standard SKU, static IPv4 | East US |
| **Network Security Group** | `MyVM-nsg` | Inbound rules for HTTP (port 80) and SSH (port 22) | East US |
| **OS Disk** | `MyVM_OsDisk_1_1f21ad29392e47c9b6d39a3396a39120` | 30 GB, Standard SSD LRS | East US |
| **Resource Group** | Lab resource group | 2 succeeded deployments, containing the VM, public IP, NSG, network interface, disk and virtual network | East US |

### Network Configuration

| Setting | Value |
| :--- | :--- |
| VM size | Standard B2s (2 vCPUs, 4 GiB memory) |
| Operating system | Linux, Ubuntu 24.04 LTS (Canonical) |
| Admin username | `VmUser` |
| Private IP address | `172.16.0.4` |
| Public IP address | `172.172.176.239` |
| Public IP allocation | Static, Standard SKU, IPv4 |
| Virtual network / subnet | `vnet-eastus-1` / `snet-eastus-1` |
| DNS name | Not configured |
| IP forwarding | Disabled |
| Boot diagnostics | Enabled |
| Security type | Standard |

### Network Security Group Inbound Rules

| Priority | Rule | Port | Protocol | Source | Destination | Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 100 | `allow-http` | 80 | TCP | Any | Any | Allow |
| 300 | `SSH` | 22 | TCP | Any | Any | Allow |
| 65000 | `AllowVnetInBound` | Any | Any | VirtualNetwork | VirtualNetwork | Allow |
| 65001 | `AllowAzureLoadBalancerInBound` | Any | Any | AzureLoadBalancer | Any | Allow |
| 65500 | `DenyAllInBound` | Any | Any | Any | Any | Deny |

The Azure Resource Manager template for the resource group is included in this repository as [`template.json`](template.json). It contains the virtual machine, virtual network and subnet, network interface, public IP address, network security group and its HTTP and SSH security rules.

---

## 2. Step-by-Step Implementation

### Step 1: Review the Virtual Machine and Its Networking

Opened the `MyVM` virtual machine in the Azure portal and reviewed the Overview essentials. The VM showed status Running in East US, with a Linux operating system on the Standard B2s size. The Networking section confirmed public IP address `172.172.176.239` on network interface `myvm549`, private IP address `172.16.0.4`, and virtual network/subnet `vnet-eastus-1/snet-eastus-1`.

![MyVM Overview](images/01-myvm-overview.png)

*The `MyVM` overview showing Running status, East US location, Standard B2s size, public and private IP addresses and the virtual network/subnet.*

---

### Step 2: Connect to the VM over SSH

Connected to the VM over SSH as `VmUser`, reaching the `VmUser@MyVM` shell prompt in the home directory.

![SSH Login to MyVM](images/02-ssh-login-myvm.png)

*The SSH session on `MyVM` at the `VmUser@MyVM` prompt.*

---

### Step 3: Update the Package Lists

Refreshed the Ubuntu package lists before installing the web server:

```bash
sudo apt-get update
```

![Update Package Lists](images/03-update-package-lists.png)

*Running `sudo apt-get update` on `MyVM`.*

---

### Step 4: Install NGINX

Installed the NGINX web server on the VM:

```bash
sudo apt install nginx
```

![Install NGINX](images/04-install-nginx.png)

*Running `sudo apt install nginx` on `MyVM`.*

---

### Step 5: Open the Web Page for Editing

Moved to the NGINX web root and opened the default page in the nano editor:

```bash
cd /var/www/html
sudo nano index.html
```

![Open index.html](images/05-open-index-html.png)

*Opening `/var/www/html/index.html` with nano on `MyVM`.*

---

### Step 6: Create the Custom Welcome Page

Replaced the page content with a simple custom welcome page and saved the file:

```html
<html>
<body>
    <h2>Welcome to Azure!</h2>
</body>
</html>
```

![Create Welcome Page](images/06-create-welcome-page.png)

*The custom `index.html` welcome page in nano, saved as 5 lines.*

---

### Step 7: Restart NGINX

Restarted the NGINX service to serve the updated page:

```bash
sudo systemctl restart nginx
```

![Restart NGINX](images/07-restart-nginx.png)

*Running `sudo systemctl restart nginx` from `/var/www/html` on `MyVM`.*

---

### Step 8: Configure Network Security Group Inbound Rules

Reviewed the inbound port rules on the `MyVM-nsg` network security group. The `allow-http` rule at priority 100 allows inbound TCP traffic to port 80 from any source, and the `SSH` rule at priority 300 allows inbound TCP traffic to port 22 from any source. The default `AllowVnetInBound`, `AllowAzureLoadBalancerInBound` and `DenyAllInBound` rules complete the inbound rule set.

![NSG Inbound Port Rules](images/08-nsg-inbound-port-rules.png)

*The inbound port rules allowing HTTP on port 80 and SSH on port 22, with the default Azure rules below.*

---

### Step 9: Validate Public Access in the Browser

Browsed to the VM public IP address `172.172.176.239` over HTTP. The custom page loaded with the heading "Welcome to Azure!", confirming that NGINX was serving the page and that the `allow-http` network security group rule allowed public web access to the VM.

![Validate Welcome Page in Browser](images/09-validate-welcome-page-browser.png)

*The "Welcome to Azure!" page loading in the browser at the VM public IP address.*

---

### Step 10: Review the Resource Group

Reviewed the lab resource group in the Azure portal. It was located in East US with 2 succeeded deployments and contained six resources, all in East US: the `MyVM` virtual machine, `MyVM-ip` public IP address, `MyVM-nsg` network security group, `myvm549` network interface, the OS disk, and the `vnet-eastus-1` virtual network.

![Resource Group Resources](images/10-resource-group-resources.png)

*The resource group containing the virtual machine and its networking resources in East US with 2 succeeded deployments.*

---

## 3. Validation Summary

- The `MyVM` Linux virtual machine showed status Running in East US on the Standard B2s size.
- The VM networking confirmed public IP `172.172.176.239`, private IP `172.16.0.4`, and virtual network/subnet `vnet-eastus-1/snet-eastus-1`.
- SSH access to the VM succeeded as `VmUser`.
- NGINX was installed on the VM and the custom "Welcome to Azure!" page was published in `/var/www/html`.
- The `MyVM-nsg` inbound rules allow HTTP on port 80 (priority 100) and SSH on port 22 (priority 300).
- Browsing to the public IP address over HTTP loaded the custom welcome page, confirming public network access to the VM.
- The resource group showed 2 succeeded deployments containing the VM and all of its networking resources in East US.

---

## 4. Skills Demonstrated

- Azure virtual machine review and networking configuration in the Azure portal
- Virtual network and subnet addressing (`172.16.0.0/16`, `172.16.0.0/24`)
- Public and private IP addressing for a virtual machine
- Network security group inbound rule configuration for HTTP and SSH
- SSH access to a Linux virtual machine
- Ubuntu package management with APT
- NGINX installation, web page publishing and service restart with systemctl
- Public web access validation through the VM public IP address
- Resource group validation of provisioned VM and networking resources
- Azure Resource Manager template export
