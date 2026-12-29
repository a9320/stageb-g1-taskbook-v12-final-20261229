# 外部 Docker 试跑 · 阶段 B · **G1 专用环境建置与隔离验证任务书**（**v1.2 FINAL · 已冻结**；按 GPT建议72 完成 R1 固定指纹与 C1 边界补充；不构成执行授权）· 2026-12-29

> **状态：v1.2 FINAL · 已冻结（仅文档；不构成执行授权；未做任何环境操作）**。依据：GPT建议68、69、70、71、72；**GPT 确认（PASS_PENDING_ONE_CLERICAL_FIX：R1 固定指纹 PASS、R2 PASS、R3 PASS、R4 PASS、C1 边界 PASS；§七 版本状态文字修正后确认冻结为 v1.2 FINAL）**；12-27 G1-A 有限阶段终验归档（`G1-A-终验归档-20261227.zip`，106 内容文件 / 1,125,246 B / sha256 `1ee827e1…454e`）；R-6 复算 35/35 PASS（PASS_WITH_DISCLOSED_SCOPE_BOUNDARIES）。
> **基线状态（2026-12-29）**：D1-1500 PASS 已收口；R-6 PASS；**E-6 OPEN**（`EnableDockerAI=true` 保留，不改设置、不启动 Docker Desktop）；E-5 OPEN；1b NOT AUTHORIZED；G2 未开始；P2-3 因 H6 quarantine 异常路径整改待终验（与本任务书为两条独立工作线）。

## 一、G1 目标与非目标

- **目标**：建立专用、可隔离、可监控、可停止的 Docker Engine 试验环境（专用 WSL 发行版 + 专用目录 + 出口控制 + 预算监控 + 看门狗/独立监督），并产出可复算证据。
- **非目标**：不开始题目拉取；不拉取/构建题目镜像；不启动题目容器；不运行 Agent；不调用真实模型；不进入 G2 或 1b；不销毁发行版（销毁需单独人工二次确认 + 单独授权）。

## 二、G1 范围（G1-A ～ G1-E）

### G1-A 宿主机准备（历史证据引用 + 当前动态状态重新采集；P1）

**A. 历史证据直接引用（不重做、不覆盖、不复制进新目录）**
- 引用 12-27 G1-A 终验归档：`G1-A-终验归档-20261227.zip`（193,106 B / sha256 `1ee827e13adbb04ba7200bdfce4efede254542cb536e3bc5534b8fb0a1a6454e`；106 内容文件 / 1,125,246 B；`MANIFEST.md` 2,270 B / sha256 `fd7ce43e4a234c139d03c38636d181566d0785f74d009245cf6e21757b9512e6`；`MANIFEST.sha256` 11,201 B / sha256 `94edaeff83cce5c74eecad167293350ed999d7bb7ae6a00900f15518dc3bc1e9`）；R-6 已接受其完整性复算（35/35 PASS）。
- 不重新制作旧归档、不覆盖旧文件、不重新执行已完成的历史采集；不把历史归档复制进新证据目录（只记录其归档身份与 SHA-256）。

