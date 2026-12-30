# CI macOS Runner 选择策略

> **状态**：现行｜**最后更新**：2026-12-30
> 适用范围：`OrzMC/OrzMCApp` 的 GitHub Actions（`.github/workflows/ci.yml`、`release-app.yml`、`release-ios.yml`、`publish-docs.yml`）。

## 1. 结论

- **日常 PR / push 的 macOS job 固定到 `macos-15-intel`**（标准 Intel 池，独立于紧缺的 arm64 池，
  且避开 `macos-26-intel` 当前已知的偶发挂死）。`split` 继续跑 `ubuntu-latest`。
- **主架构（Apple Silicon）原生验证不删除**：`ci.yml` 增加每日 `schedule`（18:17 UTC），
  同一套完整 CI 在 `macos-26`（arm64）上重跑；`workflow_dispatch` 也可手动指定
  `runner: macos-26`。
- **`intel` job 保持在 `macos-26`**：它的职责是「在 arm64 上交叉编译 `x86_64`」；改到 Intel 上
  native 编译就失去交叉编译切片验证意义。它只在每日 schedule / `workflow_dispatch` / PR 带
  `intel` label 时跑（不再随每次 main push 自动跑，避免合并 main 时又被 arm64 队列卡住；
  日常 x86_64 切片已由 `macos-15-intel` 原生构建覆盖）。
- **签名/发布**：`release-app.yml` 默认固定主架构 `macos-26`，新增 `runner` 输入可在容量紧张时
  临时切 `macos-15-intel`；新增 universal 断言（必须同时含 `arm64` + `x86_64`，防止换 runner
  后产物丢切片）。`release-ios.yml` 同样增加 `runner` 覆盖输入，默认 `macos-26`。
- **非日常专项**：`publish-docs.yml` 不是 PR 门禁，继续固定在主架构 `macos-26`。

## 2. 为什么这个策略（证据）

1. **官方 GitHub-hosted macOS arm64 池持续容量不足**：`actions/runner-images#15291` 中 GitHub
   staff 确认这是 macOS hosted runner 容量问题，影响 arm64 `macos-15`/`macos-26`，偶发也影响
   `macos-15-intel`；未分配机器时 job 会在 15 分钟后被自动取消，`timeout-minutes` 只从真正
   拿到机器后开始计时，加长它不会增加排队窗口。`actions/runner#4833` 也记录了同类
   “never acquire a runner” 现象。
2. **如何区分资源失败与代码失败**：未分配 runner 被取消的 job 在 Jobs API 中表现为
   `runner_id=0`、`runner_name=""`、`steps=[]`，注解包含
   `The job was not acquired by Runner of type hosted even after multiple attempts`；
   日志里没有任何 checkout/测试步骤。这类失败不是代码问题，不要改产品代码，也不做无限重试。
3. **本组织实测**：`OrzPythonMC` 的每日 Acceptance 中，同一批 macOS 任务里 arm64
   `macos-15` 多次在 15 分钟后以 `steps=[]` 取消（2026-12-18/22/24/29 等），而
   `macos-15-intel` 多数成功；属于上述容量问题，不是验收脚本失败。
4. **`macos-26-intel` 当前不可靠（2026-12-30 实测 + 官方 issue）**：
   - `actions/runner-images#15596`：`macos-26-intel` 偶发 runner 中途停止响应，
     步骤/作业超时都不触发、cancel 不被确认、日志 blob 丢失（该报告窗口 435 个 job 中 7 个卡死，
     而 `macos-15-intel` 2446 个 job 中 0 个）。
   - 本次 PR #186 首次试跑 `macos-26-intel` 时复现：4 个 macOS job 18 秒内全部拿机，但
     `build (generic/platform=iOS Simulator)` 在 Build 步骤超过 45 分钟作业上限后仍未结束，
     手动 cancel 也未被 runner 确认（>2 分钟仍在 in_progress），与 #15596 描述一致。
     `protocol-live` / `build (macOS)` / `ui-smoke` 在该次冷缓存运行中分别以 4m01s / 16m55s /
     28m52s 通过——能跑，但冷缓存慢且存在挂死风险。
   - 因此日常 Intel 池选择 `macos-15-intel`（官方 macOS 15 Intel 镜像自带 Xcode 26.3 与
     iOS 26 模拟器，满足本工程工具链），并保留 `macos-26-intel` 作为 `workflow_dispatch`
     可选项；等 GitHub 修复 #15596 后再评估切回。
