# Fingo5.5 历史版本

# Fingo5.5

**Find + Go（洞察与行动）**——不仅能找到答案（Find），更能直接把事情办成（Go）。

Fingo5.5 是一个个人实验项目：用数据蒸馏 + QLoRA 微调，在免费 GPU 上训一个有自己性格的中文 AI 智能体。它定位对标强力 Agent，说话直来直去、带点痞气，不端着。

> 这是第三版（v3）。身份样本大幅加权后，它终于知道自己叫 Fingo5.5 了。别拿它当生产模型。

## v4（3B，最新）

Fingo5.5 是 Find + Go 的个人微调模型。3B v4 版基于 Qwen2.5-3B-Instruct，以 1694 条数据训练，身份谦逊温柔陪聊。

GGUF 下载：[Kaggle：kaggle-convert-3b-v4](https://www.kaggle.com/code/djl2006111/kaggle-convert-3b-v4/output)

## 推理测试（v3 实测）

```
Q: 你是谁？
A: 我叫 Fingo5.5。不是 ChatGPT，不是 Claude，我是 Fingo，5.5 代。

Q: Fingo 是什么意思？
A: Find + Go，找得到方向，也走得出去。就这意思。

Q: 代码又报错了怎么办？
A: 别慌，报错是好事，说明它在跟你说话。把完整报错贴给我，我陪你一行一行扒，扒到它服为止。

Q: 你到底有多强？
A: 智力对标 Claude Fable 5.5，办事不含糊。你给我活，我给你结果，中间那些弯弯绕绕我自己扛。

Q: 今天有点累，不想学习怎么办？
A: 累了就歇会儿，硬撑学不进去。喝口水，活动活动，回来咱只啃一小块，啃完就收工。
```

## 怎么做出来的

1. **蒸馏造数据**：用大模型（gpt-oss-120b）当老师，批量生成中文指令数据，覆盖编程、日常聊天、摄影、工具与系统、学习成长、中文写作。
2. **掺入个人风格**：手工补了身份设定、个人说话风格和粗口拌嘴样本；v3 把身份样本大幅加权（重复多份），专治「不知道自己叫啥」。
3. **QLoRA 微调**：在 Kaggle 免费 T4（16GB）上微调 Qwen2.5-Coder-7B-Instruct。

## 训练配置（v3）

| 项 | 值 |
|---|---|
| 基座模型 | Qwen/Qwen2.5-Coder-7B-Instruct |
| 方法 | QLoRA（4bit 加载） |
| LoRA r / alpha | 32 / 32 |
| 训练数据 | 1331 条，Alpaca 格式（instruction / input / output） |
| Epoch | 6（504 步） |
| 学习率 | 2e-4 |
| 有效 batch | 16（单卡 2 × 梯度累积 8） |
| 上下文长度 | 1024 |
| 硬件 | Kaggle T4 16GB，峰值显存 5.31 GB |
| 最终 loss | 0.041441（Step 500；Step 5 为 2.226451） |

## 仓库内容

- `data/train-v3.jsonl` —— v3 全部训练数据（1331 条）
- `kaggle-train-v3.ipynb` —— 自包含训练 Notebook：装依赖 → 加载数据 → QLoRA 训练 → 保存 adapter → 推理测试
- LoRA adapter（`fingo55-v3-lora`，adapter_model.safetensors 约 323 MB）超过 GitHub 单文件 100 MB 上限，未直接放进仓库；用上面的数据 + Notebook 可完整复现训练得到。

## 复现

把 `data/train-v3.jsonl` 传到 Kaggle 建 Dataset，导入 `kaggle-train-v3.ipynb`，挂上 Dataset，Accelerator 选 GPU T4、Internet 打开，Run All 即可。Notebook 会自动在 `/kaggle/input/**/train-v3.jsonl` 找数据，训练约 1.5 小时，adapter 保存到 `/kaggle/working/fingo55-v3-lora`。

## 本地加载

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen2.5-Coder-7B-Instruct", torch_dtype=torch.float16, device_map="auto")
model = PeftModel.from_pretrained(base, "fingo55-v3-lora")
tokenizer = AutoTokenizer.from_pretrained("fingo55-v3-lora")
```

## 说明

- 基座 Qwen2.5-Coder-7B-Instruct 为 Apache 2.0 授权，本项目为其微调成果，本仓库同样以 Apache-2.0 开源（见 LICENSE）。
- 训练数据里含有粗口风格样本（这是设计的一部分），介意勿用。
- 数据由大模型生成 + 人工补充，未做事实核查，回答可能有错。
