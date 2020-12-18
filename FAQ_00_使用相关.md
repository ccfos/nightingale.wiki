**Q1: 用户资源中心，如何把资源挂载到不同节点**

参照这个动图：[资源挂载到不同叶子节点](https://s3-gz01.didistatic.com/n9e-pub/gif/bind_res.gif)

**Q2: 监控插件可以正常输出，但是页面上看不到监控数据**

- 1、首先要保证脚本有可执行权限
- 2、查看web端配置的插件脚本路径，拿着这个绝对路径去执行，agent就是直接通过绝对路径去执行的
- 3、endpoint字段输出的内容和机器的“英文标识”是否一致，经常有朋友把endpoint输出为机器名，但是机器的英文标识用的ip，二者对不上，可以把endpoint直接留空，agent会自动补上

**Q3：fs-detect报没权限的问题**

3.3.1之前的夜莺版本，默认会采集一个指标叫 `disk.rw.error` 采集逻辑是周期性去**所有分区**touch一个.fs-detect文件，然后再删掉，测试是否可以读写，n9e-agent如果不是root账号，有些目录就会碰到权限问题，这个报错可以忽略，如果有洁癖，可以屏蔽这些目录，不采集，调整agent.yml的配置即可：

```
  # ignore disk mount point
  mountIgnore:
    # 就是这里！可以把不想采集的分区前缀配置到这里
    prefix:
      - /var/lib
      - /run
    # collect anyway
    exclude: [] 
```

**Q4：组件启动报错，比如`fail:  'addr:10.32.0.49' not ip`**

etc目录下有个identity.yml，里边配置了一条shell获取ip，这个shell未必能兼容所有的机器环境，这个报错就是典型，说明这个shell打印的output多了一个`addr:`前缀，解决办法有两个，一个是修改这个identity.yml里的shell，用awk或cut切掉`addr:`；另一个是直接把ip写死指定在specify里




