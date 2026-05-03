# onezion-wechat-mac-mcp

Mac 微信全功能方案：**读消息** + **发消息**，完整踩坑记录。

## 架构

```
┌─────────────────────────────────────────────────────────┐
│                    Your AI Agent                        │
├──────────────────┬──────────────────────────────────────┤
│  HTTP API / CLI  │  桌面控制层                          │
│       ▼          │       ▼                              │
│  chatlog_alpha   │  AppleScript + OCR + pyautogui       │
│  (端口 5030)     │  (onezion-desktop-control-for-macos) │
│                  │                                      │
│  读历史、搜索、  │  截图 → OCR → 点击 → 粘贴 → 回车    │
│  联系人、群聊    │                                      │
└────────┬─────────┴──────────────┬───────────────────────┘
         │                        │
   解密本地 SQLite          macOS Accessibility API
   数据库（内存扫描）        + 截图 OCR + pyautogui
         │                        │
┌────────▼────────────────────────▼───────────────────────┐
│                 WeChat for Mac (4.1.9)                  │
└─────────────────────────────────────────────────────────┘
```

## 组件

| 组件 | 功能 | 状态 |
|------|------|------|
| [chatlog_alpha](https://github.com/teest114514/chatlog_alpha) | 读聊天记录 (HTTP API + MCP SSE) | ✅ 稳定 |
| 桌面控制 skill | 发消息 (截图+OCR+AppleScript) | ✅ 可用 |
| [WeChat-MCP](https://github.com/BiboyQG/WeChat-MCP) | 发消息 (Accessibility API) | ⚠️ 4.1.9 兼容问题 |
| [wechat-db-decrypt-macos](https://github.com/Thearas/wechat-db-decrypt-macos) | 备选读取方案 | ✅ 可用 |

## 快速开始

### 1. 安装依赖

```bash
brew install sqlcipher
pip install fastmcp wechat-mcp-server
```

### 2. 启动 chatlog（读消息）

```bash
cd ~/wechat-tools/chatlog_alpha && sudo ./chatlog
# 在 TUI 里获取密钥 → 启动 HTTP 服务
# 访问 http://127.0.0.1:5030/
```

### 3. 读取消息

```bash
# 会话列表
curl 'http://127.0.0.1:5030/api/v1/sessions?format=json&limit=10'

# 聊天历史
curl 'http://127.0.0.1:5030/api/v1/history?chat=群名&limit=50&format=json'

# CLI 方式
cd ~/wechat-tools/chatlog_alpha && ./chatlog http call --endpoint search --query keyword=关键词 --query limit=20
```

### 4. 发送消息（桌面控制）

```bash
SKILL_DIR=~/.workbuddy/skills/onezion-desktop-control-for-macos/scripts

# 激活微信 → 搜索联系人 → 输入消息 → 回车
python $SKILL_DIR/applescript_app.py --action activate --app "WeChat"
```

## 踩坑记录

### 1. `task_for_pid` 权限不足

**症状**: `scan memory failed, code=-2`

**原因**: macOS 不允许读取有签名的进程内存

**解决**:
```bash
# 去掉冲突的 VLC 插件签名
codesign --remove-signature /Applications/WeChat.app/Contents/Frameworks/vlc_plugins/librtp_mpeg4_plugin.dylib

# ad-hoc 重签微信
codesign --force --deep --sign - /Applications/WeChat.app

# 重启微信
killall WeChat && open /Applications/WeChat.app
```

### 2. chatlog TUI 密钥不存在

**症状**: Keys Status: 不存在，HTTP Server: 未启动

**解决**: TUI 里用方向键选「重启并获取密钥」→ 等微信重启登录 → 密钥自动提取

### 3. WeChat-MCP 搜索功能失效

**症状**: `Could not find WeChat search results list via Accessibility API`

**原因**: WeChat 4.1.9 的搜索 UI Accessibility 树结构变了，AXTitle 为空

**解决**: 改用桌面控制 skill（截图 + OCR + pyautogui）

### 4. chatlog 主仓库下架

`sjzar/chatlog` 被微信官方合规函搞下架（2025-10），改用 fork `teest114514/chatlog_alpha`

### 5. Go 构建 chatlog 失败

**原因**: 需要 CGO（依赖 sqlite3）

**解决**: `CGO_ENABLED=1 go build -trimpath -ldflags '-w -s' -o chatlog .`

## 权限配置

- **Accessibility（辅助功能）**: 系统设置 → 隐私与安全性 → 辅助功能 → 添加终端
- **Screen Recording（屏幕录制）**: 系统设置 → 隐私与安全性 → 屏幕录制 → 添加终端
- **sudo**: chatlog 内存扫描需要

## 关闭微信自动更新

```bash
defaults write com.tencent.xinWeChat AutoUpdateEnabled -bool false
```

每次微信大版本更新后，需要重新执行签名修复。

## License

MIT
