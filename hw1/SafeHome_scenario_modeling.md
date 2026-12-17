# SafeHome 场景建模：LLM 生成 vs. 教材模型（§9.2）

> 课程作业 hw1 ｜ 对应 Pressman《软件工程：实践者的研究方法》第 9 章 §9.2；课件 Chapter 09 第 28–29 页练习。
>
> 任务：把 SafeHome 叙述（§9.2）交给 LLM，生成用例清单与活动图，再与教材图 9.4 / 9.5 / 9.6 对比，回答"它漏掉了什么"。

---

## 摘要

LLM 初稿能把"登录 → 选 surveillance → 选摄像头 → 看画面"这条主成功路径画通，但相对教材模型漏掉了三类东西：

1. **隐式参与者**：`Cameras`（系统参与者）、`System administrator`（次要参与者），以及它们在交互中的职责；
2. **边界与终止**：无效密码的重试上限、退出功能、切换摄像头后的回环；
3. **领域不变量与职责分配**：1 帧/秒、窗口按 camera ID 标注、`Interface` 与 `Camera` 两条泳道的职责。

更根本的漏项是**系统上下文**：教材把这个用例放回 SafeHome 的主功能菜单和完整用例图里；LLM 把叙述这一"切片"当成了系统全貌。

一句话：**AI 会画流程，但不会自动补"谁还参与、哪里会失败、什么必须永远成立"。**

---

## 1. 输入：§9.2 的 SafeHome 叙述

> 说明：课件只给了练习，没有附 9.2 叙述正文。下面按教材 §9.2.1 "Initial use case: display camera views" 重建；英文为教材措辞，中文为对照翻译。

**Use case: display camera views ｜ Actor: homeowner**

> If I'm at a remote location, I can use any PC with appropriate browser software to log on to the SafeHome Web site. I enter my user ID and two levels of passwords and, once I'm validated, I have access to all the functionality. To access a specific camera view, I select "surveillance" and then "pick a camera". The floor plan of the house is displayed. I then select the camera that I'm interested in. Alternatively, I can look at thumbnail snapshots from all cameras simultaneously by selecting "all cameras" as my viewing choice. Once I choose a camera, I select "view" and a one-frame-per-second view appears in a viewing window that is identified by the camera ID. If I want to switch cameras, I select "pick a camera" and the original viewing window disappears and the floor plan of the house is displayed again.

中文要点：

- 远程、任意 PC + 浏览器 → 访问 SafeHome Web 站点；
- 身份验证：user ID + 两级密码；
- 通过验证后进入"主功能"菜单，再选 surveillance；
- 选摄像头有两条路径：房屋平面图上点图标 / 选 "all cameras" 看全部缩略图；
- 画面：**1 帧/秒**，窗口以 **camera ID** 标识；
- 换摄像头：选 "pick a camera" → 原窗口消失 → 回到平面图。

### 1.1 叙述里已经埋着、但容易被忽略的建模信息

| 叙述措辞 | 它其实是一条需求 |
|---|---|
| two levels of passwords | 两级认证，属于安全性需求（正式用例：两个各至少 8 位的密码） |
| all functionality / major function buttons | 这是一个多主功能系统，本用例只是其中一个入口 |
| "all cameras" → thumbnail snapshots | 备选流：批量缩略图查看 |
| one frame per second | 性能/非功能约束，**不是**"实时视频" |
| window identified by the camera ID | UI 不变量与可追溯性 |
| original window disappears … floor plan displayed again | 明确的状态转换与回环 |
| remote location, any PC with browser | 部署与通道约束 |

这些信息没有一条以"需求条目"的形式出现，全靠建模者从定语和从句里抠出来——这正是 LLM 最容易漏的地方。

---

## 2. LLM 初稿（只读叙述，未参考图 9.4–9.6）

使用的单轮 Prompt（可复现）：

```text
你是需求分析助手。仅根据下面这段 SafeHome 叙述：
(1) 识别参与者并给出用例清单；
(2) 针对"显示摄像头画面"用例画一张 UML 活动图（Mermaid）。
不要参考教材图示，不要追问。
```

### 2.1 参与者

