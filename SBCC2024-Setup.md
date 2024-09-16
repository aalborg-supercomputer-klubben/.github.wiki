# This page documents the setup of the cluster for SBCC 2024

The network is set up using two services, `NetworkManager` and `dnsmasq` on a DHCP server between the LAN of the cluster and the internet. It will give the devices hostnames, and ip-addresses.

The NetworkManager setup was defined using the following commands:
```sh
nmcli c add type ethernet ifname enx00e04c680d9e ipv4.method shared con-name dhcp
nmcli c modify dhcp ipv4.addresses 10.0.0.100/24
systemctl restart NetworkManager
```

And dnsmasq was set up using the following file (/etc/dnsmasq.conf):
```
interface=enx00e04c680d9e
dhcp-option=3,172.25.26.116
dhcp-range=10.0.0.100,10.0.0.200,12h

dhcp-host=00:e0:4c:68:04:5e,worker1,10.0.0.2,infinite
dhcp-host=00:e0:4c:68:04:6d,worker2,10.0.0.3,infinite
dhcp-host=00:e0:4c:68:01:ff,worker3,10.0.0.4,infinite
dhcp-host=00:e0:4c:68:02:c7,worker4,10.0.0.5,infinite
dhcp-host=00:e0:4c:68:02:22,worker5,10.0.0.6,infinite
dhcp-host=00:e0:4c:68:01:8a,worker6,10.0.0.7,infinite
dhcp-host=00:e0:4c:68:01:a2,worker7,10.0.0.8,infinite
dhcp-host=00:e0:4c:68:00:36,worker8,10.0.0.9,infinite
dhcp-host=00:e0:4c:68:01:d7,worker9,10.0.0.10,infinite
dhcp-host=00:e0:4c:68:00:db,worker10,10.0.0.11,infinite
dhcp-host=00:e0:4c:68:01:cd,worker11,10.0.0.12,infinite
dhcp-host=00:e0:4c:68:01:24,worker12,10.0.0.13,infinite
dhcp-host=00:e0:4c:68:01:1a,worker13,10.0.0.14,infinite
dhcp-host=00:e0:4c:68:00:c5,worker14,10.0.0.15,infinite
dhcp-host=00:e0:4c:68:02:51,worker15,10.0.0.16,infinite
dhcp-host=00:e0:4c:68:04:3f,worker16,10.0.0.17,infinite
```

A rough topology of the network is shown below

<img src="https://cdn.discordapp.com/attachments/889964274229854248/1285135664152838206/IMG_20240916_091008.jpg?ex=66e92b5b&is=66e7d9db&hm=041f7b8425c22a9f34a2a6e6bc2befc00080ff5658a2975ad73f74420c940c94&" width=50%>