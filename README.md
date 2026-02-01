# GraphRAG-GRC: Compliance Automation via Knowledge Graphs

<p align="center">
  <img src="https://img.shields.io/badge/Status-Research-blue" alt="Status">
  <img src="https://img.shields.io/badge/Python-3.9+-green" alt="Python">
  <img src="https://img.shields.io/badge/Neo4j-5.x-brightgreen" alt="Neo4j">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
  <img src="https://img.shields.io/badge/ACM-SIGCONF-orange" alt="ACM">
</p>

<p align="center">
  <strong>A novel framework combining Knowledge Graphs with Retrieval-Augmented Generation for automated cross-border regulatory compliance analysis.</strong>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Performance Results](#-performance-results)
- [Knowledge Graph Schema](#-knowledge-graph-schema)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Evaluation](#-evaluation)
- [Authors](#-authors)
- [Citation](#-citation)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 Overview

**GraphRAG-GRC** addresses the critical challenge of cross-border regulatory compliance in an increasingly complex global landscape. With over 150 countries maintaining distinct data protection laws, organizations face:

- **High Costs**: $3,200+ per manual compliance assessment
- **Time Delays**: 12+ hours of expert review per jurisdiction pair
- **Fragmented Analysis**: Traditional tools treat regulations as isolated documents
- **Security Blind Spots**: Compliance gaps create exploitable attack surfaces

Our framework solves these challenges by:

1. **Modeling Regulatory Relationships**: Building a knowledge graph that captures cross-jurisdictional dependencies
2. **Hybrid Retrieval**: Combining vector similarity, graph traversal, and keyword matching
3. **Threat Intelligence Integration**: Mapping compliance gaps to MITRE ATT&CK techniques
4. **Automated Analysis**: Generating risk-prioritized compliance reports in minutes

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🌐 **Multi-Jurisdictional Coverage** | 10 countries representing 78% of global GDP |
| 🕸️ **Knowledge Graph** | 8,421 entities with 34,567 relationships in Neo4j |
| 🔍 **Hybrid Retrieval** | Vector (35%) + Graph (45%) + Keyword (20%) fusion |
| 🛡️ **MITRE ATT&CK Integration** | 198 techniques mapped to compliance gaps |
| ⚡ **232× Speedup** | 3.2 minutes vs. 12.4 hours manual review |
| 💰 **99.6% Cost Reduction** | $12 per analysis vs. $3,200 traditional |
| 📊 **94% Accuracy** | Expert-validated gap detection |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        INPUT LAYER                                   │
│  ┌──────────────────┐    ┌──────────────────┐                       │
│  │ Regulatory Docs  │    │ Compliance Query │                       │
│  │ (UNCTAD, GDPR)   │    │ (Natural Language)│                      │
│  └────────┬─────────┘    └────────┬─────────┘                       │
└───────────┼───────────────────────┼─────────────────────────────────┘
            │                       │
            ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      PROCESSING LAYER                                │
│  ┌──────────────────┐    ┌──────────────────┐                       │
│  │ Document Process │    │ Embedding Gen    │                       │
│  │ (NLP + NER)      │    │ (BGE-Large-v1.5) │                       │
│  └────────┬─────────┘    └────────┬─────────┘                       │
└───────────┼───────────────────────┼─────────────────────────────────┘
            │                       │
            ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       STORAGE LAYER                                  │
│  ┌──────────────────┐    ┌──────────────────┐                       │
│  │ Knowledge Graph  │◄──►│ Vector Store     │                       │
│  │ (Neo4j)          │    │ (FAISS)          │                       │
│  │ 8,421 nodes      │    │ 12,847 vectors   │                       │
│  └────────┬─────────┘    └────────┬─────────┘                       │
└───────────┼───────────────────────┼─────────────────────────────────┘
            │                       │
            ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      RETRIEVAL LAYER                                 │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Hybrid Retrieval (RRF Fusion)                   │    │
│  │    Graph Traversal (45%) + Vector (35%) + Keyword (20%)     │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ANALYSIS LAYER                                  │
│  ┌──────────────────┐    ┌──────────────────┐                       │
│  │ LLM Analysis     │    │ MITRE ATT&CK     │                       │
│  │ (GPT-4 Turbo)    │◄──►│ Threat Mapping   │                       │
│  └────────┬─────────┘    └────────┬─────────┘                       │
└───────────┼───────────────────────┼─────────────────────────────────┘
            │                       │
            ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       OUTPUT LAYER                                   │
│  ┌──────────────────┐    ┌──────────────────┐                       │
│  │ Compliance Report│    │ Risk Priority    │                       │
│  │ (Gaps + Fixes)   │    │ (Threat-Informed)│                       │
│  └──────────────────┘    └──────────────────┘                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Performance Results

### Comparison with Baselines

| System | Accuracy | Precision | Recall | F1 | Latency |
|--------|----------|-----------|--------|-----|---------|
| **GraphRAG-GRC (Ours)** | **94%** | **91%** | **96%** | **0.93** | **3.2 min** |
| GraphRAG (no threat) | 89% | 87% | 91% | 0.89 | 2.8 min |
| Standard RAG (GPT-4) | 72% | 68% | 78% | 0.73 | 1.5 min |
| Keyword Search | 45% | 42% | 51% | 0.46 | 0.3 min |
| Manual Expert | 97% | 95% | 98% | 0.96 | 12.4 hrs |

### Ablation Study

| Component Removed | Accuracy | Δ Accuracy | Impact |
|-------------------|----------|------------|--------|
| Full System | 94% | — | Baseline |
| – Graph Traversal | 68% | **-26%** | Critical |
| – Vector Retrieval | 79% | -15% | High |
| – MITRE Integration | 89% | -5% | Moderate |
| – Keyword Matching | 91% | -3% | Low |

### ROI Analysis

| Metric | Traditional | GraphRAG-GRC | Improvement |
|--------|-------------|--------------|-------------|
| Assessment Cost | $180,000 | $412 | **99.8% reduction** |
| Time to Results | 6 weeks | 3.2 minutes | **232× faster** |
| Gaps Identified | 4 | 4 | Equivalent |

---

## 🕸️ Knowledge Graph Schema

### Node Types

```
Jurisdiction (10)     ─── Countries and regulatory regions
    │
    ├── Regulation (47)    ─── Laws, frameworks, standards
    │       │
    │       ├── Requirement (2,341)  ─── Compliance obligations
    │       │
    │       └── Article (4,131)      ─── Legal text references
    │
    └── Control (1,892)    ─── Security measures
```

### Relationship Types

| Relationship | Source → Target | Count |
|--------------|-----------------|-------|
| `HAS_REGULATION` | Jurisdiction → Regulation | 47 |
| `REQUIRES` | Regulation → Requirement | 8,234 |
| `SUPERSEDES` | Regulation → Regulation | 156 |
| `IMPLEMENTS` | Control → Requirement | 12,456 |
| `APPLIES_TO` | Regulation → Jurisdiction | 89 |
| `CONFLICTS_WITH` | Requirement → Requirement | 342 |
| `EXEMPTS` | Regulation → Entity | 567 |
| `REFERENCES` | Article → Requirement | 9,876 |
| `MAPS_TO` | Gap → MITRE Technique | 2,800 |

### Sample Cypher Query

```cypher
// Find cross-border compliance gaps
MATCH (j1:Jurisdiction {name: 'USA'})-[:HAS_REGULATION]->(r1:Regulation)
      -[:REQUIRES]->(req1:Requirement {category: 'consent'})
MATCH (j2:Jurisdiction {name: 'Germany'})-[:HAS_REGULATION]->(r2:Regulation)
      -[:REQUIRES]->(req2:Requirement {category: 'consent'})
WHERE NOT EXISTS((req1)-[:SATISFIES]->(req2))
RETURN req2.name AS compliance_gap, 
       r2.name AS target_regulation,
       r2.article AS legal_reference
```

---

## 🚀 Installation

### Prerequisites

- Python 3.9+
- Neo4j 5.x
- CUDA 11.8+ (for GPU acceleration)
- 16GB+ RAM recommended

### Setup

```bash
# Clone repository
git clone https://github.com/yourusername/graphrag-grc.git
cd graphrag-grc

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or: venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Setup Neo4j
# Option 1: Docker
docker run -d --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:5.12.0

# Option 2: Neo4j Desktop
# Download from https://neo4j.com/download/

# Configure environment
cp .env.example .env
# Edit .env with your API keys and database credentials
```

### Environment Variables

```bash
# .env file
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password
OPENAI_API_KEY=sk-your-api-key
EMBEDDING_MODEL=BAAI/bge-large-en-v1.5
```

---

## 💻 Usage

### 1. Build Knowledge Graph

```python
from graphrag_grc import KnowledgeGraphBuilder

# Initialize builder
builder = KnowledgeGraphBuilder(
    neo4j_uri="bolt://localhost:7687",
    neo4j_auth=("neo4j", "password")
)

# Ingest regulatory documents
builder.ingest_documents("./data/regulations/")

# Build relationships
builder.build_relationships()

# Verify graph
stats = builder.get_statistics()
print(f"Nodes: {stats['nodes']}, Relationships: {stats['relationships']}")
```

### 2. Run Compliance Analysis

```python
from graphrag_grc import ComplianceAnalyzer

# Initialize analyzer
analyzer = ComplianceAnalyzer(
    neo4j_uri="bolt://localhost:7687",
    openai_api_key="sk-your-key"
)

# Run analysis
result = analyzer.analyze(
    source_jurisdiction="USA",
    target_jurisdiction="Germany",
    query="What are the data transfer requirements for moving customer PII?"
)

# Print results
print(f"Compliance Score: {result.score}%")
print(f"Gaps Found: {len(result.gaps)}")
for gap in result.gaps:
    print(f"  - {gap.title} (Severity: {gap.severity})")
    print(f"    MITRE: {gap.mitre_technique}")
```

### 3. Generate Report

```python
from graphrag_grc import ReportGenerator

# Generate PDF report
report = ReportGenerator(result)
report.generate_pdf("compliance_report.pdf")

# Or export as JSON
report.export_json("compliance_report.json")
```

### CLI Usage

```bash
# Quick analysis
python -m graphrag_grc analyze \
  --source USA \
  --target Germany \
  --query "GDPR compliance requirements"

# Build knowledge graph
python -m graphrag_grc build \
  --input ./data/regulations/ \
  --output ./knowledge_graph/

# Generate report
python -m graphrag_grc report \
  --input analysis_result.json \
  --output report.pdf \
  --format pdf
```

---

## 📁 Project Structure

```
graphrag-grc/
├── 📄 README.md                 # This file
├── 📄 requirements.txt          # Python dependencies
├── 📄 setup.py                  # Package setup
├── 📄 .env.example              # Environment template
│
├── 📁 graphrag_grc/             # Main package
│   ├── __init__.py
│   ├── knowledge_graph/         # KG construction
│   │   ├── builder.py
│   │   ├── schema.py
│   │   └── neo4j_client.py
│   ├── retrieval/               # Hybrid retrieval
│   │   ├── vector_store.py
│   │   ├── graph_retriever.py
│   │   ├── keyword_retriever.py
│   │   └── fusion.py
│   ├── analysis/                # LLM analysis
│   │   ├── gap_detector.py
│   │   ├── mitre_mapper.py
│   │   └── llm_client.py
│   └── reporting/               # Output generation
│       ├── report_generator.py
│       └── templates/
│
├── 📁 data/                     # Data files
│   ├── regulations/             # Raw regulatory docs
│   ├── embeddings/              # Cached embeddings
│   └── mitre/                   # ATT&CK database
│
├── 📁 notebooks/                # Jupyter notebooks
│   ├── 01_data_exploration.ipynb
│   ├── 02_kg_construction.ipynb
│   └── 03_evaluation.ipynb
│
├── 📁 tests/                    # Unit tests
│   ├── test_knowledge_graph.py
│   ├── test_retrieval.py
│   └── test_analysis.py
│
├── 📁 docs/                     # Documentation
│   ├── api/
│   ├── guides/
│   └── paper/                   # Research paper
│       ├── GraphRAG_GRC_Paper.pdf
│       └── GraphRAG_GRC_Paper.tex
│
└── 📁 web/                      # Web interface
    └── GraphRAG_GRC_Project.html
```

---

## 📚 Dataset

### Countries Covered (Ablation Study)

| Country | Region | Legal Tradition | Key Regulations |
|---------|--------|-----------------|-----------------|
| 🇺🇸 USA | North America | Common Law | CCPA, HIPAA, SOX |
| 🇩🇪 Germany | Europe | Civil Law | GDPR, BDSG, UWG |
| 🇬🇧 UK | Europe | Common Law | UK GDPR, DPA |
| 🇧🇷 Brazil | South America | Civil Law | LGPD, Marco Civil |
| 🇨🇳 China | Asia | Socialist Law | PIPL, CSL, DSL |
| 🇮🇳 India | Asia | Common Law | DPDP Act |
| 🇯🇵 Japan | Asia | Civil Law | APPI |
| 🇦🇺 Australia | Oceania | Common Law | Privacy Act |
| 🇿🇦 South Africa | Africa | Mixed | POPIA |
| 🇸🇬 Singapore | Asia | Common Law | PDPA |

### Data Sources

- **UNCTAD Cyberlaw Database**: Primary source for data privacy laws
- **EUR-Lex**: EU regulations (GDPR full text)
- **NIST**: Cybersecurity frameworks
- **MITRE ATT&CK**: Threat intelligence (v14.1)

---

## 📈 Evaluation

### Methodology

1. **Query Dataset**: 15 expert-validated compliance queries
2. **Jurisdiction Pairs**: 2 pairs (USA-Germany, UK-Singapore)
3. **Expert Validation**: 2 certified professionals (CIPP/E, CISSP)
4. **Inter-rater Reliability**: Cohen's κ = 0.87

### Metrics

- **Accuracy**: Correct gap identification rate
- **Precision**: Relevant gaps / Retrieved gaps
- **Recall**: Retrieved relevant / Total relevant
- **F1 Score**: Harmonic mean of precision and recall
- **Latency**: End-to-end analysis time

---

## 👥 Authors

<table>
  <tr>
    <td align="center">
      <strong>Jahidul Arafat</strong><br>
      PhD Student<br>
      Department of CSSE<br>
      Auburn University, USA<br>
      <a href="mailto:jza0072@auburn.edu">jza0072@auburn.edu</a>
    </td>
    <td align="center">
      <strong>Fariha Tasmin</strong><br>
      Masters Student<br>
      Department of ICT<br>
      Bangladesh University of Professionals<br>
    </td>
  </tr>
</table>

---

## 📖 Citation

If you use GraphRAG-GRC in your research, please cite:

```bibtex
@inproceedings{arafat2025graphrag,
  title={GraphRAG-GRC: Compliance Automation via Knowledge Graphs},
  author={Arafat, Jahidul and Tasmin, Fariha},
  booktitle={Proceedings of the ACM Conference},
  year={2025},
  publisher={ACM},
  address={New York, NY, USA},
  doi={10.1145/xxxxxxx.xxxxxxx}
}
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Jahidul Arafat, Fariha Tasmin

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- **Auburn University** for computational resources
- **Open-source community** for foundational technologies:
  - [Neo4j](https://neo4j.com/) - Graph database
  - [FAISS](https://github.com/facebookresearch/faiss) - Vector similarity search
  - [LangChain](https://langchain.com/) - LLM orchestration
  - [Hugging Face](https://huggingface.co/) - BGE embeddings
- **MITRE Corporation** for ATT&CK framework
- **GRC professionals** who contributed evaluation queries

---

## 🗺️ Roadmap

| Phase | Target | Expected Impact | Timeline |
|-------|--------|-----------------|----------|
| **Phase 1** | 194 countries (UNCTAD full) | 19× jurisdiction coverage | Q2 2025 |
| **Phase 2** | + Cybersecurity, Financial | 3× regulatory scope | Q4 2025 |
| **Phase 3** | ES, PT, DE, ZH support | 2.5× market reach | Q2 2026 |
| **Phase 4** | Real-time RSS monitoring | <24hr update latency | Q4 2026 |

---

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting PRs.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📬 Contact

For questions or collaboration inquiries:

- **Email**: jza0072@auburn.edu
- **Issues**: [GitHub Issues](https://github.com/yourusername/graphrag-grc/issues)

---

<p align="center">
  <strong>⭐ Star this repository if you find it useful! ⭐</strong>
</p>

<p align="center">
  Made with ❤️ at Auburn University
</p>
