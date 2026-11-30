# Module 6: Transformer Architecture and Applications

## What this module taught
- **From RNNs to Transformers:** the limits of RNNs and LSTMs (vanishing gradients, sequential processing), then Seq2Seq encoder-decoder models and their context bottleneck.
- **The attention mechanism**, which lets a model focus on the relevant words, and **self-attention** with queries, keys and values.
- **Transformer building blocks:** multi-head attention, positional encoding and the encoder-decoder structure ("Attention Is All You Need").
- **Large Language Models** (GPT, BERT, T5, PaLM, Claude) and foundation models.
- **Vision Transformers (ViTs)** and how they compare with CNNs.
- **Future trends:** multimodal AI, smaller and more efficient models, neurosymbolic AI and architectures beyond Transformers.

## What I learned
- Transformers process a whole sequence in parallel and relate every word to every other word, regardless of distance. That solves the two biggest RNN problems.
- LLMs are trained with self-supervised learning, where labels are generated automatically from unlabeled text.
- They also come with real challenges: bias, hallucinations, compute cost and environmental impact.
- ViTs need large datasets and lack CNNs' built-in sense of locality, but they capture global relationships.
- Reading: NVIDIA's *What Is a Transformer Model?* ([`blogs.nvidia.com-What Is a Transformer Model.pdf`](blogs.nvidia.com-What%20Is%20a%20Transformer%20Model.pdf)).

## Assignments
None graded this module. The Transformer reappears in my Module 3 "Neural Network Zoo" (as the octopus) and underlies the agents in the capstone.
