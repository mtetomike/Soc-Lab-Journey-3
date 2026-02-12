Network Traffic Analysis

```markdown
# 🌐 Network Traffic Analysis – Normal vs Malicious Activity

## 🎯 Objective
Understand the difference between legitimate traffic and reconnaissance activity using Wireshark.

---

## 🛠 Tools Used

- Wireshark
- tcpdump
- Nmap

---

## 🌐 Normal Traffic Observed

- TCP 3-way handshake (SYN, SYN-ACK, ACK)
- HTTPS encrypted sessions
- DNS queries resolving domain names
- Stable session duration

---

## 🚨 Nmap Scan Traffic Observed

- Multiple SYN packets to sequential ports
- RST responses from closed ports
- Short-lived connections
- High packet burst rate

---

## 🔍 Packet Indicators

### SYN Scan Pattern
- SYN → RST
- No full session establishment

### DNS Behavior
- Frequent queries during browsing
- No DNS activity during direct IP scan

---

## 🛡 Detection Insights

Indicators of port scanning:
- Many ports targeted in short timeframe
- Incomplete TCP handshakes
- High SYN packet ratio

---

## 📌 Key Learning Outcome

Learned how to:
- Interpret packet captures
- Identify reconnaissance behavior
- Compare normal vs suspicious traffic
- Think like a network defender

