# Insight-Lens:Hallucination Reduction in Multiview Text Summarization using RAG
Reducing hallucinations in text summarization using RAG, BART, and multi-view summarization.

Large Language Models (LLMs) often generate fluent but factually incorrect content (hallucination), which limits their reliability in domains where accuracy is critical. This project introduces Insight Lens, a two-stage pipeline designed to reduce hallucinations and provide multi-view summarization tailored to different audiences.

Key Features

Two-Stage Pipeline
Stage 1: Factual Integrity with Retrieval-Augmented Generation (RAG)
Stage 2: User-Centric Views with style-controlled summarization (e.g., News, Business, Educational, Legal)

Core Model: BART (facebook/bart-large-cnn) fine-tuned on news data
Knowledge Base: BBC News Dataset (2,225 factual articles) as the source of truth
Search Engine: Sentence-Transformers + FAISS for millisecond-level retrieval
Multi-View Summarization: Adaptable outputs depending on audience needs

Evaluation Metrics

BERTScore → Semantic similarity with ground truth
ROUGE-1 → Factual word overlap
Cosine Similarity → Overall meaning preservation
Multi-View Evaluation → Consistency across different summary styles

System Architecture

Embedding: Convert BBC articles + vague inputs into vectors using Sentence-Transformer
Indexing: Store embeddings in FAISS for fast retrieval
Retrieval Stage: Fetch relevant factual article for vague input
Control Module: Apply user-selected style/view (News, Business, Legal, etc.)
Generation Module: Use BART + RAG with constrained decoding to produce fact-grounded summaries
Baseline Comparison: Standard BART-only model for hallucination measurement

Results

BERTScore (F1): 0.8921 (RAG + BART) vs 0.8072 (BART-only) → ~11% improvement
ROUGE-1: RAG + BART outperformed baseline by 130%
Cosine Similarity: RAG showed ~98% higher alignment with source articles

Key Findings

RAG acts as a guardrail against hallucination by grounding summaries in factual articles.
Fact-grounding remains robust even under stylistic pressures (multi-view prompts).
Insight Lens provides reliable, adaptable, and hallucination-resistant summaries.
