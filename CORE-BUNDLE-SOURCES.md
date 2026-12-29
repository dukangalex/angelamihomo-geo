# core-bundle 资产来源记录（仓内留录）

本文件记录本仓 `core-bundle-*` 系列 Release 中两个资产的来源链，作为仓内
长期留录（各 Release 的发布说明中亦有同一记录）。项目方针：所有数据必须
是官方原版、且有据可查；来源链只认发布者官方渠道。

## BundleMRS.7z

- 内容：mihomo 规则集整包（.mrs 格式），AngelaMihomo 内置脚本 managed.js
  引用的 40 条 `path-in-bundle` 规则文件即取自本包。
- 发布者：MetaCubeX（mihomo 内核官方组织）
- 官方仓：MetaCubeX/meta-rules-dat（许可证 GPL-3.0）
- 官方地址：https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/BundleMRS.7z
- 当前分发版：core-bundle-2026.12（2026-11-19 取回官方 `latest` 滚动
  Release「Release 2026-11-19 11:43」；该仓为滚动日更，来源同一性以
  取回时哈希为准）
- 大小：9,404,378 B
- SHA-256：`6d357bde4bb37cfc7708cae0843c365950b171e755842912a24ae0febf8832c3`
- 官方性验证：与发布者官方旁车文件 BundleMRS.7z.sha256sum 公布值逐字节
  一致；整包 85,670 个条目，managed.js 引用的 40 条路径逐条核对存在且
  可实解压（40/40）。
- 历史注记：core-bundle-2026.11 中的同名文件经审计追溯为第三方转分发
  （appshubcc/bett-rules），非官方渠道，已由 2026.12 版以官方原件取代；
  .11 保留不动作历史记录。

## zash.zip

- 内容：zashboard 面板 UI 包（AngelaMihomo 的 Web 面板）。
- 发布者：Zephyruso
- 官方仓：Zephyruso/zashboard（许可证 MIT）
- 原始资产：v3.29.1 Release（发布于 2026-09-23）的 `dist-no-fonts.zip`，
  镜像时更名为 zash.zip。
- 当前分发版：core-bundle-2026.12（沿用 core-bundle-2026.11 已证原件，
  逐字节未变）
- 大小：2,883,237 B
- SHA-256：`21371cd111b6b3d87774f3ea3ddeacdcb0f6aff8690a16d652daa3ea6e3b0145`
- 官方性验证：2026-11-19 自发布者官方仓重新下载原件比对，与分发文件
  逐字节一致。

## 完整性纪律

- 每个 core-bundle Release 均附 `sha256sums.txt`（覆盖全部资产）与项目
  数据签名私钥的 Ed25519 分离签名 `sha256sums.txt.sig`；验签公钥内置于
  AngelaMihomo App（lib/common/data_signature.dart）。
- 换版时在本文件追加新版的取回日期、大小与 SHA-256，不改写历史记录。

## 2026-12-07 刷新记录（tag 沿用 core-bundle-2026.12，覆盖更新）

### BundleMRS.7z（新快照）

- 取回日期：2026-12-07（官方 `latest` 滚动 Release「Release 2026-12-06 11:21」）
- 大小：9,476,105 B
- SHA-256：`7c33c961f8c4f3f341e12d24549c4c0518abf940ed106d429c94adbf338a95af`
- 官方性验证：与发布者官方旁车 BundleMRS.7z.sha256sum 公布值逐字节一致；
  整包 86,134 个条目，managed.js 引用的 50 条路径逐条核对存在（50/50，
  含上游更名 category-ai-!cn / geolocation-!cn）。

### zash.zip（升级 v3.30.0）

- 原始资产：v3.30.0 Release（2026-10-29）的 `dist-no-fonts.zip`（自 v3.29.1 升级）
- 大小：2,894,440 B
- SHA-256：`ec794e7c4daf4c839ecbc0a1292fdaf7bc7a6e3e4a4ce284db2b32379145c278`

---

# Core Bundle Source Records

