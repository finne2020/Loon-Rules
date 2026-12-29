# Loon-Rules

个人维护的 Loon 分流规则集。

## 八达通（Octopus）

`Octopus.list` 收录八达通 App 及相关服务的域名与 User-Agent，用于在 Loon 中单独指定分流策略。

覆盖范围：

- `USER-AGENT,OctopusQuickBuild*`
- `octopus.com.hk`
- `octopuscards.com`
- `octopus-cards.com`
- `oepay.com.hk`
- `octopus.queue-it.net`

### 在 Loon 中引用

在配置的 `[Remote Rule]` 段加入下面一行，并把 `你的策略组` 换成你自己的策略组名称（例如香港节点组，或 `DIRECT`）：

```ini
[Remote Rule]
https://raw.githubusercontent.com/finne2020/Loon-Rules/main/Octopus.list, policy=你的策略组, tag=Octopus, enabled=true
```

规则文件本身不指定策略，流量最终走直连还是某个节点，由引用时填写的 `policy` 决定。建议把这条远程规则放在更宽泛的规则（如 `GEOIP`、`FINAL`）之前，以免先被其他规则命中。