**B. 当前动态状态必须重新采集（以本轮执行时实际状态为准）**
- C/E/F 盘可用空间；`E:\bench-pilot-20261227\` 当前 ACL；Docker / WSL 当前状态；防火墙规则快照（条数 + hash）；WSL 发行版清单；相关进程清单（只读）。
- 不触碰日常 `Ubuntu-24.04` 和 `docker-desktop`；**不启动 Docker Desktop**；不改任何设置。

**C. 历史与当前证据关系登记**
- 产出 `prior_g1a_reference.json`（或同名 .md）：历史归档 SHA-256、历史 MANIFEST SHA-256、本轮是否引用、本轮重新采集了哪些动态状态、未重新采集的历史项目及其原因。
- 产出 G1-A 只读基线证据；任何无法读取/无法确认的项如实记录（不得以空值当 0）。

**D. 旧目录 `E:\bench-pilot-20261227\` 现有 10 个旧文件**
- 记录准确文件名、大小、SHA-256、NTFS 实际分配空间、G1 开始前是否存在；G1 完成后重新核对哈希；不覆盖、不删除、不移动、不擅自修改；旧 10 文件计入 20GB 预算总量（见 G1-E）。

### G1-B 专用 WSL 发行版（固定信任锚；R1）

- **官方来源两层验证**（不只 HTTPS + SHA256）：
  1. **校验清单真实性（固定信任锚）**：
     - 下载 `SHA256SUMS` 与 `SHA256SUMS.gpg`（`https://cloud-images.ubuntu.com/wsl/releases/24.04/current/`）。
     - **记录用于验签的完整密钥指纹**；该指纹必须通过**独立可信的 Ubuntu 官方渠道**核验（不能仅凭与 `SHA256SUMS.gpg` 同源下载的公钥就认定可信；需记录核验来源 URL/文档/时间）。
     - **验签时指定已核验的密钥**；**不接受**未知密钥、指纹不符、密钥来源不明或签名验证失败。
     - 记录密钥指纹、签名验证结果、工具版本。
  2. **校验 rootfs 内容**：从官方 HTTPS 地址下载 `ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz`；对照**经过签名验证的** `SHA256SUMS`；计算本地 SHA-256；校验文件大小（12-27 记录期望 sha256 `2a790896740b14d637dbdc583cce1ba081ac53b9e9cdb46dc09a2f73abbd9934`、356,736,729 B，执行时以签名验证后的 `SHA256SUMS` 为准）；任一不匹配立即停止。
  - 信任链：**可信密钥 → 签名清单 → rootfs 哈希**。
- **固定信任锚（冻结，GPT建议72 R1）**：
  - 预期签名密钥完整指纹：**`D2EB 4462 6FDD C30B 513D 5BB7 1A5D 6C4C 7DB8 7C81`**（40 位十六进制：`D2EB44626FDDC30B513D5BB71A5D6C4C7DB87C81`；UID：`UEC Image Automatic Signing Key <cdimage@ubuntu.com>`）。
  - 独立可信 Ubuntu 官方核验来源 URL：`https://documentation.ubuntu.com/public-images/public-images-how-to/verify-image-checksum/`（该页明确写明 `D2EB44626FDDC30B513D5BB71A5D6C4C7DB87C81` 为 Ubuntu 使用的签名密钥公钥 ID，并给出完整指纹）。
  - 核验日期：**2026-12-29**（ZCode 只读核验：官方文档指纹 + 实际 `SHA256SUMS.gpg` 签名者指纹一致；`gpg --verify` 结果为 Good signature，见 §十 附件 A）。
  - **执行时必须确认 `SHA256SUMS.gpg` 的实际签名密钥与该指纹完全一致**；不得在执行现场自行选择或替换信任锚；如签名密钥发生轮换或不匹配 → 立即停止，重新审查并取得授权。
- **宿主机网络**：保持当前 Windows 防火墙配置；**不临时启用 Public Profile**；不为本次下载新增宽泛的程序级规则；不改变已有防火墙策略；若当前网络策略不允许访问官方 HTTPS 源 → 停止并单独审查最小必要网络变更（不自行改动）。
- 记录下载时间、DNS 解析、TLS 证书主机名、实际字节数；保存到 `E:\bench-pilot-20261227\rootfs\`。
- 导入专用发行版 `bench-pilot-disposable`（`wsl --import bench-pilot-disposable E:\bench-pilot-20261227\wsl <rootfs.tar>`）；**导入过程不联网**；记录 `wsl -l -v` 前后、导入目录、注册信息；不触碰其他发行版。
- 导入后先完成基础环境检查（OS 版本、内核、磁盘、systemd/cgroup v2 是否可用、网络初始状态）；检查完成前不做网络/安装操作。

### G1-C 网络出口控制（分阶段；R2）

**G1-C1 最小 allowlist 隔离验证（真实代理出口测试）**
- 仅允许完成隔离验证所必需的目标。**C1 固定一个专门用于隔离测试的外部 HTTPS 测试目标**（非 Docker / Ubuntu 安装源；**在任务书中明确固定，不得执行时临时挑选**）：
  - 测试目标：`https://httpbin.org/anything`（主机名 `httpbin.org`，HTTPS 443；目标侧返回请求回显 JSON 作为「请求确实到达目标」的目标侧记录）。
  - 该目标列入 C1 固定目标清单（精确主机名白名单），随 G1 授权一并批准。
