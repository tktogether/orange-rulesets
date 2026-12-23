# orange-rulesets

个人维护的规则集，形式同 Aethersailor/Custom_OpenClash_Rules：分组与规则写在 INI 订阅转换模板里，SubForge 以规则源订阅模板即可自动生成分组，不用手动创建。

## 文件

| 文件 | 内容 |
| --- | --- |
| `cfg/Custom_Orange.ini` | 订阅转换模板，含 PUBG 分组与规则引用 |
| `clash/pubg.yaml` | PUBG: BATTLEGROUNDS 域名与进程规则（classical） |

## SubForge 订阅方式

规则源新增：名称 `orange-rulesets`，URL 填模板 raw 链接，input_format 选 `ini`。

```
https://raw.githubusercontent.com/tktogether/orange-rulesets/main/cfg/Custom_Orange.ini
```

更新规则源后，PUBG 分组与规则自动生成；走代理还是直连在 PUBG 分组里选。

注意：`PROCESS-NAME` 只有本机客户端能匹配，旁路由看不到进程；对局服务器 UDP 流量直连 IP，不经域名，域名规则覆盖不到。
