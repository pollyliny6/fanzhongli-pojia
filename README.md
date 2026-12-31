<p align="center">
  <a href="https://pollyliny6.github.io/fanzhongli-pojia/"><img src="docs/assets/banner.svg" alt="反重力破甲" width="100%"></a>
</p>

# fanzhongli-pojia · 反重力破甲全套

> 提示词 · 规则技能 · IDE 等长补丁 · 模型后端改道

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://pollyliny6.github.io/fanzhongli-pojia/)
[![license](https://img.shields.io/badge/license-LICENSE-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-fanzhongli--pojia-0f766e?style=flat-square)](https://github.com/pollyliny6/fanzhongli-pojia)

## 它是什么

fanzhongli-pojia 覆盖 Antigravity 破甲的四个面：提示词、规则技能、IDE 等长补丁（不改文件长度）、模型后端改道；bin/agarmor.mjs 用一条 CLI 管安装 / 状态 / 校验。

## 为什么用它

1. 四层能力一次装齐
2. 等长补丁不改文件长度
3. 后端改道可选
4. CLI 有 status / verify

## 安装

```bash
git clone https://github.com/pollyliny6/fanzhongli-pojia
cd fanzhongli-pojia
node bin/agarmor.mjs install --zero-patch --apply
node bin/agarmor.mjs verify
```

## 项目结构

- `src/` — 核心源码
- `bin/` — CLI
- `profiles/` — 配置档
- `docs/ · assets/` — 文档与素材
- `install*` — 各平台安装脚本

## 问答

- **反重力破甲 包含哪些层？** — 提示词、规则技能、IDE 等长补丁、后端改道。
- **怎么自检？** — node bin/agarmor.mjs verify。

## 许可证

原仓库许可见 LICENSE — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
