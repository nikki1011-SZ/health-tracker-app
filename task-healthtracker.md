# 健康追踪 App - 项目任务记忆

> 最后更新：2026-07-02
> 本文件是本项目的持久化上下文记录，每次修改 App 后应同步更新对应章节（尤其是"已完成功能清单"和"更新历史记录"）。

---

## 1. 项目概述

**用途**：一款给用户本人使用的私人健康追踪 Web App，用于每日记录更年期相关的健康指标，并结合 AI 分析趋势、辅助与医生沟通。

**用户健康背景**（写死在 App 设置页里，供 AI 分析时作为上下文）：
- 52 岁女性
- 因子宫平滑肌瘤已行**子宫切除术**，术后正式绝经
- ⚠️ 禁忌：任何形式的雌激素补充
- 关注重点：心血管健康、骨质疏松预防、定期妇科复查
- App 内设有"异常出血"预警机制：术后出现出血属于异常情况，一旦记录到出血/分泌物异常会立即弹出危险横幅提示尽快就医

**技术架构**：
- 纯前端单文件 Web App（HTML + CSS + 原生 JS，无构建工具、无框架、无后端服务器）
- 数据持久化：浏览器 **IndexedDB**（本地存储，不上传，除非用户主动使用 AI 分析功能）
- AI 分析：调用**智谱 GLM-4-Flash** 云端 API（唯一会产生网络请求、发送健康数据摘要的地方）
- 图表：原生 SVG 手写折线图，无第三方图表库
- PWA：已支持安装到安卓手机主屏幕（manifest + Service Worker），通过 **GitHub Pages** 提供 HTTPS 访问
- 移动端适配：viewport 锁定、iOS/Android PWA meta 标签、底部 Tab 导航

---

## 2. 已完成功能清单

App 内版本号：**1.3（第四步 — PWA 安卓桌面安装）**，说明是分阶段开发（第一/二/三步分别对应基础记录、历史趋势、AI分析，具体分期日期未记录，如需精确时间线建议向用户确认或查 `git log`）。

### 2.1 今日记录页（首页）
- 记录日期选择器：可回填/编辑任意历史日期的记录（选择非当天日期时，保存按钮文案会变为"保存此日记录（覆盖）"）
- 🌡️ 潮热出汗：今日发生次数、程度（无/轻/中/重，单选）、多发时间段（早晨/上午/下午/傍晚/夜间，多选）
- 🌙 睡眠状况：入睡时间、起床时间、夜间惊醒次数（无/1次/2次/多次，单选）、睡眠质量评分（1-5）
- 💜 情绪状态：情绪评分（1-5）、情绪症状（情绪平稳/焦虑/烦躁/低落/易怒，多选）
- 💪 身体症状：关节酸痛部位（无/膝关节/腰部/肩颈/手腕/其他，多选）、其他症状（以上均无/头痛/心悸，多选）、疲劳程度（1-5）
- 🚨 **异常出血预警**（重点功能）：选择"出血"或"分泌物异常"时，立即显示顶部危险横幅 + 卡片内联警示文案，提示立即联系主诊医生
- 🫃 腹部感受：腹痛程度（0-5）、腹胀程度（0-5）
- ⚖️ 今日体重（kg）
- 🚶 运动情况：类型（无/散步/快走/广场舞/瑜伽/游泳/其他，多选）、时长（分钟）
- 🥗 饮食营养：钙质食物（未摄入/豆制品/牛奶/酸奶/鱼类/绿叶菜，**固定多选，不支持自由填写**）、今日饮水量（毫升）
- 👁️ 眼睛护理：眨眼练习次数（组）、眼睛干涩程度（0-5）
- 📝 今日记录：去了哪里/做了什么（文本）、用药及保健品（文本）
- 保存后 Toast 提示，写入 IndexedDB `records` store