- `Homeowner`（主参与者）
- SafeHome Web 站点（被当作系统本身，未列为参与者）

初稿没有识别出 `Camera` 是**外部系统参与者**，也没有 `System administrator`。

### 2.2 用例清单 v1

| ID | 用例 | 参与者 | 一句话说明 | 粒度判断 |
|---|---|---|---|---|
| UC-01 | 登录 SafeHome | Homeowner | 输入 ID 与密码进入系统 | 可保留，但应作为 «include» |
| UC-02 | 访问摄像头监控 | Homeowner | 通过 Internet 进入监控功能 | 与 UC-03/05/06 重叠 |
| UC-03 | 从平面图选择摄像头 | Homeowner | 在平面图上点选摄像头图标 | 应是主场景步骤，不是用例 |
| UC-04 | 查看全部摄像头缩略图 | Homeowner | 选 all cameras 看缩略图 | 应是备选流 |
| UC-05 | 查看摄像头画面 | Homeowner | 选 view 显示画面 | 应并入 UC-02 |
| UC-06 | 切换摄像头 | Homeowner | pick a camera 回平面图 | 应是主场景中的循环 |

初稿的典型问题：**把"用户动作序列"逐条升级成了用例**，一个用户目标被拆成六个"用例"。

### 2.3 活动图 v1

```mermaid
flowchart TD
    S(["开始"]) --> A["登录 SafeHome 网站"]
    A --> B["输入用户 ID 和密码"]
    B --> C{"验证通过?"}
    C -->|"否"| B
    C -->|"是"| D["选择 surveillance"]
    D --> E["选择 pick a camera"]
    E --> F["显示房屋平面图"]
    F --> G["选择摄像头"]
    G --> H["点击 view"]
    H --> I["显示摄像头画面"]
    I --> J{"继续观看?"}
    J -->|"是"| G
    J -->|"否"| T(["结束"])
```

（Mermaid 没有原生 UML 活动图语法，此处用 `flowchart` 近似；菱形对应决策/合并节点。）

初稿自评：主路径可读，但——

- 无效密码直接回边，**没有重试计数，也没有终止条件**，活动图理论上不终止；
- 只有一条选摄像头路径，漏掉 "all cameras" 缩略图分支；
- 登录后直接进 surveillance，漏掉"选择主功能"这一层菜单；
- 画面没有 1 帧/秒、没有 camera ID 标注；
- 没有泳道，无法看出谁负责提示、谁负责生成视频。

---

## 3. 教材模型长什么样

### 3.1 图 9.4：用例图

- 系统边界：`SafeHome`；
- 左侧参与者：`Homeowner`；
- 右侧参与者：`Cameras`（画成类框，表示外部系统参与者，不是人）；
- 三个用例：
  1. `Access camera surveillance via the Internet`
  2. `Configure SafeHome system parameters`
  3. `Set alarm`
- `Homeowner` 与三个用例都相连；`Cameras` 只与第一个用例相连；
- 图中没有画 «include» / «extend»。

读法：教材用一张图交代了两件叙述里没显式写的事——**系统还有其他主功能**，以及**摄像头是外部系统**。

### 3.2 图 9.5：活动图

流程节点（按图自上而下）：

1. 起始 → `Enter password and user ID`；
2. 决策：`Valid passwords/ID` / `Invalid passwords/ID`；
3. 无效 → `Prompt for reentry` → 决策 `Input tries remain`：
   - 有 → 回到 `Enter password and user ID`；
   - `No input tries remain` → 终止（bullseye）；
4. 有效 → `Select major function`（旁注：`Other functions may also be selected`）→ `Select surveillance`；
5. 决策二选一：
   - `Thumbnail views` → `Select specific camera - thumbnails`；
   - `Select a specific camera` → `Select camera icon`；
6. 两条路径汇合 → `View camera output in labeled window`；
7. `Prompt for another view` → 决策：
   - `See another camera` → 回到摄像头选择；
   - `Exit this function` → 终止。

### 3.3 图 9.6：泳道图

三条泳道：`Homeowner` / `Camera` / `Interface`。

