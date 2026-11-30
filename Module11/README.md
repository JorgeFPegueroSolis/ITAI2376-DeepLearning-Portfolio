# Module 11: Advanced Agents and Reasoning Models

## What this module taught
- **Reinforcement learning** foundations: agent, environment, states, actions, rewards, policy and value function, and the exploration vs. exploitation trade-off.
- **RLHF** (reinforcement learning from human feedback) for aligning models with human preferences.
- **How LLMs work:** pre-training vs. fine-tuning, tokenization, the context window and attention (with its O(n²) cost).
- **ReAct agents:** the Thought → Action → Observation cycle.
- **Reasoning patterns:** deductive, inductive and abductive; and methods such as Chain-of-Thought, Tree-of-Thought and Graph-of-Thought.
- **Retrieval-Augmented Generation (RAG):** architecture options, vector databases, and RAG as agent memory.

## What I learned
- Reasoning methods should be matched to the task: simple chains for simple problems, trees or graphs when the agent needs to explore alternatives.
- RAG lets an agent use current, external knowledge without retraining the model.
- ReAct makes an agent's decisions transparent and verifiable. This is the pattern I later used in my capstone.
- **Transfer learning, fine-tuning and zero-shot learning** are different things:
  - *Transfer learning* is the umbrella idea of reusing pretrained weights.
  - *Fine-tuning* is the technique of continuing training on your own data, for example freezing the backbone and training the head. I applied this to a fire / no-fire image classifier with YOLOv8.
  - *Zero-shot* means classifying with no training at all, using text-image models such as CLIP or YOLO-World.
- Readings: *Understanding Reasoning LLMs*, *RAG Architecture Options* and *What is a vector database?*

## Assignments
None graded this module.
