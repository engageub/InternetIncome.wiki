Before you add proxies to your setup, it pays to check that they will actually be accepted. A proxy can connect perfectly and still be refused, because bandwidth-sharing platforms look at the **IP's reputation** (datacenter, VPN, blacklisted) and not just whether the tunnel works.

This page lists tools that do that check for you. 🛠️

---

## 🌟 Why Check First?

- ✅ Save time: skip proxies that will never pass
- 💸 Avoid paying for IPs that get flagged as datacenter or VPN
- 🧹 Clean up an existing list before running a large setup
- 🔁 Re-check IPs now and then, since reputation can change

> 💡 A clean result only tells you the **IP** is acceptable. If a device is still locked, look at account and device limits (too many devices, or several IPs from the same subnet under one account).

---

## 📑 Tools

1. **[![](https://www.google.com/s2/favicons?domain=birdproxies.com&sz=16)](https://birdproxies.com/en/tools/earnapp-proxy-checker) [IP Checker (web)](https://birdproxies.com/en/tools/earnapp-proxy-checker)**
   Paste your proxy IPs (up to 50 at once) and get a clean/flagged result with the reason. No account or login needed. Easiest option for a quick check.

2. **[💻 Proxy Checker (open-source CLI)](https://github.com/Birdproxies-com/earnapp-proxy-checker)**
   The same check as the web tool, run locally. Python 3.7+ only, no extra packages, MIT licensed. Best for large lists and automation.

3. **[🧰 Alternate CLI (GUI)](https://github.com/nguoisaohoa01/earnapp-checker)**
   A small desktop GUI (Tkinter) that checks proxies in bulk. Good if you prefer a window to the command line.

---

## 🚀 Quick Start

### 🌐 Option 1: Web checker
1. Open the [![](https://www.google.com/s2/favicons?domain=birdproxies.com&sz=16)](https://birdproxies.com/en/tools/earnapp-proxy-checker) [web checker](https://birdproxies.com/en/tools/earnapp-proxy-checker)
2. Paste one **IP address** per line (e.g. `1.2.3.4`)
3. Read the results and keep only the clean IPs

[Click here to sign up for BirdProxies](https://birdproxies.com/@internetincome)

<details>
<summary>▶ Click here to watch the demo and purchase</summary>

  https://github.com/user-attachments/assets/95ec3da9-a8ba-4498-aea5-93ca47365d43

</details>

> 🔐 **Tip:** The web checker accepts plain IP addresses, so you don't need to paste the full proxy. Use just the IP instead of `ip:port:user:pass` to avoid leaking your proxy password to a third-party site. The check is about the IP's reputation, so the port and login aren't needed.

### 💻 Option 2: Open-source CLI

```bash
git clone https://github.com/Birdproxies-com/earnapp-proxy-checker
cd earnapp-proxy-checker
python3 earnapp_check.py proxies.txt
```

**Accepted formats** (one per line):

```
1.2.3.4
1.2.3.4:8000
1.2.3.4:8000:user:pass
http://user:pass@1.2.3.4:8000
```

**Useful options:**

| Option | What it does |
|---|---|
| `--json` | Machine-readable output |
| `--workers N` | Number of parallel checks, e.g. `--workers 20` |
| `--egress URL` | Send the checks through one clean residential/ISP proxy |

**Output files:**
- 📗 `clean.txt`: proxies that passed
- 📕 `flagged.txt`: flagged IPs with the reason

> ⚠️ Run the CLI from your home connection if you can. If you run it from a VPS or datacenter, the check itself may be blocked and results show as `unknown`. Use `--egress` with a clean residential/ISP proxy in that case.

### 🧰 Option 3: Alternate CLI (GUI)

```bash
git clone https://github.com/nguoisaohoa01/earnapp-checker
cd earnapp-checker
pip install requests
python tool_vip.py
```

1. Paste proxies in the box, one per line, in this exact format: `ip:port:user:pass`
2. Click **▶ Start Check**
3. Results show as 🟢 OK, 🔴 Blocked or 🟡 Error. Use **💾 Export** to save them.

> ⚠️ This tool only understands `ip:port:user:pass`. A line in any other format is not rejected. It is checked **without** a proxy, so the result reflects your own IP and not the proxy. Format your proxies first (see [Formatting proxies to user:password@ip:port](https://github.com/engageub/InternetIncome/wiki)).
>
> It also treats any non-200 reply as "Blocked", so an odd result may be a network issue. Re-test those.

---

## 📊 Reading the Results

| Verdict | Meaning | Use it? |
|---|---|---|
| 🟢 Clean | The IP is not blocked | ✅ Yes |
| 🔴 Datacenter IP | Flagged as a datacenter range | ❌ No |
| 🔴 VPN / proxy reputation | Flagged for VPN or proxy use | ❌ No |
| 🔴 Blacklisted | On the platform's blacklist | ❌ No |
| 🟡 Unknown / Error | The check could not complete | 🔁 Re-test |

---

## 🛠️ Tips

- 🏠 Static **residential or ISP** IPs are the most likely to pass
- 1️⃣ Use **one fixed IP per instance**
- 🔄 Re-check your list now and then
- 📦 Test a few proxies from a provider **before** buying a large batch
- 🔐 Check with the **IP address only** when you can, and keep your proxy logins private. Only paste full proxies (with user and password) into tools you trust or run locally

---

## ⚠️ Disclaimers

- The web tool and the first CLI are published by **BirdProxies**, a company that sells proxies. Their recommendations may favour their own product.
- These are third-party tools, not affiliated with the platform. Results reflect its public IP check at the time of the test and are not a guarantee.
- Sharing bandwidth may breach the platform's or your ISP's terms. Check them before you start.