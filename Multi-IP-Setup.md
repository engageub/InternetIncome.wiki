To utilize **multiple IPs**, you must use the [test branch](https://github.com/engageub/InternetIncome/tree/test) 🌿 and enable multi-IP rotation by setting **`USE_MULTI_IP=true`** in the `properties.conf` file. 🔄🚀

### Example format for `multi_ips.txt` file 📋

```
5.6.4.3      
5.6.4.1      
5.6.4.21     
5.6.4.25     
6.7.8.9      
```

- Each line in the `multi_ips.txt` file represents **your Public IP address** 📍  
- One IP per line – no protocols, no ports, just the raw IPv4 address! ⚡

**Make iptables Rules Persistent Across Reboots**

To ensure that your iptables rules persist after a system reboot, install and enable the iptables-persistent package. The following commands are for Debian/Ubuntu-based systems:

```
sudo apt-get update
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
sudo netfilter-persistent reload
```
Note:

- During installation, you may be prompted to save the current IPv4 and IPv6 rules. Select Yes if you want to persist the existing rules.
- netfilter-persistent save saves the current firewall rules.
- netfilter-persistent reload reloads the saved rules.
- Rules are typically stored in:
  - IPv4: /etc/iptables/rules.v4
  - IPv6: /etc/iptables/rules.v6

For other Linux distributions (such as RHEL, CentOS, Rocky Linux, or Fedora), use the firewall persistence mechanism supported by your OS, such as iptables-services or firewalld.