- 完成测试：
  - **正向**：从专用 WSL **通过代理**访问该固定外部 HTTPS 目标，验证请求确实到达目标（代理日志 + 目标侧回显响应 + DNS/TLS/访问结果）。
  - **负向**：对同一目标绕过代理进行 IPv4、IPv6 直连测试，必须失败。
  - **fail-closed**：代理失效时，对同一目标的访问必须失败（无直接回退）。
- 记录：代理日志、目标侧响应证据、DNS、TLS、时间、访问结果、规则全文。
- **边界（GPT建议72）**：
  - **固定精确主机名**：只允许 `httpbin.org`（HTTPS 443）；不自动允许 `www.httpbin.org` 或其他子域名；如发生重定向到清单外主机名 → **停止，不跟随**。
  - **最小化 GET 请求**：只发起无请求体的 GET；不发送 Cookie、Authorization、内部文件内容或其他敏感信息。
  - **低频与限流**：httpbin `/anything` 约每秒 2 次请求限制；测试请求按低频顺序执行；遇到 HTTP 429、服务不可用或响应异常时，该次测试记为 **INCONCLUSIVE / NOT VERIFIED**，不得解释为网络隔离成功，也不得通过增加请求频率反复尝试。
  - **证据表述**：保存目标服务返回的请求回显响应作为**目标端响应证据**（与代理日志、DNS、TLS 和客户端访问结果交叉核对）；该响应**不等同于** httpbin 服务端独立审计日志。
- 通过后才进入 G1-C2。

**G1-C2 安装源扩展与重新验证（固定精确主机名白名单）**
- 仅添加任务书预先列明的固定目标清单（**精确主机名白名单，不是域名后缀白名单**；每个域名记录用途、协议、端口、解析结果）：

| 主机名（精确） | 用途 | 协议/端口 |
|---|---|---|
| `download.docker.com` | Docker 官方 APT 源与 GPG key | HTTPS 443 |
| `archive.ubuntu.com` | Ubuntu 官方软件包源（依赖） | HTTP 80 / HTTPS 443（优先 HTTPS） |
| `security.ubuntu.com` | Ubuntu 官方安全更新源 | HTTP 80 / HTTPS 443（优先 HTTPS） |

- 精确主机名规则示例：`download.docker.com` 获准 ≠ `cdn.docker.com` 自动获准 ≠ `*.docker.com` 获准；`archive.ubuntu.com` 获准 ≠ 其他 Ubuntu 镜像站自动获准。
- **DNS 解析到 CDN IP 本身不等于新增域名**：区分 DNS 解析结果与实际 HTTP/TLS 访问主机名；若实际访问主机名仍是清单内精确主机名且代理能验证 SNI/Host 与目标策略，可以继续；若实际请求重定向/跳转到清单外主机名，则**停止**。
- 实际依赖出现额外域名（CDN 跳转、APT 源重定向、GPG key/软件包从其他主机下载、新的 Docker 子域、Ubuntu 依赖需要其他官方主机）→ **停止并申请变更**；不得因「看起来也是官方」自动扩展 allowlist。
- 仅添加上表目标；**执行时不得自行增加新域名**；超出清单必须停止并申请变更（授权边界：用户可在一次 G1 授权中批准本固定清单）。
- 重跑完整正向和负向测试（含 C1 固定外部 HTTPS 测试目标的正向/负向/fail-closed）；通过后才允许进入 G1-D。

### G1-D Docker Engine（安装后隔离复验 + 禁止安装脚本自动启动；P4、P5、R3）

