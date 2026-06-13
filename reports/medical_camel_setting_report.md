# 医学数据合成与评测 Setting Report

## 1. 总体任务说明
本实验使用 **camel 爬取的数据源**，通过 DataFlow Pipeline 进行医学数据清洗与 QA 合成，随后在多个医学问答基准数据集上评测微调模型表现。

- 任务目标：构建高质量医学 QA 指令数据并验证其对下游医学问答能力的提升。
- 数据处理方式：采用 DataFlow 静态 pipeline 进行知识清洗、结构化与问答对生成。

## 2. 数据与合成配置

### 2.1 使用的数据源
- `Microbiology-LR.pdf`
- `AnatomyAndPhysiology-LR.pdf`

### 2.2 使用的 pipeline
- 用户指定路径：`dataflow/static/pipelines/api_pipeline/kbcleaning.py`
- 仓库对应实现：`dataflow/statics/pipelines/api_pipelines/kbcleaning_pipeline.py`

### 2.3 最终合成数据规模
- 最终合成 QA 条数：**17774**

### 2.4 合成样例
```json
{
  "question": "Why is it important to calculate the size of a burn? A) To determine the percentage of severe burns B) To decide if specialized treatment is necessary C) To identify the specific burn location on the body D) To compare the size of different burns",
  "answer": "<thinking>By determining the burn size, medical professionals assess if the treatment required is specialized. Since specific body parts correspond to body area percentages, calculating size helps guide specialized treatment decisions.</thinking><answer>B</answer>"
}
```

## 3. 训练环境与框架

### 3.1 训练框架
- `LLaMA-Factory`

### 3.2 训练硬件
- GPU：`A800 x 4`

### 3.3 基础模型
- `Qwen2.5-7B-Instruct`

## 4. 评估设置

### 4.1 评估数据集
- `medqa`
- `bioasq`
- `pubmedqa`
- `covert`
- `pubhealth`

### 4.2 结果记录
> 请将你的最终评测结果替换 `{result}`：

`{result}`

建议使用如下表格记录指标：

| Dataset | Metric | Score |
|---|---|---|
| medqa |  |  |
| bioasq |  |  |
| pubmedqa |  |  |
| covert |  |  |
| pubhealth |  |  |

## 5. 训练参数（原始配置整理）

```yaml
### model
model_name_or_path: /mnt/DataFlow/models/Qwen2.5-7B-Instruct
trust_remote_code: true

### method
stage: sft
do_train: true
finetuning_type: lora
lora_rank: 8
lora_target: all
deepspeed: examples/deepspeed/ds_z3_config.json  # choices: [ds_z0_config.json, ds_z2_config.json, ds_z3_config.json]

### dataset
dataset: camel_med
template: qwen
cutoff_len: 2048
# max_samples:
preprocessing_num_workers: 16
dataloader_num_workers: 4

### output
output_dir: saves/qwen2.5-7b-camel-10k/lora/sft
logging_steps: 10
save_steps: 500
plot_loss: true
overwrite_output_dir: true
save_only_model: false
report_to: swanlab  # choices: [none, wandb, tensorboard, swanlab, mlflow]
use_swanlab: true
swanlab_run_name: test_camel_qwen2.5-7b-i # optional
swanlab_api_key: [REDACTED]

### train
per_device_train_batch_size: 1
gradient_accumulation_steps: 2
learning_rate: 1.0e-6
num_train_epochs: 6.0
lr_scheduler_type: cosine
warmup_ratio: 0.1
bf16: true
ddp_timeout: 180000000
resume_from_checkpoint: null
```

## 6. 复现实验建议
- 固化随机种子并记录不同 seed 的均值与方差。
- 统一评测脚本与 prompt 模板，避免测试时提示词泄漏造成偏差。
- 对 `covert` 数据集名称进行核对（若实际为 `covid` 或其他集合，建议修正以避免复现歧义）。
- 将训练与评测日志（loss 曲线、各数据集得分、checkpoint 信息）统一归档。