| 泳道 | 负责的活动 |
|---|---|
| Homeowner | 输入 ID/密码、选择主功能、选 surveillance、两种选摄像头方式、查看标注窗口中的画面 |
| Camera | `Generate video output`（**唯一一个不属于人的活动**） |
| Interface | 密码有效性决策、`Prompt for reentry`、重试次数决策、`Prompt for another view`、退出决策 |

图 9.6 相对图 9.5 新增的关键信息不是流程，而是**职责**：界面负责"提示"，摄像头负责"生成视频输出"，房主负责"选择"。

---

## 4. 对比：它漏掉了什么

### 4.1 三个最关键的漏项

1. **`Cameras` 这个系统参与者（图 9.4）**
   LLM 把摄像头当成被动数据源，因此不会产生"摄像头接口、无线连接、离线/超时"这类需求；泳道图里也不会有 `Camera` 的责任。教材用一个类框明确它是外部系统——这是"参与者边界"问题，不是措辞问题。

2. **重试上限与终止条件（图 9.5/9.6）**
   初稿的 `验证通过? --否--> 输入密码` 是一个无限循环。教材用 `Input tries remain` / `No input tries remain` 明确：重试有上限，耗尽即终止。这不是流程图细节，而是一条安全需求；漏掉它，测试就永远不会测"锁定/拒绝"路径。

3. **"Prompt for another view" 的两个出口（图 9.5/9.6）**
   初稿只画了"继续观看? 是/否"，把"换一个摄像头"和"退出功能"混成一个二选一。教材区分了：
   - `See another camera` → 回到摄像头选择（原窗口消失、重新显示平面图）；
   - `Exit this function` → 结束。
   两种语义不同的出口被压扁，后续顺序图和界面状态机就会跟着错。

### 4.2 完整漏项表（教材有、LLM v1 无）

| # | 教材元素（图号） | LLM v1 | 后果 | 等级 |
|---|---|---|---|---|
| 1 | `Cameras` 系统参与者（9.4） | 未出现 | 缺摄像头接口/通道/离线异常需求；泳道缺 Camera 责任 | P0 |
| 2 | `Configure SafeHome system parameters`、`Set alarm`（9.4） | 未出现 | 只建模切片；认证与主功能菜单的复用上下文丢失 | P0 |
| 3 | `Select major function` + "Other functions may also be selected"（9.5/9.6） | 登录后直接进 surveillance | 漏主功能菜单与返回其他功能的路径 | P0 |
| 4 | `Prompt for reentry` + `Input tries remain` / `No input tries remain`（9.5/9.6） | 无提示活动、无计数、无终止 | 无限重试；安全需求缺失；活动图不终止 | P0 |
| 5 | 两条选摄像头路径：缩略图 vs 平面图图标，汇合到 `View`（9.5/9.6） | 只有一条 | 备选流缺失，"all cameras" 需求无归宿 | P1 |
| 6 | `Prompt for another view` → `See another camera` / `Exit this function`（9.5/9.6） | 单一"继续?"回边 | 缺"换摄像头回平面图"与"退出"两个不同语义 | P0 |
| 7 | `View camera output in labeled window`（9.5/9.6） | "显示摄像头画面" | 丢失"窗口以 camera ID 标注"的 UI 不变量 | P1 |
| 8 | `Generate video output`（9.6 Camera 泳道） | 无 | 职责未分配，无法映射到第 10 章的分析类 | P1 |
| 9 | `Interface` 负责提示（9.6） | 无 | 无法平滑过渡到类模型/顺序图 | P1 |
| 10 | 两级密码（§9.2.3 正式用例） | 单次密码 | 认证需求被简化 | P1 |
| 11 | 1 帧/秒（§9.2.3 特殊需求） | 未出现（易被写成"实时"） | 非功能需求丢失，且被错误泛化 | P1 |

### 4.3 LLM 多出来 / 画错的（教材无、LLM 有）

