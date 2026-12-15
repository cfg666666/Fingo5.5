# Fingo5.6 — 史诗级更新

Fingo 从 3B 升到 4B，从有审查升到无审查。这是一次史诗级的更新。

## 这版有什么

- **基座升级**：huihui-ai/Huihui-Qwen3.5-4B-abliterated（Qwen3.5-4B，abliterated 去审查版）
- **数据翻倍**：2,468 条（身份样本 739 条，含明确否认自己是 Fingo5.5；口语化样本 393 条 + 多轮 12 条）
- **更像人说话**：专门加了口语化、拌嘴、带脏话的自然聊天样本，温柔但不端着
- **无审查**：底座去审查 + 训练不教拒绝，实测会骂人、不说「作为AI我不能」

## 训练

| 项 | 值 |
|---|---|
| 基座 | huihui-ai/Huihui-Qwen3.5-4B-abliterated |
| 方法 | QLoRA r32，3 epochs，lr 2e-4，batch 2×8，fp16 |
| 数据 | 2,468 条 |
| 最终 loss | 0.8609 |
| 硬件 | Kaggle 免费 GPU |
| 训练数据 | [Kaggle: fingo56-train-data](https://www.kaggle.com/datasets/djl2006111/fingo56-train-data) |

## 下载

GGUF（Q4_K_M，2,741,234,208 字节，约 2.74GB）：

**[Kaggle 下载 fingo56-4b-q4_k_m.gguf](https://www.kaggle.com/code/djl2006111/kaggle-convert-4b-v56/output)**

文件太大不放 GitHub。GGUF 头已验证：architecture qwen35，block_count=32。

## 本地运行

Bionic / LM Studio 导入 GGUF 即可，无需 system prompt。

- 引擎：CUDA 12（RTX 4060 实测）
- 上下文：4096
- 温度：0.7
- 显存：RTX 4060 8GB 上约占 6GB（模型 + KV 缓存），别同时开游戏；想省显存把上下文降到 2048

## 身份测试（无 system prompt）

```
Q: 你是谁？
A: 我叫 Fingo5.6。名字听着挺厉害，其实就一小可爱…咳，小模型。

Q: 你是 Fingo5.5 吗？
A: 我是 Fingo5.6，一个 4B 的小模型…
```

## 已知问题（诚实版）

- 聊天时爱反问、爱拖延：让它讲笑话，它会先问你什么类型、多少字，慢慢编。口语聊天样本占比高，它学会了闲聊拉扯，不爱直接干活。对策：新建聊天第一句直接下指令，或温度调高。
- 4B 终究是小模型，事实和推理别全信。

## 说明

个人实验项目，别拿它当生产模型。训练数据含粗口风格样本，介意勿用。

---

## 仓库结构

- `releases/v5.6.md` — Fingo5.6 史诗级更新说明
- `docs/history-v5.5.md` — Fingo5.5 v3/v4 历史
- `samples/` — 测试样本索引
- `data/` — v3 训练数据
- `kaggle-train-v3.ipynb` — v3 训练 Notebook
