# Azure VM Deployment and Disk Management

**Windows Server Infrastructure with Azure PowerShell**  
Microsoft Software & Systems Academy (MSSA): Server and Cloud Administration

![Illustrated cover: Azure VM deployment and disk management with PowerShell](images/azure-vm-cover.jpg)

## Overview

I deployed a Windows Server virtual machine in Microsoft Azure, verified remote administration, and attached a managed data disk using Azure PowerShell. I used the commands to create and update the resources, then checked them in the Azure Portal.

### Lab scenario

Adatum's London branch is evaluating Azure for Windows Server workloads. Before moving beyond a test environment, its IT team needs to know whether it can provision servers consistently, administer them remotely, and add storage without rebuilding a VM.

I worked through those requirements using Azure Cloud Shell and PowerShell, then checked the resulting infrastructure in the Azure Portal. This was a small lab deployment; I ran the administration steps individually.

**Technologies:** Microsoft Azure, Azure PowerShell, Azure Cloud Shell, Windows Server 2022 Azure Edition, Azure Managed Disks, RDP

---

## Lab Environment

| Component | Configuration |
|---|---|
| Resource group | `ResourceGroup1` |
| Region | East US (`eastus`) |
| Virtual machine | `TestVM1` |
| OS and VM size | Windows Server 2022 Azure Edition · `Standard_D2s_v7` |
| Public IP resource | `TestPublicIp` |
| Remote management | RDP over TCP 3389 |
| Additional data disk | `disk1` · 1 GiB · Premium SSD LRS · LUN 0 |
| Disk caching | ReadOnly |

![Conceptual overview of Azure TestVM1, its managed disks, and remote access](images/azure-vm-architecture.jpg)

*The diagram illustrates the lab environment. The screenshots below are from the actual Azure session.*

---

## 1. Deploy the Resource Group and Virtual Machine

I started by creating a resource group to keep the VM and its supporting resources together:

```powershell
New-AzResourceGroup -Name ResourceGroup1 -Location eastus
```

Azure returned a successful provisioning state. I then collected administrator credentials and used a PowerShell **hashtable** to hold the VM configuration:

```powershell
$cred = Get-Credential

$vmParams = @{
    ResourceGroupName  = 'ResourceGroup1'
    Name               = 'TestVM1'
    Size               = 'Standard_D2s_v7'
    Location           = 'eastus'
    ImageName          = 'Win2022AzureEdition'
    PublicIpAddressName = 'TestPublicIp'
    Credential         = $cred
    OpenPorts          = 3389
}

$newVM1 = New-AzVM @vmParams
```

Using **parameter splatting** kept the VM settings separate from the deployment command. I could review the settings in one place and reuse them when rerunning a command.

### Verification

I retrieved the resulting VM object and checked its OS and networking details:

```powershell
$newVM1
$newVM1.OSProfile | Select-Object ComputerName, AdminUserName
$newVM1 | Get-AzNetworkInterface |
    Select-Object -ExpandProperty IpConfigurations |
    Select-Object Name, PrivateIpAddress
```

![Azure PowerShell output identifying TestVM1 and ResourceGroup1](images/01-vm-deployment-powershell.png)

PowerShell returned `TestVM1` in `ResourceGroup1`, in East US. I then used RDP to check access to the Windows guest.

## 2. Verify Remote Administration

I retrieved the VM's public IP resource using Azure PowerShell:

```powershell
$rgName = $newVM1.ResourceGroupName
$publicIp = Get-AzPublicIpAddress `
    -Name TestPublicIp `
    -ResourceGroupName $rgName

$publicIp | Select-Object Name, IpAddress,
    @{Label='FQDN'; Expression={$_.DnsSettings.Fqdn}}
```

From the Windows lab client, I connected through **Remote Desktop Protocol (RDP)**, authenticated to the Windows Server 2022 VM, and accessed Server Manager.

Connecting to Server Manager confirmed that I could administer the Windows guest after deployment.

