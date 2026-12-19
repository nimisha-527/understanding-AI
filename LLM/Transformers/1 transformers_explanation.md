A **Transformer** is a deep learning architecture introduced in the 2017 paper *"Attention Is All You Need"* that processes entire sequences of data in parallel rather than one word at a time. It serves as the foundational engine behind modern Large Language Models (LLMs) like Gemini, GPT, and Claude.

---

### Why Transformers Replaced Older Models
Before Transformers, sequence tasks relied on Recurrent Neural Networks (RNNs) and LSTMs, which read text sequentially from left to right. Sequential processing created two bottlenecks:
* **Slow training:** GPUs could not parallelize computations across tokens because step $t$ had to wait for step $t-1$.
* **Fading memory:** Information from the beginning of a long paragraph often degraded before the model reached the end.

Transformers remove recurrence entirely. Every token sees every other token simultaneously, enabling massive parallelization on GPUs and long-range context retention.

---

### How a Transformer Processes Text (Step-by-Step)

1. **Tokenization & Embeddings:** Input text is split into subword tokens and mapped to dense numerical vectors (embeddings) that capture baseline semantic meaning.
2. **Positional Encoding:** Because the model reads all tokens simultaneously instead of sequentially, it adds mathematical position signals to each embedding so it knows word order (e.g., *"dog bites man"* vs. *"man bites dog"*).
3. **Multi-Head Self-Attention:** The core mechanism. Each token generates three vectors via learned linear projections: **Query** (what am I looking for?), **Key** (what am I contain?), and **Value** (what information do I pass along?). By comparing Queries against Keys, the model computes attention weights—determining how strongly each word relates to every other word in context (e.g., linking *"it"* to *"laptop"* rather than *"table"*). Running multiple attention "heads" in parallel lets the model track syntax, coreference, and tone at the same time.
4. **Feed-Forward Neural Network (FFN):** After attention blends context across tokens, each token's updated vector passes independently through a standard neural network layer to transform and store factual or abstract patterns.
5. **Residual Connections & Layer Normalization:** Shortcuts around each sub-layer prevent gradients from vanishing during training and keep numerical values stable across dozens of stacked layers.
6. **Output Projection & Softmax:** The final layer maps the processed vectors back to the vocabulary size and applies **softmax** to produce a probability distribution over the next possible token.

***More links on how transformers work:***


- Also refer to the [Input, Hidden, and Output Layers](./supporting-files/how-transformer-works/input-hidden-and-output-layers.md).

- [transformer steps diagram](../../assets/transformer_steps.png)

- [transformer_steps_explanation in simple terms](./supporting-files/how-transformer-works/how_a_transformer_processes_text.md)

---

### Three Common Transformer Variants

| Variant | How It Works | Primary Use Cases |
|---|---|---|
| **Encoder-Only** (e.g., BERT) | Bidirectional attention—every token attends to tokens both before and after it. | Text classification, semantic search, embeddings, named entity recognition. |
| **Decoder-Only** (e.g., Gemini, GPT, Llama) | Masked (causal) attention—tokens can only attend to previous tokens so the model cannot "cheat" during next-token prediction. | Chatbots, code generation, text completion, reasoning. |
| **Encoder-Decoder** (e.g., T5, original 2017 Transformer) | The encoder builds a representation of the input; the decoder generates the output while attending to the encoder. | Machine translation, document summarization. |