- **把 UI 步骤升级为用例**：`选择摄像头`、`查看缩略图`、`切换摄像头` 都是主成功场景中的步骤，不是用户目标级用例。教材只保留一个 user-level 用例，其余放在活动图/扩展流里。
- **"登录"与主用例并列**：登录可以作为 «include» 的子功能用例，但初稿把它画成并列用例，关系语义不清；教材图 9.4 干脆没有画它。
- **潜在的范围蔓延**：如果提示词换成更广的干系人陈述，模型容易把"录制/回放、密码封禁摄像头"塞进 display 用例。教材在本用例中刻意排除了这些，正确做法是列为独立用例或明确 out of scope。
- **潜在幻觉**：注册、忘记密码、账户管理等叙述里没有的流程，模型有时会"补全"出来。

### 4.4 两边都缺的（叙述要求、但教材图 9.4–9.6 也没展开）

教材给的是一张**示范性、初步的**模型，不是完整需求规格。以下缺口两边都有：

- 异常流：摄像头离线/无响应、网络中断、超时、未配置任何摄像头、用户 ID 错与密码错的区分、重试耗尽后的解锁流程；
- 前置条件、成功保证、最小保证；
- 干系人：`System administrator` 在正式用例中出现，但图 9.4–9.6 没有展开其配置/封禁权限；
- 非功能：1 fps 之外的响应时间、浏览器兼容性、无线链路安全；
- 频率与并发：多摄像头、多用户同时查看；
- 可追溯性：UC 编号 → 需求条目 → 测试用例；
- 开放问题（open issues）清单。

所以更准确的说法是：**LLM 的差距不只是"没抄全教材"，而是既没画出教材的建模决策，也没有把教材同样遗漏的缺口标出来。** 后者恰恰是 AI 评审最该补的价值。

### 4.5 为什么会漏（根因）

1. 叙述是"用户口语 + happy path"，异常与不变量藏在定语里（two levels、one frame per second、identified by the camera ID）；
2. 没有显式的参与者/系统边界清单，模型不会主动引入外部系统（`Cameras`）；
3. 直接做"动作 → 节点"的转写，跳过了 §9.2.1 初步 → §9.2.2 细化 → §9.2.3 正式 的三级抽象；
4. 活动图没有"泳道/分析类"的提示，就不会分配职责；
5. 模型倾向把流程"补全成合理的样子"（如实时视频），从而覆盖掉领域约束。

---

## 5. 修订版（人工评审后）

### 5.1 用例清单 v2

| ID | 用例 | 层级 | 主参与者 | 次参与者 | 关系 | 说明 |
|---|---|---|---|---|---|---|
| UC-01 | Access camera surveillance via the Internet—display camera views | 用户目标级 | Homeowner | Cameras；System administrator | «include» UC-02 | 主用例，含备选流 A1–A5 |
| UC-02 | Authenticate homeowner | 子功能级 | Homeowner | — | 被 UC-01 include | 两级密码、重试上限 |
| UC-03 | Configure SafeHome system parameters | 用户目标级 | Homeowner | System administrator | — | 教材图 9.4 |
| UC-04 | Set alarm | 用户目标级 | Homeowner | — | — | 教材图 9.4 |
| — | Record / replay camera output；Block camera with password | 范围外 | Homeowner | — | 待定 | 来自更广的干系人陈述，本用例不展开 |

备选流（写在 UC-01 内部，不单独立用例）：

- A1 选 "all cameras" → 显示全部缩略图 → 选一个 → 进入主场景第 9 步；
- A2 无效密码 → 提示重新输入 → 有剩余次数则重试，否则拒绝并结束；
- A3 看另一摄像头 → 原窗口消失 → 回平面图重新选；
- A4 退出该功能 → 结束；
- A5（补充）摄像头离线/超时 → 提示不可用，允许改选或退出。

### 5.2 活动图 v2（含泳道）

