# T-POT Honeypot Deployment & Threat Intelligence Analysis

## Project Overview
This project demonstrates the deployment, secure isolation, and analysis of a T-POT multi-honeypot platform. The objective was to expose a vulnerable-by-design environment to the public internet, capture automated attacks, and analyze the resulting threat intelligence to identify current attacker trends, origins, and methodologies.

Over the course of the deployment, the honeypot captured **12,000+ attack events**, revealing a heavy concentration of crypto-mining botnet activity.

---

## Architecture & Security Design
To safely expose the honeypot without compromising my internal home lab, I implemented a strict DMZ architecture and zero-trust mesh network.

### 1. The Virtual Environment
* **Hypervisor:** Proxmox VE
* **Operating System:** Fedora Linux
* **Storage:** 128GB (Configured via LVM to prevent Elasticsearch watermark locks during heavy log ingestion)
* **Platform:** T-POT (Debian-based Docker deployment)

### 2. Network Isolation & Firewalling (pfSense)
To ensure attackers could only interact with the honeypot and could not pivot into my internal network, the following firewall rules were established:

* **WAN Port Forwarding:** Explicitly routing Port 22 (SSH) traffic from the public IP directly to the honeypot's internal IP (`10.0.0.102`), acting as the primary trap for Cowrie.
* **LAN DMZ Enforcement:** A strict block rule preventing `10.0.0.102` from initiating connections to any other internal LAN subnets.

![pfSense WAN Rules](./screenshots/PfSense%20WAN%20Firewall%20Rules.png)
*(Caption: Exposing Port 22 to the public internet)*

![pfSense LAN Rules](./screenshots/PfSense%20LAN%20Firewall%20Rules.png)
*(Caption: Securing the internal network by blocking the honeypot from reaching other local subnets)*

### 3. Zero Trust Architecture -- Out-of-Band Management (Tailscale)
To safely manage the Fedora server without exposing management ports to the public internet or fighting internal routing, I deployed **Tailscale** directly onto the VM. This created a secure, wireguard tunnel, allowing me to SSH into the machine natively from my workstation bypassing the pfSense firewall entirely.

---

# Network Topology

```mermaid
flowchart TD
    %% Clean, dark-theme styling matching the SOC Lab aesthetic
    classDef default fill:#2b2b2b,stroke:#666,stroke-width:1px,color:#eee;

    subgraph External [External]
        Attacker[Attacker Node]
    end

    subgraph Proxmox [Proxmox Host Home Lab]
        direction TB
        
        subgraph Edge [Edge / Gateway]
            pfSense[pfSense Firewall]
        end

        subgraph DMZ [Target Honeypot]
            direction LR
            TPOT[T-POT Server]
            IP[IP: 10.0.0.102]
        end

        subgraph LAN [Internal Network]
            Workstation[Workstation]
        end
    end

    subgraph Overlay [Encrypted Overlay Network]
        Tailscale[Tailscale VPN]
    end

    %% Traffic Flow (Dotted for external/blocked, Solid/Thick for internal)
    Attacker -. "SSH Brute Force" .-> pfSense
    pfSense ==> |NAT Port Forward| TPOT
    TPOT -. "LAN Block Rule" .-x Workstation
    
    %% Management Flow
    Workstation --> |Auth & Tunnel| Tailscale
    Tailscale --> |Secure SSH Access| TPOT
```

---

## Threat Intelligence & Analysis
Once the architecture was secured, the honeypot was left live to ingest traffic. Below is the analysis of the captured events.

### Global Attack Distribution
![Kibana Attack Map](./screenshots/Kibana%20Attack%20Map.png)

**Analysis:**
* The majority of the attacks originated from the United States, China, Singapore, Romania, and Germany. While the attacks are spread out through various continents, those countries are where the most events originated from.

### Attacker Infrastructure (Top ASNs & Source IPs)
![Top ASNs](./screenshots/Top%20ASNs.png)
![Top Source IPs](./screenshots/Top%20Source%20IPs.png)

**Analysis:**
* The Autonomous System Number (AS/N) demonstrated that the China attacks came from Tencent, China Telecom, and Beijing Baidu Netcom. While in the case of where some of the United States attacks were from Microsoft Corporations.
* This data goes to show that attackers leverage legitimate cloud hosting providers to launch brute-force campaigns.

### Methodology: The Crypto-Botnet Discovery
![Usernames and Passwords](./screenshots/Usernames%20and%20Passwords%20Tagcloud.png)

**Analysis:**
While standard default credentials (`root/admin`, `root/123456`) were prevalent, the most critical finding was the presence of highly targeted crypto-mining botnet activity.
* **Targeted Web3 Infrastructure:** The highest frequency username attempts included `solana`, `raydium`, `ethereum`, and `firedancer`. 
* **Conclusion:** This indicates that the automated scanners are specifically hunting for exposed, poorly secured cryptocurrency nodes, validator servers, and blockchain infrastructure.

---

## Technical Challenges Overcome
* **Elasticsearch Storage Locks:** T-POT generates massive amounts of data. When the Fedora logical volume reached 98% capacity, Elasticsearch engaged a high-watermark lock, preventing new data ingestion. I successfully navigated Proxmox storage expansion and used Linux LVM commands (`growpart`, `lvextend`, `xfs_growfs`) to stretch the filesystem to 128GB, successfully reviving the Kibana dashboard and saving the honeypot.
* **Daisy Chain and Public IP:** Initially, I was stuck in a Double NAT scenario where traffic was navigating through my ISP before reaching the PfSense firewall. Issue was caused due to my setup, where I had various modems connected to each other, which caused overhead issue. The fix came when I turned those modems into AP, and I performed MAC Spoofing on my ISP modem so that pfSense could have a public IP.

---

## Conclusion
Deploying T-POT provided hands-on experience with network security architecture, strict firewall rule implementation, and SIEM data analysis. It successfully demonstrated how quickly exposed infrastructure is targeted.
