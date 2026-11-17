# 🌐 Separate DNS for different providers

`USE_SEPARATE_DNS` runs **two DNSCrypt instances** in each proxy tun container instead of one. DNS sent to Google's resolvers is answered by Google, and DNS sent to Cloudflare's resolvers is answered by Cloudflare. The two are never mixed.

---

## 💡 When is it useful?

- 🗄️ **You want to cache DNS.** Both instances cache answers locally (controlled by `USE_DNS_CACHE`), so repeated lookups are answered faster.
- 📡 **Your proxy does not support UDP**, but you still want DNS to work for specific resolver IPs. Queries to `8.8.8.8`, `8.8.4.4`, `1.1.1.1` and `1.0.0.1` are answered locally over HTTPS, so they need no UDP through the proxy.
- 🎯 **You want each resolver IP to keep its own provider.** Queries to Google DNS are answered by Google, and queries to Cloudflare DNS are answered by Cloudflare.

---

## 📋 Requirements

| Setting | Value |
|---|---|
| `USE_SEPARATE_DNS` | `true` |
| `USE_DNS_OVER_HTTPS` | `true` |
| `USE_DNSCRYPT` | not `false` (DNSCrypt is the default) |
| Connection mode | Proxies (`USE_PROXIES=true`) |

> ⚠️ Hickory DNS is **not** supported yet. With `USE_DNSCRYPT=false` this setting has no effect.

---

## ⚙️ How to enable

In `properties.conf`:

```
USE_DNS_OVER_HTTPS=true
USE_SEPARATE_DNS=true
```

The default is `false`. With the default, the script keeps its original behaviour: one DNSCrypt instance on `127.0.0.1:53` using all four resolvers.

---

## 🧠 How it works

Two DNSCrypt instances start inside the tun container. Each one only talks to its own provider.

| Instance | Config file | Listens on | Upstream servers |
|---|---|---|---|
| 🔵 Google | `dns-config-google.toml` | `127.0.0.1:55` | `google1`, `google2` |
| 🟠 Cloudflare | `dns-config-cloudflare.toml` | `127.0.0.1:56` | `cloudflare1`, `cloudflare2` |

DNS is redirected to the right instance based on the **destination IP only**:

| DNS query sent to | Redirected to | Answered by |
|---|---|---|
| `8.8.8.8`, `8.8.4.4` | `127.0.0.1:55` | ✅ Google |
| `1.1.1.1`, `1.0.0.1` | `127.0.0.1:56` | ✅ Cloudflare |
| Any other IP (for example `9.9.9.9`) | not redirected | ⚠️ default path, see below |

There is **no catch-all redirect**, so DNS sent to any other IP is left alone and uses the default path.

---

## ⚠️ Limitations

DNS sent to a resolver other than the four above is **not** redirected to the DNS-over-HTTPS instances. It leaves the container as plain UDP through the tun interface. If your proxy **does not support UDP**, that query is never answered, so lookups against resolvers like `9.9.9.9` will not work.

For DNS to work, one of these must be true:

- ✅ Apps use one of the four listed resolvers (`8.8.8.8`, `8.8.4.4`, `1.1.1.1`, `1.0.0.1`).
- ✅ Apps do not specify any resolver. They use the generated `resolv.conf`, which lists the four resolvers, so they pick one of them automatically.
- ✅ The proxy supports UDP.

Also note:

- 💾 **Higher RAM usage.** The current code creates **two separate DNSCrypt instances** per tun container, one for Google and one for Cloudflare, so RAM consumption is **doubled** compared with a single instance. Because the instances are created per provider, memory use also **grows with the number of different proxy providers** you run.
- 🚫 If `USE_DOCKER_EMBEDDED_DNS=true`, the generated `resolv.conf` is not mounted into app containers, so the automatic pick-up above does not apply.
- 🚫 Only the **proxy mode** tun containers (tun2socks and hev-socks5) use this setting. VPN mode, multi-IP mode, direct connection, `USE_TUN2PROXY=true` and `USE_SOCKS5_DNS=true` are not affected.
- 📦 URnetwork proxy mode and EarnFM Fleetshare keep their own single instance on `127.0.0.1:53`.

---

## 🔧 Possible improvement

The extra memory can be reduced if logic is implemented in the code to **identify the DNS address via code** (for example, inspecting the destination resolver IP of each query) and route it to the right upstream provider from a **single shared DNSCrypt instance**. That would avoid starting one instance per provider, so RAM use would stay roughly constant however many proxy providers are configured.

---

## 🧹 Files created

| File | Purpose |
|---|---|
| `dns-config-google.toml` | Google instance config |
| `dns-config-cloudflare.toml` | Cloudflare instance config |

Both are removed by `sudo bash internetIncome.sh --delete`.