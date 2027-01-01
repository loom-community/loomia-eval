# loomia-eval

[English](README.md) | [简体中文](README.zh-CN.md)

`loomia-eval` 是教学链路 `loomia → loomia-train → loomia-infer → loomia-eval` 中一个
小型、仅本地的评测框架。它用 SHA-256 固定任务文件的精确字节，通过 adapter 边界运行
显式声明的 scorer 操作，并产出确定性的 JSON 与 Markdown 报告。它不是生产基础设施，
也不是质量排行榜。

## 精确的离线命令

在本目录下运行：

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -t .
PYTHONPATH=src python3 -m compileall -q src tests
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --config-json '{"scorer":"fixture-v1"}' \
  --json-out /tmp/loomia-eval.json \
  --markdown-out /tmp/loomia-eval.md
```

该命令只使用确定性 fixture，不接触网络。fixture 是机制/测试数据，不是训练好的模型，
也不构成 benchmark 宣称。要在运行前固定任务字节，加上 `--expected-sha256`，摘要由
以下命令打印：

```sh
shasum -a 256 fixtures/tiny_tasks.jsonl
```

做 baseline 门禁时，先写一份报告，再用 `--baseline /tmp/loomia-eval.json`、必需指标
和显式容差跑另一份报告：

```sh
PYTHONPATH=src python3 -m loomia_eval.cli \
  --tasks fixtures/tiny_tasks.jsonl \
  --checkpoint fixtures/tiny_checkpoint.json \
  --seed 17 \
  --baseline /tmp/loomia-eval.json \
  --required-metric ppl --tolerance ppl=0.0 \
  --required-metric bpb --tolerance bpb=0.0 \
  --required-metric multiple_choice_accuracy --tolerance multiple_choice_accuracy=0.0 \
  --required-metric generation_contains_accuracy --tolerance generation_contains_accuracy=0.0 \
  --json-out /tmp/loomia-eval-gated.json \
  --markdown-out /tmp/loomia-eval-gated.md
```

只有当 baseline 兼容且每个必需指标都满足其显式容差时，门禁才以 `0` 退出；回归/不完整
运行以 `1` 退出，非法输入以 `2` 退出。不存在隐式的通用阈值。

## 任务 JSONL schema

每个非空行是一个 JSON 对象。ID 必须唯一。支持的记录类型：

```json
{"id":"p1","kind":"ppl_bpb","tokens":[1,2,3],"byte_count":3}
{"id":"m1","kind":"multiple_choice","context":"2+2=","choices":["3","4"],"answer":1}
{"id":"g1","kind":"generation","prompt":"hello","target":"world","mode":"contains","max_tokens":32}
```

`ppl_bpb` 要求非负整数 token 和非负字节数；空 token 序列和零字节能通过 schema 校验，
但会得到显式的 scorer 错误，而不是 `NaN` 或编造的分数。multiple-choice 用选项
log-likelihood 求和，平局时取最小下标。generation 只支持字面 `exact` 与 `contains`，
不做归一化，也没有语义裁判。

`TaskSet.load` 记录精确输入字节的 SHA-256、schema 版本和任务数。`--expected-sha256`
在任何摘要不符时 fail closed。畸形 JSON、空行、重复 ID、未知 kind、缺字段、非法类型
都会显式失败。

## Adapter 契约

公开 adapter 协议只暴露：

- `token_logprobs(tokens)`，用于 PPL/BPB；
- `choice_loglikelihood(context, choice)`，用于 multiple choice；
- `generate(prompt, max_tokens, seed)`，用于字面生成；
- 非机密 identity 和显式声明的能力集合。

`LocalCheckpointAdapter` 读取确定性 fixture 使用的小型 `loomia-eval-checkpoint-v1`
JSON 交换格式。它**不**宣称加载真实训练出的 `.pt` checkpoint。未来的真实 adapter
必须使用 loomia 的公开模型/tokenizer 契约，并保留 checkpoint identity。

`OpenAICompatibleAdapter` 是一个窄化的 `/v1/completions` 边界。网络默认禁用，每次
endpoint 调用都要求 `allow_network=True`。未经显式开启，不会尝试任何 URL 操作。
最小 endpoint 契约只声明 generation；PPL/BPB 与 multiple-choice 明确不支持，除非
endpoint 契约扩展出 token 级 log-probability。凭证只接受显式参数或 `OPENAI_API_KEY`
环境变量，绝不放入 identity、任务或报告。测试从不调用外部 endpoint。

## 报告与可复现性

报告从同一份结果列表派生，包含：

- 精确的任务清单与 adapter identity；
- seed、JSON 配置快照、Python 环境元数据；
- 每任务 `ok`、`unsupported` 或 `error` 结果；
- PPL/BPB、multiple-choice 准确率、exact/contains 聚合指标；
- baseline diff，标出不兼容、新增/删除任务、缺失指标和数值变化。

`render_json(report)` 与 `render_markdown(report)` 从同一对象派生两种格式。除非显式
提供，否则省略墙钟时间戳，因此固定的任务字节、adapter fixture、seed、配置和时间戳
产出稳定报告。报告包含公式与分母：PPL 为 `exp(-sum(logprob)/tokens)`，BPB 为
`-sum(logprob)/(ln(2)*bytes)`。

fixture 报告在两种格式中包含相同的聚合值：

```json
{
  "metrics": {
    "bpb": 0.2885390081777927,
    "generation_contains_accuracy": 1.0,
    "multiple_choice_accuracy": 1.0,
    "ppl": 1.2214027581601699
  },
  "summary": { "error": 0, "ok": 3, "total": 3, "unsupported": 0 }
}
```

Markdown 报告把指标渲染成表格（`Metric | Value`），每任务一行；提供 `--baseline` 时
再加一节 `Baseline diff`。

## 范围与非目标

本包刻意不包含：LLM-as-judge、大而全的 benchmark 目录、排行榜、数据下载、托管数据集、
分布式执行、训练、checkpoint 晋升、部署、遥测、生产监控。它不导入 `loomia-infer`
内部实现，也不检查 Infer 的 cache 或 scheduler。Infer 的 cache-on/cache-off 等价性与
刻意设置的 mutation gate 仍属于 Infer/模型侧的验收要求。

在真实、许可证清晰的 `loomia-mini` 数据集与训练 checkpoint 存在之前，无法给出有意义
的 PPL 或生成质量/性能宣称。内置的 tiny fixture 只验证机制；绝不能把它当作语言质量
证据。真实 checkpoint 集成也仍受阻于尚未商定的 loomia 公开 cache/模型/tokenizer 契约
与 checkpoint identity。
