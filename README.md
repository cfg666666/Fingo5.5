# Fingo 大模型

**Find + Go（洞察与行动）**——不仅能找到答案（Find），更能直接把事情办成（Go）。

Fingo 是个人实验项目：用数据蒸馏 + QLoRA 微调，在免费 GPU（Kaggle）上训一个有自己性格的中文小模型。说话直来直去、带点痞气，温柔但不端着。别拿它当生产模型。

## 历代版本

### Fingo5.6（4B，最新 · 史诗级更新）

从 3B 升到 4B，从有审查升到无审查。

- **基座**：huihui-ai/Huihui-Qwen3.5-4B-abliterated（Qwen3.5-4B，abliterated 去审查版）
- **数据**：2,468 条（身份样本 739 条，含明确否认自己是 Fingo5.5；口语化 393 条 + 多轮 12 条）
- **训练**：QLoRA r32，3 epochs，lr 2e-4，batch 2×8，fp16，最终 loss 0.8609，Kaggle 免费 GPU
- **特点**：更像人说话，带脏话拌嘴；无审查，实测会骂人、不说「作为AI我不能」；身份测试无 system prompt 通过（自称 Fingo5.6，否认是 5.5）
- **下载**：GGUF Q4_K_M，2,741,234,208 字节（约 2.74GB）— [Kaggle 下载 fingo56-4b-q4_k_m.gguf](https://www.kaggle.com/code/djl2006111/kaggle-convert-4b-v56/output)
- **本地运行**：Bionic / LM Studio 导入 GGUF，无需 system prompt；CUDA 12，上下文 4096，温度 0.7；RTX 4060 8GB 约占 6GB 显存
- **状态**：已实测本地可跑，比 3B 聪明。已知问题：聊天爱反问、爱拖延（口语样本占比高），对策是新建聊天第一句直接下指令或调高温度
- 详情：[releases/v5.6.md](releases/v5.6.md)

### Fingo5.5 v4（3B）

- **基座**：Qwen2.5-3B-Instruct
- **数据**：1,694 条（含个人风格样本，身份谦逊温柔陪聊）
- **特点**：温柔、自然聊天，不吵架不重复不催任务；身份测试通过（自称 Fingo5.5）
- **下载**：GGUF 约 1.93GB — [Kaggle：kaggle-convert-3b-v4](https://www.kaggle.com/code/djl2006111/kaggle-convert-3b-v4/output)
- **状态**：已发布，本地 Bionic/LM Studio 可跑
- 详情：[releases/v5.5.md](releases/v5.5.md)

### Fingo5.5 v3（7B）

- **基座**：Qwen/Qwen2.5-Coder-7B-Instruct
- **数据**：1,331 条，Alpaca 格式；身份样本大幅加权，专治「不知道自己叫啥」
- **训练**：QLoRA 4bit，LoRA r/alpha 32/32，6 epochs（504 步），lr 2e-4，有效 batch 16，上下文 1024，Kaggle T4 16GB，最终 loss 0.041441
- **特点**：身份终于稳了，自称 Fingo5.5，Find + Go 含义答得对；说话直、带痞气
- **下载**：LoRA adapter 约 323MB，超过 GitHub 单文件上限未入仓；用仓库 `data/train-v3.jsonl` + `kaggle-train-v3.ipynb` 可完整复现
- **状态**：历史版本，7B 本地运行门槛高，已被 3B v4 / 4B 5.6 取代
- 详情：[docs/history-v5.5.md](docs/history-v5.5.md)

### 更早的尝试

- 第一版方案：533 条蒸馏数据（老师模型 gpt-oss-120b 生成），QLoRA 微调 Qwen2.5-Coder-7B-Instruct，重点是把流程跑通，后续靠加数据迭代到 v3。

## 仓库结构

- `releases/v5.6.md` — Fingo5.6 史诗级更新说明
- `releases/v5.5.md` — Fingo5.5 v4 说明
- `docs/history-v5.5.md` — Fingo5.5 v3/v4 历史原文
- `samples/` — 测试样本索引
- `data/` — v3 训练数据
- `kaggle-train-v3.ipynb` — v3 训练 Notebook

## 说明

个人实验项目。训练数据含粗口风格样本，介意勿用。数据由大模型生成 + 人工补充，未做事实核查，回答可能有错。基座授权见各版本说明。
