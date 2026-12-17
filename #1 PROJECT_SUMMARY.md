# dos-detection-soc-project
DoS Attack Detection & Investigation — SOC Project

Tools: Kali Linux, hping3, Slowloris, Wireshark, tshark, tcpdump, Splunk, Apache
Lab: VMware (Kali = attacker, Ubuntu Server = target), Host-Only network

1. Lab Setup

Steps performed:

Created Kali (attacker) and Ubuntu Server (target) VMs on a Host-Only network
Installed and confirmed Apache running on Ubuntu
Verified connectivity between both machines

Kali IP Configuration Ubuntu IP Configuration Ping Test Success Apache Running

2. Attack 1 — SYN Flood (hping3)

Command used:

bash
sudo hping3 -S --flood -V -p 80 <target-ip>

hping3 Command Running Apache Unresponsive During Attack

Wireshark Investigation

Filter used: tcp.flags.syn==1 and tcp.flags.ack==0

Wireshark IO Graph Spike Wireshark Top Talkers Wireshark SYN ACK Filter

Findings: (fill in after analysis)

Attack start time:
Peak packets/sec:
Attacker source IP:
Target port:
SYN count vs completed handshakes:
Splunk Detection
spl
index=dos_project | timechart span=1m count by src_ip
index=dos_project tcp.flags.syn=1 tcp.flags.ack=0 | stats count by src_ip
index=dos_project | top dst_port

Splunk Upload Splunk Field List Splunk SYN ACK Ratio Query Splunk SYN Flood Dashboard Splunk Alert Config

3. Attack 2 — Slowloris

Command used:

bash
python3 slowloris.py <target-ip> -p 80

Slowloris Command Running Apache Slow Response

Wireshark Investigation

Wireshark Long-Lived Connections Wireshark Incomplete HTTP Requests

Findings: (fill in after analysis)

Number of concurrent connections from attacker IP:
How long connections stayed open:
HTTP request pattern observed:
Splunk Detection
spl
index=dos_project sourcetype=slowloris | stats dc(dst_port) by src_ip
index=dos_project sourcetype=slowloris | stats count avg(tcp.len) by src_ip

Splunk Upload Slowloris Splunk Concurrent Connections Query Splunk Slowloris Dashboard

4. Combined Dashboard & Comparison

Final Combined Dashboard Alert Triggered Comparison Panel

Metric	SYN Flood	Slowloris
Total packets		
Attack duration		
Bandwidth used		
Handshake behavior	Incomplete (SYN only)	Completed
Detection method	SYN/ACK ratio, volume spike	Concurrent connection count, long duration
Difficulty to detect	Easy (obvious spike)	Harder (low volume)
5. Mitigation (Bonus)
bash
# iptables SYN flood rate limit
sudo iptables -A INPUT -p tcp --syn -m limit --limit 1/s --limit-burst 3 -j ACCEPT
sudo iptables -A INPUT -p tcp --syn -j DROP


6. MITRE ATT&CK Mapping
SYN Flood → T1498 (Network Denial of Service)
Slowloris → T1499 (Endpoint Denial of Service)
7. Skills Demonstrated
Network traffic capture and analysis (Wireshark, tcpdump)
PCAP-to-log conversion for SIEM ingestion (tshark)
SIEM detection engineering and dashboarding (Splunk / SPL)
Attack simulation in an isolated lab (hping3, Slowloris)
Incident documentation and MITRE ATT&CK mapping
Basic mitigation and hardening (iptables, Apache config)