- 仅在专用发行版中安装 Docker Engine；**仅访问已批准的官方源**；不允许 apt 自动访问未登记的第三方镜像；遇到额外依赖域名 → **停止**，不自动扩展 allowlist。
- **安装过程不得意外启动 dockerd（R3）**：
  - 安装前设置并**验证**阻止安装脚本自动启动服务的机制（如 `policy-rc.d` 返回 101、或安装前 mask `docker.service`/`docker.socket` 等；具体机制在实施记录中写明并验证生效）。
  - 安装过程中确认 **dockerd 没有被自动启动**（进程检查、socket 不存在、`systemctl is-active` 检查）。
  - **如果无法证明自动启动已被阻止 → 停止安装**。
  - **只有在预算监控、看门狗和出口控制均已就绪后**，才允许执行**明确记录的启动命令**。
  - 启动后立即核验进程身份、socket、监听端口和网络规则。
  - 原则：**「安装 Docker Engine」≠「允许安装脚本自行启动 Docker Engine」**；启动动作留给明确授权的执行步骤。
- 记录：源地址、GPG key、包版本与校验信息。
- **安装前**保存完整网络规则快照（iptables、ip6tables、路由、DNS、监听端口、代理配置）；**安装后**重新采集同样内容，并**重跑 G1-C 的正向、负向测试**；验证 Docker daemon 没有创建意外的 TCP 监听或改变出口策略；**安装前后规则差异必须可解释；无法解释的差异不得直接接受（停止并上报）**。
- 启动并核验：`docker version` / `docker info` 正常；dockerd 仅 Unix socket `/var/run/docker.sock`；无 TCP 监听；无 Windows npipe 暴露；socket 不与宿主机或其他 WSL 发行版共享；Docker context 指向专用发行版内部 Engine；不把用户加 `docker` 组当权限解决。
- **明确禁止**：不设置任何容器自动重启策略；不启用 Docker socket 的 TCP 暴露；不允许 Docker Engine 在非授权情况下自动启动；**G1 完成后按任务书定义的停止流程停止 dockerd**；不允许通过 Windows Docker Desktop 或其他 WSL 发行版访问这个 Engine。
- **实施回执必须明确记录（GPT建议72 R3 细节）**：① 实际采用了哪一种阻止自动启动的机制；② 安装前如何验证机制生效；③ APT 安装过程中是否有服务启动尝试；④ 安装后 `docker.service`、`docker.socket`、`dockerd` 进程及 socket 的实际状态。**不能只记录「创建了 policy-rc.d 文件」就判定成功；必须证明安装脚本没有启动 dockerd。**
- **不启动 Docker Desktop**；不拉取/构建镜像；不启动任何容器。

### G1-E 监控与停止机制（20GB 硬上限 + 18GB 预警 + 操作前余量检查；P6、P7、R4）

