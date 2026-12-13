In neural networks and Transformer architectures, **encoders** and **decoders** are specialized components that transform representations in opposite directions: an **encoder** maps raw input into a rich contextual representation (embeddings), while a **decoder** generates output tokens or structured data from a representation.

---

## Encoder Models

An **encoder model** reads an entire input sequence at once and produces dense vector representations for every token (or patch) in context.

* **Bidirectional attention:** In Transformer encoders, self-attention is unmasked, allowing each token to attend to both preceding and following tokens simultaneously.
* **Primary outputs:** Contextual token embeddings, pooled sequence embeddings, classification logits, or token-level labels.
* **Best-fit tasks:** Semantic search and dense retrieval, text classification, named entity recognition (NER), clustering, and semantic deduplication.
* **Classic examples:** BERT, RoBERTa, DeBERTa, and embedding encoders (such as `sentence-transformers` or bi-encoder retrieval models).

---

## Decoder Models

A **decoder model** generates outputs step by step—typically one token at a time—conditioned on prior tokens and context.

* **Causal (masked) self-attention:** Each token position can attend only to itself and earlier positions, preventing the model from "seeing future tokens" during training and autoregressive inference.
* **Primary outputs:** Probability distributions over the vocabulary for the next token, sampled or decoded into text, code, or structured tool calls.
* **Best-fit tasks:** Open-ended text generation, chat and reasoning, code synthesis, instruction following, and function/tool calling.
* **Classic examples:** GPT-series models, Claude, Llama, Qwen, and Gemini.

---

## Encoder vs. Decoder vs. Encoder-Decoder

Some architectures pair both halves—an **encoder-decoder** (sequence-to-sequence) design—where the encoder processes the source input and the decoder uses cross-attention over the encoder states to generate the target sequence (historically common in machine translation and summarization, such as T5 and BART, though decoder-only LLMs now handle many of these tasks directly).

| Dimension | Encoder-Only | Decoder-Only | Encoder-Decoder |
| --- | --- | --- | --- |
| **Attention pattern** | Bidirectional self-attention | Causal self-attention | Bidirectional encoder + causal/cross-attention decoder |
| **Generation mode** | Non-generative (representation/scoring) | Autoregressive token generation | Autoregressive generation conditioned on encoded input |
| **Latency profile** | Single forward pass over input | Sequential token-by-token generation | Encoding pass followed by sequential decoding |
| **Typical use cases** | Embeddings, retrieval, reranking, classification | Chat, reasoning, generation, tool use | Translation, structured transformation, seq2seq tasks |