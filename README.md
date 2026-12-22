# quan

个人分流规则仓库，主要存放 Clash/Mihomo 规则集、Egern 规则集，以及少量模块/脚本配置。

## 根目录 YAML 配置文件

根目录下的 `.yaml` 多数是给 Clash / Mihomo / OpenClash 使用的 rule-provider 规则集，统一采用：

```yaml
payload:
  - DOMAIN-SUFFIX,example.com
```

当前文件说明：

- `direct.yaml`：其他直连分流规则，包含域名、IP 段和端口规则。
- `proxy.yaml`：其他代理分流规则。
- `crypto.yaml`：加密货币相关服务分流规则，例如 Bybit、Binance 及相关域名/IP。
- `krak.yaml`：Krak / Kraken 支付 App 代理分流规则（Kraken 旗下金融 App）。
- `copilot.yaml`：Microsoft Copilot 及其相关服务的代理分流规则。
- `meta.yaml`：Meta AI / Muse 的代理分流规则。Muse 登录走 Facebook 账号体系，因此包含 facebook.com 等基础域名；WhatsApp / Instagram / Messenger 相关域名默认注释，需要时再启用。
- `module-redirect.yaml`：Egern 模块跳转配置，用于将部分插件/模块安装链接改写为 Egern 导入链接。

## egern 目录

`egern/` 目录存放给 Egern 使用的规则集，是根目录部分规则的 Egern 格式版本。

Egern 规则不使用 `payload:`，而是按规则类型拆成不同集合，例如：

```yaml
domain_suffix_set:
- example.com

ip_cidr_set:
- 100.66.1.0/24

dest_port_set:
- '60000'
```

当前文件说明：

- `egern/direct.yaml`：对应直连分流规则。
- `egern/proxy.yaml`：对应代理分流规则。
- `egern/crypto.yaml`：对应加密货币相关分流规则。
- `egern/emby-direct.yaml`：对应 Emby 直连线路规则。
- `egern/emby-bypass-japan.yaml`：对应 Emby 绕日本线路规则。
- `egern/emby-proxy.yaml`：对应 Emby 代理线路规则。
- `egern/krak.yaml`：对应 Krak/Kraken 代理分流规则。
- `egern/copilot.yaml`：对应 Microsoft Copilot 代理分流规则。
- `egern/meta.yaml`：对应 Meta AI / Muse 代理分流规则。

其他客户端目录：`loon/` 为 Loon 规则集，`surge/` 为 Surge 规则集，这两端不写策略，由订阅或 `RULE-SET` 指定；`quantumultx/` 为 Quantumult X 规则集，必须自带策略，详见下文。

## quantumultx 目录

`quantumultx/` 目录存放给 Quantumult X 使用的远程分流规则集，与 `loon/`、`surge/` 同名同源。

QX 规则固定为 `类型, 内容, 策略` 三段式，必须带策略，因此文件内写入兜底策略：直连类规则集写 `direct`，其余写 `proxy`。实际使用时在 `[filter_remote]` 引用并用 `force-policy` 指向自己的策略组，会覆盖兜底值：

```ini
[filter_remote]
https://raw.githubusercontent.com/<user>/quan/main/quantumultx/emby-proxy.list, tag=Emby代理, force-policy=Emby代理, update-interval=86400, enabled=true
```

格式对照：

```text
host-suffix, example.com, proxy
host, example.com, proxy
host-keyword, example, proxy
ip-cidr, 100.66.1.0/24, direct
```

当前文件与 `loon/` 一一对应：`bybit`、`copilot`、`crypto`、`direct`、`emby-bypass-japan`、`emby-direct`、`emby-proxy`、`krak`、`meta`、`proxy`、`wificalling-uk`。

与 Loon 的已知差异（QX 能力所限，不能等价表达）：

- 无端口规则：`emby-proxy` 中 embymv.cc 仅 8096 端口走代理的规则在 QX 中无法实现，该域名在 QX 下需整体归入单一策略；`emby-direct` 中原本注释的「非 8096 端口直连」也保持注释状态。
- 无组合逻辑规则：`wificalling-uk` 中「英国 IP + UDP + 目标端口 500/4500」的组合条件无法表达，该条已注释。
- `ip-cidr` 无 `no-resolve`：QX 的 IP 规则会参与本地 DNS 解析判断，不会像 Loon/Surge 那样强行跳过解析。

以上差异均以注释形式保留在各文件内，不静默丢弃。

## 英国 Wi-Fi Calling

`wificalling-uk.yaml`、`egern/wificalling-uk.yaml`、`loon/wificalling-uk.list` 和 `surge/wificalling-uk.list` 转换自 [LOWERTOP/Shadowrocket-First](https://github.com/LOWERTOP/Shadowrocket-First) 的 WiFiCallingUK 规则。使用时将规则集指向支持 UDP 转发的英国节点；Clash/Mihomo 使用 `classical` 格式，Loon 的逻辑规则需要 3.1.7 或更高版本。上游规则只适用于部分英国 SIM 卡。

Egern 规则集暂不包含上游的「英国 IP 且 UDP 目标端口为 500 或 4500」组合条件：官方文档列出了 `and_set`，但没有给出可验证的规则集语法。需要此条件时，在 Egern 主配置的 `rules` 中另外添加以下规则，`policy` 改成自己的英国节点或策略组，并放在可能提前匹配的规则之前：

```yaml
- and:
    match:
    - geoip:
        match: GB
    - protocol:
        match: udp
    - dest_port:
        match: "500,4500"
    policy: UK
```

这条主配置规则与 Egern 规则集要指向同一英国策略。规则集中的 IP-CIDR 使用 `no_resolve: true`；上面的 GeoIP 条件按上游规则不加 `no_resolve`。

## embymv.cc 按端口分流

`embymv.cc` 只有 8096 端口走代理，其余端口直连。两侧规则都带端口条件，因此与规则集引用顺序无关：

```yaml
# emby-proxy.yaml
- AND,((DOMAIN-SUFFIX,embymv.cc),(DST-PORT,8096))

# emby-direct.yaml
- AND,((DOMAIN-SUFFIX,embymv.cc),(NOT,((DST-PORT,8096))))
```

Loon/Surge 对应 `DEST-PORT`；Loon 需 3.1.7 或以上版本。

直连侧不能写成裸 `DOMAIN-SUFFIX,embymv.cc`：那会匹配所有端口，一旦该规则集排在前面，8096 就轮不到代理规则。

`egern/emby-proxy.yaml` 与 `egern/emby-direct.yaml` 不包含端口条件：Egern 规则集内所有条件为「或」关系，`and_set` 无可验证语法。需要在 Egern 主配置 `rules` 中按上面两条依次补充：

```yaml
- and:
    match:
    - domain_suffix:
        match: embymv.cc
    - dest_port:
        match: "8096"
    policy: Emby代理
- and:
    match:
    - domain_suffix:
        match: embymv.cc
    - not:
        match:
        - dest_port:
            match: "8096"
    policy: DIRECT
```

## 维护约定

- 新增或更新根目录 Clash/Mihomo `.yaml` 规则时，必须同步更新 `egern/` 下的对应文件。
- 同步到 Egern 时要做格式转换：`DOMAIN-SUFFIX` → `domain_suffix_set`，`DOMAIN` → `domain_set`，`DOMAIN-KEYWORD` → `domain_keyword_set`，`IP-CIDR` → `ip_cidr_set`，`DST-PORT` → `dest_port_set`。
- 域名类规则优先使用 `DOMAIN-SUFFIX` / `domain_suffix_set`。
- 从 URL 添加规则时，只保留域名，去掉协议、端口和路径。
