# Azure Network Traffic Analysis Lab

## Overview
This project demonstrates how to deploy and connect Windows and Linux Virtual Machines in Microsoft Azure, capture live network traffic using Wireshark, and analyze key network protocols including ICMP, SSH, DHCP, DNS, and RDP.

Additionally, Network Security Group (NSG) rules were configured to simulate firewall behavior by blocking and restoring traffic between virtual machines.

---

## Objectives
- Deploy Windows and Linux Virtual Machines in Azure
- Establish remote access using RDP and SSH
- Capture and analyze live network traffic using Wireshark
- Observe behavior of core network protocols
- Configure and test firewall rules using Network Security Groups

---

## Technologies Used
- Microsoft Azure
- Wireshark
- Windows 11 Virtual Machine
- Ubuntu Server 24.04
- Remote Desktop Protocol (RDP)
- PowerShell
- Network Security Groups (NSGs)

---

## Environment Setup

### Step 1 - Resource Group Creation
- Created a Resource Group named `lab-01-rg` in the West US region
- Resource Groups act as logical containers for managing related Azure resources

> Note: Resource group naming (`lab-01-rg`) is intentionally reused from a previous lab to maintain consistency and reuse existing documentation.

![Resource Group Creation](images/step1-rg-creation.png)  
![Resource Group Confirmed](images/step1-rg-confirmed.png)

---

### Step 2 - Virtual Machine Deployment
- Created a Windows 11 VM named `windows-vm`
- Created a Linux VM (Ubuntu Server 24.04) named `linux-vm`
- Both VMs were placed in the same Virtual Network (`lab-01-vnet`) and subnet to enable internal communication
- Linux VM configured with username/password authentication

![Windows VM Creation](images/step2-windows-vm-creation.png)  
![Windows VM Confirmed](images/step2-windows-vm-confirmed.png)  
![Linux VM Creation](images/step2-linux-vm-creation.png)  
![Linux VM Auth](images/step2-linux-vm-auth.png)  
![Linux VM VNet Confirmed](images/step2-linux-vm-vnet-confirmed.png)  
![Linux VM Confirmed](images/step2-linux-vm-confirmed.png)  
![Both VMs Running](images/step2-both-vms-running.png)

---

### Step 3 - Remote Desktop Connection (RDP)
- Connected to `windows-vm` using Remote Desktop via its public IP address
- Successfully established a remote session from a Mac device

![Windows App Add PC](images/step3-windows-app-add-pc.png)  
![RDP Connected](images/step3-rdp-connected.png)

---

### Step 4 - Wireshark Installation and Capture
- Installed Wireshark on the Windows VM
- Installed Npcap to enable packet capture
- Initiated packet capture on the Ethernet interface

![Wireshark Download Site](images/step4-wireshark-download-site.png)  
![Wireshark Installing](images/step4-wireshark-installing.png)  
![Npcap Installing](images/step4-npcap-installing.png)  
![Wireshark Installed](images/step4-wireshark-installed.png)  
![Wireshark Capture Started](images/step4-wireshark-capture-started.png)

---

## Network Traffic Analysis

### Step 5 - ICMP Traffic (Ping)
- Applied ICMP filter in Wireshark
- Retrieved private IP of `linux-vm` and initiated ping from `windows-vm`
- Observed ICMP Echo Requests and Replies
- Verified connectivity between virtual machines within the same network
- Demonstrated how ICMP is used for reachability testing

![ICMP Filter No Traffic](images/step5-icmp-filter-no-traffic.png)  
![ICMP Ping Initiated](images/step5-icmp-ping-initiated.png)  
![ICMP Ping Replies](images/step5-icmp-ping-replies.png)  
![ICMP Traffic Wireshark](images/step5-icmp-traffic-wireshark.png)  
![IPConfig All](images/step5-ipconfig-all.png)

---

