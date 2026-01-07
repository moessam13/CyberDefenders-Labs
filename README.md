# 🧪 Lab Name – CyberDefenders

## 📌 Lab Type
Network Traffic Analysis / SOC / Incident Response

## 🎯 Objective
Analyze network traffic to detect malicious activity such as C2 communication or data exfiltration.

## 🛠️ Tools Used
- Wireshark
- Zeek
- VirusTotal
- MITRE ATT&CK

## 🔍 Analysis Steps
1. Identified suspicious outbound connections
2. Detected beaconing behavior
3. Analyzed DNS queries
4. Mapped activity to MITRE ATT&CK

## 🚨 Findings
- C2 Traffic detected over HTTPS
- Suspicious domain with low reputation
- Periodic beaconing every 60 seconds

## 🧠 MITRE ATT&CK Mapping
- T1071 – Application Layer Protocol
- T1041 – Exfiltration Over C2 Channel

## ✅ Conclusion
Confirmed malicious traffic and recommended blocking the domain and isolating the host.
