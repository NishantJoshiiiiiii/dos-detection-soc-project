# dos-detection-soc-project
DoS Attack Detection & Investigation — SOC Project

Tools: Kali Linux, hping3, Slowloris, Wireshark, tshark, tcpdump, Splunk, Apache
Lab: VMware (Kali = attacker, Ubuntu Server = target), Host-Only network

1. Lab Setup

Steps performed:

Created Kali (attacker) and Ubuntu Server (target) VMs on a Host-Only network
Installed and confirmed Apache running on Ubuntu
Verified connectivity between both machines
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_120808183.jpg)

Kali IP Configuration Ubuntu IP Configuration Ping Test Success Apache Running

2. Attack 1 — SYN Flood (hping3)

Command used:

bash
sudo hping3 -S --flood -V -p 80 <target-ip>

hping3 Command Running Apache Unresponsive During Attack
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_120722750.jpg)

Wireshark Investigation
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_122939586.jpg)

Filter used: tcp.flags.syn==1 and tcp.flags.ack==0
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_123026400.jpg)

Wireshark IO Graph Spike Wireshark Top Talkers Wireshark SYN ACK Filter
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_124033062.jpg)
Findings: (fill in after analysis)

Attack start time:2026-10-26 01-38-24
Peak packets/sec:2768.3
Attacker source IP:192.168.137.128
Target port:
SYN count vs completed handshakes:
Splunk Detection
spl
index=dos_project | timechart span=1m count by src_ip
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_133118522.jpg)
index=dos_project tcp.flags.syn=1 tcp.flags.ack=0 | stats count by src_ip
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_134557784.jpg)
index=dos_project | top dst_port
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_134852879.jpg)

Splunk Upload Splunk Field List Splunk SYN ACK Ratio Query Splunk SYN Flood Dashboard Splunk Alert Config
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_141546745.jpg)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261026_141546745.jpg)

3. Attack 2 — Slowloris

Command used:

bash
python3 slowloris.py <target-ip> -p 80
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_132825786.jpg)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_132849230.jpg)

Slowloris Command Running Apache Slow Response
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_132943257.jpg)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_134922590.jpg)

Wireshark Investigation
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_142617560.jpg)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_143558021.jpg)
Wireshark Long-Lived Connections Wireshark Incomplete HTTP Requests

Findings: (fill in after analysis)

Number of concurrent connections from attacker IP:2153
How long connections stayed open:256 sec
HTTP request pattern observed:
Splunk Detection
spl
index=dos_project sourcetype=slowloris | stats dc(dst_port) by src_ip
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_143558021.jpg)
index=dos_project sourcetype=slowloris | stats count avg(tcp.len) by src_ip
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261028_144506130_BURST000_COVER_TOP.jpg)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261028_144729588.jpg)

Splunk Upload Slowloris Splunk Concurrent Connections Query Splunk Slowloris Dashboard
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261028_145340207.jpg)

4. Combined Dashboard & Comparison

Final Combined Dashboard Alert Triggered Comparison Panel

Metric	SYN Flood	Slowloris
Total packets		
Attack duration		
Bandwidth used		
Handshake behavior	Incomplete (SYN only)	Completed
Detection method	SYN/ACK ratio, volume spike	Concurrent connection count, long duration
Difficulty to detect	Easy (obvious spike)	Harder (low volume)
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261028_145340207.jpg)
5. Mitigation (Bonus)
bash
# iptables SYN flood rate limit
sudo iptables -A INPUT -p tcp --syn -m limit --limit 1/s --limit-burst 3 -j ACCEPT
sudo iptables -A INPUT -p tcp --syn -j DROP
(https://github.com/NishantJoshiiiiiii/dos-detection-soc-project/blob/main/IMG_20261027_142110633.jpg)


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
