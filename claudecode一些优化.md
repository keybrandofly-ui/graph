# Claude Code 一些优化

我个人要管的 Claude Code 配置清单。按优先级排，**只列我真正要动手做的**。

---

## ✅ 已完成

### 1. 全局 CLAUDE.md
- **位置**：`C:\Users\73948\.claude\CLAUDE.md`
- **作用**：所有项目自动加载，写个人通用偏好（中文回复、不啰嗦、提交前问我等）
- **维护**：偶尔补一两条，别频繁改

### 2. gh CLI 安装
- 装好了 v2.93.0，登录账号 `keybrandofly-ui`
- Claude Code 现在可以直接帮我创建 / 合并 PR

---

## 🔴 必做（每个新项目都要）

### 3. 项目级 CLAUDE.md
- **位置**：项目根目录 `CLAUDE.md`（进 git，团队共享）
- **作用**：写项目的"潜规则"和"验证闭环"
- **核心 6 节**：
  - Tech Stack（精确版本，比如 LangGraph 1.0+）
  - 项目结构关键点
  - 必须遵守的约定（async、命名等）
  - **验证闭环**（改完跑什么命令）⭐ 最有用
  - 别做的事（踩过的坑）
  - 代码风格
- **长度**：50-80 行最佳，超过 150 行就太啰嗦
- **状态**：当前项目 `graph_xiaohongshu` 还没写，下一步要做

### 4. （可选）`CLAUDE.local.md`
- **位置**：项目根 + 默认进 `.gitignore`
- **作用**：项目专属但只给我自己看的（本地路径、私人备注）
- 大部分项目用不上

---

## 🟡 按需（看具体场景才装）

### 5. Skills 安装
来源仓库：https://github.com/sanjay3290/ai-skills

**候选清单**（已评估）：
- [ ] **atlassian**（公司用 Jira 才装，先看上周 Jira 网页点击 >10 次）
- [ ] **postgres** 或 **mysql**（日常查业务数据库的话装）
- [ ] **deep-research**（$2-5/次，偶尔技术调研值得，高频别装）

**安装方式**：`npx skills`

**重要原则**：不要装"备用的"。装上越多，Claude 决策时扫的描述越多，反而拖累。

### 6. Hooks（进阶）
- **作用**：在 Claude 执行特定动作前后自动跑脚本
- **典型用例**：每次改完 Python 文件自动跑 `ruff format`
- **配置位置**：`settings.json`
- **何时考虑**：当我发现自己反复要求 Claude "改完格式化一下" 时

### 7. MCP 服务器（按需）
- **作用**：让 Claude 连接外部数据源（Google Drive、Jira、本地数据库）
- **比 Skills 更重**：Skills 是 CLI 调用，MCP 是常驻服务
- **何时考虑**：装多个 skill 都不能解决的复杂集成时

---

## ⚫ 不用管（Claude 自动处理）

### MEMORY.md / memory 系统
- **位置**：`~/.claude/projects/<project-hash>/memory/`
- **谁写**：Claude 自己判断 + 主动让它记
- **我的角色**：
  - 完全不管也行
  - 想长期记住的事说一句「记一下：xxx」
- **千万别**：花时间整理 memory、把 debug 经验塞进去

### 自动 commit / 验证闭环
- 这些通过 CLAUDE.md 配置即可，不是单独要管的东西

---

## 我的下一步

1. ⏳ 给当前项目 `graph_xiaohongshu` 写一份 CLAUDE.md
2. ⏳ 判断是否装 atlassian skill（看 Jira 使用频率）
3. ⏳ 暂时不碰 Hooks / MCP，等真有需求再说

---

## 维护原则

- **CLAUDE.md 短 > 全**：超过 150 行就该拆 / 删
- **每个新项目都写**：3 个月后回看仍然有效的，才是好规则
- **踩坑后才补**：别凭空想"以后可能会犯什么错"
