## Introduction
[DNSCrypt-proxy](https://github.com/jedisct1/dnscrypt-proxy) is a DNS proxy that implements the [dnscrypt](https://dnscrypt.info/protocol) and [DNS-over-HTTPS (doh)](https://tools.ietf.org/html/draft-ietf-doh-dns-over-https) protocols

## Installation

For the NAS devices please follow the instructions here: https://synocommunity.com/

On routers you need to download the spk file for correct [architecture](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model). The spk files can be found here: https://github.com/publicarray/spksrc/releases. Next you need to change the trust level in your Package Center settings to `Any publisher`. If you have the know how I suggest unzipping and inspecting the scripts inside of the spk file. This is to make sure that there is nothing malicious going on. Finally click the 'Manual Install' button in the Package Center and Install the spk file.

 * RT2600ac = ipq806x
 * RT1900ac = northstarplus

## Configuration

![](https://user-images.githubusercontent.com/5497998/38861183-47b6694c-4275-11e8-88d8-6488ad928092.png)

- Listen Addresses: List of local addresses and ports to listen to. Can be IPv4 and/or IPv6.
- IPv6 Servers: Use servers reachable over IPv6 -- Do not enable if you don't have IPv6 connectivity
- Server Names: List of [servers](https://dnscrypt.info/public-servers) to use. If empty, all registered servers matching the require_* filters will be used, The proxy will automatically pick the fastest, working servers from the list.

If you don't have the DNS Server package installed and DHCP is off (if you don't know what DHCP is and you installed DNSCrypt-proxy on a NAS, chances are that it is off) than I suggest to change the port to 53 e.g. `'0.0.0.0:53'`

If you installed DNSCrypt-proxy on a router or you have DHCP is enabled than you have the option of making all local network devices point to DNSCrypt-proxy. Unfortunately there is to GUI way to do this at the moment. If you still like to continue here are the instructions:

* [Enable ssh](https://www.synology.com/en-global/knowledgebase/SRM/help/SRM/RouterApp/admin_services#t1_1)
* ssh into the device
  * `ssh root@192.168.1.1`
* Modify dhcpd.config / dnsmasq (you have 2 options)
  * Add `127.0.0.1#{Port-Number}` to the `/etc/dhcpd/dhcpd.conf` file (forward queries)
    * `echo 'server=127.0.0.1#1054' > /etc/dhcpd/dhcpd-custom-custom.conf` 
    * `echo 'enable="yes"' > /etc/dhcpd/dhcpd-custom-custom.info`
    * Make sure that DNSCrypt-proxy is listening on the localhost IP: `127.0.0.1` and is on a port higher than 1024
  * Or add `port=0` to the `/etc/dhcpd/dhcpd.conf` file (free port 53 and set dnscrypt-proxy to run on this port as root)
    * `echo 'port=0' > /etc/dhcpd/dhcpd-custom-custom.conf` 
    * `echo 'enable="yes"' > /etc/dhcpd/dhcpd-custom-custom.info`
    * Make sure that DNSCrypt-proxy is listening on LAN IP: e.g. `192.168.1.1` or `0.0.0.0` and is on port 53
* Restart dnsmasq
  * `/etc/rc.network nat-restart-dhcp`
* Start/Restart DNSCrypt-proxy

## Network devices configuration

https://1.1.1.1/#setup-instructions has some good instructions on how to change your dns settings to point to a custom dns server. Instead of 1.1.1.1 you need to use your Synology's IP address. e.g. `192.168.1.1`