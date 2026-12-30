<p align="center"><img width="96" height="96" src="assets/icon.png" alt="少敲 AI 输入法"></p>

# 少敲 AI 输入法 · ReplyKB

**少敲几个字，表达完整意思。** 选择适合自己系统的中文输入法。Mac 支持拼音、五笔 86 和混输。Windows 与 Ubuntu 提供离线拼音和固定短句补全预览版。

[官方网站](https://www.zhiyuanv.com/replykb.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [安装和卸载](https://www.zhiyuanv.com/replykb.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao#downloads) · [English](README.en.md) · [SHA-256](SHA256SUMS)

## 选择 0.1.2 安装包

| 系统 | 官方下载 | 第一次使用 |
| --- | --- | --- |
| macOS 14 及以上，Apple 芯片或 Intel | [Mac 通用版](https://www.zhiyuanv.com/downloads/replykb/ReplyKB-0.1.2.dmg) | 打开“安装 少敲 AI 输入法”，在简体中文输入源中添加少敲。已通过苹果公证。 |
| Windows x64 预览版 | [TSF 安装器](https://www.zhiyuanv.com/downloads/replykb/ReplyKB-0.1.2-windows-x64.exe) | 在系统设置添加“中文（简体，中国）”，管理员安装后按 Win + 空格选择少敲。仅支持 TSF 的 64 位桌面应用，安装包尚未签名。 |
| Ubuntu 24.04 x64 预览版 | [IBus](https://www.zhiyuanv.com/downloads/replykb/ibus-replykb_0.1.2_amd64.deb) 或 [Fcitx5](https://www.zhiyuanv.com/downloads/replykb/fcitx5-replykb_0.1.2_amd64.deb) | 按当前框架二选一。已在 X11 和 GTK 输入框中测试。 |

Ubuntu 在下载目录运行以下命令中的一条，安装完成后注销并重新登录。在键盘输入源或 Fcitx5 配置中添加少敲。使用 Fcitx5 时避免在同一个进程中同时加载其他 Rime 插件。

```sh
# 使用 IBus
sudo apt install ./ibus-replykb_0.1.2_amd64.deb

# 使用 Fcitx5
sudo apt install ./fcitx5-replykb_0.1.2_amd64.deb
```

## 试一试

- **Mac**　开启智能联想后，输入开头，看到合适的续写按 Tab 采纳。开启简写扩写后，可以输入「分析 页面 性能 方案」，按 Control + 分号查看建议。你决定是否采纳和发送。
- **Windows 和 Ubuntu**　输入 `shoudao`，按 Tab 填入“收到了，谢谢。”。按空格仍然选普通拼音候选。按 Esc 可取消。预览版没有五笔、个人记忆、屏幕识别或云端 AI。

![Mac 版智能联想、英文补全和回复示例](assets/typing.webp)

## 安装指南与常见问题

[Mac 五笔拼音混输](https://www.zhiyuanv.com/replykb-mac-pinyin-wubi.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [Windows 切换和排查](https://www.zhiyuanv.com/replykb-windows-pinyin.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao) · [Ubuntu 选 IBus 还是 Fcitx5](https://www.zhiyuanv.com/replykb-ubuntu-chinese-input.html?utm_source=github&utm_medium=referral&utm_campaign=shaoqiao)

Mac 首次安装也可查看[发布者维护的 Homebrew Cask](https://github.com/gifts1912/homebrew-tap/blob/main/Casks/replykb.rb)，然后运行 `brew install --cask gifts1912/tap/replykb`。注销并重新登录后添加输入源。已经使用 DMG 安装的用户请沿用原安装方式。

## 隐私与价格

基础输入免费。Mac 智能联想和回复建议为可选 Pro 功能，具体以[官网说明](https://www.zhiyuanv.com/replykb.html#pricing)为准。屏幕识别可单独关闭。使用云端 AI 时，当前输入和被选中的相关窗口文字或资料片段可能发给云端。不要在反馈中提供私人聊天、词库或密钥。

这是官方产品介绍和下载索引。应用为专有软件。本仓库不发布输入法源代码。
