# Wireshark-Analysis-lab


Wireshark Lab

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

I captured my own network traffic with Wireshark and used display filters to extract specific data. This is daily work for a SOC analyst.

## Results

| Metric | Value |
|--------|-------|
| Packets captured | 12,840 |
| HTTP traffic | 1,243 bytes |

![Capture](images/capture.jpg)

## Filters

```text
http                      # unencrypted web traffic
dns                       # domain name lookups
ip.addr == 102.67.99.50   # all traffic to or from one IP
tcp.port == 443           # traffic on one port (HTTPS)
tcp.analysis.flags        # TCP problems (retransmissions, duplicate ACKs)
arp                       # address resolution traffic
```

Combine filters with `&&` (and), `||` (or), and `!` (not):

```text
http && ip.addr == 102.67.99.50
```

## If a filter does not work

- Press **Enter** and check the bar color: green is valid, red is a syntax error.
- Use a double equals sign: `==`.
- Type it in the display filter bar, not in the Find box.
- `http` shows nothing for HTTPS traffic. Use `tls` instead.
![](Wiresharkjpg)
## Key takeaway

You can't spot abnormal traffic without knowing what normal traffic looks like, and filters let you narrow thousands of packets down to the suspicious ones.

## Author

Younoussa Gassama, IT Support Technician | CompTIA Security+ | Aspiring SOC Analyst
To set up the repository:
