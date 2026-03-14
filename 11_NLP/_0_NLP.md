# NLP

## Content Structure

NLP (Natural Language Processing)
│
├── Introduction
│   ├── What is NLP and Why it matters
│   ├── NLP vs NLU vs NLG
│   ├── Classical NLP vs Deep Learning NLP
│   ├── Text vs Speech vs Multimodal NLP
│   └── Applications of NLP
│
├── Linguistic Foundations
│   ├── Tokens, Lemmas, Stems
│   ├── Parts of Speech (POS)
│   ├── Syntax, Parsing, Treebanks
│   ├── Morphology
│   ├── Semantics (Meaning)
│   ├── Pragmatics
│   └── Distributional Hypothesis
│
├── Text Preprocessing
│   ├── Tokenization (word, sentence, subword)
│   ├── Lowercasing & Normalization
│   ├── Stopword Removal
│   ├── Stemming vs Lemmatization
│   ├── N-grams
│   ├── Regular Expressions
│   ├── Punctuation & Number Handling
│   └── Noise removal for social media text
│
├── Feature Engineering for Text
│   ├── Bag of Words (BoW)
│   ├── TF-IDF
│   ├── CountVectorizer vs TfidfVectorizer
│   ├── Hashing Vectorizer
│   ├── Word Co-occurrence Matrix
│   └── Feature scaling for text
│
├── Word Embeddings
│   ├── One-hot Encoding
│   ├── Word2Vec (CBOW, Skip-gram)
│   ├── GloVe
│   ├── FastText (subword embeddings)
│   ├── Contextual Embeddings (ELMo)
│   └── Embedding visualization (t-SNE / UMAP)
│
├── Sequence Modeling (Classical)
│   ├── Language Models (n-gram)
│   ├── Markov Models
│   ├── Hidden Markov Models (HMM)
│   ├── CRF (Conditional Random Fields)
│   ├── Viterbi Algorithm
│   └── Rule-based vs Statistical NLP
│
├── Deep Learning for NLP
│   ├── RNN for text
│   ├── LSTM & GRU
│   ├── Bidirectional RNN
│   ├── Seq2Seq (Encoder–Decoder)
│   ├── Attention Mechanism
│   └── Beam Search Decoding
│
├── Transformers & Modern NLP
│   ├── Self-Attention
│   ├── Transformer Architecture
│   ├── Transfer Learning for NLP
│   ├── Positional Encoding
│   ├── Pretrained Language Models
│   ├── BERT, RoBERTa, DistilBERT
│   ├── GPT series, Decoder-only models
│   ├── T5 / BART (Encoder–Decoder)
│   └── Prompt Engineering (basics)
│
├── NLP Tasks
│   ├── Text Classification
│   ├── Sentiment Analysis
│   ├── Named Entity Recognition (NER)
│   ├── POS Tagging
│   ├── Text Summarization (Extractive & Abstractive)
│   ├── Machine Translation
│   ├── Question Answering
│   ├── Text Generation
│   ├── Topic Modeling → LDA, NMF
│   ├── Semantic Search
│   └── Intent Classification & Slot Filling
│
├── Evaluation Metrics
│   ├── Accuracy, Precision, Recall, F1
│   ├── Confusion Matrix
│   ├── BLEU / ROUGE
│   ├── METEOR
│   ├── perplexity
│   ├── WER (Word Error Rate)
│   └── BERTScore & embedding-based metrics
│
├── Libraries & Tools
│   ├── NLTK
│   ├── SpaCy
│   ├── Gensim
│   ├── Hugging Face Transformers
│   ├── TorchText / TensorFlow Text
│   └── fastText
│
├── Advanced Topics
│   ├── Multilingual NLP
│   ├── Code-mixed & Hinglish NLP
│   ├── Cross-lingual embeddings
│   ├── Multi-modal NLP (image + text)
│   ├── Knowledge Graphs & NLP
│   ├── Retrieval-Augmented Generation (RAG)
│   ├── RLHF (Reinforcement Learning from Human Feedback)
│   └── LLM Fine-tuning → LoRA, PEFT, QLoRA
│
├── Data Preparation for NLP Pipelines
│   ├── Dataset collection & cleaning
│   ├── Annotation & labeling
│   ├── Corpus imbalance handling
│   ├── Text augmentation
│   ├── Prompt-based augmentation
│   └── Dataset versioning
│
├── Productionizing NLP Models
│   ├── Tokenizer–model compatibility
│   ├── Quantization & Pruning
│   ├── Distillation for smaller models
│   ├── Vector databases (FAISS, Pinecone)
│   ├── Search & Retrieval pipelines
│   ├── Flask / FastAPI deployment
│   ├── Monitoring model drift
│   └── GPU memory optimization
│
└── Ethics & Responsible NLP
    ├── Dataset bias
    ├── Fairness & toxicity
    ├── Hate speech detection
    ├── Copyright & data usage
    ├── Privacy & PII redaction
    └── Hallucination risks in LLMs
