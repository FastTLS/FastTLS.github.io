# 浏览器配置候选与 JA3/H2 参数

## H2 流级配置

Python 0.5.0 / Node 0.14.0 支持完整 Spec 内的 `http2.first_stream_id`、`http2.stream_window_increment`。省略或零值保持流 1、不发送初始流更新。非零流编号须为不超过 2147483647 的奇数；每个物理连接重新起号，后续请求递增 2，不发送占位请求。窗口增量在每个请求初始 HEADERS（含全部 CONTINUATION）之后发送一次，Trailer 不重复触发；增量与 SETTINGS_INITIAL_WINDOW_SIZE 之和不得超过 31 位上限。增加额度也增加单流潜在缓冲，应结合并发预算配置。

任一字段非零须把 `http2.stream.v1` 加入 `capabilities.required_features`，保留其它必要能力。SDK 在创建 owner/转换前检查原生 `http2_stream_v1`；旧解析器和后端明确拒绝不支持的配置。Spec、Bundle 和 C ABI 版本仍为 1。JA3/H2 紧凑参数没有编码这两项，转换保留 base 值；Bundle 摘要、pin/回滚、同步/异步及 fetch 继续共用契约。

候选须显式导入与固定，不静默替换内置 selector。Firefox Windows 冷请求还需原始 TLS、头序和 SETTINGS；两个流级值不足以重现浏览器。回放独立检查首流编号，不依赖 HEADERS 是否携带优先级，并比较原始初始帧；匹配不代表整个浏览器语义等价。示例与协议来源见 [English contract](/en/reference/browser-profiles.md#optional-h2-stream-configuration)。


Python 0.4.0 / Node 0.13.0 提供同一个离线转换器。详细格式及 ABI 契约见 [English contract](/en/reference/browser-profiles.md)。

```python
import json
from fastls import ProfileSpec, Session

with open("base-spec.json", encoding="utf-8") as file:
    base = ProfileSpec(json.load(file))
spec = ProfileSpec.from_fingerprints(base,
    h2="2:0;4:131072;1:4096|100000|3:1:0:201|p,a,m,s")
with Session(profile_spec=spec) as session:
    response = session.get("https://example.com")
```

Node 使用 `ProfileSpec.fromFingerprints(base, { ja3, h2, library })`；Go 使用 `fastls.AdaptProfile(base, fastls.FingerprintParameters{JA3: text, H2: text})`。结果是标准完整 Spec，继续使用已有会话、逐请求、异步和 fetch 的 Spec 参数。保留 selector/Spec 互斥与显式 H3 的能力限制。

JA3 格式为 `771,密码套件,扩展,曲线,点格式`，各有序列表用 `-` 分隔。必须提供完整基础配置；JA3 未编码的签名算法、ALPN、TLS 版本、密钥份额及 HTTP 身份继续使用基础值。仅能选择基础配置已经明确参数的扩展；重复、越界、显式 GREASE、未知扩展和冲突密钥份额均被拒绝。转换固定扩展顺序、取消可选扩展省略；不会凭空补齐未知行为。

H2 格式为 `settings|连接窗口增量|优先级帧|伪头顺序`。例如 `2:0;4:131072|100000|3:1:0:201|p,a,m,s`。设置保持输入顺序；优先级帧字段为 `stream:exclusive:dependency:weight`，多个用逗号分隔，`0` 表示没有。weight 是 **1–256** 的语义值。伪头必须是 `m,a,s,p` 的完整排列。未编码的 HEADERS 优先级保留基础值；不同采集器方言不能默认互认。

结果使用 `custom` 身份变体，并清除继承的实测验证证据。JA3/H2 相同不代表整个浏览器行为相同。每个紧凑参数限制 16 KiB，基础 Spec 限制 256 KiB。转换不创建会话、不执行 DNS 或请求，失败不修改输入或现有配置。旧原生库缺少 `fingerprint_adapter_v1` 能力或符号时返回 `unsupported_capability`。

```sh
python -m fastls profile adapt base-spec.json candidate.json --h2 '2:0;4:131072|100000|0|m,a,s,p' --source 'reviewed local parameters'
```

## 源库维护与本次交付（2026-12-17）

已发布的 `imitate v0.1.4` 包含 Chrome **159.0.8154.108**、Edge **159.0.4402.55** 和 Firefox **162.0.1** 的 Windows 配置，数据修订为 `browser-269fba07cce9aef8`，完整目录共154项。使用规范 ID `chrome/159/windows`、`edge/159/windows`、`firefox/162/windows`；既有默认 selector 保持兼容，不保证默认别名选中这些实测版本。服务接受的显式名称为 `chrome159`、`edge159`、`firefox162`。

[源库维护工作流](https://github.com/FastTLS/imitate/blob/8adc1867c3c8729aa9ed5518d648079cee6d6eea/.github/workflows/browser-maintenance.yml)每天提供六次机会，cron 为 `17 2,6,10,14,18,22 * * *`（UTC）。只有 Chrome、Edge、Firefox 三产品的真实成功采集均在过去18小时内，才跳过重复采集；绿色轻量跳过不会刷新采集时钟。GitHub 调度可能延迟或丢弃排队任务，配置存在不等于自动事件已验收。新配置的[真实自然事件50010137571](https://github.com/FastTLS/imitate/actions/runs/50010137571)于北京时间12月17日16:26:52创建、16:28:45成功完成；默认分支与该run提交中的workflow/selector内容hash均已核对匹配，select、三个capture和adopt共5个job全部success，属于三产品任务执行而非轻量跳过。该结果不代表目录必有变更、下游自动升级或完整浏览器/H3指纹一致。手动触发不能代替schedule证明，原16:04尚未观察的记录保留其历史时点。调度边界见 [GitHub 官方说明](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)。

每产品采集三个 TLS/H1/H2 场景、各五个独立冷进程；验证原始观察、完整 Spec 和六项在线/离线回放后，由独立采用任务正常快进提交至默认分支。采集只读，采用具有受限写权限。失败保留证据，不移动标签、不强制覆盖分支；版本与输入未变时可复用相同来源的验证，仍导出固定快照。

证据仅覆盖 Windows x64 冷导航：Chrome 为 en-US 有界面最小化；Edge 为 en-US 窗口移至屏幕外并使用软件图形模式；Firefox 为 zh-CN 无头。Chromium 扩展成员和参数比较不证明随机顺序分布等价；恢复连接、ECH、其它系统、H3 和整个浏览器行为未获认证，ML-DSA 仍仅为声明能力。Chrome 本地 SHA256 不冒充厂商摘要。

**源库采用、模块发行与用户升级分别核对。** Python **0.7.4**、Node **0.16.4** 已完成正式发行、来源与安装核验；Fetch **v0.3.3**、RPC **v0.3.4**、MITM **v0.1.5** 和 fcurl **v0.2.4** 已完成正式发行与安装验收，均采用此模块。11月22日 Python0.7.3、Node0.16.3 与对应服务/CLI 已正式交付，固定的是 imitate v0.1.3。源库维护不会自动发布这些消费者，也不会在导入、创建会话或请求时下载更新。旧安装须显式升级，或通过现有 `ProfileStore` 导入、核对摘要、固定及回滚单产品 Bundle。原始采集和快照见 [Actions](https://github.com/FastTLS/imitate/actions/workflows/browser-maintenance.yml)，已发布源模块见 [v0.1.4](https://github.com/FastTLS/imitate/releases/tag/v0.1.4)。

```sh
go get github.com/FastTLS/fastls@v0.2.1
go get github.com/FastTLS/imitate@v0.1.4
go run github.com/FastTLS/imitate/cmd/imitate-export@v0.1.4 -output fingerprints.json
```

Go 导出的完整目录由 Go 离线 Provider 加载；Python/Node 的 ProfileStore 使用单产品 ProfileBundle v1，不能直接导入完整目录快照。Bundle 只对应固定版本，不是自动未来数据订阅。普通 Python/Node 平台包内置原生库与固定数据，无需 Go。手动采集入口仍保留：[Firefox](https://github.com/FastTLS/imitate/blob/v2/tools/firefox/README.md)、[Chrome/Edge](https://github.com/FastTLS/imitate/blob/v2/tools/chromium/README.md)、[维护与恢复](https://github.com/FastTLS/imitate/blob/v2/tools/maintenance/README.md)。

当前来源：[FINGERPRINTS.zh-CN.md](https://github.com/FastTLS/fastls-ffi/blob/a4f2055efa58369a107eaf48b4259ee9dc3c17b2/FINGERPRINTS.zh-CN.md)；核对日期：2026-12-17。