**20GB 预算监控**
- **硬上限 = 20,000,000,000 B（十进制，非 GiB）**；**预警阈值 = 18,000,000,000 B**（保护阈值，不是把上限改成 18GB）；计量口径 = NTFS 实际分配空间；主指标 = `E:\bench-pilot-20261227\` 下**所有专用文件的实际分配空间总和**；采样间隔 5 秒。
- 统计范围包括：rootfs 压缩包；WSL 发行版 VHDX；Docker 数据目录；安装包及缓存；日志和运行时文件；其他由 G1 创建的文件；**旧有 10 个文件也计入总预算**。
- VHDX 同时记录逻辑大小与 NTFS 实际分配大小，**不得把二者相加**；Linux `df` 与 Docker 自身逻辑统计仅作辅助数据，**不得重复加入物理占用总量**。
- **预警阈值 18,000,000,000 B**：触及 → 停止新增非必要数据、禁止启动高增长操作。
- **绝对硬上限 20,000,000,000 B**：超过 → 立即进入停止流程；**预算触发后不允许通过清理日志或缓存来自动恢复执行**。
- **操作前预算余量检查**：每个可能产生大量数据的操作，执行前先检查预算余量；**无法估算最大增长量的操作不得启动**。
- 预算监控器必须能够识别新增文件；不能读取分配空间时**不得用逻辑文件大小替代**；不能可靠计算时 → `BUDGET_MONITOR_FAILED`。
- 监控器检测到异常增长或采样中断时 → **立即进入停止流程**；**不能保证实际占用不越过硬上限时，不得把 5 秒采样描述为绝对硬限制**。
- 预算监控器失效（PID + 进程身份/启动时间 + 最新采样时间戳检查）→ `BUDGET_MONITOR_FAILED`，禁止新操作，尝试停止并记录，无法证明停止 → 停后续并上报。

**看门狗（300s）**
- 单调时钟；Docker 命令自身超时；PID + 启动时间 + `/proc/<pid>/exe` + `/proc/<pid>/cmdline` 与启动记录比对；僵尸 `Z` 视为失效；`WATCHDOG_FAILED` / `STOP_FAILED`。

**独立监督者 + 自身失效保护**
- 长操作放入独立 cgroup v2 / systemd transient scope（`RuntimeMaxSec` 硬期限 + `KillMode=control-group`）；实测 systemd/cgroup v2 启用、`RuntimeMaxSec` 真正生效、scope 覆盖全部子进程；第二层守护 S2 监测 S1；S1 失效 → S2 终止操作 scope；S2 也失效仍有 OS 硬期限；无法建立可验证 OS 保护 → `BLOCKED_ENV`。

**故障注入成功判据（P7）**
- 故障注入不只是观察报错，还必须证明：① 剩余监督层检测到故障；② 被监督的操作进程及其子进程被停止；③ 后续操作确实被阻断；④ 停止结果有独立证据；⑤ 无法证明停止时，系统进入 `BLOCKED_ENV`，不继续执行。
- 故障注入项：人为终止预算监控器 + 模拟停止失败；人为终止看门狗；杀 S1 / 模拟 S2 失效 / 主流程挂起或终止。
- **注入对象仅普通长操作进程，不涉及真实 Docker 容器**（G1/G3 边界，GPT建议41）。

## 三、G1 验收出口

| # | 验收项 | 判定 |
|---|---|---|
| 1 | 隔离有效（含 C1 真实代理出口测试 + 负向测试全部通过，直接外联不可绕过；**安装 Docker Engine 后已重新验证**） | PASS/FAIL |
| 2 | 预算监控可用（20,000,000,000 B 硬上限 + 18,000,000,000 B 预警 + 操作前余量检查 + NTFS 实际分配空间完整计量范围可可靠计算） | PASS/FAIL |
| 3 | 看门狗可用（含故障注入成功判据 ①–⑤） | PASS/FAIL |
| 4 | Docker Engine 可在专用环境运行（安装期未自动启动、显式启动；socket/TCP/npipe/边界核验；无自动启动/无 TCP 暴露/无重启策略；G1 完成按流程停止 dockerd） | PASS/FAIL |
| 5 | 没有触碰日常 WSL 和 Docker Desktop | PASS/FAIL |
| 6 | 原始证据完整、可复算（MANIFEST + SHA-256 + 原始输出；新目录未覆盖旧目录） | PASS/FAIL |

未通过/无法证明项如实标 NOT VERIFIED 或 BLOCKED_ENV；**不得降标准、不得扩 allowlist 碰运气**。

## 四、G1 授权文本必须写清楚的边界

| 允许范围 | 明确禁止 |
|---|---|
| 官方 rootfs 下载（含 SHA256SUMS.gpg 验签 + 独立核验指纹） | 拉取题目镜像或题目数据 |
| 专用 WSL 导入 | 启动 Docker Desktop |
| 专用发行版网络隔离配置（G1-C1 固定外部 HTTPS 测试目标 + G1-C2 固定三域名精确主机名清单） | 触碰日常 Ubuntu-24.04 / docker-desktop |
| 安装专用 Docker Engine（仅已批准官方源；安装期禁止自动启动） | 构建题目镜像 |
| 预算监控、看门狗部署和验证（20GB 硬上限 + 18GB 预警） | 启动题目容器 |
| 专用环境隔离验证（含安装后复验） | 运行 Agent 或真实模型 |
| G1 证据封存 | 进入 G2 或 1b |

## 五、G1 停止条件

1. rootfs 无法取得官方 SHA-256 或 `SHA256SUMS.gpg` 验签失败/密钥指纹无法独立核验/指纹不符 → 停止。
2. 出口控制不能通过负向测试或 C1 真实代理出口测试 → 停止。
3. 安装 Docker Engine 后隔离复验失败或出现无法解释的网络规则差异 → 停止。
4. 安装过程中 dockerd 被自动启动或无法证明自动启动已被阻止 → 停止。
5. 无法证明 Docker socket 不与宿主机或其他 WSL 发行版共享 → 停止。
6. 预算监控无法可靠计算物理占用 → 停止。
7. 看门狗失效或无法停止（故障注入判据 ①–⑤ 任一不满足） → 停止。
8. 出现未经授权的网络目标、镜像或容器，或 apt 依赖/重定向超出 G1-C2 精确主机名清单 → 停止并保留证据。
9. 任何无法证明安全停止的情况 → 停止后续操作并上报。

## 六、证据与封存（P8）

- 新证据目录：`ic27-tmp/g1-20261229/`，结构：

```
ic27-tmp/g1-20261229/
├── 00-baseline/
├── 01-rootfs/
├── 02-wsl-import/
├── 03-network-isolation/
├── 04-docker-engine/
├── 05-budget-watchdog/
├── 06-fault-injection/
├── scripts/
├── reports/
└── MANIFEST.sha256
```

- **目录已存在时不允许直接覆盖**；若之前有未完成同名目录，先核验其内容和身份，必要时创建新的 run-id 子目录。
- 旧目录 `E:\bench-pilot-20261227\` 10 个旧文件：保留；记录准确文件名、大小、SHA-256、NTFS 实际分配空间、G1 开始前是否存在；G1 完成后重新核对哈希；不覆盖、不删除、不移动、不擅自修改。
- 历史归档不复制进新目录（只记录归档身份 + SHA-256）；G1 报告 + `MANIFEST.sha256`（逐文件 SHA-256/字节）+ companion + 归档 zip；可复算。
- G1 完成后**停止**，等 ZCode/GPT 验收及用户对 G2 的单独授权；不自动进入 G2/G3/1b。

## 七、授权声明

- 本文件为 G1 任务书 v1.2 FINAL，已完成文档审查与冻结，**不构成执行授权**；G1 执行授权只覆盖 G1，不覆盖 G2，更不覆盖 1b；拉取授权 ≠ 构建授权 ≠ 启动容器/运行 Agent 授权。
- 授权文本待 GPT 复核通过后另行起草，由用户明确批准。

## 八、v1.1 → v1.2 修订对照（GPT建议71 R1–R4）

| 编号 | 位置 | 修订内容 | 落实 |
|---|---|---|---|
| R1 | G1-B | 固定 Ubuntu 官方签名密钥指纹：独立可信渠道核验、记录完整指纹、验签指定已核验密钥、拒绝未知/不符/来源不明/验签失败 | §二 G1-B |
| R2 | G1-C1 | 正向测试改为受控外部 HTTPS 代理出口测试（固定目标 `https://httpbin.org/anything`，非安装源；正向/直连负向/fail-closed + 代理日志/目标侧记录/DNS/TLS） | §二 G1-C1 |
| R3 | G1-D | 安装期阻止 APT 安装脚本自动启动 dockerd（安装前设置并验证机制、安装中确认未启动、无法证明则停止；监控/看门狗/出口控制就绪后才显式启动；启动后立即核验） | §二 G1-D |
| R4 | G1-E | 增加 18,000,000,000 B 预警阈值、操作前预算余量检查、无法估算最大增长量不得启动、异常增长/采样中断立即停止、5 秒采样非绝对硬限制 | §二 G1-E |
| 补充 | G1-C2 | 固定清单解释为精确主机名白名单（非后缀）；DNS CDN IP ≠ 新域名；实际 HTTP/TLS 主机名或重定向到清单外 → 停止 | §二 G1-C2 |
| 最终 R1 | G1-B | 固定签名密钥完整指纹 `D2EB4462…7C81` + 独立官方核验来源 URL + 核验日期 2026-12-29；执行时实际签名密钥必须完全一致，不得现场选择/替换，轮换或不匹配 → 停止重审 | §二 G1-B + §十 附件 A |
| 最终 C1 | G1-C1 | 固定精确主机名 `httpbin.org`（不含 www/子域、重定向不跟随）；最小化无请求体 GET；低频请求、429/异常记 INCONCLUSIVE/NOT VERIFIED；回显响应为目标端响应证据（非独立服务端日志） | §二 G1-C1 |
| 最终 R3 | G1-D | 实施回执必须记录：实际机制、安装前验证、安装过程有无启动尝试、安装后服务/进程/socket 实际状态；不能只记创建 policy-rc.d | §二 G1-D |