### 2.2 历史查看页
- 按日期查询单日记录，字段友好标签展示（`FIELD_LABELS` 映射）
- 最近 30 天趋势图（纯 SVG 折线图）：仅覆盖 4 个字段 —— 体重、睡眠质量、情绪评分、潮热次数，含最低/最高/最新统计
- 无记录时显示"暂无数据"占位

### 2.3 医疗记录页
- 新增就诊记录表单：就诊日期、医院科室、医生姓名、检查项目、指标数值、医嘱、下次复查日期、备注
- 保存就诊记录时，若填写了"下次复查日期"，会**自动同步**到全局复查提醒设置（与设置页的复查日期字段共享同一份数据）
- 历史就诊记录列表（按日期倒序展示，只能新增，不能编辑/删除）

### 2.4 AI 健康分析页
- 汇总最近 30 天记录生成文字摘要：记录天数、体重变化趋势、平均睡眠质量/情绪评分/疲劳、日均潮热次数、高频情绪症状/关节酸痛/其他症状、异常出血天数及日期、运动天数与日均时长、日均饮水量
- 调用智谱 GLM-4-Flash（`glm-4-flash` 模型），30 秒超时保护，system prompt 中注入用户健康背景，要求 AI 分点给出：① 近期趋势总结 ② 需关注的异常信号（含建议尽快就医提示）③ 具体生活方式建议
- 分析结果本地缓存在 `settings.ai_last_analysis`，下次打开页面自动回显，附带生成时间
- 记录不足 3 天或未配置 API Key 时给出对应的错误提示，不发起请求

### 2.5 设置页
- 智谱 API Key 输入与本地保存（IndexedDB，非上传），支持显示/隐藏切换按钮
- 复查提醒日期设置：自动计算天数差，分三档提醒（已过期 / 今天 / 14天内），对应今日记录页顶部会显示提醒横幅
- 静态健康背景说明列表
- "关于本应用"说明：数据本地保存不上传、AI分析会发送数据摘要、紧急情况需就医、当前版本号

### 2.6 PWA 支持（2026-07-02 新增，详见第4节）
- `manifest.json`：App 名称/图标/`display: standalone`/主题色
- `sw.js` Service Worker：缓存 App 外壳文件实现离线打开首页；仅拦截**同源** GET 请求，智谱 API 的跨域请求不受影响、始终直连网络
- 紫色渐变圆角图标 `icon-192.png` / `icon-512.png`
- 已部署到 GitHub Pages，支持安卓手机 Chrome "添加到主屏幕"安装

### 2.7 基础设施
- IndexedDB 数据库 `HealthTrackerDB`（version 2），处理多标签页冲突（`onversionchange`/`onblocked` 均有用户提示）
- 三个 object store：`records`（keyPath: `date`）、`settings`（keyPath: `key`）、`medical_records`（keyPath: `id`, autoIncrement）

---

## 3. 重要文件路径清单

