# orange-rulesets

个人维护的 mihomo 规则集，通过 SubForge 的 rule-provider 订阅更新。规则集只负责匹配，走代理还是直连在引用处设置。

## 规则集

| 文件 | 内容 |
| --- | --- |
| `clash/pubg.yaml` | PUBG: BATTLEGROUNDS 域名与进程 |

## SubForge / mihomo 引用示例

```yaml
rule-providers:
  pubg:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/tktogether/orange-rulesets/main/clash/pubg.yaml
    path: ./ruleset/pubg.yaml
    interval: 86400
rules:
  - RULE-SET,pubg,<策略组>
```

注意：`PROCESS-NAME` 只有本机客户端能匹配，旁路由看不到进程；对局服务器 UDP 流量直连 IP，不经域名，域名规则覆盖不到。
