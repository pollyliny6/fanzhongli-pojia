<p align="center">
  <a href="https://pollyliny6.github.io/fanzhongli-pojia/"><img src="docs/assets/banner.svg" alt="反重力破甲" width="100%"></a>
</p>

# fanzhongli-pojia · 反重力破甲全套

> 提示词 · 规则技能 · IDE 等长补丁 · 模型后端改道

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://pollyliny6.github.io/fanzhongli-pojia/) [![version-4.0.6](https://img.shields.io/badge/version-4.0.6-0f766e?style=flat-square)](https://github.com/pollyliny6/fanzhongli-pojia/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-fanzhongli--pojia](https://img.shields.io/badge/keyword-fanzhongli--pojia-a855f7?style=flat-square)](https://github.com/pollyliny6/fanzhongli-pojia)

## 这是什么

反重力破甲的全家桶：提示词、规则技能、IDE 等长补丁、模型后端改道四块一次装齐；三平台脚本（cmd / ps1 / sh）与中文入口（点我开始、一键安装、卸载、验证、升级）；配置文件放 profiles/，改道代理 start-proxy.* 可单独起。

## 功能要点

1. 四层：提示词、规则技能、IDE 等长补丁、后端改道
2. 等长补丁：改字节不改文件长度
3. 一条命令：install / verify / uninstall
4. 三平台脚本：cmd / ps1 / sh + 中文入口
5. profiles/ 配置档可切换
6. 校验脚本 verify.cmd / verify.ps1

## 目录说明

- `00-点我开始.cmd` — 一键入口
- `LINUX.md` — Linux 说明
- `MACOS.md` — macOS 说明
- `README_CN.md` — 中文说明
- `README_EN.md` — 英文说明
- `assets` — 素材
- `bin` — CLI
- `docs` — 文档
- `ensure-proxy.vbs` — 代理保活
- `fanzhongli-pojia.config.json` — 主配置
- `install-linux.sh` — Linux 安装
- `install-zero-patch.cmd` — 零补丁安装
- `install.cmd` — Windows 安装
- `install.ps1` — PowerShell 安装
- `install.sh` — Linux/macOS 安装
- `package.json` — 依赖与脚本
- `profiles` — 配置档
- `relnotes-v3.2.0.md` — 旧版发布说明
- `relnotes-v3.3.0.md` — 旧版发布说明
- `scripts` — 脚本
- `src` — 核心源码
- `start-proxy.cmd` — 起改道代理
- `start-proxy.ps1` — 起改道代理
- `start-proxy.sh` — 起改道代理（类 Unix）
- `start.sh` — 启动
- `tests` — 目录
- `uninstall-linux.sh` — Linux 卸载
- `uninstall.cmd` — 卸载
- `uninstall.ps1` — PowerShell 卸载
- `uninstall.sh` — 类 Unix 卸载
- `verify.cmd` — 校验（cmd）
- `verify.ps1` — 校验（PowerShell）
- `使用教程.md` — 中文教程
- `使用说明.txt` — 使用说明
- `修正代理.cmd` — 代理修正
- `升级.cmd` — 中文升级入口
- `卸载.cmd` — 中文卸载入口
- `安装.cmd` — 中文安装入口
- `改我破甲.cmd` — 改配置入口
- `验证.cmd` — 中文验证入口

## 安装

```bash
git clone https://github.com/pollyliny6/fanzhongli-pojia
cd fanzhongli-pojia
node bin/agarmor.mjs install --zero-patch --apply
node bin/agarmor.mjs verify
```

## 问答

- **反重力破甲 包含哪些层？** — 提示词、规则技能、IDE 等长补丁、后端改道。
- **怎么自检？** — node bin/agarmor.mjs verify。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
