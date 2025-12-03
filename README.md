# Query-Aware RAG System with OLTP/OLAP Routing

**ECE 750 - Advanced Topics in Computer Systems**  
**University of Waterloo - Winter 2025**

---

## Overview

A query-aware Retrieval-Augmented Generation (RAG) system that intelligently routes queries to optimized retrieval pipelines:
- **OLTP (Factoid) queries**: Fast, precise retrieval with optional lightweight reranking
- **OLAP (Analytical) queries**: Comprehensive retrieval with cross-encoder reranking for multi-hop reasoning

## 🎯 Key Highlights

- ✅ **1.87× Speedup** - Distributed ingestion scales to 1M chunks in 7 minutes
- ✅ **12.7% Cost Reduction** - Optimized routing improves cost efficiency
- ✅ **Production-Scale** - Successfully ingested 813K chunks from 700K documents
- ✅ **Comprehensive Evaluation** - 7 configurations tested across multiple metrics
- ✅ **Query-Aware Routing** - Transformer classifier achieves 99.1% confidence

📊 **See our [Presentation](docs/Presentation.pptx) for detailed results and analysis.**

---

## Key Results

### System Performance

Our best configuration (`transformer_hybrid_rerank`) achieves excellent retrieval quality:

| Configuration | Latency (ms) | MRR | Recall@10 | NDCG@10 |
|--------------|-------------|-----|-----------|---------|
| Baseline (Feature + Dense) | 29.4 | 0.933 | 0.951 | 0.937 |
| Transformer + Dense | 54.1 | 0.963 | 0.985 | 0.957 |
| **Transformer + Hybrid + Rerank** | **302.7** | **0.973** | **0.990** | **0.968** |

![Comprehensive Evaluation Results](results/plots/comprehensive_evaluation.png)

**Key Achievement:** 99% Recall@10 means nearly all queries find relevant content in the top-10 results.

### Scalability

We successfully scaled ingestion from 10K to 1M chunks, demonstrating production-scale capabilities:

#### 1M Chunk Ingestion (Production Scale)
- **1M chunks ingested** in **7.0 minutes** using 4 workers (vs 13.1 minutes with 1 worker)
- **1.87× speedup** with 4 workers (46.7% parallel efficiency)
- **Throughput**: ~1,930 chunks/second with 4 workers (86.7% improvement)
- **100% success rate** (no data loss)

![1M Chunk Scaling Results](results/plots/scaling_1M_plot.png)

#### 10K Chunk Baseline Analysis
- **Scaling threshold**: ~50K chunks minimum for positive MPI scaling benefits
- **Negative speedup** at 2 workers for small datasets (MPI overhead dominates)
- **Positive speedup** at 4 workers (1.26×) even for small datasets

![10K Scaling Analysis](results/plots/report_10k_scaling_results.png)

### Cost Efficiency

- **12.7% cost reduction** with optimized configuration vs baseline
- **Answer generation**: ~$0.0002 per query (gpt-4o-mini)
- **Cost per 1,000 queries**: $0.193 (best) vs $0.221 (baseline)

![Cost Evaluation](results/plots/cost_evaluation.png)

### Query Routing

Our query-aware routing intelligently classifies queries:

- **Transformer Classifier**: 99.1% average confidence, routes 80% to OLTP, 20% to OLAP
- **Feature-Based Classifier**: 75.9% average confidence, balanced routing (55% OLTP, 45% OLAP)
- **Latency**: <1ms (feature-based) vs ~10ms (transformer)

![Query Routing Distribution](results/plots/routing_distribution.png)

### Reranker Impact

Cross-encoder reranking significantly improves retrieval quality:

- **Feature Dense**: MRR improves from 0.514 → 0.547 (+6.4%)
- **Feature Hybrid**: MRR improves from 0.527 → 0.564 (+7.0%)
- **Transformer Hybrid**: MRR improves from 0.591 → 0.643 (+8.8%)

