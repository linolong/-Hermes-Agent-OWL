# Hermes-Agent-OWL
# SOP: 从 0 到 1 — 在 VPS 上安装 Hermes Agent (OWL) 并接入飞书

> **版本**: v1.0  
> **日期**: 2026-06-20  
> **适用系统**: Ubuntu 22.04 / Debian 12 (VPS)

---

## 目录

1. [准备工作](#1-准备工作)
2. [安装 Hermes Agent](#2-安装-hermes-agent)
3. [配置 OWL 模型 (openrouter/owl-alpha)](#3-配置-owl-模型)
4. [配置飞书接入](#4-配置飞书接入)
5. [启动并验证](#5-启动并验证)
6. [接入飞书后能做什么](#6-接入飞书后能做什么)
7. [常用运维命令](#7-常用运维命令)
8. [故障排查](#8-故障排查)

---

## 1. 准备工作

### 1.1 VPS 要求

| 项目 | 最低要求 |
|------|---------|
| 系统 | Ubuntu 22.04 / Debian 12 |
| 内存 | 2 GB |
| 磁盘 | 10 GB |
| 网络 | 能访问 GitHub、OpenRouter、飞书 API |

### 1.2 更新系统并安装依赖

```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装基础依赖
sudo apt install -y curl git build-essential python3 python3-pip python3-venv

# 安装 Node.js (飞书 SDK 需要)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# 验证安装
python3 --version   # 需要 3.9+
node --version      # 需要 18+
```

### 1.3 注册必要的服务

| 服务 | 用途 | 注册地址 |
|------|------|---------|
| OpenRouter | 提供 OWL 模型 API | https://openrouter.ai |
| 飞书开放平台 | 创建飞书机器人应用 | https://open.feishu.cn |

---

## 2. 安装 Hermes Agent

### 2.1 一键安装

```bash
# 官方安装脚本
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

### 2.2 验证安装

```bash
# 检查版本
hermes --version

# 运行健康检查
hermes doctor
```

### 2.3 初始化配置

```bash
# 运行设置向导（交互式）
hermes setup
```

在向导中：
- **Model**: 选择 `openrouter` → `openrouter/owl-alpha`（后续手动配置）
- **Terminal**: 选择 `local`
- **Gateway**: 先跳过，后面手动配置飞书

---

## 3. 配置 OWL 模型

### 3.1 获取 OpenRouter API Key

1. 访问 https://openrouter.ai/keys
2. 创建一个新的 API Key
3. 复制 Key（格式：`sk-or-v1-xxxxxxxx`）

### 3.2 配置 API Key

```bash
# 方式一：通过环境变量
echo 'OPENROUTER_API_KEY=sk-or-v1-你的API密钥' >> ~/.hermes/.env

# 方式二：通过配置文件
hermes config set model.provider openrouter
hermes config set model.default openrouter/owl-alpha
```

### 3.3 编辑完整配置文件

```bash
# 打开配置文件
hermes config edit
```

确保以下内容正确：

```yaml
# ~/.hermes/config.yaml
model:
  default: openrouter/owl-alpha
  provider: openrouter
  context_length: 131072

agent:
  max_turns: 90

terminal:
  backend: local
  timeout: 180

gateway:
  bind: 0.0.0.0
  port: 3000
```

### 3.4 测试模型

```bash
# 启动交互式对话测试
hermes chat -q "你好，请用中文自我介绍"
```

如果看到 OWL 的回复，说明模型配置成功。

---

## 4. 配置飞书接入

### 4.1 创建飞书机器人应用

1. 登录 [飞书开放平台](https://open.feishu.cn/app)
2. 点击 **创建企业自建应用**
3. 填写应用名称（如 `OWL 智能助手`）和描述
4. 记录 **App ID** 和 **App Secret**

### 4.2 配置应用权限

在应用页面左侧导航：**添加应用能力** → 添加 **机器人**

然后进入 **权限管理**，搜索并开通以下权限：

```
im:message          — 获取与发送消息
im:message:send_as_bot — 以机器人身份发送消息
im:chat             — 获取群组信息
contact:user.base:readonly — 读取用户基本信息
```

### 4.3 配置事件订阅

1. 进入 **事件订阅**
2. 请求地址填写：`http://你的VPS公网IP:3000/webhooks/feishu`
3. 添加事件：`im.message.receive_v1`（接收消息）

> **注意**：如果 VPS 没有公网 IP 或使用 NAT，可以用内网穿透工具（如 frp、ngrok）将端口暴露出去。

### 4.4 发布应用

1. 进入 **版本管理与发布** → 创建版本 → 提交发布
2. 管理员审批通过后，应用正式上线

### 4.5 在 Hermes 中配置飞书

```bash
# 打开配置
hermes config edit
```

添加飞书平台配置：

```yaml
# ~/.hermes/config.yaml
gateway:
  bind: 0.0.0.0
  port: 3000
  platforms:
    feishu:
      enabled: true
      app_id: cli_xxxxxxxxxx          # 你的飞书 App ID
      app_secret: xxxxxxxxxxxxxxxx     # 你的飞书 App Secret
      verification_token: xxxxxxxxxx   # 验证令牌（事件订阅页面获取）
      encrypt_key: xxxxxxxxxx          # 加密密钥（可选）
```

或者通过环境变量：

```bash
# ~/.hermes/.env
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxx
FEISHU_VERIFICATION_TOKEN=xxxxxxxxxx
```

---

## 5. 启动并验证

### 5.1 启动 Gateway

```bash
# 前台启动（测试用）
hermes gateway run

# 后台启动（生产用）
hermes gateway install
hermes gateway start
```

### 5.2 检查状态

```bash
# 查看 Gateway 状态
hermes gateway status

# 查看日志
tail -f ~/.hermes/logs/gateway.log
```

### 5.3 在飞书中测试

1. 打开飞书
2. 搜索你创建的机器人应用名称
3. 给机器人发送一条消息，如：`你好`
4. 如果收到 OWL 的回复，说明接入成功！

---

## 6. 接入飞书后能做什么

接入飞书后，你可以在飞书聊天中直接 @机器人 发送指令，以下是主要能力：

### 6.1 日常办公

| 场景 | 示例指令 |
|------|---------|
| 写通知/公告 | `帮我写一个高温天气安全作业通知` |
| 写邮件 | `帮我写一封项目进度汇报邮件` |
| 翻译 | `把这段话翻译成意大利语：xxx` |
| 会议纪要 | `根据以下讨论内容整理会议纪要：xxx` |
| 飞书文档 | `在飞书文档中创建一个项目计划` |

### 6.2 信息获取与处理

| 场景 | 示例指令 |
|------|---------|
| 搜索资料 | `帮我搜索最新的 AI 行业动态` |
| 网页摘要 | `总结这篇文章的要点：https://xxx` |
| 文件分析 | 发送文件给机器人，`帮我分析这个 Excel 数据` |
| PDF 提取 | 发送 PDF，`提取这份文档的关键信息` |

### 6.3 编程与技术

| 场景 | 示例指令 |
|------|---------|
| 写代码 | `用 Python 写一个爬虫脚本` |
| 代码审查 | `帮我审查这段代码的问题` |
| 调试 | `这段代码报错了：xxx，帮我看看` |
| 执行脚本 | `在服务器上执行这个部署脚本` |

### 6.4 定时任务与自动化

| 场景 | 示例指令 |
|------|---------|
| 定时提醒 | `每天早上 9 点提醒我开晨会` |
| 定时报告 | `每天下午 6 点汇总今日工作日志发给我` |
| 监控告警 | `监控这个网站，如果挂了通知我` |

### 6.5 文件与媒体

| 场景 | 示例指令 |
|------|---------|
| 生成 PPT | `帮我做一个项目汇报 PPT` |
| 生成图片 | `画一张科技感的背景图` |
| 文字转语音 | `把这段话转成语音` |

### 6.6 项目管理

| 场景 | 示例指令 |
|------|---------|
| GitHub | `帮我创建一个 GitHub Issue` |
| 任务管理 | `在看板中添加一个待办任务` |

---

## 7. 常用运维命令

```bash
# === Gateway 管理 ===
hermes gateway start          # 启动
hermes gateway stop           # 停止
hermes gateway restart        # 重启
hermes gateway status         # 状态

# === 配置管理 ===
hermes config                 # 查看当前配置
hermes config edit            # 编辑配置
hermes config set KEY VALUE   # 设置配置项
hermes doctor                 # 健康检查

# === 模型管理 ===
hermes model                  # 切换模型
hermes status                 # 查看组件状态

# === 会话管理 ===
hermes sessions list          # 列出会话
hermes sessions stats         # 会话统计

# === 定时任务 ===
hermes cron list              # 列出定时任务
hermes cron create "0 9 * * *" --prompt "发送日报提醒"  # 创建定时任务

# === 日志 ===
tail -f ~/.hermes/logs/gateway.log   # 实时查看日志
grep -i "error" ~/.hermes/logs/gateway.log | tail -20  # 查看错误

# === 更新 ===
hermes update                 # 更新到最新版本
```

---

## 8. 故障排查

### 8.1 飞书机器人不回复

```bash
# 1. 检查 Gateway 是否运行
hermes gateway status

# 2. 检查日志
tail -50 ~/.hermes/logs/gateway.log

# 3. 检查端口是否开放
curl http://localhost:3000/health

# 4. 检查防火墙
sudo ufw status
sudo ufw allow 3000/tcp
```

### 8.2 模型不响应

```bash
# 1. 检查 API Key
echo $OPENROUTER_API_KEY

# 2. 测试模型连通性
hermes chat -q "hello"

# 3. 检查余额
# 访问 https://openrouter.ai/credits
```

### 8.3 常见问题

| 问题 | 解决方案 |
|------|---------|
| `command not found: hermes` | 重新运行安装脚本，或检查 PATH |
| 飞书显示"验证失败" | 检查 verification_token 是否正确 |
| 消息发送超时 | 检查 VPS 网络是否能访问飞书 API |
| 内存不足 | 增加 swap 或升级 VPS 配置 |
| 端口被占用 | `sudo lsof -i :3000` 查看占用进程 |

### 8.4 启用 systemd 持久化（防止 SSH 断开后服务停止）

```bash
# 安装为系统服务
hermes gateway install

# 启用开机自启
sudo systemctl enable hermes-gateway

# 查看服务状态
sudo systemctl status hermes-gateway
```

---

## 附录

### A. 完整配置文件参考

```yaml
# ~/.hermes/config.yaml
model:
  default: openrouter/owl-alpha
  provider: openrouter
  context_length: 131072

agent:
  max_turns: 90

terminal:
  backend: local
  timeout: 180

gateway:
  bind: 0.0.0.0
  port: 3000
  platforms:
    feishu:
      enabled: true

compression:
  enabled: true
  threshold: 0.50
  target_ratio: 0.20

display:
  show_reasoning: false
  show_cost: true
```

```bash
# ~/.hermes/.env
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxx
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxx
FEISHU_VERIFICATION_TOKEN=xxxxxxxxxx
```

### B. 安全建议

1. **不要将 `.env` 文件提交到 Git**
2. **限制 VPS 防火墙**，只开放必要端口
3. **定期更新** Hermes Agent：`hermes update`
4. **使用强密码**保护 OpenRouter API Key
5. **定期备份**配置文件：`cp -r ~/.hermes ~/.hermes.bak`

### C. 参考链接

- Hermes Agent 文档：https://hermes-agent.nousresearch.com/docs
- Hermes Agent GitHub：https://github.com/NousResearch/hermes-agent
- OpenRouter：https://openrouter.ai
- 飞书开放平台：https://open.feishu.cn
