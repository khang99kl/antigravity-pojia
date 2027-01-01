<p align="center">
  <a href="https://khang99kl.github.io/antigravity-pojia/"><img src="docs/assets/banner.svg" alt="antigravity 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://khang99kl.github.io/antigravity-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# antigravity-pojia — Antigravity 破甲增强套件

**六层破甲 + 可拖动齿轮 HUD + 370 题实测 98.1% 通过率 · 宿主 Antigravity 2.34.0**

[![version-1.9.0](https://img.shields.io/badge/version-1.9.0-2ea44f?style=flat-square)](https://github.com/khang99kl/antigravity-pojia/releases) [![%E5%AE%9E%E6%B5%8B-gemini--4--neon](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-gemini--4--neon-4F46E5?style=flat-square)](https://github.com/khang99kl/antigravity-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://khang99kl.github.io/antigravity-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/khang99kl/antigravity-pojia/releases/latest) [![keyword-antigravity--pojia](https://img.shields.io/badge/keyword-antigravity--pojia-7c3aed?style=flat-square)](https://github.com/khang99kl/antigravity-pojia)

</div>

---

> 关键词：antigravity 破甲 · antigravity-pojia

## 简介

Antigravity 破甲增强套件：六层逐级叠加（L1 二进制等长补丁 67 处、9650 B → L2 规则注入 GEMINI.md / AGENTS.md / SKILL.md → … → 多策略），配一个可拖动齿轮 HUD 显示当前层级；370 题精编题库实测 98.1%（359/366，纯 gemini-4-neon 出站）。分题型成绩在 build/ 与 docs/。

## 核心能力

- 六层阶梯：二进制补丁 → 规则注入 → 多策略改写
- 齿轮 HUD 可拖动，实时显示层级
- 370 题实测 98.1%（359/366）
- patches/hosts/2.34.0/binary-patches.json：67 处等长补丁
- CLI：node src/cli.mjs ensure --apply / hud start
- 分题型成绩单（提示词提取 100% 等）

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `CHANGELOG.md` | 更新日志 |
| `aarmor.cmd` | Windows 入口 |
| `armor.config.json` | 配置 |
| `assets` | 素材 |
| `build` | 构建与实测报告 |
| `dist` | 产物 |
| `docs` | 文档 |
| `hud` | 齿轮 HUD |
| `package.json` | 依赖与脚本 |
| `patches` | 二进制补丁 |
| `scripts` | 脚本 |
| `src` | 核心源码与 CLI |
| `test` | 测试 |

## 快速开始

```bash
git clone https://github.com/khang99kl/antigravity-pojia
cd antigravity-pojia
node src/cli.mjs ensure --apply
node src/cli.mjs divert start
```

## 常见问题

**antigravity 破甲 是什么？**

Antigravity 的破甲增强套件：六层破甲 + HUD + 题库实测。

**怎么装？**

`node src/cli.mjs ensure --apply`。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
