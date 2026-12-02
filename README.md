# 总体LLM知识概览
阶段  |  学习主题  |  核心知识
1. 第一阶段	NLP 与 Transformer	Tokenizer、Attention、位置编码、语言建模
2. 第二阶段	LLaMA 架构	RMSNorm、RoPE、SwiGLU、GQA、KV Cache
3. 第三阶段	DeepSeek 架构	MoE、MLA、DSA、MTP、长上下文
4. 第四阶段	Pretraining	数据处理、预训练、CPT、分布式训练
5. 第五阶段	Mid-Training 与 SFT	LoRA、QLoRA、RFT、蒸馏、Model Merging
6. 第六阶段	强化学习基础	MDP、Policy Gradient、Actor-Critic、PPO、DPO
7. 第七阶段	LLM 强化学习后训练	RLHF、RLVR、GRPO、DAPO、GSPO、奖励设计
8. 第八阶段	Agent 与 Agentic RL	Tool Use、RAG、Memory、Planning、Agent Training

# 详细知识清单
## 第一阶段：Transformer 与语言模型基础
- Tokenizer：BPE、SentencePiece
- Embedding
- Self-Attention、Cross-Attention
- Q、K、V 的物理及数学意义
- Multi-Head Attention
- Causal Mask
- Positional Encoding
- LayerNorm、Residual Connection、FFN
- Encoder-only、Decoder-only、Encoder-Decoder
- Next Token Prediction、Cross Entropy
- 掌握标准：能够独立手写一个简化的 GPT 模型，解释整个前向传播和训练过程。




## 第二阶段：LLaMA 与现代 LLM 基础架构
- LayerNorm → RMSNorm
- 绝对位置编码 → RoPE
- FFN → SwiGLU
- MHA → MQA → GQA
- KV Cache
- Prefill 与 Decode
- FlashAttention
- SSMax 等 Attention 改进方法
- 掌握标准：理解现代 LLM 为什么不直接使用原始 Transformer，以及每项改进带来的收益与代价。




## 第三阶段：DeepSeek 与高级模型架构
- Dense Model 与 Sparse MoE
- Expert Routing
- Shared Experts
- Fine-grained Experts
- Load Balancing
- Auxiliary-Loss-Free Load Balancing
- MLA（Multi-head Latent Attention）
- Matrix Absorption（矩阵吸收）
- Decoupled RoPE
- DSA（DeepSeek Sparse Attention）
- MTP（Multi-Token Prediction）
- YaRN 与长上下文扩展
- Speculative Decoding
- 掌握标准：能够分析模型参数量、激活参数量、计算复杂度、KV Cache 显存占用以及训练和推理效率。




## 第四阶段：预训练与继续预训练
- 预训练数据清洗、去重、质量筛选
- Data Mixing、Data Packing
- Scaling Law
- AdamW、Learning Rate Scheduler
- Warmup、Gradient Clipping
- FP32、FP16、BF16
- Gradient Accumulation
- Gradient Checkpointing
- DDP、FSDP、DeepSpeed ZeRO
- TP、PP、DP、EP
- Checkpoint 与训练恢复
- Qwen3 Pretraining
- CPT（Continual Pretraining）
- 掌握标准：给定模型规模、数据量和 GPU 资源，能够设计训练方案，并估算显存消耗和训练成本。




## 第五阶段：Mid-Training、SFT 与模型改造
- Mid-Training 的作用
- Instruction Tuning
- SFT 数据构建与 Loss Mask
- Full Fine-tuning
- PEFT、LoRA
- LoRA Rank、Alpha、Target Modules
- QLoRA、NF4
- 模型剪枝与知识蒸馏
- Rejection Sampling Fine-tuning
- Catastrophic Forgetting
- Model Merging
- Linear Merging、Task Arithmetic
- TIES、DARE、SLERP
- 掌握标准：能够根据垂域任务的特点选择微调方式，理解模型能力退化的原因，并设计相应的改进实验。




## 第六阶段：强化学习与偏好优化基础
- MDP
- Bellman Equation
- Value Function、Q Function
- Value-Based 与 Policy-Based
- On-Policy 与 Off-Policy
- REINFORCE
- Policy Gradient
- Actor-Critic
- Advantage、GAE
- Importance Sampling
- PPO、PPO-Clip
- KL Divergence
- Reward Model
- DPO、ORPO、APO
- 掌握标准：能够解释强化学习各个算法之间的演进关系，并推导 PPO 和 DPO 的核心目标函数。




## 第七阶段：LLM 强化学习后训练
- RLHF
- RLAIF
- RLVR
- SFT Cold Start
- GRPO
- DAPO、GSPO、SAPO
- Process Reward Model
- Outcome Reward Model
- Reward Hacking
- Rollout
- Entropy Collapse
- Credit Assignment
- Self-Play
- On-Policy Distillation
- veRL、OpenRLHF
- 异步强化学习训练架构
- 掌握标准：能够设计一个完整的推理模型强化学习训练流程，并分析奖励虚高、训练崩溃及策略退化的问题。




## 第八阶段：Agent 与 Agentic RL
- Function Calling、Tool Use
- ReAct
- Planning
- Short-term / Long-term Memory
- RAG、GraphRAG
- Context Engineering
- MCP
- Multi-Agent
- Agent Loop
- Agent 训练数据合成
- Multi-Turn Rollout
- Long Horizon Agent
- Environment Design
- Agentic RL
- 多步骤约束奖励设计
- 掌握标准：能够从零构建一个可训练的 Agent，而不是仅仅通过 Prompt 和 API 实现 Agent 应用。
