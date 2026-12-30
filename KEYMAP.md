# 个人键盘映射（CH57x 6 键 + 1 旋钮）

`ch57x-keyboard-tool` 是上游仓库（kriomant/ch57x-keyboard-tool）的 clone，
`README.md` 是上游文档，所以个人映射单独放这份文件。

> 设备：vendor `0x1189` / product `0x8890`，model = `ch57x-2`
> 配置文件：`6key-keyboard.yaml`（3 层内容一致，无需切层）
> LED：Mode 1（常亮）

## 物理布局与映射

```
┌──────────┬──────────────────┬─────────────────┐
│  K1      │  K2              │  K3             │
│  ↑ Up    │  workspace 切换  │  pane 切换      │
├──────────┼──────────────────┼─────────────────┤
│  K4      │  K5              │  K6             │
│  ↓ Down  │  Escape          │  rcmd（语音）   │
└──────────┴──────────────────┴─────────────────┘
                         🎛️ 旋钮
                 CCW = Page Up
                 CW  = Page Down
                 Press = Enter
```

| 键 | 映射值 | 功能 | 依赖 |
|----|--------|------|------|
| K1 | `up` | 方向键 ↑ | — |
| K2 | `ctrl-alt-rightbracket` (`ctrl+alt+]`) | workspace 切换 | rex `session.next` |
| K3 | `ctrl-shift-rightbracket` (`ctrl+shift+]`) | pane 切换 | rex `pane.focus_next` |
| K4 | `down` | 方向键 ↓ | — |
| K5 | `escape` | Escape | — |
| K6 | `rcmd` | Right Command（语音输入触发） | 语音输入工具 |
| 🎛️ CCW | `pageup` | Page Up（浏览上下文） | — |
| 🎛️ CW | `pagedown` | Page Down（浏览上下文） | — |
| 🎛️ Press | `enter` | Enter | — |

## 3 键版（旧配置，`my-keyboard.yaml`）

| 键 | 映射值 | 功能 |
|----|--------|------|
| K1 | `ctrl-alt-rightbracket` | workspace 切换 |
| K2 | `ctrl-shift-rightbracket` | pane 切换 |
| K3 | `rcmd` | 语音触发 |
| 🎛️ | 同上 | Page Up / Page Down / Enter |

## rex 侧依赖（`~/.config/rex/init.lua`）

```lua
rex.bind("ctrl+shift+]", "pane.focus_next")
rex.bind("ctrl+shift+[", "pane.focus_previous")
rex.bind("ctrl+alt+]", "session.next")      -- herdr 的 next_workspace 迁过来
```

注意：`session.next` 在只有 1 个 session 时不会有反应；如果「workspace」
指的是 rex 的 window/tab，对应 action 是 `session.focus_next_window`。

## 上传 / 验证

```sh
cd ~/Workspace/ch57x-keyboard-tool
ch57x-keyboard-tool validate 6key-keyboard.yaml
ch57x-keyboard-tool upload  6key-keyboard.yaml
ch57x-keyboard-tool led 1     # LED Mode 1 常亮
```

## 排错记录

- **按键无反应**：先 `ioreg -p IOUSB -l -w 0 | grep -E "idVendor|idProduct"`
  或 `hidutil list | grep 0x1189`，确认键盘真的在 USB 上枚举了。
- **主键盘粘滞键感**：小键盘如果留下未释放的修饰键，会叠加到蓝牙主键盘上
  （macOS 修饰键状态是跨设备聚合的）。当时是用 IOKit HID 报告监听抓到
  `0x1189:0x8890` 的按键报文（modifiers 字节 + 6 个 keycode）定位的。
