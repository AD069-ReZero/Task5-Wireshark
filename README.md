# 🧠 Task 5 - Capture and Analyze Network Traffic Using Wireshark

## 🎯 Objective
To capture live network packets using **Wireshark**, analyze basic network protocols, and understand how data travels across the network.

---

## 🧰 Tools Used
- **Wireshark** – For capturing and analyzing network packets  
- **Kali Linux Terminal** – To generate live network traffic using ping and DNS queries

---

## ⚙️ Steps Performed

### 1. Started Wireshark Capture
- Opened Wireshark and selected the active **Wi-Fi** interface.  
- Clicked on the blue **shark fin icon** to begin packet capture.

### 2. Generated Network Traffic
Used basic **ping commands** in the terminal to create ICMP and DNS packets:
# ping 8.8.8.8 
- Ping Google DNS - Internet connectivity test
# ping google.com 
- Ping a domain - generates DNS + ICMP packets
# ping 192.168.0.1 
- Ping local gateway - generates LAN ICMP packets
This activity produced visible **ICMP Echo Request** and **Echo Reply** packets in Wireshark.

### 3. Stopped and Saved the Capture
- After running the commands for a few seconds, stopped the capture.  
- Saved the file as **task5_capture.pcap**.

### 4. Filtered and Analyzed Protocols
Applied Wireshark filters to isolate protocols:
# icmp  ---->  Show only ping traffic
# dns   ----> Show DNS queries and responses
# tcp   ----> Show TCP-based connections
# udp   ----> Show UDP-based traffic

# 📊 Protocols Identified


---

## 📊 Protocols Identified

| Protocol | Description | Example Activity |
|-----------|--------------|------------------|
| ICMP | Internet Control Message Protocol – used by ping to test connectivity | `ping 8.8.8.8` and `ping 192.168.0.1` |
| DNS | Domain Name System – resolves domain names to IP addresses | `ping google.com` |
| TCP | Transmission Control Protocol – ensures reliable data delivery | Background system communication |
| UDP | User Datagram Protocol – used by DNS and lightweight traffic | DNS queries to name servers |

---

## 📈 Observations
- The ping commands created **ICMP Echo Requests** and **Replies**.  
- **DNS traffic** appeared when resolving *google.com* to its IP address.  
- Local ICMP packets (to **192.168.0.1**) stayed within the LAN.  
- No HTTP packets were observed because no web browsing occurred during capture.

---

## 📁 Files Included

| File Name | Description |
|------------|-------------|
| `task5_capture.pcap` | The saved Wireshark capture file containing ICMP, DNS, and other packets |
| `commands.txt` | Contains all terminal commands and Wireshark filters used |
| `screenshots/` *(optional)* | Screenshot of ping commands and Wireshark results |

---

## 🧠 Key Learnings
- How to capture and analyze live network packets using **Wireshark**.  
- Understanding of **ICMP** and **DNS** protocols.  
- How to apply filters in Wireshark for focused analysis.  
- Basic understanding of **TCP/IP communication flow**.

---

## 🪪 Author
**Name:** Aritra Adak  
**Internship Task:** Cyber Security Internship - Task 5  
**Tool:** Wireshark 