**Security consideration:** Opening TCP 3389 made remote access straightforward in the lab. For production, RDP exposure should be restricted to trusted management sources or replaced with a controlled access method such as Azure Bastion. I did not configure those production controls in this exercise.

## 3. Attach a Managed Data Disk

The next requirement was to add storage to the existing VM **without rebuilding it**. Azure managed disks allow data storage to be managed separately from the operating system disk.

I retrieved `TestVM1`, added a data disk to its PowerShell configuration, and submitted the updated VM object:

```powershell
$VirtualMachine = Get-AzVM `
    -ResourceGroupName 'ResourceGroup1' `
    -Name 'TestVM1'

Add-AzVMDataDisk `
    -VM $VirtualMachine `
    -Name 'disk1' `
    -LUN 0 `
    -Caching ReadOnly `
    -DiskSizeinGB 1 `
    -CreateOption Empty

Update-AzVM `
    -ResourceGroupName 'ResourceGroup1' `
    -VM $VirtualMachine
```

**`Add-AzVMDataDisk` changes the local VM configuration object; `Update-AzVM` applies the change to Azure.** Both commands are needed to attach the disk through this workflow.

### Verification

In the Azure Portal, I opened **TestVM1 → Disks** and confirmed that `disk1` appeared under Data disks.

![Azure Portal showing disk1 attached to TestVM1 at LUN 0](images/02-managed-disk-attached.png)

| Verified property | Result |
|---|---|
| Disk name | `disk1` |
| Size | 1 GiB |
| Storage type | Premium SSD LRS |
| LUN | 0 |
| Attachment | Displayed under TestVM1 data disks |

The disk was attached and visible in Azure. Initialization, partitioning, and formatting inside Windows were not part of the recorded checks.

---

## Troubleshooting

I ran into four issues during deployment and administration:

| Issue | Action and result |
|---|---|
| **Az.Accounts failed to load** | A `Microsoft.ApplicationInsights` assembly dependency caused a module error. I updated PowerShell and moved to PowerShell 7, after which Azure authentication worked. |
| **Cloud Shell session restarted** | The credential variable was lost. I recreated it with `Get-Credential` and reassigned `$vmParams.Credential = $cred`. Hashtable values do not automatically update when the original variable changes. |
| **VM deployment errors** | I investigated a *Subscription not found* error by checking subscription and resource state; its exact cause was not established. A separate password-complexity error was addressed by correcting administrator credentials. |
| **RDP command in the wrong environment** | `mstsc.exe` failed in Linux-based Azure Cloud Shell. I switched to Remote Desktop Connection on the Windows lab client. |

I checked the PowerShell session, loaded modules, Azure resource state, and the machine running each command. In the RDP case, the command needed to run on the Windows lab client; my Cloud Shell session was running Linux.

## Results

| Requirement | Demonstrated result |
|---|---|
| Provision cloud infrastructure | Resource group and Windows Server VM created |
| Inspect deployment | VM and networking details retrieved through PowerShell |
| Administer the server remotely | RDP connection and Server Manager access confirmed |
| Expand existing VM storage | 1 GiB managed disk attached and visible in Azure Portal |

I completed the deployment, remote-access check, and storage update through this workflow. The hashtable made the settings easier to reuse. I did not measure time or cost savings.

The lab included `Remove-AzResourceGroup -Name ResourceGroup1 -Force` as a cleanup procedure. I do not have a final cleanup result in the lab record. Before using that command, check that the group contains only disposable lab resources and that any required data has been saved.

## Configuration and validation

Changing the PowerShell VM object and applying that configuration to Azure are separate steps. I checked the result at each level: PowerShell returned the VM configuration, RDP confirmed server access, and the Portal showed the managed disk attachment. Initialization and formatting inside Windows were not part of the recorded checks.

**Technical scope:** Azure PowerShell · VM Provisioning · Parameter Splatting · Azure Networking · Remote Administration · Azure Managed Disks · VM Configuration Updates · Troubleshooting
