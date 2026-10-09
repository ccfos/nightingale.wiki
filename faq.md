# Before You Start

When you run into a problem with Nightingale, here are the ways to find an answer:

- Check the module's error logs — this is the most important tool. Searching GitHub issues, Baidu and Google are skills every engineer should have.
- Synchronize machine clocks. A monitoring system depends heavily on consistent time, otherwise all sorts of strange problems appear. The machine running the browser, the machine running n9e-server and the machine running the TSDB must all have their clocks in sync.
- Read through the official documentation: [n9e.github.io](https://n9e.github.io/). Most problems can be solved by reading the docs.
- Nightingale video tutorials: introductory videos are available on Bilibili and our WeChat official account; they take about 2 hours to watch. [Link](https://space.bilibili.com/442531657/channel/seriesdetail?sid=571645)
- If the above still doesn't solve your problem, it may be because your advanced Linux knowledge needs work. The author recorded a course you can take: [Advanced Linux](https://edu.51cto.com/course/31049.html)
- The ultimate weapon: engage in a commercial partnership with us (we started a company: [Flashcat](https://flashcat.cloud/)) and purchase technical support. The author provides 24/7 support and shares industry best practices. For the cost of half an engineer, you get senior big-tech experts walking you through things hands-on, improving you and your team and saving you time, so your company can spend more time on higher-value work. A win-win — thank you for your support.


## 001. In a multi-cluster deployment, how many MySQL and Redis instances do I need?

There is a video on our WeChat official account explaining [how to connect multiple time series databases](https://mp.weixin.qq.com/s/ThFjha8ocjdz3sqI1Pjwjg); please watch it first. You only need one MySQL, no matter how many n9e-webapi and n9e-server instances you deploy. Redis can also be a single instance shared by all n9e-webapi and n9e-server instances. However, if you deploy multiple sets of n9e-server (a set may consist of multiple n9e-server instances forming a cluster) spread across different regions where the network links may be poor, it is recommended that each n9e-server set has its own Redis, and n9e-webapi uses its own Redis.

## 002. Can I run the architecture without Prometheus at all?

In principle, yes. In Nightingale's architecture, Prometheus serves as the time series database. Besides Prometheus, you can also use VictoriaMetrics, M3DB, etc., because these databases all implement the Prometheus Querier interface, which Nightingale relies on to fetch monitoring data and evaluate alerts.

## 003. Can a machine belong to only one business group?

Yes.

You might follow up: a machine may host multiple services at the same time, so how do we describe that reality (after all, software is a model of reality)? In monitoring, this kind of association is expressed through labels. For example, a piece of monitoring data with the labels `host=cs-node001.hna service=n9e-server method=get api=/ping statuscode=200` means: this data belongs to the n9e-server service, comes from the machine cs-node001.hna, and describes the /ping endpoint, which is a GET endpoint returning status code 200. That's very rich information — it includes both the service name and the machine — and it tells us how services and machines are related.

Please don't bring CMDB-style machine grouping requirements into Nightingale; that's a mismatch of responsibilities.

So why provide the concept of business groups at all? Isn't it redundant? Business groups are mainly about permissions. Alert rules, mute rules, subscription rules, dashboards, self-healing scripts and so on should only be managed by their owners and must not be modified or deleted by unrelated people. Put these rules into a business group, and only that group's admins can manage them; nobody else can mess with them.

Then why do machines belong to business groups? Also for permissions. Self-healing scripts belong to a business group, and script execution needs access control — scripts can't just run on any machine. The current rule is that a script can only run on machines under its own business group.

To be honest, I can't think of any scenario where a machine (i.e., a monitored target in the system) must belong to multiple business groups. The key reason is that monitoring data is self-describing when reported — it already carries all kinds of information — so there is no need to re-classify it externally. Machine grouping is a real need, but it's a CMDB need, not something monitoring should handle.

Update: in addition, machines (monitored targets) can be tagged, and tags can express some classification, e.g. `region=bj env=prod` means a production machine in the bj region. Tags use the K=V format, where K expresses a dimension; most classification needs can be met with tags. The only tricky case is multiple values for the same dimension, e.g. `K=V1 K=V2`. This is not supported, because target tags are attached to the target's time series data, whose labels are a map, so `K=V1 K=V2` with the same K would overwrite each other. Therefore the UI doesn't allow such tags on monitored targets at all.

## 004. Why does my target_up metric flip between 0 and 1, causing alerts to fire and recover repeatedly?

This is most likely because you changed the agent's collection/reporting interval. Telegraf reports every 10s by default, which doesn't cause this problem. n9e-server generates a target_up value every 15s to indicate whether a machine is reporting data normally: if it sees metrics being reported from the machine, target_up is set to 1, otherwise 0. If you increase the agent's reporting interval, e.g. to 60s, then during some check cycles n9e-server really won't see any data from the agent, since the reporting interval is too long. In that case, adjust server.conf to lengthen the liveness check interval as well, e.g. to 60 seconds:

```toml
[NoData]
Metric = "target_up"
# unit: second. If you don't want the line chart to flip between 0 and 1, increase this value, e.g. to 130
Interval = 60
```

You can also adjust the alert rule for this situation, for example:

```
# Set the alert rule's duration to 0. This PromQL means no monitoring data has been reported for 130s, so an alert should fire.
max_over_time(target_up[130s]) == 0
```

Another possible reason for target_up being 0 is that the agent is hung — try restarting it — or the agent's machine is under heavy load, affecting network communication between the agent and the server.

## 005. Does the Redis used by Nightingale support cluster or sentinel mode?

No, it uses standalone Redis. Adapting it to cluster or sentinel mode shouldn't be a big deal. Public clouds generally offer highly available Redis (primary/replica), which is good enough, and you can also build your own. The probability of a machine failure is actually small, so meeting your SLA shouldn't be a problem.

Update: cluster and sentinel modes are supported starting from version 5.9.0.

## 006. Telegraf reports the hostname as the host identifier by default. Can it automatically report the IP instead?

You can make it report the IP as the unique identifier, but it can't obtain the IP automatically. My suggestion is to use a batch execution tool such as Ansible to deploy Telegraf in bulk, with the deployment script fetching the target machine's IP and filling it into telegraf.conf.

## 007. What is the logic for triggering alerts and recoveries?

Three settings in an alert rule are critical: the PromQL, the evaluation interval and the duration. At each evaluation interval, the PromQL is executed (as an instant query, i.e. calling the Prometheus `/api/v1/query` API). If data is returned, the threshold is considered triggered. Whether a triggered threshold produces an alert event depends on the duration. If the duration is 0, there's no waiting — an event is generated as soon as the threshold is triggered. If the duration is greater than 0, every PromQL query within that duration must trigger the threshold before an event is generated. The duration is equivalent to `for` in an alert rule in prometheus.yml.

For example, with the PromQL `cpu_usage_idle{cpu="cpu-total"} < 20`, an evaluation interval of 10s and a duration of 60s, the PromQL is executed every 10s over 60s; if all 6 queries return data, an alert event is generated.

Recovery logic: once an alert event exists, the PromQL is queried again; if nothing is returned, the current data no longer satisfies the threshold condition in the PromQL, which means it has recovered. Of course, if data points are missing, the PromQL won't return anything either, and this will also be reported as a recovery, because Nightingale really can't tell whether nothing was returned due to missing data or due to the threshold not being met. You might ask: why not parse the PromQL, strip the operator and threshold, and query just the left-hand part to distinguish "no data" from "threshold not met"? That's actually very hard. The example above is a simple case; complex PromQL can be very complex, and the operator and threshold can't be removed that easily.

## 008. How do I monitor a machine's CPU, memory, disk, IO, network and processes?

The docs have the answer. In the Telegraf chapter there's a link to research notes that explain it clearly. Besides these machine-level metrics, they also cover how to do PING monitoring, TCP probing, etc.

## 009. Can Nightingale be connected to Grafana for visualization?

Yes, but not by using Nightingale as a data source, because that's really unnecessary. Nightingale's backend can connect to multiple time series databases: Prometheus, M3DB, VictoriaMetrics, etc. All of these can be used directly as Grafana data sources, so as long as the monitoring data is in these databases, Grafana can display it directly.

## 010. Can I use InfluxDB QL in Nightingale alert rules?

No. Currently only PromQL is supported. Nightingale integrates with time series databases on two levels. First, via remote write: Nightingale forwards the data it receives to the database, so any storage that supports the remote write interface can be connected this way to receive data forwarded by Nightingale. Second, if the database exposes a Prometheus-compatible Querier interface, Nightingale can also read data from it for alert evaluation. Prometheus, M3DB, VictoriaMetrics, Thanos, etc. are fully compatible with the Prometheus Querier interface, so Nightingale can configure alert rules that read monitoring data from them. OpenTSDB, InfluxDB, etc. don't support the Prometheus Querier interface, so Nightingale alert rules can't read data from them; these can only serve as remote write targets.

## 011. Where do I get the WeChat robot token?

First of all, it's WeCom (WeChat Work), not WeChat. Create a group in WeCom, open group management, add a robot, then view the robot's details to see its webhook URL. The webhook URL contains a `key` parameter; the value after `key=` is the token. With this token, create a user in Nightingale, e.g. named "xx WeCom robot", and set the user's Wecom Robot Token to the token obtained from the webhook. Then add this user to an alert receiving team, and related alerts will be sent to that WeCom group.

## 012. How do I add monitored targets to the target list? Both the target list and the target view are empty.

Watch the full video tutorial on our WeChat official account to understand the overall design. In short, monitoring data needs to be reported to n9e-server, which then forwards it to the time series database. Only when the data flows through n9e-server can n9e-server extract the value of the `ident` label from it; n9e-server registers the `ident` value as a monitored target in the database, and then it shows up in the list. If the data doesn't flow through n9e-server at all, or the data has no `ident` label, it can't be extracted.

Nightingale supports Telegraf as well as grafana-agent as collectors. Neither of them actually reports an `ident` label, but Telegraf reports a `host` label and grafana-agent reports an `agent_hostname` label, and these are automatically converted to the `ident` field.

Of course, even if targets aren't registered in the target view, it doesn't really matter — you just won't be able to browse charts from the target view perspective. Nightingale will keep improving and add custom views, at which point the target view may become optional.

## 013. In v5, how can I include the alias field when reporting data via the API?

The reporting interfaces currently supported by v5 are the OpenTSDB protocol, the remote write protocol and the Datadog protocol, none of which support an alias field, and the field has also been removed from the database. So in v5 you can't report this field via the API. However, v5 has a note field and a custom tags field, which you could use to store an alias. This requires operating on the DB directly or modifying the monitored target via the API — in any case, it can't be done through the data reporting interfaces.

## 014. Where is the mail server (SMTP) configuration for alerts in v5?

For v5.4 and later, it's in server.conf. For versions before v5.4, it's in the first few lines of etc/script/notify.py, which are easy to find.

## 015. Why did an alert rule configured in business group A send alerts for machines in business group B?

See question 007 for the alert rule logic. Each evaluation simply queries the time series database with PromQL, and the database has no business group information, so the PromQL applies to all monitored targets. Recommended approach: tag all machines in group A with `bg=a` and all machines in group B with `bg=b`, and include this label as a filter when configuring alert rules. For example, `cpu_usage_idle{bg="a"}<15` only applies to machines with the label `bg=a`, i.e. only to machines in business group A.

Recent versions of Nightingale support restricting an alert rule to the current business group when configuring it, which solves this problem to some extent. Attaching the business group directly as a label to time series data will also be supported later, which will make this even easier.

## 016. When Telegraf pushes data to n9e-server, how can I add authentication for security?

Have Telegraf send data to n9e-server using the Datadog output (requires version 5.2.1 or later):

```toml
[[outputs.datadog]]
timeout = "5s"
url = "http://localhost:19000/datadog/api/v1/series"
apikey = "datadog-api-key"
```

Add this configuration to n9e-server:

```toml
[BasicAuth]
apiKey = "datadog-api-key"
```

Note: with this configuration, all requests to n9e-server go through basic auth, so the original path where Telegraf sends data via the OpenTSDB interface will no longer work.

In addition, the BasicAuth section can contain multiple entries, one per line. For example, if you want to add authentication for pushing data to n9e-server from Prometheus with username admin and password 1234, add a line to BasicAuth:

```toml
[BasicAuth]
apiKey = "datadog-api-key"
admin = "1234"
```

## 017. How do I upgrade from an older version to a newer one?

First, go to the GitHub [releases](https://github.com/ccfos/nightingale/releases) page and find your version, then go through every version newer than yours and check what needs to be updated in each release log, paying particular attention to SQL changes. For example, if you're on 5.1.0 and the current version is 5.3.0, review all versions in (5.1.0, 5.3.0], from oldest to newest, and run the SQL from each version's release log (if a release log mentions no SQL, that version has no DB schema changes, which makes it even simpler). Finally, replace the n9e binary and the contents of etc with the latest version. If you had custom configuration under etc, remember to re-apply it on top of the latest config files.

## 018. Putting Telegraf's base configuration and middleware collection configs all in one telegraf.conf is hard to manage. What should I do?

Telegraf supports two startup flags, `--config` and `--config-directory`, which can be used together. Use `--config` to specify the main config file and `--config-directory` to specify a config directory. All non-generic configs can go into the config directory, each file ending in .conf, and Telegraf will pick them all up. For example:

```shell
./usr/bin/telegraf --config etc/telegraf/telegraf.conf --config-directory etc/telegraf.d
```

Then I created a mysql.conf in the telegraf.d directory specifically for monitoring MySQL, with the following content for your reference:

```toml
[[inputs.mysql]]
servers = ["root:1234@tcp(localhost:3306)/?tls=false"]
metric_version = 2
gather_global_variables = true
interval_slow = "1m"
tagexclude = ["innodb_version"]
```

## 019. What are append tags for, and how should I use them?

Append tags are not the same as labels in PromQL. Labels in PromQL are used to filter time series data, whereas append tags are attached to an alert event after it is generated, as metadata of the event, to make subsequent muting, subscription and classification easier.

For example, the alert rule `cpu_usage_idle{cpu="cpu-total"} < 15` produces alert events that automatically carry 3 labels: `__name__`, `cpu` and `ident`, where `__name__` is the metric name, `cpu` is the CPU core, and `ident` is the machine. That's already fairly rich, so no extra tags are needed.

But another PromQL, `system_load1 / system_n_cpus > 2`, which is the average load per CPU core, is calculated by division, so the alert events it generates have no `__name__` label. In this case, we can manually add an append tag to define the metric name: `__name__=system_load1_per_cpu`, making the generated alert events more informative.

In addition, we can put information such as the owning service, team or region into append tags, and later aggregate, mute or subscribe to events based on it.

## 020. Can Nightingale integrate with Grafana?

Nightingale doesn't need to integrate with Grafana. Nightingale stores monitoring data in backend time series databases such as Prometheus, VictoriaMetrics, M3DB, etc.; just configure these databases as Grafana data sources.

## 021. Alert events have a lot of labels. Can I customize how they are displayed?

The format of alert events is defined by the templates under `etc/template`. These templates follow Go template syntax; to change the event content, just modify them.

Which variables can be referenced in the templates? You can find the answer in this [struct](https://github.com/ccfos/nightingale/blob/main/src/models/alert_cur_event.go#L13).

- Option 1: instead of displaying the whole TagsJSON, pick specific labels from TagsMap.
- Option 2: the rule note of an alert rule can be customized (v5.8.0+), written in the Prometheus style, e.g. `Metric: {{$labels.__name__}} Business group: {{$labels.busigroup}}`. Then modify the alert template — it supports Go template syntax, so you can add a condition in the tpl: if the rule note is not empty, display the rule note instead of the labels; if it is empty, display TagsJSON.
