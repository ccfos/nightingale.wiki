**Q1: 如何启用 ntp 指标采集**   
agent.yml中增加 ntpServers 配置，如下
```
sys:
  # timeout in ms
  # interval in second
  ntpServers:
    # 如果连不通aliyun，可以使用自己公司的ntp服务器
    - ntp.aliyun.com
  timeout: 5000
  interval: 30
  ifacePrefix:
    - eth
    - em
    - ens
```