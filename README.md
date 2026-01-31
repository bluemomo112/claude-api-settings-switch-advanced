# Claude API Settings Switch Advanced

Claude API 配置切换工具 - 增强版

这是 `claude-config-switch` 的增强版本，在原有功能基础上新增了**快速循环切换**功能。

## ✨ 新增功能

### 快速循环切换
使用 `ccs next` 或 `ccs n` 命令可以快速切换到下一个 API 配置，无需交互确认。

```bash
# 切换到下一个配置
ccs next

# 或使用简写
ccs n
```

当切换到最后一个配置时，会自动循环回到第一个配置。

## 📦 安装

```bash
npm install -g claude-api-settings-switch-advanced
```

## 🚀 使用方法

### 1. 配置 API 列表

首先需要创建 API 配置文件：

```bash
ccs o api
```

这会打开 `~/.claude/apiConfigs.json` 文件，按以下格式添加你的 API 配置：

```json
[
  {
    "name": "官方API",
    "config": {
      "env": {
        "ANTHROPIC_AUTH_TOKEN": "sk-ant-xxx",
        "ANTHROPIC_BASE_URL": "https://api.anthropic.com",
        "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
      },
      "permissions": {
        "allow": [],
        "deny": []
      }
    }
  },
  {
    "name": "代理API",
    "config": {
      "env": {
        "ANTHROPIC_AUTH_TOKEN": "your-proxy-token",
        "ANTHROPIC_BASE_URL": "https://your-proxy.com/api",
        "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
      },
      "permissions": {
        "allow": [],
        "deny": []
      }
    }
  }
]
```

### 2. 切换配置

#### 交互式选择（原有功能）
```bash
ccs ls
# 或
ccs list
```

会显示所有可用配置，通过上下键或输入序号选择。

#### 快速循环切换（新功能）⭐
```bash
ccs next
# 或
ccs n
```

直接切换到下一个配置，无需确认。适合频繁切换场景。

### 3. 其他命令

```bash
# 查看帮助
ccs --help

# 打开 API 配置文件
ccs o api

# 打开 settings 配置文件
ccs o setting

# 检查 API 健康状态
ccs health

# 配置企微通知
ccs notify

# 查看版本
ccs -v
```

## 📋 配置文件说明

工具使用两个配置文件：

- `~/.claude/apiConfigs.json` - 存储所有可用的 API 配置列表
- `~/.claude/settings.json` - 当前激活的配置（由 Claude Code 使用）

切换配置时，工具会自动更新 `settings.json`，同时保留你的 hooks 等其他设置。

## 🔄 工作原理

1. **交互式切换** (`ccs ls`)：显示配置列表，让你选择要切换的配置
2. **快速切换** (`ccs next`)：自动切换到下一个配置，循环往复

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🙏 致谢

本项目基于 [claude-config-switch](https://github.com/canglong/claude-code-switch) 开发，感谢原作者的贡献。

## 📝 更新日志

### v1.0.0
- ✨ 新增 `ccs next` / `ccs n` 命令，支持快速循环切换配置
- 🔧 保持原有交互式切换功能
- 📦 重新打包发布
