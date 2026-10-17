# DNS Leak: How to Check and What It Looks Like

A DNS leak happens when your device or browser sends DNS requests outside the proxy/VPN tunnel, for example directly through the VPS's own resolver. Anyone watching that path can then see which domains you visit, even though your web traffic itself is routed correctly.

This page shows how to test for a DNS leak with the `CUSTOM_CHROME` option and how to read the result.

## Steps to check

1. Download the `test` branch.
2. Enable `CUSTOM_CHROME`.
3. In the browser, open <https://browserleaks.com/dns>.
4. Compare the two sections of the result:
   - **Your IP Address** (the location your traffic appears to come from)
   - **Your DNS Servers** (the locations of the resolvers that answered the test)

**Both should show the same location.** If the DNS servers show a different location, such as your VPS location, DNS requests are not going through the proxy and there is a DNS leak.

> The test resolves 50 random domain names (25 IPv4-only and 25 IPv6-only) and reports which DNS servers answered them.

## Example 1: DNS leak

<img width="987" height="649" alt="2fb9b44d-281b-4d28-8179-72b040154d8d" src="https://github.com/user-attachments/assets/0cf0a25c-d052-4a81-b4fc-31307e74897f" />


| Field | Value |
|---|---|
| IP Address | *(masked)* |
| ISP / Location | RCN, United States, Ashburn |
| Test Results | Found 34 Servers, 1 ISP, **3 Locations** |
| DNS Servers | Cloudflare, Germany (Frankfurt am Main) and France (Paris) |

**Result: leaking.** The IP address is in the United States (Ashburn), but the DNS servers are in Germany and France. The locations do not match, and the test reports 3 different locations. DNS requests are leaving through a different path than your traffic.

## Example 2: No DNS leak
<img width="936" height="601" alt="07643108-6909-4a8b-be89-7cb90a97e714" src="https://github.com/user-attachments/assets/11dab7a9-8b1a-4f65-9c76-95c81a1b3d96" />

| Field | Value |
|---|---|
| IP Address | *(masked)* |
| ISP / Location | RCN, United States, Ashburn |
| Test Results | Found 61 Servers, 1 ISP, **1 Location** |
| DNS Servers | Google LLC, United States (Washington D.C.) |

**Result: no leak.** The IP address and the DNS servers are both in the United States (Ashburn / Washington D.C. area), and the test reports a single location. DNS requests follow the same path as your traffic.

## Quick reference

| | Leak | No leak |
|---|---|---|
| DNS server location vs. IP location | Different | Same |
| Locations found | Several (3 in the example) | 1 |
| DNS servers in example | Cloudflare, Germany / France | Google, United States |

## Notes

- Exact DNS server IPs and counts vary between runs; compare the **locations**, not the individual addresses.
