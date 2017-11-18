## 在 macos 上 sniff 127.0.0.1 的数据

```bash
$ ifconfig | grep LOOPBACK
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> mtu 16384
```

in scapy

```python
>>> sniff(count=1,filter="icmp and ip host 127.0.0.1",iface=["lo0","en0"])
# ping localhost in another terminal tab
<Sniffed: TCP:0 UDP:0 ICMP:1 Other:0>
>>> _.summary()
Loopback / IP / ICMP 127.0.0.1 > 127.0.0.1 echo-reply 0 / Raw
```

## send arp

```python
>>> ls(Ether)
...
>>> ls(ARP)
...
>>> p=Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst="192.168.1.100")
>>> p
<Ether  dst=ff:ff:ff:ff:ff:ff type=0x806 |<ARP  pdst=192.168.1.100 |>>
>>> p.show()
...
>>> (srp1(p)).show()
...
```