5. **OrzMCApp 现状**：最近 40 次 workflow run 中未发现 runner 未分配取消（已有取消均为
   `concurrency` 取消旧 run），但现有 5 个 macOS job 全部跑 `macos-26`（arm64 池），
   在容量高峰期会直接暴露在上述风险下。2026-12-30 手动 `workflow_dispatch`（指定
   `runner=macos-26`）实测：6 个 macOS job 全部成功，但拿机分散在 0 / 5 / 12 / 18 分钟
   （部分已逼近 15 分钟取消线），说明 arm64 池排队确实存在。

## 3. 工具链与架构约束

- App GUI 工程最低 macOS **14.0**；SwiftPM 逻辑层最低 macOS **13.0**；发布包要求
  **Universal（`x86_64` + `arm64`）**（见父仓库 `docs/platform-support.md`）。
- 工程使用 Swift tools 6.0 + Xcode **26.3**；`macos-15-intel` 镜像已安装
  `/Applications/Xcode_26.3.app` 与 iOS 26 模拟器（官方 `actions/runner-images` 的
  macOS 15 Intel 镜像清单），能运行现有 macOS/iOS 构建、单测与 UI smoke。
- 项目没有仅 arm64 可用的运行时依赖/原生测试；Intel 切片是正式发布包的一部分，
  在 Intel runner 上原生跑单测/构建是有效验证。主架构 arm64 的原生运行验证由夜间
  `macos-26` 完整回归保留。

## 4. Runner 标签、弃用与风险

- 官方标准（public repo 免费）标签：
  - `macos-26` / `macos-latest` = macOS 26 **arm64**（3 vCPU M1 / 7 GB）
  - `macos-26-intel` = macOS 26 **x86_64**（4 vCPU / 14 GB，独立 Intel 池）
  - `macos-15` = macOS 15 arm64；`macos-15-intel` = macOS 15 **x86_64**（独立 Intel 池）
- **弃用时间**：`macos-15` 系列将于 **2027-08-02 开始弃用、2027-11-29 完全停止支持**
  （`actions/runner-images#15456`）。当前（2026-12）仍处于支持期，不是「已进入弃用倒计时」；
  用它作为日常主力有明确兼容性理由（避开 #15596 的 `macos-26-intel` 挂死）。
- **复核触发点**：到达 2027 年进入弃用倒计时前，或 `actions/runner-images#15596` 修复/关闭后，
  重新评估切到 `macos-26-intel`（只改 `ci.yml` 的默认 runner 常量，并同步本文件与
  `docs/iteration-flow.md`）。所有 macOS 标签都显式写版本，不依赖 `macos-latest`。

## 5. 工作流 → Runner 对照（改后）

