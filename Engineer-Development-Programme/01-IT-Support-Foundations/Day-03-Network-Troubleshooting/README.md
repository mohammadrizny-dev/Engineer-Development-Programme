# Day 3 — Network Connectivity Troubleshooting

**Status:** Pending practical completion  
**Lab type:** Personal Windows 11 learning lab  
**Scenario:** Simulated IT Support ticket — laptop connected to Wi-Fi but websites do not open

## 1. Objective

Learn to inspect Windows IP configuration and perform basic connectivity tests.

## 2. Concepts to learn

- IPv4 address
- Subnet mask
- Default gateway
- DNS (Domain Name System)
- ICMP
- Ping and round-trip time

## 3. Commands to practise

```cmd
ipconfig
ipconfig /all
ping 127.0.0.1
ping <your-default-gateway>
ping 8.8.8.8
ping google.com
```

Replace `<your-default-gateway>` with the gateway shown by your own `ipconfig` output.

## 4. Simulated company ticket

**Ticket:** INC-00126 — Cannot access websites  
**Reported issue:** “My laptop is connected to Wi-Fi, but websites are not opening.”

## 5. Practical results

Complete the tests before filling in this section.

| Test | Result (success/failure) | Notes |
|---|---|---|
| `ipconfig` | Pending | Do not publish private network details. |
| `ping 127.0.0.1` | Pending | Tests the local TCP/IP stack. |
| Ping default gateway | Pending | Tests reachability of the local gateway. |
| `ping 8.8.8.8` | Pending | Tests reachability to an external IP; ICMP may be blocked. |
| `ping google.com` | Pending | Requires name resolution and a ping response. |

## 6. Troubleshooting notes

A successful ping to an IP address but a failed ping to a domain name may suggest a DNS issue. Confirm with further checks such as `nslookup`; do not assume a single ping result proves the cause.

A failed ping does not always mean the destination is unavailable because firewalls and networks can block ICMP.

## 7. Reflection

To be completed after the practical lab.

## 8. Next mission

To be assigned after Day 3 results are reviewed.
