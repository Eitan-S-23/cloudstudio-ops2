# Domain Rule Transfer (prepared 2026-12-04)

Rules now have an independent two-button row: 导入规则 / 导出规则.
Use /clash import or /clash export. Export sends only ordered custom
domain rules as clash-domain-rules.yaml. Import accepts UTF-8 YAML/TXT
up to 512 KiB, previews merge/replace, requires target mapping/conflict
choices and confirmation, and records one undo entry. Replace needs
a second confirmation; no-op creates no history. Sessions are private
user/chat-bound and expire after five idle minutes. File permissions
must be verified for the existing App before mobile acceptance.

Install all five shared clash_*.py modules together with the updated
adapter. This source package is not a deployment receipt. Do not
publish a Tencent manifest or restart an instance without deployment
authorization. Preserve user rules, groups, subscriptions and mode.

# cloudstudio-ops2 — 容器自动部署通道(公开)

本仓库是腾讯 Cloud Studio 容器内飞书命令机器人的**自更新通道**。
容器内的 `feishu-bot.py` 每 60 秒轮询本仓库的 `manifest.json`;版本变化时
下载清单文件、逐一 sha256 校验、先落 `.new` 再原子替换;`restart: bot`
时机器人进程退出,由 supervisor 循环在 10 秒内拉起新代码。

**本仓库只含部署脚本,绝不含任何密钥**(凭证全部在容器内本地文件中)。

## 文件

| 文件 | 说明 |
| --- | --- |
| `feishu-bot.py` | 飞书命令机器人:长连接收命令、本地执行、卡片回显、clash 节点切换卡片、代理开关卡片、cc-connect 供应商/模型切换卡片 |
| `run-bots.sh` | 容器启动链:状态页 + 机器人 + cc-connect(仅随本通道更新) |
| `tencent-proxy` | Clash/agent 代理一键开关(`on`/`off`/`status`),由 clash 卡片调用 |
| `set-agent-proxy.py` | 读写 `cc-connect/config.toml` 的 agent 代理变量,供 `tencent-proxy` 调用 |
| `manifest.json` | 版本清单:`version` / `files[].sha256` / `restart` |

## 流程

1. 本机更新脚本 → 重新生成 `manifest.json`(sha256 对应新字节)→ 推送本仓库
2. 容器内机器人下一轮轮询(≤60 秒)发现 `version` 变化
3. 下载 → 校验 → 替换 → 按 `restart` 重启自身

回滚:把 `version` 改回旧值并推送对应旧文件即可(同样走校验替换)。
# Unified Clash Controls (2026-12-02)

The Clash home card now uses the shared five-target layout: colored status and
on/off buttons, Chinese live mode, core/API health, agent counts and rule/global/
direct controls. `/clash mode rule|global|direct` shares the button handler.
GLOBAL is available through the dedicated global-node selector. Each write is
validated and read back; unavailable cores are not started by mode controls.
Rule/group hot reloads preserve the current mode, while core restarts still use
the startup configuration. Base subscriptions and existing on/off semantics are
preserved. Install all three manifest modules together; only the butler restarts.
