# Dense 逐题评测结果

统一评测包含 24 个实验条件、79,914 条预测。同一题在不同模型、协议或复测中各有一条记录。每个条件的样本数、质量均值、token 合计、推理耗时合计（毫秒）和通信量合计（字节）见 [totals.csv](totals.csv)。

按 `directory` 打开对应的条件目录。[M3 HumanEval 逐题明细](dense_original_data_v1/m3_sender_qwen3_4b__receiver_qwen3_0.6b/humaneval/protocol_a/per_question.csv) 可以直接用表格软件查看。原始预测、参考答案、评分与分阶段计量保存在同目录的 `predictions.jsonl.gz`，解压后与原运行文件逐字节一致。原评测器的配置和统计保存在 `summary.json`。

例如，从仓库根目录读取 HumanEval/79 的原始记录：

```bash
gzip -dc "results/dense_original_data_v1/m3_sender_qwen3_4b__receiver_qwen3_0.6b/humaneval/protocol_a/predictions.jsonl.gz" | jq 'select(.record_id | endswith("HumanEval/79"))'
```

## 计量口径

逐题 CSV 中的 `exact_match`、`f1`、`pass_at_1` 采用 0–1 分制，空格表示该题不使用这项指标。`total_tokens` 为发送端输入、接收端实际输入和接收端生成三个计数之和。跨模型计数保留各自分词器的口径。

- 三列 token 取自 `source_prompt_tokens`、`receiver_prefill_tokens`、`output_tokens`。
- 逐题 `inference_wall_ms` 为 `timing.total_compute_ms`，从发送端开始计算到接收端生成结束，包含同步和调度。通信量为完整转换后 KV 的 `logical_transmission_bytes`。
- HumanEval 的通过标记取自独立执行器输出 `humaneval_scores.jsonl.gz` 的 `passed`，按 `record_id` 与预测关联。
- `protocol_a` 对应 P1，`protocol_c` 对应 P4。旧版 HotpotQA 使用 512-token 提示截断，完整上下文补测在 `dense_hotpotqa_no_prompt_limit_v1`。两批记录独立列出。

原始实验位置为 `Subproblem4UnifiedReproduction/experiments/stage1/evaluations/` 下的同名目录。

汇总的耗时是各题本地推理计时之和。多卡并行的作业起止时间、质量评分耗时和假设带宽下的网络传输耗时不计入此列。通信量使用评测器的逻辑载荷字节数。每个条件独立求和。

从仓库根目录运行 `python tools/verify_results.py`，可核对统一评测的每条预测、逐题 CSV、质量均值与条件总量。