## 九、冻结确认记录

- GPT 复核 v1.2 FINAL：R1 固定指纹 **PASS**、R2 外部代理测试目标 **PASS**、R3 安装期禁止自动启动 **PASS**、R4 预算安全余量 **PASS**、C1 边界补充 **PASS**；唯一需修正为 §七 版本状态文字（原「草案 v1.2」→「G1 任务书 v1.2 FINAL，已完成文档审查与冻结」）。
- ZCode 已按上述修正 §七 第一条并同步标题/状态为「已冻结」；GPT 确认：修正后可冻结为 **G1 任务书 v1.2 FINAL**（不需要 v1.3，不重新审查整个任务书，不再补 R1–R4 证据）。
- 冻结后边界不变：**G1 执行 NOT AUTHORIZED**（等待用户另行明确授权）；G2、1b 未授权；题目镜像/容器/Agent/真实模型不在 G1 授权范围；不启动 Docker Desktop、不修改 `EnableDockerAI`、不触碰日常 WSL。

---

## 十、附件 A · 固定签名密钥指纹核验记录（冻结）

| 项 | 值 |
|---|---|
| 预期签名密钥完整指纹 | `D2EB 4462 6FDD C30B 513D 5BB7 1A5D 6C4C 7DB8 7C81`（`D2EB44626FDDC30B513D5BB71A5D6C4C7DB87C81`） |
| UID | `UEC Image Automatic Signing Key <cdimage@ubuntu.com>` |
| 独立可信官方核验来源 | `https://documentation.ubuntu.com/public-images/public-images-how-to/verify-image-checksum/`（Ubuntu Public Images 文档；写明该公钥 ID 为 Ubuntu 使用的签名密钥并给出完整指纹） |
| 核验日期 | 2026-12-29 |
| 实际对象（只读抓取） | `https://cloud-images.ubuntu.com/wsl/releases/24.04/current/SHA256SUMS`（642 B / sha256 `337176fdeda3dbbf7bd36146894c03670d5ed8cffc2bd804f39d4c4ace0d424f`）与 `SHA256SUMS.gpg`（833 B / sha256 `c0deb277ccda24b8fcc2d36bf9d9530c0aed7138f30375dc45b6539a6aa6799b`） |
| 实际签名者指纹 | `D2EB44626FDDC30B513D5BB71A5D6C4C7DB87C81`（与预期完全一致） |
| 验签结果 | `gpg --verify SHA256SUMS.gpg SHA256SUMS` → Good signature from "UEC Image Automatic Signing Key <cdimage@ubuntu.com>"（GnuPG 2.4.9；公钥取自 keyserver.ubuntu.com，指纹与官方文档一致） |
| 执行时规则 | 执行时必须确认 `SHA256SUMS.gpg` 实际签名密钥与该指纹完全一致；不得现场选择/替换信任锚；签名密钥轮换或不匹配 → 立即停止，重新审查并取得授权 |

---

*ZCode 主会话，2026-12-29；G1 任务书 v1.2 FINAL · 已冻结（GPT 确认；不构成执行授权）。*