### Step 6 - Firewall Configuration (NSG)
- Initiated continuous ping using `ping <private-ip> -t`
- Configured NSG rule to deny inbound ICMP traffic to `linux-vm`
- Observed request timeouts in PowerShell and dropped packets in Wireshark
- Removed deny rule to restore connectivity
- Demonstrated how firewall rules directly impact network communication
- Validated traffic blocking and restoration in real time

![Perpetual Ping Running](images/step6-perpetual-ping-running.png)  
![NSG Inbound Rules](images/step6-nsg-inbound-rules.png)  
![ICMP Blocked Wireshark](images/step6-icmp-blocked-wireshark.png)  
![ICMP Timeout PowerShell](images/step6-icmp-timeout-powershell.png)  
![ICMP Traffic Resumed](images/step6-icmp-traffic-resumed.png)

---

### Step 7 - SSH Traffic
- Initiated SSH session from Windows VM to Linux VM:
  ```bash
  ssh LinuxUN@10.0.0.6
  ```
- Authenticated and executed commands (`id`, `hostname`, `uname -a`, `pwd`, `touch`, `ls`)
- Observed SSH traffic in Wireshark over TCP port 22
- Confirmed that SSH encrypts payload data
- Demonstrated secure remote command execution between systems

![SSH Command Initiated](images/step7-ssh-command-initiated.png)  
![SSH Traffic Wireshark](images/step7-ssh-traffic-wireshark.png)  
![SSH Session Established](images/step7-ssh-session-established.png)  
![SSH TCP Port 22](images/step7-ssh-tcp-port22.png)

---

### Step 8 - DHCP Traffic
- Executed IP renewal using:
  ```bash
  ipconfig /release
  ipconfig /renew
  ```
- Observed DHCP Discover, Request, and Acknowledgment packets
- Demonstrated dynamic IP address assignment process
- Highlighted DHCP’s role in automated network configuration

![DHCP Bat Executed](images/step8-dhcp-bat-executed.png)  
![DHCP Traffic Wireshark](images/step8-dhcp-traffic-wireshark.png)

---

### Step 9 - DNS Traffic
- Performed DNS lookup using:
  ```bash
  nslookup disney.com
  ```
- Observed DNS query and response packets in Wireshark
- Demonstrated domain-to-IP resolution process
- Verified successful communication with external DNS servers

![DNS nslookup Disney](images/step9-dns-nslookup-disney.png)  
![DNS Disney IP Verified](images/step9-dns-disney-ip-verified.png)

---

### Step 10 - RDP Traffic
- Filtered Wireshark using:
  ```
  tcp.port == 3389
  ```
- Observed continuous RDP traffic
- Demonstrated that RDP generates constant traffic due to live screen streaming
- Highlighted persistent nature of remote desktop sessions

![RDP Traffic Wireshark](images/step10-rdp-traffic-wireshark.png)

---

## Lab Cleanup
- Terminated Remote Desktop session
- Deleted `lab-01-rg` Resource Group and all associated resources
- Removed `NetworkWatcherRG` created by Azure
- Verified complete cleanup to prevent unnecessary charges

![RG Delete Confirmation](images/step11-rg-delete-confirm.png)  
![RG Deletion Verified](images/step11-rg-deletion-verified.png)

---

## Key Takeaways
- Successfully deployed and configured cloud-based virtual machines
- Captured and analyzed real network traffic using Wireshark
- Gained hands-on experience with core networking protocols:
  ICMP, SSH, DHCP, DNS, and RDP
- Implemented firewall rules using Network Security Groups
- Observed real-time impact of security configurations on traffic flow
- Practiced proper cloud resource management and cleanup

---

## Why This Project Matters
This project demonstrates practical, hands-on experience with cloud networking, packet analysis, and security concepts.

It highlights the ability to:
- Work with cloud infrastructure (Azure)
- Analyze and interpret real network traffic
- Understand protocol behavior in live environments
- Configure and validate firewall rules

These are foundational skills for roles in IT support, networking, and cybersecurity.

---

## Author
Alex Barajas