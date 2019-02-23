## 概述

- 大致分类层级: 使用场景 -> 编程语言, 向更容易查找的分层优化
- 熟悉的或具有广泛使用场景的
- 作为能立即使用的技术参考而非尚未熟悉的新技术列表
- 不同分支下保留重复项方便查询
- linux first

## 内容

- network
  - shell
    - tcpdump
    - wireshark
    - nmap
    - nc
    - iproute2 (ss ip arp nstat)
    - [deprecated] net-tools (netstat ifconfig)
  - tcp-udp
    - c
      - libevent
      - libuv
      - zeromq (nanomsg)
    - java
      - netty
    - clojure
      - aleph
      - manifold
  - http
    - java
      - feign
      - apache httpclient
    - clojure
      - aleph
  - rpc
    - thrift
    - grpc
    - serialize
      - json
      - msgpack
      - protobuf
    - java
      - dubbo
- logging
  - java
    - slf4j
    - logback
    - log4j
- env
  - clojure
    - environ
- message queue
  - kafka
  - rocketmq
  - rabbitmq

## 记录

- 读了 msgpack-c 解析原始包的代码 20190204
- 读了 curl 解析 http 原始包的代码 20190204