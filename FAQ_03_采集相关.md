**Q1: 如何启用 ntp 指标采集**   
agent.yml中增加 ntpServers 配置，如下
```
sys:
  # timeout in ms
  # interval in second
  ntpServers:
    - ntpserver.addrs
  timeout: 5000
  interval: 30
  ifacePrefix:
    - eth
    - em
    - ens
```