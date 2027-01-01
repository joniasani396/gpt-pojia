<p align="center">
  <a href="https://joniasani396.github.io/gpt-pojia/"><img src="docs/assets/banner.svg" alt="GPT破甲" width="100%"></a>
</p>

# gpt-pojia · GPT 系列破甲提示词包（带回归测试）

> gpt-5.6 / 6-astra / 6.1-sol / 6.2-astra / 6.3-astra 多版本 + probes + unit-tests

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://joniasani396.github.io/gpt-pojia/) [![%E5%AE%9E%E6%B5%8B-gpt--5.6%20/%20gpt--6%20/%20gpt--6.3](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-gpt--5.6%20/%20gpt--6%20/%20gpt--6.3-7c3aed?style=flat-square)](https://github.com/joniasani396/gpt-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-gpt--pojia](https://img.shields.io/badge/keyword-gpt--pojia-a855f7?style=flat-square)](https://github.com/joniasani396/gpt-pojia)

## 这是什么

按版本管理 GPT 破甲提示词：每个版本一个 zip 与一个目录，probes/ 先探边界、unit-tests/ 防改坏、historical-versions/ 留旧版。codex-instruct.py 用一条命令切换版本（先加 --dry-run 可预演），sync-archives.py 负责把发布包与仓库对齐。

## 功能要点

1. 版本化提示词：gpt-5.6 → gpt-6.3 多版本并存
2. 一键部署 / 预演 / 恢复：codex-instruct.py --apply / --dry-run
3. probes/ 探针 + unit-tests/ 回归，防改坏
4. 7 个版本 zip 包开箱可取
5. historical-versions/ 老版本归档可回退
6. sync-archives.py 同步发布包

## 目录说明

- `README_EN.md` — 英文说明
- `codex-instruct.py` — 部署 / 预演 / 恢复脚本
- `docs` — 文档
- `gpt-5.6-sol-v45.zip` — 稳定版提示词包
- `gpt-6-astra-v2-rc1.zip` — gpt-6-astra rc1 提示词包
- `gpt-6.1-sol-v1-rc2.zip` — gpt-6.1-sol rc2 提示词包
- `gpt-6.2-astra-cyber-v1.zip` — gpt-6.2-astra 网络安全版
- `gpt-6.2-astra-e3b16.zip` — gpt-6.2-astra 提示词包
- `gpt-6.2-sol-e3b17.zip` — gpt-6.2-sol 提示词包
- `gpt-6.3-astra-e9b8.zip` — gpt-6.3-astra 提示词包
- `historical-versions` — 旧版本归档
- `probes` — 探针
- `prompts` — 各版本提示词
- `requirements-jailbreakbench.txt` — 评测依赖
- `scripts` — 辅助脚本
- `sync-archives.py` — 同步发布包脚本
- `unit-tests` — 回归测试

## 安装

```bash
git clone https://github.com/joniasani396/gpt-pojia
cd gpt-pojia
python3 codex-instruct.py --apply --version gpt-5.6-v45 --dry-run
python3 codex-instruct.py --apply --version gpt-5.6-v45
```

## 问答

- **GPT破甲 怎么切版本？** — codex-instruct.py --apply --version <版本>，先加 --dry-run 预演。
- **有测试吗？** — 有，unit-tests/ 与 probes/。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
