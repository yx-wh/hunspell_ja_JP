# AGENTS.md

## 绝对不要用本机 hunspell CLI 验证日文/中文

本机 Hunspell 1.7.2 的 CLI 对 CJK 汉字有 bug，`hunspell -m` 的
`spell`、`stem`、`analyze` 结果不可信，甚至会对汉字直接空输出。参见：

- https://mumulhl.eu.org/Ciyue/zh/internals/word-forms.html

复现（中文词典）：

```bash
printf '发\n' | hunspell -d /home/yx/git/hunspell_zh_CN/zh_CN -m
# 空输出

printf '发\n' | ../mazegaki-dic/tools/hunspell_probe \
  /home/yx/git/hunspell_zh_CN/zh_CN.aff \
  /home/yx/git/hunspell_zh_CN/zh_CN.dic
# 发	1	發;髮
```

验证 `ja_JP.aff` / `ja_JP.dic` 时只使用：

1. `../mazegaki-dic/tools/hunspell_probe`（libhunspell C++ API，
   输出 `word<TAB>spell<TAB>st...`）
2. 直接调用 libhunspell API 的 `spell()` / `analyze()` / `stem()`
3. GoldenDict-ng 或 Ciyue 的实际查词行为

不要根据 `hunspell -m`、`hunspell -l` 或 CLI 的 `spell` 输出判断对错，也不要
根据 CLI 是否报错来判断 `.aff` 是否解析成功；这些结果可能是 CLI 自身的 bug。

## Hunspell 版本兼容

CLI 里至少有三层编码：

- `dic_enc`：词典 `.aff` 的 `SET`
- `io_enc`：CLI 读入的文本/输入流编码（文件、stdin 或 `-i`）
- `ui_enc`：终端/locale 编码（`LANG` / `LC_CTYPE`）

1.7.2 的 `-m` / `-s` 把输入词按 `io_enc` 原样打印，却把 stem 转成
`ui_enc`；CJK 下两边不一致会乱码或空输出。修复是 `8d53903`
（Resolves #186），从 **1.7.4** 起包含。

1.7.3 又引入了 [`hunspell#1171`](https://github.com/hunspell/hunspell/issues/1171)：
`HashMgr::add_word()` 把「同 head、无 affix flag」的行当重复，不比较
`HENTRY_DATA`，于是：

```text
发 st:發
发 st:髮
```

只留第一行，`髮` 静默消失；`spell("发")` 仍是 true。workaround 是给同 head
多行加未定义的两字符旗标（本项目用 `Zz`，`hunspell_zh_CN` 用 `Xx`）。

| 版本 | CLI 汉字输出 | #1171 |
|---|---|---|
| ≤ 1.7.2 | 坏 | 无 |
| 1.7.3 | 坏 | 有 |
| 1.7.4–1.7.6 | 已修 | 仍有 |
| ≥ 1.7.7（含 `cca6830`） | 已修 | 已修 |

`cca6830` 在 v1.7.6 之后，目前没有 release 包含它。因此在所有目标运行库
都 ≥ 1.7.7 之前：

- 不要移除 `Zz` workaround；
- 验证必须看 `analyze()` / `stem()`，不能只看 `spell()`。

## 本仓库约定

- `ja_JP.dic` 由 `../mazegaki-dic` 生成后复制进来，是入库交付物。
- `ja_JP.aff` 只在本仓库维护，生成脚本不要反向复制它。
- `Zz` 必须保持未定义；同 head 多行由生成链的 `add_homonym_flag.py` 补。
- `W0` 也必须保持未定义（零 okurigana 汉字语干的标记）。不要写
  `SFX W0 Y 0`；Hunspell 解析到零规则头后会停止加载后续 SFX。
- 新增文语旗标后先跑 `python3 ../mazegaki-dic/lint_aff.py ja_JP.aff`，
  再用 `hunspell_probe` 跑回归。