In-repo provenance record for the two assets distributed by this
repository's `core-bundle-*` releases. Project rule: all data must be
official originals with a traceable source chain; only the publisher's
official channel counts.

## BundleMRS.7z

- Contents: the mihomo rule-set bundle (.mrs); the 40 `path-in-bundle`
  rule files referenced by AngelaMihomo's bundled managed.js come from
  this package.
- Publisher: MetaCubeX (the mihomo kernel's official organization)
- Official repo: MetaCubeX/meta-rules-dat (licence GPL-3.0)
- Official URL: https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/BundleMRS.7z
- Current distribution: core-bundle-2026.12, retrieved 2026-11-19 from
  the official rolling `latest` release ("Release 2026-11-19 11:43";
  the tag rolls daily, so provenance is pinned by the retrieved hash)
- Size: 9,404,378 B
- SHA-256: `6d357bde4bb37cfc7708cae0843c365950b171e755842912a24ae0febf8832c3`
- Authenticity: byte-identical to the publisher's official
  BundleMRS.7z.sha256sum sidecar; 85,670 entries, all 40 managed.js
  paths verified present and extractable (40/40).
- History: the file of the same name in core-bundle-2026.11 was traced
  by audit to a third-party redistribution (appshubcc/bett-rules), not
  the official channel, and was superseded by the 2026.12 official
  original; .11 is kept untouched as history.

## zash.zip

- Contents: the zashboard web dashboard package.
- Publisher: Zephyruso
- Official repo: Zephyruso/zashboard (licence MIT)
- Original asset: `dist-no-fonts.zip` from the v3.29.1 release
  (published 2026-09-23), mirrored under the name zash.zip.
- Current distribution: core-bundle-2026.12 (carried over unchanged
  from the already-proven core-bundle-2026.11 copy)
- Size: 2,883,237 B
- SHA-256: `21371cd111b6b3d87774f3ea3ddeacdcb0f6aff8690a16d652daa3ea6e3b0145`
- Authenticity: re-downloaded from the publisher's official repo on
  2026-11-19 and confirmed byte-identical to the distributed file.

## Integrity discipline

- Every core-bundle release ships `sha256sums.txt` (covering all
  assets) plus a detached Ed25519 signature `sha256sums.txt.sig` by the
  project's data-signing key; the verification key is embedded in the
  AngelaMihomo app (lib/common/data_signature.dart).
- On re-issue, append the new retrieval date, size and SHA-256 here;
  never rewrite history.

## Refresh record, 2026-12-07 (tag core-bundle-2026.12 kept, in-place update)

### BundleMRS.7z (new snapshot)

- Retrieved: 2026-12-07 (official rolling `latest` release "Release 2026-12-06 11:21")
- Size: 9,476,105 B
- SHA-256: `7c33c961f8c4f3f341e12d24549c4c0518abf940ed106d429c94adbf338a95af`
- Authenticity: byte-identical to the publisher's official BundleMRS.7z.sha256sum
  sidecar; 86,134 entries, all 50 managed.js paths verified present (50/50,
  including the upstream renames category-ai-!cn / geolocation-!cn).

### zash.zip (upgraded to v3.30.0)

- Original asset: `dist-no-fonts.zip` from the v3.30.0 release (2026-10-29),
  upgraded from v3.29.1
- Size: 2,894,440 B
- SHA-256: `ec794e7c4daf4c839ecbc0a1292fdaf7bc7a6e3e4a4ce284db2b32379145c278`

## 2026-12-29 补漏合并（china-operator-ip）

自每日同步起，BundleMRS.7z 不再逐字节镜像：仅 `geo/geoip/cn.mrs` 一条与 geo-data 的 `geoip-cn.mrs` 同为合并版——官方 cn 集并入 gaoyifan/china-operator-ip（MIT）纯 BGP china.txt/china6.txt 补漏，官方段不删；china-rir 永不使用。护栏（补漏 IPv4 新增 ≤官方 1% 等）失败时两处降级官方字节，发布说明明示。其余条目官方字节不变。
