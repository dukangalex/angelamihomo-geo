# AngelaMihomo Geo Data（五藏 · 自有数据仓）

AngelaMihomo 的自有数据仓。App 的全部运行时数据自此从本仓 Release 分发：首次启动与每日检查时拉取、验签通过后落本地使用，运行时不直连任何第三方数据地址。本仓共三条发布线：

| 发布线 | 标签 | 内容 |
|---|---|---|
| 运行时数据镜像 | `geo-data-<年>.<月>` | GEO 资源、规则集、ASN 库与内置脚本分发副本 |
| 核心附带包 | `core-bundle-<年>.<月>` | 规则集整包与面板 UI 包 |
| 城市级地理库 | `v<年>.<月>.<序号>` | 城市级 IP 地理数据（AMCity 格式） |

三条线共用同一套数据纪律：只用官方原版、来源链可查（唯一例外：geoip-cn.mrs 与 BundleMRS.7z 内 geo/geoip/cn.mrs 并入 gaoyifan/china-operator-ip 纯 BGP 中国段补漏，MIT，官方段不删，护栏失败降级官方字节并在发布说明明示）；每份 Release 附 SHA-256 清单与 Ed25519 分离签名，App 以内置公钥验签通过后才信任。

## 运行时数据镜像（geo-data-2026.11）

App 的 GEO 资源、规则集与内置脚本的数据通道镜像，共 57 个资产：

- `geoip.metadb`、`geosite.dat`、`geoip.dat` 与 50 个 `.mrs` 规则集——来源：MetaCubeX/meta-rules-dat 官方 Release；
- `ASN.mmdb`——来源：DB-IP 官方免费 ASN Lite 2026-11 版（CC BY 4.0），署名：IP Geolocation by [DB-IP](https://db-ip.com)；
- `managed.js`——App 内置脚本的分发副本（正本在 AngelaMihomo 主仓 `assets/scripts/managed.js` 维护，设备端经数据通道更新）；
- `sha256sums.txt` 为其余 55 个资产的 SHA-256 清单，`sha256sums.txt.sig` 为清单的 Ed25519 分离签名（App 内置公钥验签）。

## 核心附带包（core-bundle）

规则集整包与面板 UI 包：`BundleMRS.7z`（MetaCubeX 官方原件，仅 geo/geoip/cn.mrs 为上述补漏合并版）与 `zash.zip`（面板 UI），附 `sha256sums.txt` 与签名，验签纪律同上。各版资产的完整来源链（官方地址、取回日期、哈希）记于对应 Release 正文。

## 城市级地理库

城市级 IP 地理数据文件，App 在首次启动时从本仓 Release 自动拉取、校验后落到本地，之后所有地理查询都在本地完成。

### 数据来源与授权

- 数据源：DB-IP 官方发布的 **IP to City Lite** 数据库（月度更新），官方下载页：https://db-ip.com/db/download/ip-to-city-lite
- 授权：Creative Commons Attribution 4.0 International（CC BY 4.0）
- 署名：**IP Geolocation by [DB-IP](https://db-ip.com)**
- 本仓对原始数据只做字段裁剪（仅保留国家、省份/州、城市）与紧凑格式重编码，不改变数据内容含义；个别网格单元内存在多个城市记录时取覆盖份额最大者，详见 FORMAT.md。
- 本仓构建脚本以 GPL-3.0 发布；数据文件权利归 DB-IP 所有、按 CC BY 4.0 使用。

### 数据文件

每个 Release 附带：

| 文件 | 说明 |
|---|---|
| `amcity.bin` | 城市库本体（格式见 FORMAT.md），由 App 解压后直接使用 |
| `amcity.bin.gz` | 同上内容的 gzip 压缩版，App 实际下载此文件（约 10 MB） |
| `sha256sums.txt` | 上述两文件的 SHA-256 校验值 |
| `sha256sums.txt.sig` | 清单的 Ed25519 分离签名 |

当前版本（v2026.11.1，源数据为 DB-IP 2026-11 版）：`amcity.bin` 29,894,012 字节，覆盖 IPv4 /24 网格 14,461,948 个单元与 IPv6 /48 网格，城市/国家与源数据的一致率经抽样实测为 99.8%（网格多数决单元除外）。

### 构建

```sh
./build.sh 2026-11   # 参数为源数据月份，缺省取当前月
```

流程：从 DB-IP 官方直链下载当月 MMDB → 与官方公布的校验值核对 → `extract.py` 提取并合并区间 → `encoder.go` 编码为 AMCITY 格式。依赖：Python 3（包 `maxminddb`）、Go。

格式规范见 [FORMAT.md](FORMAT.md)。

## 版本与更新节奏

- 三条线均随 AngelaMihomo 项目的既有维护节奏同步重建与发布（源数据为月度更新），不单独长期搁置。

---

## English

Self-hosted data repository for **AngelaMihomo**. All runtime data of the app is served from this repository's Releases — fetched on first launch and during daily checks, verified against a SHA-256 manifest with an Ed25519 detached signature (the app verifies with its embedded public key), and used locally afterwards. The app never contacts third-party data services at runtime. Three release lines:

- **geo-data-<year>.<month>** — runtime data mirror: GEO resources (`geoip.metadb`, `geosite.dat`, `geoip.dat`), 50 `.mrs` rule sets (source: official MetaCubeX/meta-rules-dat releases), `ASN.mmdb` (DB-IP ASN Lite, CC BY 4.0 — IP Geolocation by [DB-IP](https://db-ip.com)), and the distribution copy of the app's managed script.
- **core-bundle-<year>.<month>** — bundled rule-set archive (`BundleMRS.7z`, official MetaCubeX original except geo/geoip/cn.mrs merged with the gaoyifan/china-operator-ip pure-BGP supplement, MIT) and dashboard UI package (`zash.zip`), with manifest and signature; full provenance is recorded in each Release's notes.
- **v<year>.<month>.<n>** — city-level IP geolocation in the compact AMCITY format (see FORMAT.md), built from DB-IP's **IP to City Lite** database (official download: https://db-ip.com/db/download/ip-to-city-lite), licensed under CC BY 4.0. Fields are trimmed to country / region / city; within a grid cell that contains multiple city records, the record covering the largest share wins.

Build scripts in this repository are GPL-3.0; the data remains under its respective licenses (DB-IP data under CC BY 4.0).
