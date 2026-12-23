# Reka 规则集

本目录存放 [Reka](https://getreka.com/) 官方 `rule-sets` 格式（YAML `payload:`）的自定义规则集，由原 `surge/` 目录迁移并重写。

| 文件 | behavior | format | 说明 |
| :--- | :--- | :--- | :--- |
| `Direct.yaml` | `domain` | `yaml` | 自定义直连域名（已移出 `ubits.club`，改为在主配置中单独走代理） |
| `Jav.yaml` | `domain` | `yaml` | Jav 相关域名 |
| `HK_Broker.yaml` | `classical` | `yaml` | 港美股券商（富途 / Moomoo / 长桥 / 老虎 / 雪球盈立 / IBKR / 嘉信） |
| `LAN.yaml` | `classical` | `yaml` | 局域网 / 本机回环 |
| `Antigravity.yaml` | `classical` | `yaml` | Google Antigravity IDE |

## Raw 地址

```
https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Direct.yaml
https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Jav.yaml
https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/HK_Broker.yaml
https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/LAN.yaml
https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Antigravity.yaml
```

## Reka 配置引用示例

```yaml
rule-sets:
  direct-custom:
    name: Direct Custom
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Direct.yaml
    interval: 86400

  jav:
    name: Jav
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Jav.yaml
    interval: 86400

  hk-broker:
    name: HK Broker
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/HK_Broker.yaml
    interval: 86400

  lan-custom:
    name: LAN Custom
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/LAN.yaml
    interval: 86400

  antigravity:
    name: Antigravity
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/TatisZ/My-rules/main/reka/Antigravity.yaml
    interval: 86400
```
