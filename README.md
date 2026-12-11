# PandaTV 分流规则集（Loon）

PandaTV / PandaLive（韩国直播，`pandalive.co.kr`）的 Loon 分流规则：让它的 API 和媒体流量走你指定的策略组，不再落到 FINAL / 默认代理。

仓库：<https://github.com/ilemon666/pandatv-rules>

## 覆盖的域名

| 域名 | 说明 | 来源 |
| --- | --- | --- |
| `pandalive.co.kr`（全部子域名） | 网站、API、媒体 CDN | `DOMAIN-SUFFIX` 覆盖 |
| `api.pandalive.co.kr` | 小流量 API 请求 | 2026-12-11 请求记录实测 |
| `cdn.pandalive.co.kr` | 大流量媒体请求（实测一条约 7.78MB 下载） | 2026-12-11 请求记录实测 |

除上述域名外没有加入任何其他域名——没有凭猜测加域名。如果以后在请求记录里看到新的 PandaTV 必需域名，追加一行即可。

## 文件

| 文件 | 用途 |
| --- | --- |
| `PandaTV.plugin` | **Loon 插件**：在 Loon 里直接安装，安装时选策略组 |
| `PandaTV.list` | Loon 远程规则（也兼容 Surge / Quantumult X / Stash 规则集） |
| `PandaTV.yaml` | Clash / Mihomo rule-provider（备用，Loon 不用） |
| `README.md` | 本说明 |

## 使用方法（Loon，二选一）

**策略组占位名是 `PandaTV`**：请把它改成你自己的策略组名（例如你原来走的新加坡节点所在的组），或在 Loon 里新建一个名为 `PandaTV` 的策略组。规则必须放在 **FINAL（默认规则）之前**，否则请求仍会落到 FINAL。

### 方法一：安装插件（推荐，最省事）

1. 在 Loon 里打开插件安装，URL 填：
   `https://raw.githubusercontent.com/ilemon666/pandatv-rules/main/PandaTV.plugin`
2. 安装时 Loon 会让你选策略组——选你想走的组（例如走新加坡节点的组）。
   插件里的规则只能写 `PROXY`，所以策略组是在安装这一步选的，不用改文件。
3. 保存后打开 `pandalive.co.kr` 验证：请求应命中 PandaTV 规则，不再显示 FINAL。

### 方法二：添加远程规则

1. Loon → 配置 → 远程规则，添加一条，URL 填：
   `https://raw.githubusercontent.com/ilemon666/pandatv-rules/main/PandaTV.list`
2. 策略选你的目标策略组（或先保持 `PandaTV` 占位名，再按需改名）。
3. 保存后刷新规则，打开 `pandalive.co.kr` 验证：请求应命中 PandaTV 规则，不再显示 FINAL。

Surge 配置写法示例（直接写进配置文件亦可）：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ilemon666/pandatv-rules/main/PandaTV.list,PandaTV
```

### Clash / Mihomo（备用）

在配置中添加 rule-provider 并引用：

```yaml
rule-providers:
  PandaTV:
    type: http
    behavior: domain
    url: "https://raw.githubusercontent.com/ilemon666/pandatv-rules/main/PandaTV.yaml"
    path: ./rules/PandaTV.yaml
    interval: 86400

rules:
  - RULE-SET,PandaTV,PandaTV   # 第二个 PandaTV 请改成你自己的策略组名
```

## QUIC 说明

实测中到 `cdn.pandalive.co.kr` 的 QUIC 尝试曾被 Block QUIC 拦下，随后走 TCP 443 正常。本规则按域名匹配，与 QUIC/TCP 无关；**建议保持客户端的 Block QUIC（或禁用 QUIC）开启**，让媒体流量稳定走 TCP 443 并命中本规则。

## 假设与待确认

1. **客户端已确认为 Loon**：按 Loon 格式提供了插件（`.plugin`）和远程规则（`.list`）两种导入方式；Clash 的 `.yaml` 仅作备用。
2. **策略组名未指定**：`.list` 里用一目了然的占位名 `PandaTV`，daddy 改成自己的组名即可；插件（`.plugin`）里按 Loon 规范只能写 `PROXY`，策略组在安装时选。规则本身不指定走哪个节点。
3. **只覆盖 `pandalive.co.kr`**：除实测的 `api` / `cdn` 子域外，未核实其他域名，一律未加入；如后续发现漏网域名再补。

## 版本

- v1.1.0（2026-12-11）：新增 Loon 插件 `PandaTV.plugin`；`.list` 明确列出 `api` / `cdn` 子域；说明改为 Loon 优先。
- v1.0.0（2026-12-11）：首版，覆盖 `pandalive.co.kr`。
