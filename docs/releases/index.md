# 版本、安装渠道与升级

核对日期：2026-12-17。以下SDK、服务与CLI已完成正式发行、来源和实际安装核验。请固定精确版本，registry默认标签可能变化。

- Go Fastls **v0.2.1**、profile **v0.1.1**、ftransport **v0.1.2** 保持固定核心图。
- 已发布源模块 imitate **v0.1.4**，数据修订 `browser-269fba07cce9aef8`。
- 已发布SDK：Python **fastls==0.7.4**、Node **@fastls/fastls@0.16.4**；六个npm包必须采用同一版本。
- 已发布服务/CLI：[Fetch **v0.3.3**](https://github.com/FastTLS/fastls-fetch/releases/tag/v0.3.3)、[RPC **v0.3.4**](https://github.com/FastTLS/fastls-rpc/releases/tag/v0.3.4)、[MITM **v0.1.5**](https://github.com/FastTLS/fastls-mitm/releases/tag/v0.1.5)、[fcurl **v0.2.4**](https://github.com/FastTLS/fastls-curl/releases/tag/v0.2.4)。

## 2026-12-17：SDK、服务与CLI交付

五个依赖升级PR已合并。已发布SDK、服务与CLI采用 imitate v0.1.4 的Windows Chrome159、Edge159与Firefox162配置。四个服务/CLI发行已核对下载产物、精确源码/模块身份、签名来源与实际安装；SDK也已核对registry版本、包摘要、签名来源与实际安装；PR合并或候选绿色不能单独证明已经发布。见[源库维护与用户升级](../reference/browser-profiles.md)。

本次最终 main `adb7847` 的 [Linux通用资源任务](https://github.com/FastTLS/fastls-ffi/actions/runs/50007174019/job/154150635984)使用 Node **24.22.3** 的默认堆配置；测试命令显式启用 `--expose-gc`，没有 `--max-semi-space-size` 或 `--max-old-space-size` 等堆限制，其余标准测试参数保持原场景。在 **300.089628秒、53,690次请求**的原场景中，RSS恢复增量 **90,681,344字节**低于原 **100,663,296字节（96MiB）**门槛，峰值增量 **94,609,408字节**低于原 **134,217,728字节（128MiB）**门槛；Go heap峰值增量 **6,701,056字节**，FD和goroutine增量均为 **0**，任务通过。原生输入与源码绑定已核对；该结果只适用于记录的Linux场景与实际输入，不外推任意负载。11月22日默认VM失败与受控参数通过的历史结果仍保留；其它平台检查和正式包装分别核对。

源工作流每天六次机会，仅在三产品真实采集均新鲜时按18小时条件跳过。新配置的[真实自然事件50010137571](https://github.com/FastTLS/imitate/actions/runs/50010137571)于北京时间12月17日16:26:52创建、16:28:45成功完成；默认分支v2和该run提交里的workflow/selector内容hash均与冻结配置匹配，select、三个capture和adopt全部success。本次属于三产品任务执行而非轻量跳过，不代表下游自动升级或完整浏览器/H3指纹一致。原16:04尚未观察的结论仍保留其历史时点。

11月1日Node0.16.1曾部分上传，现存记录尚未证明该精确版本补齐。后续0.16.2/0.16.3完整发行不证明0.16.1已完成，也不自动授权恢复其过期窗口。以下历史章节保持原交付范围。

## 2026-11-22：浏览器指纹交付

11月22日正式版本为 Python **0.7.3**、Node **0.16.3**、Fetch **v0.3.2**、RPC **v0.3.3**、MITM **v0.1.4** 和 fcurl **v0.2.3**，固定 imitate v0.1.3（`browser-8ee4c22c6b779cbb`），包含 Chrome 158.0.8127.37、Edge 158.0.4370.33、Firefox 160.0.1 的 Windows x64 冷导航配置。每日源库维护不自动升级既有安装；请显式升级或通过 ProfileStore 导入和固定 Bundle。三个服务补齐 firefox159／firefox160 选择，既有默认 selector 保持兼容。

本批按依赖和原生打包风险进行跨平台、竞态、短时资源与实际安装检查；每份发行物核对来源和摘要。npm 通过既有 GitHub Actions OIDC Trusted Publisher 发布。验证范围和自动更新边界见[浏览器配置维护](../reference/browser-profiles.md)。

Node 的通用资源长测使用固定测试进程参数；默认 Node 24.22.3 的 RSS 观察仍保留未达同一门槛的记录，不作默认 VM 的相同内存保证。条件与原始失败范围见 [Node 验收说明](https://github.com/FastTLS/fastls-ffi/blob/node-v0.16.3/node/PARITY.md)。

2026-11-07 已发布 Python 0.7.2／Node 0.16.2，为省略协议的代理地址补齐 HTTP 默认协议；下方 11 月 1 日的未完成状态保留为历史记录。

## 2026-11-01：连接回收与交付收口

Go **v0.2.1**、Python **0.7.1**、Node **0.16.1** 候选、Fetch **v0.3.1**、RPC **v0.3.2**、MITM **v0.1.3** 使用同一最终核心，配套 profile **v0.1.1** 与 ftransport/imitate **v0.1.2**。核心默认入口为 main，v1/v2 分支与历史标签保留。

H3 错误或内部重拨后停止向旧连接所属传输代分配新请求；原正文只保留自己的代，后续请求不能拖延回收。保持长正文并连续拒绝 20 次过大响应头时，真实对端在长正文结束前关闭另外 19 条连接；直连/地址策略均覆盖。服务保留可信启动配置、审计和停机契约，不额外开放七项 SDK 请求字段。

Python 正式包装可提升同提交、同依赖/工具链/配置的认证原生字节；保留原 build-info/Go buildinfo，用独立 package-info 绑定外层与生产者身份，缺少或不等价证据仍构建并检查。上传与待确认分别记录，恢复不重置首次八分钟读取期限和最多三次发布尝试；支持只读确认。进度仅留 Actions，Release 草稿通过明确文件清单及摘要检查后再公开。

平台包先上传、并行等待元数据，五个平台摘要与可信来源全部验证后才上传主包。恢复默认不重置原期限；维护者明确授权预算例外后，可手动使用一次额外八分钟窗口，仍保留原始时间、最多三次逻辑尝试与每端点/阶段十五次累计读取。发布工具变更须证明生产输入和原归档不变。详见[恢复规则](https://github.com/FastTLS/fastls-ffi/blob/821fed9fed8a08d19fe0709bf227c283e9e537a0/node/NPM_RELEASE.md)。

本批集中开发后按最高风险统一验收；正式包装、标签和上传只补缺失的身份、安装、签名与线上证明。原 0.7.0 交付中 Node 保留原归档，Python 复用源码/资源证明但仍重编了原生库；该历史结果不当作新字节实测。详情见[交付契约](https://github.com/FastTLS/fastls-ffi/blob/v0.7.1/DELIVERY_LIFECYCLE.zh-CN.md)。

## Python 0.7.0 / Node 0.16.0：H3 配置

固定 Go v0.2.0，通过增量 `http3_config_v1` 能力接入七项强类型 H3 参数、字段发现和 owner 有效快照；只接受显式 H3 与创建时配置，旧库在分配前明确拒绝。ABI/JSON v1 保持兼容。五平台、Linux race、一次五分钟资源与安装集中验收，正式发布复用可追溯候选证明；Python 原生重编与 Node 原字节复用边界见上方修正，npm 仅用 GitHub Actions OIDC。范围与边界见 [H3 配置](../reference/h3-policy.md) 与 [SDK 发行](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.7.0)。Fetch/RPC/MITM 版本、核心固定依赖不变。

## Go v0.2.0：受控 H3 配置

七项参数、能力查询、有效配置快照和会话隔离仅在 Go 新增。`go get github.com/FastTLS/fastls@v0.2.0`；显式 H3 要求和值域见 [H3 契约](../reference/h3-policy.md)。三系统双工具链、Linux race、独立消费者与一次五分钟资源观察统一验收；标签复用同一提交的 main 验收。Python 0.6.0、Node 0.15.0、Fetch 0.3.0、RPC 0.3.1、MITM 0.1.2 保持原始发行字节与固定核心。


## Fetch 0.3.0 / RPC 0.3.1：可选协作停机

Fetch、JSON-RPC、gRPC 新增可信启动参数 `-shutdown-cancel-after 1s`。默认 `0` 关闭，保留五秒正常排空、超时强制失败；启用值必须大于 0 且小于 5s，非法值在监听前拒绝。该配置不接受请求 JSON、Protobuf 或请求头覆盖。

收到停止事件后立即停止接入，已开始的上游请求先正常排空；到指定间隔主动取消剩余请求，并等待处理器/解码、正文、上传源及并发名额实际释放。排空、取消、回收与审计共用停止时刻起的五秒绝对期限；`-audit-drain-timeout` 可以进一步缩短审计等待，不能重置总预算。正常完成和协作取消且回收成功退出 0；不合作处理器、未完成的传输握手、审计失败或最终强制兜底仍非零退出。关闭模式保留原独立审计预算。

```sh
fastls-fetch -addr 127.0.0.1:8800 -shutdown-cancel-after 1s -audit-file /private/fetch.jsonl
fastls-jsonrpc -addr 127.0.0.1:8801 -shutdown-cancel-after 1s
fastls-grpc -addr 127.0.0.1:8802 -shutdown-cancel-after 1s
```

取消保留原请求期限与调用方取消语义，不取消其它实例；已入站但仍在解码的请求不能在停止后新发上游。HTTP 慢正文通过读期限解除阻塞，不能中断的解码仍保留名额直到实际结束。取消结果沿用原通道：Fetch `ok=false/error_code=cancelled`，JSON-RPC 返回相同结果字段；gRPC 活动调用可返回 `Canceled`。传输已关闭时调用方也可能收到连接错误，不能承诺一定收齐响应。审计保留取消分类，不记录正文或敏感请求字段。

Unix 支持 SIGINT/SIGTERM；Windows 控制台支持 Ctrl+C/Ctrl+Break，实际验收使用独立隐藏控制台的 Ctrl+Break。没有增加 Windows 服务管理器集成、远程停止 API 或强杀后的优雅保证。三入口、H1/H2/H3、正常/协作/强制路径分别验证；Linux 一次五分钟混合协议观察之后追加停机，分别记录时长。MITM v0.1.2、核心固定版本、Python 0.6.0 / Node 0.15.0 保持，未增加新协议或平台。


## Fetch / RPC 0.2.0：显式出站 H3

Fetch、JSON-RPC、gRPC 新增 `http_version: "h3"`；省略/空值保留原 H1/H2。gRPC 使用新字段 16，旧字段和方法兼容。H3 要求 HTTPS，始终校验服务器证书；私有 CA 通过可信启动参数 `-h3-ca-file` 固定，普通请求不能改变信任或地址策略。

```json
{"url":"https://api.example.test/","http_version":"h3","method":"GET","timeout":5}
```

域名须替换为实际获准且支持 H3 的目标；JSON-RPC 将对象放入 params。H3 拒绝 browser、fingerprint（含 q）、H2 settings、proxy/parent_proxy、Fetch X-Mitm-* 控制头及请求 Trailer，不套用默认 Firefox 配置。没有 TCP/代理/Alt-Svc 回退；每次新连接仅向获准数字 UDP 地址拨号。响应协议为真实 HTTP/3.0，响应头/Trailer、正文、错误、超时和限额继续沿用。证书/上游失败保留 ok=false；配置错误分别为 Fetch 400、JSON-RPC -32602、gRPC InvalidArgument。

仅 Fetch/RPC 升版；MITM 保持 v0.1.2，不扩展入站 H3/QUIC 解密、浏览器 H3 指纹、UDP 代理或新平台。核心固定版本、Python 0.6.0 / Node 0.15.0 不变。详情见 [Fetch H3](https://github.com/FastTLS/fastls-fetch/blob/v0.2.0/H3.md) 与 [RPC H3](https://github.com/FastTLS/fastls-rpc/blob/v0.2.0/H3.md)。

## 验收与发布恢复维护（不新增版本）

服务与 SDK 的运行版本保持上述正式版本。仅受控工具/文档变化时，发行门禁重新核对可信 main 祖先、原生输入、执行配置、平台/工具链和完整成功任务；RPC 的跨仓契约另行核对。未知或生产输入变化恢复相应测试。旧证明保留原生产者身份，不表示新字节已经实测。

npm 部分发布恢复会先验证全部精确版本、摘要、Sigstore 签名及可信来源，主包继续最后处理。网络/registry 传播有期限和次数限制；401/403、内容或来源冲突停止。指定透明日志临时读取失败可仅重排失败任务，同运行最多三次，不改标签或自动升版；正式上传继续使用 GitHub Actions OIDC，不使用本机登录回退。见 [维护与恢复说明](https://github.com/FastTLS/fastls-ffi/blob/main/node/NPM_RELEASE.md)。

服务安装证明归档仅包含摘要、JSON、身份和日志，并区分运行/尝试；官方原归档保留在 Releases。工具维护对未变产物可选择 Linux/Windows 只读验证，实际新发布仍覆盖对应平台。资源机制未变时不重复五分钟、150 轮或小时观察；失败和原始报告仍保留。


## Fetch / RPC / MITM 0.1.2

三个服务固定核心 `v0.1.3-0.20261030152832-0dc4eea0f32e`，在启用地址策略时于拨号前拒绝未指定目标，保持可信启动策略、默认行为及协议限制。旧服务二进制不会自动获得修正。六平台正式归档检查覆盖 RPC 双入口、签名来源与实际策略请求；开发归档改为手动，复用同一 main 提交成功验收后只构建一次正式包。配置与升级见 [Fetch](../ecosystem/fastls-fetch.md)、[RPC](../ecosystem/fastls-rpc.md)和 [MITM](../ecosystem/fastls-mitm.md)。

## Python 0.6.0 / Node 0.15.0

新增显式 H3 与可信 Session 地址策略组合、固定数字目标 UDP 拨号及 `http3_address_policy_v1` 组合能力。ABI/schema 保持兼容，不升级依赖；无策略 H3 和既有 H1/H2 行为保持。见 [契约](../reference/h3-policy.md) 与正式 [Python 发行物](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.6.0) / [Node 发行物](https://github.com/FastTLS/fastls-ffi/releases/tag/node-v0.15.0)。

## Python 0.5.0 / Node 0.14.0

新增完整 Spec 的 H2 首流编号和初始流接收窗口，贯通原生能力、共享转换及显式浏览器候选。见 [H2 配置](../reference/browser-profiles.md) 与 [发行物](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.5.0)。

## Python 0.4.0 / Node 0.13.0

新增 Go 共用的 JA3/H2 到完整 Spec 转换、ABI v1 可选能力、Firefox 159.0 Windows 实测配置更新，以及只读手动版本发现、采集、回放和离线候选。既有 API 保持兼容，已知 H2 流级差异保留，不自动启用或发布配置。参见[完整说明](../reference/browser-profiles.md)。


[Python 0.4.0](https://pypi.org/project/fastls/0.4.0/) · [Node 0.13.0](https://www.npmjs.com/package/@fastls/fastls/v/0.13.0) · [Python assets](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.4.0) · [Node assets](https://github.com/FastTLS/fastls-ffi/releases/tag/node-v0.13.0)

## Python 0.3.0 / Node 0.12.0

2026-10-30 发布。Python 新增 Basic/Bearer 认证、逐请求 Cookie 与原子会话合并；两种 SDK 新增默认关闭的业务重试、显式正文工厂及离线 ProfileBundle/ProfileStore 配置固定/回滚。总时限、取消与正文可重放规则覆盖整个跳转链；ABI v1 和既有默认行为保持兼容。原生来源、模块依赖与未修改服务分别记录。

[Python 0.3.0](https://pypi.org/project/fastls/0.3.0/) · [Node 0.12.0](https://www.npmjs.com/package/@fastls/fastls/v/0.12.0) · [SDK assets](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.3.0) · [Node archives and signatures](https://github.com/FastTLS/fastls-ffi/releases/tag/node-v0.12.0) · [Contract and examples](../reference/reliability.md)

证书/策略拒绝、取消、一次性上传及响应正文读取失败不重试；非幂等方法须显式授权。离线摘要校验完整性，不认证发布者；导入不联网。浏览器 H3 指纹、UDP 代理、Alt-Svc、在线浏览器采集和新增平台继续保留后续，维持既有五个平台。

## Python 0.2.0 / Node 0.11.0

2026-10-29 发布。本次新增可信 Session 地址策略、完整 profile Spec 快照和显式 HTTP/3，接入 C ABI、Python 同步/异步以及 Node Session/fetch。ABI v1 和旧默认请求保持兼容；旧原生库会在发请求前拒绝不支持的新选项。

[Python 0.2.0](https://pypi.org/project/fastls/0.2.0/) · [Node 0.11.0](https://www.npmjs.com/package/@fastls/fastls/v/0.11.0) · [Node 原始包与签名](https://github.com/FastTLS/fastls-ffi/releases/tag/node-v0.11.0) · [正式 SDK 资产](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.2.0) · [能力契约](https://github.com/FastTLS/fastls-ffi/blob/v0.2.0/CAPABILITIES.md)

SDK 核心依赖固定为公开版本 v0.1.3-0.20261029044750-32699153caa1。

H3 限定直连 HTTPS，失败不回退 TCP；不能与代理、地址策略、H1/H2 指纹、请求 Trailer、WebSocket 或 H2 双工组合。浏览器 QUIC 指纹、UDP 代理、自动 Alt-Svc 和通用重试仍是后续范围。服务和未改动组件不重发。

Python 保持五个平台 wheel 和一个 SDK-only sdist；Node 保持主包与五个平台包。npm 使用 GitHub Actions OIDC，PyPI 使用可信发布。来源、摘要、五平台安装与发布后 registry 安装分别核验，不把开发包改名为正式包，也不把历史资源观测当成新字节认证。

## Python 0.1.5 / Node 0.10.2 / 服务 v0.1.1

2026-10-28–29 分批发布。SDK 绑定真实正式模块图，原生库与安装包记录来源提交、模块校验值及许可证摘要。core v0.1.2 和 ftransport v0.1.1 整合连接生命周期、取消及响应契约修复；imitate v0.1.1 为许可证材料修订，profile 保留 v0.1.0。Fetch、RPC、MITM v0.1.1 整合接入/解析边界、统一响应契约及默认关闭的脱敏审计。

[Python 0.1.5](https://pypi.org/project/fastls/0.1.5/) · [Node 0.10.2](https://www.npmjs.com/package/@fastls/fastls/v/0.10.2) · [SDK 正式资产](https://github.com/FastTLS/fastls-ffi/releases/tag/v0.1.5)

Python 保持五个平台 wheel 和一个 SDK-only sdist；Node 保持主包与五个平台包。ABI、语言安装入口和默认配置不变。SDK 地址策略和完整 Spec 接口仍未实现，本次没有新增 H3 或浏览器一致性承诺。原生库按正式标签构建后重新验证，不能将开发包重命名为正式包。

## Python 0.1.4 / Node 0.10.1

Python 0.1.4 和 Node.js 0.10.1 发布于 2026-10-27。Python 提供五个平台的内置动态库 wheel，以及仅含 SDK 的源码包；Node.js 提供主包和五个平台包。

CI 结果、文件摘要和上传方式见 [PyPI 发布记录](https://github.com/FastTLS/fastls-ffi/blob/main/PYPI.md)和 [npm 发布记录](https://github.com/FastTLS/fastls-ffi/blob/main/node/NPM_RELEASE.md)。

Python 新增 aiohttp 风格 `ClientSession`；Node 新增标准 `fetch` / `Session.fetch`。Cookie、默认参数、重定向由各语言 SDK 管理，动态库只承担传输资源与 TLS。

支持 `fastls.request()`、`get()`、`post()`、`put()`、`patch()`、`delete()`、`head()` 和 `options()` 直接发起同步请求，默认完整缓存后关闭临时会话；stream=True 则在关闭响应时释放临时会话。需要复用 Cookie 和连接时使用 Session / AsyncSession。

便捷方法提供完整的 IDE 关键字参数提示，Response 与 Headers 补齐常用类型注解；wheel 和 sdist 包含类型提示文件，支持 Python 3.10+，Cookie 公共后缀校验新增 publicsuffixlist 依赖。详见 [一次性请求](../python/index.md#直接发起请求) 和 [发布说明](https://github.com/FastTLS/fastls-ffi/blob/main/RELEASE_NOTES_0.1.4.md)。

## 升级步骤

阅读对应版本说明，在隔离环境固定新版本，实际创建 Session 并访问受控目标，验证代理、CA、Cookie、流式和取消，再替换部署。清理过期的 FASTLS_LIBRARY 和不匹配原生文件。生产回退应恢复成套包与配置，不只替换一个 DLL。

Go v2 是源码分支/实现代际名称，不是要求在模块路径添加 /v2。默认分支、开发分支、Actions artifact、本地导出、GitHub 预发布和正式 registry 包的状态不同；以实际发布资产、摘要和来源记录为准。

## 来源

[Fastls Releases](https://github.com/FastTLS/fastls/releases) · [SDK Releases](https://github.com/FastTLS/fastls-ffi/releases) · [Python 已发布版本](https://pypi.org/project/fastls/) · [npm](https://www.npmjs.com/package/@fastls/fastls)

RPC v0.3.1 保留请求上下文直到响应发送/统计结束，避免 unary 返回时提前取消；正常审计、较大响应及发送阶段上下文分别验证。Fetch 沿用已发布的 v0.3.0 原始归档。