| 工作流 / job | 触发 | Runner | 理由 |
|---|---|---|---|
| `ci.yml` → `split` | PR / push / schedule / dispatch | `ubuntu-latest` | 纯静态检查，秒级 |
| `ci.yml` → `protocol-live` | 同上 | 日常 `macos-15-intel`；schedule `macos-26` | 真 socket 测试，跨架构等价的 Swift 单测；夜间补主架构原生运行 |
| `ci.yml` → `build (macOS)` / `build (iOS Simulator)` | 同上 | 日常 `macos-15-intel`；schedule `macos-26` | 日常独立 Intel 池不排队；夜间在 arm64 上完整重跑两平台构建与单测 |
| `ci.yml` → `ui-smoke` | 同上 | 日常 `macos-15-intel`；schedule `macos-26` | 模拟器 UI 冒烟；夜间保留主架构原生模拟器回归 |
| `ci.yml` → `dependency-drift` | push main / schedule / dispatch | 日常 `macos-15-intel`；schedule `macos-26` | 依赖解析漂移检查，非 PR 阻断 |
| `ci.yml` → `intel` | schedule / dispatch / PR 带 `intel` label | `macos-26`（始终 arm64） | 验证 arm64 上交叉编译 `x86_64` 切片（不随 main push 抢占 arm64） |
| `release-app.yml` → `app` | `workflow_dispatch` | 默认 `macos-26`，可选 `macos-15-intel` | 签名/公证默认主架构产物一致；容量紧张时人工切换，产物强制 universal 断言 |
| `release-ios.yml` → `archive` | `workflow_dispatch` | 默认 `macos-26`，可选 `macos-15-intel` | 归档默认主架构；可手动切换 |
| `publish-docs.yml` → `docs` | main §DocC push / `workflow_dispatch` | `macos-26` | 非日常门禁，不抢占日常资源；固定主架构版本标签 |

所有 job 名称保持不变；未修改分支保护的 required check（当前为 `split`）。
`ci.yml` 的 `workflow_dispatch` 增加 `runner` 输入（留空 = `macos-15-intel`，可填
`macos-26` / `macos-26-intel`），便于手动探针或容量应急。

## 6. 超时设置

- 日常 macOS job 超时按 Intel 冷缓存 + 挂死兜底留有余量：`protocol-live` 30 分钟、
  `build` 60 分钟、`ui-smoke` 60 分钟、`dependency-drift` 40 分钟、`intel` 45 分钟。
  （`timeout-minutes` 不改变排队取消窗口，只覆盖拿到机器后的执行时间。）
- 缓存 key 已带 `runner.arch`，避免 Intel PR 与 arm64 夜间回归互相恢复不兼容的
  DerivedData / ModuleCache；main 首次 Intel 运行会落盘 Intel 缓存，后续 PR 复用。
- 若 Intel 上某 job 接近超时，先按 §8 回退或临时提高超时，不降低测试内容。

## 7. 验证记录

- 2026-12-30 PR #186：
  - 日常 `macos-26-intel` 首次试跑：`split`/`protocol-live`/`build (macOS)`/`ui-smoke` 通过
    （UI smoke 28m52s），但 `build (iOS Simulator)` 挂死超过 45 分钟上限且 cancel 未被确认
    → 判定为 runner 故障（#15596），随后把日常默认切到 `macos-15-intel` 重跑。
  - 手动 `workflow_dispatch`（`runner=macos-26`，run `52681747613`）：全部 7 个 job 通过
    （UI smoke 18m16s、iOS build 4m27s、macOS build 6m48s、protocol-live 1m31s），
    验证夜间/主架构路径与 `runner` 输入生效。
  - `macos-15-intel` 正式验证结果记录在 PR 描述与 `HANDOFF.md` 会话日志。

## 8. 回退方案

1. **单次应急**：手动触发 `ci.yml` 时把 `runner` 填成 `macos-26`；发布工作流把 `runner`
   选回 `macos-26`（发布默认本来就是它）。
2. **整体回退**：把 `ci.yml` 中日常 `runs-on` 表达式改回 `macos-26`，删除 `schedule`
   块（或保留夜间回归但仅让它跑 `macos-26`），提交一个 revert PR 即可；无需改分支保护、
   不改 job 名、不影响任何密钥/产物格式。
3. **如果 Intel 池本身出现问题**：临时通过 `workflow_dispatch` 的 `runner` 输入切回
   `macos-26`；连续失败需按 `steps=[]`/注解区分「未分配取消」与真实失败，前者重跑（有限次）
   或切池，后者按代码失败处理。
4. **夜间主架构回归失败**：先看 runner 是否 `steps=[]`（容量问题）；确认是真实测试失败时
   不跳过、不放宽断言，按正常 bug 流程修。