| 文件 | 说明 |
|---|---|
| `C:\Users\nikki\ClaudeWork\HealthTracker\index.html` | App 主文件，HTML+CSS+JS 全部写在一个文件里 |
| `C:\Users\nikki\ClaudeWork\HealthTracker\manifest.json` | PWA 应用清单（名称、图标、显示模式） |
| `C:\Users\nikki\ClaudeWork\HealthTracker\sw.js` | Service Worker，离线缓存逻辑 |
| `C:\Users\nikki\ClaudeWork\HealthTracker\icon-192.png` | PWA 图标 192×192 |
| `C:\Users\nikki\ClaudeWork\HealthTracker\icon-512.png` | PWA 图标 512×512 |
| `C:\Users\nikki\ClaudeWork\HealthTracker\task-healthtracker.md` | 本任务记忆文件 |
| `C:\Users\nikki\ClaudeWork\HealthTracker\.git\` | 独立 git 仓库（与 `C:\Users\nikki` 主目录的空仓库无关，勿混淆） |

**数据存储位置**：不在文件系统里，而是在用户手机/电脑浏览器的 IndexedDB 中（数据库名 `HealthTrackerDB`），清浏览器数据会导致记录丢失，目前没有导出/备份功能（见第6节待完善事项）。

---

## 4. GitHub 部署信息

- **GitHub 账号**：`nikki1011-SZ`
- **代码仓库**（public）：https://github.com/nikki1011-SZ/health-tracker-app
- **GitHub Pages 访问地址**（安卓手机用这个地址安装到桌面）：**https://nikki1011-sz.github.io/health-tracker-app/**
- 分支：`main`，Pages 部署源为 `main` 分支根目录（`/`）
- 本地仓库已配置 `origin` 远程指向上述仓库；`git push` 的凭证使用的是 `gh auth git-credential`（已在本地仓库单独配置 `credential.helper`，绕过了系统全局的 `helper-selector` 导致的推送卡死问题，见第7节）
- 仓库内容仅为**前端代码**，用户的健康数据仍然只存在于其手机/电脑本地浏览器 IndexedDB 中，不会随代码仓库上传或出现在 GitHub 上
- 安卓安装方法：手机 Chrome 打开访问地址 → 右上角菜单 → "添加到主屏幕" / "安装应用"

---

## 5. GLM API 配置说明

- 使用的是**智谱 AI（Zhipu / BigModel）**的 `glm-4-flash` 模型
- API 端点：`https://open.bigmodel.cn/api/paas/v4/chat/completions`
- API Key 获取方式：登录 [bigmodel.cn](https://bigmodel.cn) 控制台申请
- API Key **仅保存在用户本机浏览器**的 IndexedDB `settings` store（key: `glm_api_key`），代码中没有硬编码任何密钥，也不会提交到 GitHub 仓库
- 在 App「设置」页的"🔑 智谱 API 设置"卡片中填写，输入框默认 `password` 类型（可点击"👁 显示密钥"切换明文）
- 请求触发方式：仅在用户点击"AI 分析"页的"✨ 生成健康分析"按钮时才会发起请求，非自动、非后台调用
- 请求体包含：健康背景 system prompt（写死在代码 `HEALTH_PROFILE` 常量里）+ 最近 30 天健康记录的文字摘要（不含姓名、地址等身份信息，仅数值和症状标签）
- 请求超时保护：30 秒（`AbortController`）
- 分析结果会缓存在本地 `settings.ai_last_analysis`，避免重复消耗 API 额度；重新点击按钮才会重新请求

---

## 6. 待完善功能清单

以下条目按用户已提出的明确需求 + 通读代码发现的潜在缺口整理，**需要在开工前与用户确认优先级**：

### 用户已明确提出（待排期）
- [ ] **食物热量计算**：目前"饮食营养"卡片只有钙质食物打卡和饮水量，没有热量记录/统计功能，需要设计输入方式（如手动输入千卡数，或选择食物自动查表）
- [ ] **食物自由填写**：目前"钙质食物"是固定的 6 个多选标签（豆制品/牛奶/酸奶/鱼类/绿叶菜/未摄入），不支持自由文本输入其他食物，需要增加文本输入框或"其他"标签+文本补充

### 代码通读发现的潜在缺口（非用户已确认需求，仅供参考）
- [ ] **无数据导出/备份**：数据全部存在浏览器 IndexedDB，清缓存/换设备/换浏览器会丢失，建议增加导出 JSON/CSV 及导入恢复功能
- [ ] **无多设备同步**：纯本地存储，无云端备份，多设备间数据不互通
- [ ] **医疗记录/健康记录不可编辑或删除**：今日记录页可通过选择同一天覆盖保存来"编辑"，但医疗记录只能新增，无法修改或删除历史条目
- [ ] **趋势图字段覆盖有限**：只有体重/睡眠质量/情绪评分/潮热次数 4 项有可视化趋势图，疲劳、腹痛腹胀、饮水量、运动时长等字段没有图表
- [ ] 版本号历史提示"第一/二/三/四步"分阶段开发，如果用户希望有完整路线图，可以整理成单独文档

---

## 7. 下次更新时的操作指引

1. **开工前**：先读取本文件（`task-healthtracker.md`）了解已完成状态和待办优先级，避免重复排查代码；如需了解精确改动历史可查 `git log`（当前仓库只有 2 次提交，此前"第一/二/三步"的开发历史未纳入这个 git 仓库，无法追溯）
2. **修改 `index.html`**：
   - 若涉及 IndexedDB 结构变更（新增 store 或字段），同步升级 `openDB()` 里的版本号（当前是 `HealthTrackerDB` version 2）和 `onupgradeneeded` 回调
   - 若新增今日记录页字段，记得同步更新 `TODAY_PLAIN_INPUTS` / `TODAY_SINGLE_GROUPS` / `TODAY_MULTI_GROUPS` / `TODAY_SCALE_FIELDS` 这几个数组（否则保存/加载/清空逻辑不会包含新字段），以及历史页的 `FIELD_LABELS`
   - 更新底部"关于本应用"里的版本号说明（当前 `1.3（第四步 — PWA 安卓桌面安装）`）
3. **若修改了 `sw.js` 缓存的文件列表**：务必把 `CACHE_NAME` 版本号往上加一（如 `health-tracker-v1` → `v2`），否则手机上已安装的 PWA 会继续使用旧缓存、看不到更新
4. **本地测试**：由于是纯前端 App，可以直接用浏览器打开 `index.html` 测试功能逻辑；但 **Service Worker 注册和 PWA 安装** 必须通过 HTTPS 或 `localhost` 才能生效，直接双击打开文件（`file://`）无法测试这部分
5. **部署上线**（在 `C:\Users\nikki\ClaudeWork\HealthTracker` 目录下执行）：
   ```
   git add <改动的文件>
   git commit -m "说明本次改了什么"
   git push
   ```
   推送后 GitHub Pages 会在约 1 分钟内自动重新发布到 https://nikki1011-sz.github.io/health-tracker-app/
   - ⚠️ 如果 `git push` 卡住不动（本机曾出现过这个问题）：是因为系统全局 git 配置里的 `credential.helper=helper-selector` 会弹出一个未连接到当前会话的 GUI 选择框导致卡死。本仓库的 `.git/config` 里已经单独配置了 `credential.helper=!gh auth git-credential` 来绕开这个问题，正常不会再复现；如果换了新电脑/新仓库遇到同样情况，运行 `gh auth setup-git` 并在目标仓库执行 `git config --local credential.helper ""  && git config --local --add credential.helper "!gh auth git-credential"` 即可
6. **完成后**：更新本文件的"已完成功能清单"（第2节）和"更新历史记录"（第8节），把对应的"待完善功能清单"条目勾掉或移除

---

## 8. 更新历史记录

> 模板：`### YYYY-MM-DD` + 简述修改内容 + 涉及文件 + （如已部署）是否已 push/上线

### 2026-07-02
- 新增 PWA 支持：`manifest.json`、`sw.js`、`icon-192.png`/`icon-512.png`，`index.html` 中添加 manifest 链接与 Service Worker 注册
- 版本号从 1.2 更新为 1.3（第四步 — PWA 安卓桌面安装）
- 在 `C:\Users\nikki\ClaudeWork\HealthTracker` 目录下初始化独立 git 仓库，创建 GitHub 仓库 `nikki1011-SZ/health-tracker-app` 并开启 GitHub Pages
- 已 push 并上线：https://nikki1011-sz.github.io/health-tracker-app/
- 生成本项目任务记忆文件 `task-healthtracker.md`

### 更早（具体日期未记录，App 版本号显示曾经历第一/二/三步）
- 第一步：基础今日健康记录表单 + IndexedDB 存储
- 第二步：历史查看页（按日期查询 + 30天趋势图）+ 医疗记录页
- 第三步：AI 健康分析页（接入智谱 GLM-4-Flash）
