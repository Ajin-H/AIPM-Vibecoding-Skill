# AIPM-Vibecoding-Skill

> 面向 AI 产品经理（不写代码）的 vibe coding 方法论 Skill 库。
> 每个 Skill 是 Claude Code 可直接加载的 `.claude/skills/` 规则文件，让 AI 按规范流程输出。
>
> **开源 · 团队复用 · 持续沉淀**

---

## 这个仓库是干什么的

从真实 AI 产品（AI圆桌）的完整 vibe coding 流程中复盘提炼，把可复用的工作流沉淀为 **Claude Code Skill**，让团队 PM 可以：

- 不需要记 prompt 模板
- 不需要每次重复对齐流程
- 直接调用 Skill，让 AI 按规范步骤执行

---

## 当前包含的 Skill

| Skill | 版本 | 说明 |
|-------|------|------|
| [vibe-coding-prd](./SKILL.md) | v1.2.0 | 生成"AI 可直接执行"的 Vibe Coding PRD（5 模块 + 4 步引导 + 19 项自查） |

### 规划中的 Skill

- **S2 Doc Auditor** — 代码与文档一致性审查
- **S3 Engineering Control Reviewer** — 上线前工程完备性审查
- **S4 Tech Spec Writer** — 技术方案文档撰写
- **S5 Test Case Generator** — 测试用例生成
- **S6 Launch Checklist** — 上线检查清单
- **S7 Iteration Log** — 迭代记录与复盘

---

## 快速开始

### 前提

- 已安装 [Claude Code](https://claude.ai/code)
- 系统目录下有 `~/.claude/skills/` 文件夹

### 安装

```bash
# 进入 skills 目录
cd ~/.claude/skills

# 克隆本仓库
git clone https://github.com/Ajin-H/AIPM-Vibecoding-Skill.git vibe-coding-prd

# 重启 Claude Code，输入 /vibe-coding-prd 验证
```

### 使用

在 Claude Code 中输入：

- `/vibe-coding-prd` 或 `/vcprd` — 启动 PRD 撰写流程
- `/vcprd` — 同上，快捷命令

Skill 会引导你完成 4 步流程：
1. **需求理解与确认** — 读取已有文档 + 补齐缺失信息
2. **产品架构确认** — 输出架构草图等你确认
3. **PRD 逐模块撰写** — C → S → P → A → G 逐个确认
4. **二次确认与自查** — 19 项检查通过才算完成

---

## 文件结构

```
vibe-coding-prd/
├── SKILL.md              # 主 skill 规则（AI 加载的核心）
├── README.md             # 本文件
├── VERSION               # 当前版本号
├── CHANGELOG.md          # 变更记录
├── examples/             # 跨平台格式参考（仅结构差异，非内容模板）
└── templates/            # 占位符模板
    └── prd-template.md
```

---

## 发布 & 更新

每次修改 Skill 后必须：

1. 编辑 `VERSION`（语义化版本）
2. 在 `CHANGELOG.md` 追加记录
3. 更新本 `README.md`（特别是版本号、包含的 Skill 列表）
4. 提交推送：

```bash
cd ~/.claude/skills/vibe-coding-prd
git add .
git commit -m "vX.X.X 改动说明"
git push
```

---

## 团队共享

团队成员拉取：

```bash
cd ~/.claude/skills
git clone https://github.com/Ajin-H/AIPM-Vibecoding-Skill.git vibe-coding-prd
```

更新：

```bash
cd ~/.claude/skills/vibe-coding-prd
git pull
```

---

## License

MIT
