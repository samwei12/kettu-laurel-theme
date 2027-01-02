# Laurel 主题（Kettu 版）

高对比度中性画布搭配 Laurel 植物点缀的 [Kettu](https://www.kettu.sh) 双色主题，移植自 [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme)。

## 包含内容

- **浅色 / 深色双模式**（`kettuTheme: 2`，每个模式 117 个配色 Token）
  - **Laurel Light**：纯净高对比中性白画布（`#ffffff`、`#f6f7f6`、`#f4f4f5`、`#f5f5f7`）搭配深墨文字（`#111311`、`#404540`、`#595e59`）、橄榄绿主色（`#4d6e32`）与柿橘外链（`#b84414`）
  - **Laurel Dark**：深邃中性炭黑画布（`#141416`、`#0f1012`、`#1c1d20`、`#222428`、`#18191c`）搭配高对比文字（`#f2f4f7`、`#adb3bc`、`#8d939e`）、常青松绿主色（`#a0ca79`）与柿橘外链（`#f98b5d`）
- **配套代码高亮**：内置 TextMate 语法配色 `assets/laurel-light-code.json` 与 `assets/laurel-dark-code.json`
- **终端 ANSI 调色板**：浅/深色均配置完整的终端前景、背景、光标、选区与 16 色高对比 ANSI
- **封面预览图**：`assets/cover.png`（1600×1000 浅深双模式预览图）

## 推荐字体与跨工具搭配

Laurel V2 与 [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme) 及离线 HTML 阅读器共用同一套 **中性高对比画布 + 月桂植物点缀** 设计体系。

Kettu 推荐字体设置：

| 用途 | 字体 | 字号 |
| --- | --- | --- |
| 界面（UI） | `LXGW Bright` | `15px` |
| 正文 / 中文（Prose / CJK） | `LXGW Bright` | `18px` |
| 代码 / 终端（Code / Terminal） | `Maple Mono NF CN` | `16px` |

## 本地安装

### 方式一：通过 Kettu 界面导入

1. 打开 Kettu，进入 **Marketplace › Add › Folder or file**。
2. 选择本主题目录（或压缩后的 `.zip` 包）。
3. 点击 **Continue to install** 并切换使用 **Laurel**。

### 方式二：多机 Git 同步（免云账号登录）

在未登录 Marketplace 云账号的 macOS 设备上，可直接克隆本仓库并一键同步到 Kettu 本地主题目录：

```bash
# 首次克隆
git clone https://github.com/samwei12/kettu-laurel-theme.git ~/kettu-laurel-theme

# 安装或一键更新到 Kettu
git -C ~/kettu-laurel-theme pull --ff-only && \
  mkdir -p "$HOME/Library/Application Support/Kettu/themes/laurel/assets" && \
  cp ~/kettu-laurel-theme/theme.json "$HOME/Library/Application Support/Kettu/themes/laurel/" && \
  cp ~/kettu-laurel-theme/assets/* "$HOME/Library/Application Support/Kettu/themes/laurel/assets/"
```

更新完成后，在 Kettu 设置里切一次其他主题再切回 **Laurel**（或重启 Kettu）即可刷新生效。

## 致谢与协议

- 采用 MIT 协议，详见 [LICENSE](./LICENSE)。
- 移植自 [samwei12/orca-laurel-theme](https://github.com/samwei12/orca-laurel-theme)（MIT）。
- 配色灵感源于 [pengx17/logseq-laurel-theme](https://github.com/pengx17/logseq-laurel-theme)（MIT），后者基于 [PiotrSss/logseq-clean-themes](https://github.com/PiotrSss/logseq-clean-themes)（MIT）。
