# 🔀 Private IP-to-Proxy Router
 
The router is **one container that holds a separate tunnel and a local bind IP for every proxy** in `proxies.txt`. An application binds its outgoing connection to one of those IPs, and the traffic leaves through the matching proxy.
 
```
bind 10.111.0.1  →  tun1  →  proxy 1
bind 10.111.0.2  →  tun2  →  proxy 2
bind 10.111.0.3  →  tun3  →  proxy 3
unbound traffic  →  tun1  (DEFAULT_TUN)
```
 
This replaces "one tunnel container plus one app container per proxy" with one router and one app container, for apps that can use a list of local IPs.
 
The implementation is in the [test branch](https://github.com/engageub/InternetIncome/tree/test).
 
---
 
## 🚀 Quick start
 
1. Get the test branch:
 
   ```bash
   git clone --branch test https://github.com/engageub/InternetIncome.git
   cd InternetIncome
   ```
 
2. Add your proxies to `proxies.txt`, one per line:
 
   ```
   socks5://user:password@host:port
   http://user:password@host:port
   ```
 
3. In `properties.conf`, set `USE_PROXIES=true` and enable router mode for a supported application.
 
4. Start:
 
   ```bash
   sudo bash internetIncome.sh --start
   ```
 
5. Check the router:
 
   ```bash
   ROUTER="tmrouter$(head -n 1 connection_state.txt)"
   sudo docker logs "$ROUTER"
   cat router-data/router_ips.txt
   ```
 
If only router mode apps are enabled, the script reports that it is switching to direct connection. This is expected: it starts the containers once, and the router still reads every proxy from `proxies.txt`.
 
---
 
## ⚙️ Optional settings
 
Add these to `properties.conf` to change the defaults.
 
| Setting | Default | Description |
|---|---|---|
| `DNS_MODE` | `dnscrypt` | `dnscrypt`, `host` or `none` (see below) |
| `DEFAULT_TUN` | `1` | Tunnel used by traffic that is not bound to an IP |
| `USE_PUBLIC_IPS` | `false` | Use each proxy's host IP as its bind IP |
| `PRIVATE_IP_PREFIX` | `10.111` | First two octets of the private bind IPs |
 
The general settings `ENABLE_LOGS` and `USE_DNS_CACHE` also apply.
 
> ❗ **Important:** `DEFAULT_TUN` must be a number from 1 to the number of proxies. The script does not check this. A higher number leaves unbound traffic on your **direct connection**.
 
### 🌐 DNS modes
 
| Mode | Behaviour | Keep in mind |
|---|---|---|
| `dnscrypt` | Port 53 queries are redirected to dnscrypt-proxy inside the router, which sends them as DNS over HTTPS through the default tunnel | All DNS depends on the default proxy |
| `host` | Port 53 queries leave through `eth0` | DNS queries are sent from your **own IP** |
| `none` | DNS follows normal routing | UDP DNS needs a proxy that supports UDP, so it will not work over HTTP proxies |
 
The `USE_DNS_OVER_HTTPS`, `USE_SOCKS5_DNS`, `USE_SEPARATE_DNS` and `USE_TUN2PROXY` settings do not change how the router handles DNS or tunnels.
 
### 📍 Bind IPs
 
**Private mode (default).** IPs are assigned in the order of `proxies.txt`:
 
| Proxy number | Bind IP |
|---|---|
| 1 | `10.111.0.1` |
| 254 | `10.111.0.254` |
| 255 | `10.111.1.1` |
 
**Public mode (`USE_PUBLIC_IPS=true`).** The proxy's host IP is used as the bind IP. Every proxy needs a unique IPv4 address as its host (no hostnames, no repeats). The startup check expects the exit IP to equal that address.
 
---
 
## 🧩 Proxy types
 
| Scheme | Engine |
|---|---|
| `socks5://`, `socks5h://` | hev-socks5-tunnel `2.21.0` |
| `http://`, `socks4://`, `socks4a://`, `ss://` | tun2socks `v2.7.0` |
 
Only the engines your proxy list needs are copied from their Docker images.
 
---
 
## 🔍 How it works
 
<img width="1360" height="1120" alt="Private IP routing to hev-socks5-tunnel and tun2socks" src="https://github.com/user-attachments/assets/a500a883-7e1b-4db1-af82-a3632b6cda32" />

On every container start, `router.sh`:
 
1. Installs its tools (first start only).
2. Creates a **dialer namespace** with a macvlan interface on `eth0`, using the `.250` address of the router's subnet.
3. Starts one tunnel engine per proxy inside that namespace.
4. Moves each `tunN` device back to the router's main namespace.
5. Gives each device its bind IP, its own routing table (`1000+N`) and a source rule.
6. Adds the default rule for unbound traffic and sets up DNS.
7. Marks the router ready, then tests DNS and each exit IP.
 
The dialer namespace keeps the engines' connections to the proxies separate from the tunnel routes. This prevents routing loops, including in public mode.
 
### 📦 Container details
 
| Item | Value |
|---|---|
| Name | `tmrouter<UNIQUE_ID>` |
| Image | `alpine:latest` |
| Privileges | `NET_ADMIN`, `SYS_ADMIN`, `/dev/net/tun` |
| Memory and CPU limits | None, as it carries all proxy traffic |
| Auto update | Disabled for the router |
| Logs | Always on, 1 MB maximum |
 
### 📁 Files created
 
| File or folder | Purpose |
|---|---|
| `router.sh` | Setup script run inside the router |
| `router-data/router_ips.txt` | Bind IPs, one per line |
| `router-data/ready`, `router-data/failed` | Setup status read by the main script |
| `dns-config.toml` | dnscrypt-proxy configuration |
| `hev-socks5-tunnel-bin`, `tun2socks-bin` | Tunnel engines |
 
---
 
## 🧪 Using the bind IPs yourself
 
A container that shares the router's network can use any bind IP. To test one from the router:
 
```bash
ROUTER="tmrouter$(head -n 1 connection_state.txt)"
sudo docker exec "$ROUTER" curl --interface 10.111.0.1 https://ifconfig.me
```
 
To attach your own container:
 
```bash
sudo docker run --rm --network="container:$ROUTER" alpine:latest \
  sh -c 'apk add -q curl && curl --interface 10.111.0.2 https://ifconfig.me'
```
 
---
 
## 🛠️ Managing the router
 
| Task | Command |
|---|---|
| 🔄 Restart all containers | `sudo bash internetIncome.sh --restart` |
| ⏹️ Stop all containers | `sudo bash internetIncome.sh --stop` |
| 🗑️ Delete containers and router files | `sudo bash internetIncome.sh --delete` |
 
- **After changing `proxies.txt` or router settings**, run `--delete` and then `--start`.
- **After restarting only the router**, restart the app containers too, because they share its network.
- `--startOnly` does not create the router or the router mode app containers.
 
---
 
## ⚠️ Limitations
 
- 🔓 **No kill switch.** The tunnel engines are not monitored or restarted. If one exits, its bind IP traffic can fall back to the default tunnel. If the default tunnel's engine exits, traffic can fall back to your direct connection.
- ⏳ **Startup window.** When containers restart, for example after a reboot, apps can start before the tunnels are ready, and unbound traffic may use your direct connection for a short time.
- 🚦 **"Ready" does not mean every proxy works.** Failed checks are only reported in the logs.
- 🔢 **SOCKS5 position limit.** A SOCKS5 proxy must be within the first 255 proxies, because of how tunnel addresses are numbered.
- ⏱️ **Startup timeout.** The main script waits about 10 minutes for the router, which matters with large proxy lists.
- 🖧 **One router per Docker network.** Two installations on the same host would both claim the `.250` dialer address.
- 🔑 **SOCKS5 passwords** containing `/` or `'` are not parsed correctly.
 
---
 
## 🩺 Troubleshooting
 
Start with `sudo docker logs <router name>`. Set `ENABLE_LOGS=true` for detailed engine logs.
 
| Message | What to check |
|---|---|
| `Dialer namespace cannot reach the internet via macvlan` | Host internet access, macvlan support, and whether `.250` is already in use |
| `tunN did not appear` | The format of proxy N and the engine logs |
| `PRIVATE_IP_PREFIX ... overlaps eth0` | Choose another private prefix |
| `USE_PUBLIC_IPS=true needs a unique IPv4 host per proxy` | Remove hostnames and repeated IPs, or use private mode |
| `DNS FAILED` | The default proxy, or try another `DNS_MODE` |
| `<bind IP> got 'nothing'` | That proxy is unreachable or its credentials are wrong |
| `Router setup failed` | The router logs show the underlying error |