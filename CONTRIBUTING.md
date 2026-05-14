# 🤝 贡献指南

感谢你想为这份指南做贡献！这份指南是社区项目，欢迎所有形式的贡献。

## 💡 你可以贡献什么

### 1. 报告问题

如果你按这份指南部署时遇到问题：
- 提 Issue，描述：
  - 你按到第几步？
  - 出现什么错误（贴原文/截图）
  - 你的环境（Windows 版本、VPS 商）

### 2. 补充新的坑点

如果你遇到了文档里没提到的坑：
- 提 PR 到 `docs/04-坑点与避坑.md`
- 格式：现象 + 原因 + 解决 + 预防

### 3. 翻译

欢迎翻译到其他语言：
- 创建 `README.en.md` / `README.ja.md` 等
- 翻译 `docs/` 下的文档

### 4. 不同平台的客户端教程

目前主要是 Windows，欢迎贡献：
- macOS 客户端（V2Box / Stash）
- Linux 客户端
- Android 详细教程
- iPhone 详细教程

### 5. 不同 VPS 商的部署经验

只覆盖了 RackNerd，欢迎贡献：
- Vultr / Linode / DigitalOcean
- 阿里云国际版 / 腾讯云国际版
- BandwagonHost / HostHatch

### 6. AI 协作优化

如果你发现 AI（ChatGPT / Claude / Gemini）按这份指南指导用户时有问题：
- 在 `for-ai/` 下补充上下文
- 优化决策树

## 📝 PR 规范

### 提 PR 前

1. Fork 仓库
2. 创建分支：`git checkout -b feature/your-feature`
3. 提交更改
4. 推送：`git push origin feature/your-feature`
5. 在 GitHub 提 PR

### Commit 格式

```
类型: 简短描述

可选的详细说明
```

类型：
- `docs`：文档改动
- `fix`：修复错误
- `feat`：新功能
- `style`：排版调整
- `refactor`：重构

例子：
```
docs: 补充 macOS V2Box 客户端配置教程

包含从下载到配置完成的完整步骤，覆盖 M 系列 Mac
```

### 内容规范

#### Markdown 风格

- 用一级标题作为页面标题
- 二级标题为主要章节
- 代码用 ``` 包围
- 命令用 `bash` 标记语言
- 文件路径用 `code` 行内代码

#### 中文规范

- 中英文之间加空格："使用 v2rayN 客户端"
- 用「」或""，不混用
- 标点用中文（。，：；！？）

#### 截图规范

- 上传到 `assets/` 目录
- 命名：`step-N-描述.png`
- 用红框/箭头标注关键位置
- 隐藏个人信息（密码、IP）

## 🎯 内容质量标准

### 对小白友好

- 假设读者完全不懂
- 每步都解释为什么
- 用心智模型类比

### 对 AI 友好

- 结构化（Markdown 严格）
- 错误信息原文呈现
- 决策点用表格/YAML

### 真实可验证

- 你贡献的步骤必须自己验证过
- 截图来自真实操作（不是网图）

## ⚠️ 安全规范

### 绝对不能做

- ❌ 提交真实的 VPS IP
- ❌ 提交真实的密码、UUID
- ❌ 提交真实的密钥
- ❌ 链接到非法资源

### 应该做

- ✅ 用占位符（`[VPS_IP]`、`example.com`）
- ✅ 截图前隐藏敏感信息
- ✅ 检查 .gitignore 是否覆盖

## 🏆 贡献者名单

会在 README 致谢。

---

**有问题？** 在 Issues 里 @ 维护者。
