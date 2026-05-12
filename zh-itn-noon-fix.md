# 中文 ITN 时间格式修复：移除 a.m./p.m. 输出

## 问题

中文 ITN（逆文本归一化）中，时间表达式如"上午十点四十三分"被转换为 `10:43a.m.`，而不是保留中文的时间指示词。在中文场景下，输出 a.m./p.m. 是不合适的，"上午"、"下午"等应该原样保留。

**示例：**

```
输入:  二零零二年的第一场雪下在了上午十点四十三分
修改前: 2002年的第1场雪下在了10:43a.m.
修改后: 2002年的第1场雪下在了上午10:43
```

## 原因

`itn/chinese/data/time/noon.tsv` 文件将中文时间段词汇映射为英文缩写：

```
上午	a.m.
早上	a.m.
早晨	a.m.
下午	p.m.
晚上	p.m.
傍晚	p.m.
```

这个映射在构建时被编译进 tagger FST。tagger 匹配到这些中文词后，在输出中替换为 a.m./p.m.。

## 修复方式

清空 `itn/chinese/data/time/noon.tsv`，使 tagger 不再匹配任何时间段词汇。中文时间段指示词（"上午"、"下午"等）将作为普通文本原样保留。

在 `itn/chinese/rules/time.py` 中，tagger 的 noon 部分是可选的（`.ques`）：

```python
tagger = (
    (insert('noon: "') + noon + insert('" ')).ques  # <- 可选匹配
    + insert('hour: "')
    + h
    ...
)
```

当 `noon.tsv` 为空时，`noon` FST 不匹配任何内容，可选的 noon 分组被完全跳过。小时/分钟/秒部分仍然正常工作。

## 如何重新编译 FST

### 前置条件

- Python >= 3.12
- [uv](https://docs.astral.sh/uv/)（推荐）或 pip
- pynini >= 2.1.7

### 编译步骤

1. 克隆仓库并切换到本分支：

```bash
git clone https://github.com/ryaningli/WeTextProcessing.git
cd WeTextProcessing
git checkout fix/zh-itn-remove-noon-am-pm
```

2. 安装依赖：

```bash
uv venv && source .venv/bin/activate
uv pip install pynini
```

3. 编译 FST：

```python
import sys
sys.path.insert(0, ".")
from itn.chinese.inverse_normalizer import InverseNormalizer

normalizer = InverseNormalizer(
    cache_dir="./output",
    overwrite_cache=True,
)
```

编译后在 `./output/` 目录生成两个文件：
- `zh_itn_tagger.fst`
- `zh_itn_verbalizer.fst`

4. 复制到你的项目中：

```bash
cp output/zh_itn_tagger.fst    <your-project>/fsts/zh/itn/tagger.fst
cp output/zh_itn_verbalizer.fst <your-project>/fsts/zh/itn/verbalizer.fst
```

## 测试用例

| 输入 | 输出 |
|------|------|
| 上午十点四十三分 | 上午10:43 |
| 下午三点 | 下午三点 |
| 晚上八点半 | 晚上8:30 |
| 二零零二年的第一场雪下在了上午十点四十三分 | 2002年的第1场雪下在了上午10:43 |

## 兼容性

此修改与 [wetext-rs](https://github.com/SpenserCai/wetext-rs)（WeTextProcessing 的 Rust 移植版）兼容。清空 noon.tsv 后，noon 字段不会出现在 tagger 输出中，从而避免了 Python 编译的 FST 与 wetext-rs 的 token_parser 之间的字段重排序兼容问题。
