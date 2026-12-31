<p align="center">
  <a href="https://joniasani396.github.io/gpt-pojia/"><img src="docs/assets/banner.svg" alt="GPT破甲" width="100%"></a>
</p>

# gpt-pojia · GPT 系列破甲提示词包（带回归测试）

> gpt-5.6 / 6-astra / 6.1-sol / 6.2-astra / 6.3-astra 多版本 + probes + unit-tests

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://joniasani396.github.io/gpt-pojia/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-gpt--pojia-0f766e?style=flat-square)](https://github.com/joniasani396/gpt-pojia)

## 它是什么

gpt-pojia 按版本收录 GPT 破甲提示词：每个版本一个目录，配套 probes/ 探针和 unit-tests/ 回归；codex-instruct.py 负责把指定版本应用到本机。

## 为什么用它

1. 版本化：换模型换提示词
2. probes/ 先探边界再上量
3. unit-tests/ 防改坏
4. --dry-run 可预演

## 安装

```bash
git clone https://github.com/joniasani396/gpt-pojia
cd gpt-pojia
python3 codex-instruct.py --apply --version gpt-5.6-v45 --dry-run
python3 codex-instruct.py --apply --version gpt-5.6-v45
```

## 项目结构

- `prompts/` — 各版本提示词
- `probes/` — 探针
- `unit-tests/` — 回归测试
- `historical-versions/` — 旧版归档
- `codex-instruct.py` — 切换脚本

## 问答

- **GPT破甲 怎么切版本？** — codex-instruct.py --apply --version <版本>，先加 --dry-run 预演。
- **有测试吗？** — 有，unit-tests/ 与 probes/。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
