<html>
<body>
<p>This table shows which TUN proxy container is launched based on the combination of network flags set in <code>properties.conf</code> and the branch being used.</p>

Network Settings | [Main Branch](https://github.com/engageub/InternetIncome) | [Test Branch](https://github.com/engageub/InternetIncome/tree/test)
|:---------------|:-----------:|:-----------:|
USE_PROXIES | tun2proxy | tun2proxy
USE_PROXIES + USE_DNS_OVER_HTTPS | tun2proxy | tun2socks
USE_PROXIES + USE_DNS_OVER_HTTPS + Socks5 proxy (socks5://) | tun2proxy | hev-socks5-tunnel
USE_PROXIES + USE_SOCKS5_DNS | hev-socks5-tunnel | hev-socks5-tunnel
USE_PROXIES + USE_TUN2PROXY | ❌ N/A | tun2proxy
USE_PROXIES + USE_TUN2PROXY + USE_DNS_OVER_HTTPS | ❌ N/A | tun2proxy
USE_PROXIES + USE_TUN2PROXY + USE_SOCKS5_DNS | ❌ N/A | tun2proxy
USE_PROXIES + Shadowsocks proxy (ss://) | tun2socks | tun2socks