```mermaid
flowchart TD
    subgraph HO["Homeowner"]
        A["输入用户 ID 与两级密码"]
        M["选择主功能"]
        SV["选择 surveillance"]
        PC["选择 pick a camera"]
        CS["选择摄像头<br/>平面图图标或缩略图"]
        VW["在带 camera ID 的窗口中查看画面"]
    end
    subgraph IF["Interface"]
        V{"密码/ID 有效?"}
        RE["提示重新输入"]
        RT{"还有重试次数?"}
        PR["提示：查看另一视图?"]
        EX{"退出该功能?"}
    end
    subgraph CAM["Camera"]
        GEN["生成视频输出<br/>1 帧/秒"]
    end
    S(["开始"]) --> A
    A --> V
    V -->|"无效"| RE
    RE --> RT
    RT -->|"是"| A
    RT -->|"否"| X(["结束：拒绝访问"])
    V -->|"有效"| M
    M -->|"surveillance"| SV
    SV --> PC
    PC --> CS
    CS --> GEN
    GEN --> VW
    VW --> PR
    PR --> EX
    EX -->|"看另一摄像头"| CS
    EX -->|"退出"| E(["结束"])
    %% 教材图 9.5 注：其他主功能也可在"选择主功能"处进入，分支从略
```

与 v1 的差别：补上了重试上限与拒绝终止、主功能菜单、两条选摄像头路径、Camera 的生成职责、Interface 的提示职责、换摄像头回环与退出出口，以及 1 fps / camera ID 两个不变量。

### 5.3 正式用例的关键字段（§9.2.3 模板，节选）

| 字段 | 内容 |
|---|---|
| Use case name | Access camera surveillance via the Internet—display camera views |
| Scope | SafeHome surveillance function |
| Level | user-level |
| Primary actor | Homeowner |
| Secondary actors | System administrator；Camera |
| Stakeholders & interests | Homeowner：远程查看、隐私；System administrator：配置与封禁；Camera：被访问的外部系统 |
| Preconditions | 账号已建立；SafeHome 在线；摄像头已安装并联网 |
| Success guarantee | 在按 camera ID 标注的窗口中以 1 帧/秒显示所选摄像头画面 |
| Main success scenario | 1 登录站点；2 输入 user ID；3 输入两个各至少 8 位的密码；4 系统显示主功能按钮；5 选择 surveillance；6 选择 pick a camera；7 显示房屋平面图；8 选择摄像头图标；9 选择 view；10 显示以 camera ID 标识的窗口；11 以 1 帧/秒显示视频 |
| Extensions | 无效密码 → 重试（有上限）；重试耗尽 → 拒绝；all cameras → 缩略图；换摄像头 → 回平面图；退出 → 结束；摄像头离线 → 提示不可用 |
| Special requirements | 1 帧/秒；需浏览器；摄像头为无线连接 |
| Open issues | 重试上限取值与解锁流程；离线/超时的提示与重试策略；并发查看上限 |

---

## 6. 评审 AI 场景模型的检查单

- [ ] 参与者是否包含**外部系统**（摄像头、支付、邮件网关）和**次要参与者**（管理员、运维）？
- [ ] 每个用例是否是**用户目标级**，而不是 UI 步骤或单个动作？
- [ ] 主成功场景的每一步是否都有明确的**系统响应**？
- [ ] 每个决策是否都有"否"分支和**终止条件**（重试上限、超时、取消）？
- [ ] 每个循环是否都有**出口**？回环回到哪个点？
- [ ] 备选流是否与主流程**汇合**，而不是各画各的？
- [ ] 领域不变量（单位、精度、ID、频率）是否写进了**特殊需求**？
- [ ] 职责是否分到**泳道/分析类**，能否平滑过渡到第 10 章？
- [ ] 前置条件、成功保证、最小保证是否齐全？
- [ ] 异常（离线、超时、权限、数据缺失）是否覆盖？
- [ ] 是否明确标注 **out of scope**，避免范围蔓延？
- [ ] 是否有 UC 编号可**追溯到需求与测试**？

---

## 7. 参考

1. R. S. Pressman, *Software Engineering: A Practitioner's Approach*, Chapter 9：§9.1 需求分析、§9.2 基于场景的建模（9.2.1 初步用例、9.2.2 细化、9.2.3 形式化用例）、§9.3 活动图与泳道图；图 9.4、9.5、9.6。
2. 课件 `Chapter_09-双语-AI版_分页版.pptx`：第 28–30 页（AI 生成的场景模型、人工评审为什么仍然重要）。
3. Pressman & Lowe, *Web Engineering: A Practitioner's Approach*：SafeHome 干系人陈述（录制/回放、密码封禁摄像头等范围外需求）。