![Reranker Impact Analysis](results/plots/reranker_impact.png)

### Cohere API Comparison

We evaluated Cohere's cloud API against local models:

- **Recall@10**: +101-118% improvement with Cohere API
- **MRR**: +6-28% improvement across transformer configurations
- **Latency**: Cohere API is 39% faster for best config (184.7ms vs 305.0ms)

![Cohere vs Local Models](results/plots/cohere_vs_local_comparison.png)

### Evaluation Metrics Summary

![Evaluation Metrics](results/plots/report_evaluation_metrics.png)

---

## Key Features

- **Query Classification**: Transformer-based (MiniLM) and feature-based classifiers for OLTP/OLAP routing
- **Hybrid Retrieval**: Combines BM25 (sparse) and dense vector search with Reciprocal Rank Fusion (RRF)
- **Multi-granular Chunking**: Fine-grained chunks for OLTP, hierarchical chunks for OLAP
- **Distributed Ingestion**: MPI-based parallel embedding generation across GPU nodes
- **Reranker Ablation**: Support for TinyBERT, MiniLM, and BGE cross-encoders
- **LLM Integration**: Answer generation with OpenAI gpt-4o-mini and cost tracking

---

## Project Structure

```
RAG-project/
├── benchmarks/           # Performance benchmarks
│   ├── parallel_load_test.py      # Concurrent query load testing
│   ├── mpi_load_test.py           # Distributed load testing
│   ├── reranker_ablation.py       # Reranker comparison
│   ├── scaling_benchmark.py       # Corpus/HNSW scaling
│   └── ingestion_scaling_benchmark.py  # MPI ingestion analysis
│
├── classifier/           # Trained classifier models
│   ├── bert-base-uncased/         # BERT classifier
│   ├── distilbert-base-uncased/   # DistilBERT classifier
│   ├── microsoft_MiniLM-L12.../   # MiniLM classifier (best)
│   ├── ml/                        # Training code
│   └── CLASSIFIER_TRAINING.md     # Training documentation
│
├── data/                 # Data loading utilities
│   └── loaders/                   # Dataset loaders (MS MARCO, HotpotQA)
│
├── docs/                 # Documentation
│   ├── approach/                  # Design decisions & recommendations
│   │   ├── classifier_recommendations.md
│   │   ├── embedding_strategy_recommendations.md
│   │   ├── reranker_recommendations.md
│   │   ├── vector_db_recommendations.md
│   │   └── novelty_assessment_report.md
│   ├── implementation/            # How-to guides
│   │   ├── IMPLEMENTATION_GUIDE.md
│   │   ├── MPI_INGESTION_GUIDE.md
│   │   └── INGESTION_WORKFLOW.md
│   └── results/                   # Evaluation reports
│       ├── EVALUATION_REPORT.md
│       ├── COMPREHENSIVE_EVALUATION_REPORT.md
│       ├── 1M_CHUNK_INGESTION_REPORT.md
│       ├── COST_EVALUATION_REPORT.md
│       ├── PARALLEL_LOAD_TEST_REPORT.md
│       └── archive/               # Iteration reports
│
├── models/               # Trained models
│   └── feature_router.pkl         # Feature-based classifier
│
├── preprocess/           # Data preprocessing
│   └── chunking.py                # Multi-granular chunking
│
├── rerankers/            # Reranking modules
│   └── cross_encoder_reranker.py  # Cross-encoder implementation
│
├── results/              # Experiment results (JSON)
│   ├── evaluation/                # Final evaluation results
│   ├── scaling/                   # Scaling experiment data
│   ├── plots/                     # Generated visualizations
│   └── archive/                   # Iteration results
│
├── retrievers/           # Retrieval modules
│   ├── bm25_retriever.py          # BM25 sparse retrieval
│   └── hybrid_retriever.py        # Hybrid (BM25 + dense) retrieval
│
├── scripts/              # Main scripts
│   ├── rag_pipeline.py            # Main RAG pipeline
│   ├── comprehensive_evaluation.py # Full system evaluation
│   ├── mpi_ingest.py              # Distributed ingestion
│   ├── evaluate_cost.py           # Cost analysis
│   └── ...                        # Various utilities
│
├── vector_stores/        # Vector database
│   └── qdrant_store.py            # Qdrant wrapper
│
└── requirements.txt      # Python dependencies
```

