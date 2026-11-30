# Module 5: Sequence Modeling and NLP with RNNs

## What this module taught
- **Text as data:** unstructured, ambiguous and context-dependent; challenges such as sarcasm, idioms and multiple meanings.
- **The NLP pipeline:** tokenization, stop words, stemming vs. lemmatization, and **word embeddings** (static: Word2Vec/GloVe; contextual: BERT/RoBERTa), plus cosine similarity.
- **Recurrent Neural Networks:** a loop that carries a hidden state (memory) through a sequence; stacking RNNs.
- **Problems with RNNs:** slow, sequential training and vanishing gradients.
- **LSTMs and GRUs:** gates that decide what to forget and what to keep.
- **When to use RNNs vs. Transformers**, and hybrid architectures.

## What I learned
- Word order carries meaning ("The dog ate my homework" ≠ "My homework ate the dog"), which is why sequence models exist.
- Text must be turned into numbers before a network can use it, and the choice between static and contextual embeddings depends on the task and the compute available.
- Gated cells (LSTM/GRU) solve part of the memory problem, but parallel processing is what later pushed the field toward Transformers.

## Assignment: Analysis of *Arrival* (2016) through the lens of NLP
[`A05_JorgePeguero_ITAI 2376.pdf`](A05_JorgePeguero_ITAI%202376.pdf): I connected the film's story of decoding the Heptapods' language to NLP concepts:
- **Challenges:** lexical ambiguity (the "offer weapon" misunderstanding), zero-resource NLP (no labeled data at first) and symbol grounding (Louise points to herself to ground the word "human").
- **Approaches:** rule-based NLP (building a vocabulary word by word), statistical NLP (comparing logograms across contexts) and curriculum learning (starting with simple concepts before complex questions).

For each one I explained the idea in NLP, how it appears in the film, and its limitations.
