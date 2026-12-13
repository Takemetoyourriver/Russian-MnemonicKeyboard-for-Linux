[English](README.ENG.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md)

# 适用于 Linux 的俄语助记键输入法（RU-Mnemonic for m17n）

## 项目简介

我刚从 Windows 转到 Linux（Ubuntu），原以为 Windows 上常见的核心体验大多已经有了对应的方案，但实际用下来，熟悉的工具和布局差异还是挺大的——尤其是我习惯使用的俄语助记键（Russian Mnemonic）输入法。Linux系统中自带和常见的俄语布局与我以前所熟悉的习惯差异较大，因此我基于 `m17n` 编写了 `ru-mnemonic-ms.mim`，希望在 Linux 上尽可能还原 Windows 微软俄语助记键的打字手感。

## 适用环境

- Linux / Ubuntu + `ibus-m17n`

## 安装与启用方法

1. 首先，你需要确认你的环境中已安装 `ibus-m17n` 与 `m17n` 数据库：
   ```bash
   dpkg -l | grep -E 'ibus-m17n|m17n-db' || true

2. 创建并检查用户级配置目录 ~/.m17n.d 是否存在：
   ```Bash
   mkdir -p ~/.m17n.d && ls -ld ~/.m17n.d
   
3. 配置 ru-mnemonic-ms.mim 文件（二选一）：
   
  - 方法一，把.mim文件放到用户主目录下（适合单用户）： ~/.m17n.d/ru-mnemonic-ms.mim，无需 sudo 权限。
  - 
  - 方法二，把文件放入系统目录（全系统可用）： /usr/share/m17n/ru-mnemonic-ms.mim，需要 sudo 权限。

5. 重启 IBus 使新配置生效；

6. 然后在系统设置里添加该输入源（在我的OS环境下，它的名称显示为： Russian (ru-mnemonic-ms(m17n))）。

## 键位与特殊组合说明

整体键位映射参考了微软官方文档说明编写：
https://learn.microsoft.com/zh-cn/globalization/keyboards/kbdrum#main

除了有一点不同于“微软俄语助记键输入法”，那就是——“右AltGr 键”，微软官方的方案是按 「右AltGr」 + 「`」 (VK_OEM_3键) 触发后，松开 「右AltGr」，再按 e→ 出ё； 按 空格 → 应出 ¨；按 `` → 应出 ` 。 
不过在 m17n 的 (trans ...) 表里，“普通字符或双键序列”指的是连续输入两个字符/按键（比如先按一下某个字符进入等待，再按 e），而不是按住修饰键 AltGr。
我之前测试 (((G-) "e") "ё")没生效，才发现是因为m17n` 对带修饰键的多步序列支持有限。
不得不改成连按2次等号键（==）来实现对应输入。

注意：在 m17n 的 ibus-m17n 实现中，带修饰键前缀的组合序列 (((G-) "e") "ё")能否在松开右 Alt 后继续等下一个键，取决于当前m17n-lib/ibus-m17n版本对多键组合的解析方式。

另外，我几乎可以说是一个俄语初学者，对于输入俄语还在新手阶段，即使以前在windows下使用“微软的俄语助记键输入法”时，很多特殊符号我都找不到在键盘的哪里，我只好切换回我熟悉的中文输入法找出特殊符号，然后再切换回“微软俄语助记键输入法”。如果有俄语母语者肯提供更改意见，会非常感激。
