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

## Muse

Meta Muse（muse.ai）精简分流规则，共 26 条生效规则。

覆盖主站、后端 API、云端 VM、附件/产物、实时语音与听写、登录鉴权与隐私网关；鉴权与语音域名全部使用精确域名，不使用 `facebook.com`、`instagram.com`、`threads`、`whatsapp`、`meta.com` 等大后缀，避免连坐其他 Meta 产品。

在 Loon 中以远程规则引用（把 `policy` 换成你自己的策略组），并排在通用 AI、Facebook、Proxy 等远程规则之前优先命中：

```ini
[Remote Rule]
https://raw.githubusercontent.com/finne2020/Loon-Rules/main/Muse.list, policy=你的策略组, tag=Muse, enabled=true
```

注意：`Muse.list` 中保留了精确域名 `www.facebook.com` 一行，登录跳转时可能会用到；如 Facebook 有单独策略组且不希望被抢占，可删掉该行。
