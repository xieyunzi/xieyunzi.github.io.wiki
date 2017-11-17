## 在 macos 上 sniff 127.0.0.1 的数据

```
$ ifconfig | grep LOOPBACK
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> mtu 16384
```

in scapy

```
>>> sniff(count=1,filter="icmp and ip host 127.0.0.1",iface=["lo0","en0"])
<Sniffed: TCP:0 UDP:0 ICMP:1 Other:0>
>>> _.summary()
Loopback / IP / ICMP 127.0.0.1 > 127.0.0.1 echo-reply 0 / Raw
```