# orange-rulesets

个人维护的规则集，形式同 Aethersailor/Custom_OpenClash_Rules：分组与规则写在 INI 订阅转换模板里，SubForge 以规则源订阅模板即可自动生成分组，不用手动创建。

## 文件

| 文件 | 内容 |
| --- | --- |
| `cfg/Custom_Orange.ini` | 订阅转换模板，含测速分组与规则引用 |
| `clash/speedtest.yaml` | 各类测速站域名规则（classical，来源 v2fly category-speedtest，国内测速点已剔除） |

## SubForge 订阅方式

规则源新增：名称 `orange-rulesets`，URL 填模板链接，input_format 选 `ini`。

```
https://cdn.jsdelivr.net/gh/tktogether/orange-rulesets@main/cfg/Custom_Orange.ini
```

更新规则源后，测速分组与规则自动生成；测节点时在测速分组里选中要测的节点，测速站流量即经该节点。