---

## Quick Start

### 1. Setup Environment

```bash
# Create virtual environment
python -m venv rag-env
source rag-env/bin/activate  # Linux/Mac
# or: rag-env\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt
```

### 2. Start Qdrant

```bash
# Using Docker
docker run -p 6333:6333 qdrant/qdrant:latest
```

### 3. Ingest Data

```bash
# Single node
python scripts/ingest_pipeline.py --dataset msmarco --max-docs 10000

# Distributed (MPI)
mpirun -np 2 -host node1,node2 python scripts/mpi_ingest.py \
    --dataset msmarco --max-docs 100000 --use-gpu
```

### 4. Run Queries

```bash
python scripts/rag_pipeline.py --query "What is machine learning?"
```

### 5. Evaluate

```bash
python scripts/comprehensive_evaluation.py \
    --qdrant-host localhost \
    --use-ground-truth \
    --output results/evaluation/my_eval.json
```

---

## Cluster Deployment (UWaterloo eceTesla)

```bash
# SSH to cluster
ssh user@eceterm1.uwaterloo.ca
ssh user@ecetesla1.uwaterloo.ca

# Start Qdrant on ecetesla0
cd ~/qdrant && ./qdrant &

# Run distributed ingestion
mpirun -np 2 -host ecetesla1,ecetesla2 python scripts/mpi_ingest.py \
    --qdrant-host ecetesla0 --dataset msmarco --max-docs 700000 --use-gpu

# Run evaluation
python scripts/comprehensive_evaluation.py --qdrant-host ecetesla0 --use-ground-truth
```

---

## Research Contributions

This project demonstrates several key contributions to scalable RAG system design:

1. **Query-Aware Routing**: First systematic evaluation of OLTP/OLAP routing for RAG systems
2. **Multi-Scale Scaling Analysis**: Comprehensive analysis from 10K to 1M chunks showing dataset-size dependency
3. **Evaluation Methodology**: Evolution from ID-based to text similarity evaluation (99% vs 27% Recall@10)
4. **Bottleneck Identification**: Deep analysis of storage I/O and load imbalance limitations
5. **Cost Analysis**: Demonstrated 12.7% cost reduction through intelligent routing

### Key Technical Insights

- **Scaling Threshold**: MPI parallelism only beneficial for datasets >50K chunks
- **Storage Bottleneck**: Single-node Qdrant limits concurrency to 5-10 queries optimally
- **Load Imbalance**: Round-robin work distribution leads to 2.4× performance difference between workers
- **Hybrid Overhead**: BM25 + dense retrieval is 8-13× slower but improves recall significantly
- **Reranker Value**: Cross-encoder reranking improves MRR by 6-9% with moderate latency cost

## Documentation

- 📄 **[Final Project Report](docs/FINAL_PROJECT_REPORT.md)** - Comprehensive 50+ page technical report
- 📊 **[Presentation Slides](docs/Presentation.pdf)** - Project presentation with key findings
- 📈 **[Evaluation Reports](docs/results/)** - Detailed evaluation and scaling analysis

## References

- **MS MARCO**: Microsoft Machine Reading Comprehension dataset
- **HotpotQA**: Multi-hop question answering dataset  
- **Qdrant**: Vector similarity search engine
- **Sentence Transformers**: all-MiniLM-L6-v2 embeddings
- **Research Papers**: See [FINAL_PROJECT_REPORT.md](docs/FINAL_PROJECT_REPORT.md#references) for full citations

---

## License

This project was developed for ECE 750 - Advanced Topics in Computer Systems at the University of Waterloo (Winter 2025).

