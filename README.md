# Azure VM Deployment with Private Networking and Point-to-Site VPN

A hands-on Microsoft Azure project demonstrating Windows Virtual Machine deployment, network security configuration, private connectivity through Point-to-Site VPN, and Azure Backup configuration.

## Project Overview

This project demonstrates how to deploy and manage a Windows Virtual Machine in Microsoft Azure using private networking.

The project includes creating an Azure Resource Group, Virtual Network, Subnets, Network Security Group, Virtual Network Gateway, and configuring certificate-based Point-to-Site VPN connectivity to access a private Azure VM.

## Project Objectives

- Deploy a Windows Virtual Machine in Microsoft Azure.
- Create and configure an Azure Virtual Network and Subnet.
- Configure Network Security Groups and inbound security rules.
- Deploy an Azure VPN Gateway.
- Configure Point-to-Site VPN using certificate authentication.
- Establish secure connectivity from a Windows PC to Azure.
- Access a private VM using Remote Desktop Protocol (RDP).
- Configure Azure Backup for VM protection.

## Azure Services and Technologies Used

- Azure Virtual Machines
- Azure Virtual Network (VNet)
- Azure Subnets
- Network Security Groups (NSG)
- Azure Virtual Network Gateway
- Point-to-Site VPN
- Azure VPN Client
- Azure Resource Groups
- Azure Backup
- Windows Server
- Remote Desktop Protocol (RDP)
- Windows PowerShell
- X.509 Certificates

## Project Architecture

Windows PC → Point-to-Site VPN → Azure VPN Gateway → Azure Virtual Network → Private Windows VM

## Implementation Steps

### 1. Create Resource Group

- Created Resource Group: `RG-Azure-VM-Project`
- Selected Central India region.
- Used the Resource Group to organise Azure resources.

### 2. Create Virtual Network

- Created Virtual Network: `VNet-Azure-Project`
- Configured address space: `10.0.0.0/16`
- Created subnet: `Subnet-VM`
- Configured subnet range: `10.0.1.0/24`

### 3. Configure Network Security Group

- Created NSG: `NSG-Azure-Project`
- Associated NSG with the VM subnet.
- Reviewed default inbound security rules.
- Created a custom RDP inbound rule:
  - Rule Name: `Allow-RDP-Private`
  - Priority: 300
  - Protocol: TCP
  - Destination Port: 3389
  - Action: Allow
  - Source: `10.0.0.0/16`

### 4. Deploy Windows Virtual Machine

- Created Windows Server Virtual Machine: `VM-Azure-Project`
- Deployed the VM inside the configured VNet and subnet.
- Used a private IP address.
- Did not assign a public IP address.
- Verified that the VM was running.

### 5. Configure Azure Backup

- Configured Azure Backup for the virtual machine.
- Used a Recovery Services vault.
- Selected a backup policy.

### 6. Configure Azure VPN Gateway

- Created Virtual Network Gateway: `VNG-Azure-Project`
- Gateway Type: VPN
- VPN Type: Route-based
- SKU: VpnGw1
- Created a dedicated `GatewaySubnet`.
- Configured Point-to-Site VPN.

### 7. Configure Point-to-Site VPN

- Configured VPN address pool: `172.16.201.0/24`
- Configured certificate-based authentication.
- Uploaded the root certificate to Azure VPN Gateway.
- Verified the client certificate and private key.
- Downloaded the Azure VPN client configuration.
- Installed the VPN configuration on a Windows PC.

### 8. Test Private Connectivity

- Connected the Windows PC to Azure using Point-to-Site VPN.
- Verified VPN connectivity.
- Connected to the Windows VM using Remote Desktop.
- Accessed the VM through its private IP address without requiring a public IP.

## Security Considerations

- Used private IP addressing for the virtual machine.
- Avoided exposing RDP directly to the public internet.
- Used certificate-based VPN authentication.
- Configured NSG inbound security rules.
- Kept certificate private keys secure.
- Followed secure network access practices.

## Project Outcome

Successfully deployed a Windows Virtual Machine in Azure with private networking and configured Point-to-Site VPN connectivity.

Established a VPN connection from a Windows PC and successfully accessed the private Azure VM using RDP.

Configured Azure Backup as part of the VM protection setup.

## Project Screenshots

### 1. Resource Group
![Resource Group](screenshots/IMG-20261225-WA0009.jpg)

### 2. Virtual Network (VNet)
![Virtual Network](screenshots/IMG-20261225-WA0006.jpg)

### 3. Subnet Configuration
![Subnet](screenshots/IMG-20261225-WA0008.jpg)

### 4. Network Security Group (NSG)
![NSG](screenshots/IMG-20261225-WA0012.jpg)

### 5. Azure Virtual Machine
![Virtual Machine](screenshots/IMG-20261225-WA0007.jpg)

### 6. Virtual Network Gateway (VNG)
![VPN Gateway](screenshots/IMG-20261225-WA0004.jpg)

### 7. Point-to-Site (P2S) VPN Configuration
![P2S Configuration](screenshots/IMG-20261225-WA0011.jpg)

### 8. VPN Connection
![VPN Connection](screenshots/IMG-20261225-WA0005.jpg)

### 9. Remote Desktop Connection (RDP)
![RDP Connection](screenshots/IMG-20261225-WA0010.jpg)

### 10. Azure Backup
![Azure Backup](screenshots/IMG-20261225-WA0003.jpg)

## Key Learnings

- Azure VM deployment and management.
- Virtual Network and subnet configuration.
- Private IP addressing.
- NSG inbound security rules.
- Azure VPN Gateway configuration.
- Point-to-Site VPN and certificate authentication.
- Remote Desktop connectivity over private networking.
- Azure Backup configuration.
- Azure infrastructure troubleshooting.

## Author

**Faizan Shaikh**

Azure Administrator | IT Support Engineer

GitHub Portfolio: Azure-VM-Deployment
