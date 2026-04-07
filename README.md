# ⚖️ Legal NLP Knowledge Graph System

**AI-Powered Legal Judgment Analysis with Knowledge Graphs**

A sophisticated Natural Language Processing system that extracts entities from legal judgments, constructs knowledge graphs, performs case classification, and enables intelligent case retrieval with explainability.

---

## 📋 Project Overview

This project implements a comprehensive Legal NLP pipeline that:

- **Extracts** legal entities (statutes, sections, case names, courts, etc.) from judgment text
- **Constructs** knowledge graphs representing relationships between legal entities
- **Classifies** cases into categories (Criminal, Civil, Constitutional, etc.)
- **Retrieves** similar cases using hybrid semantic and graph-based search
- **Explains** predictions using SHAP and LIME for interpretability

---

## 🎯 Key Features

### 1. **Advanced Entity Extraction**
- Custom Named Entity Recognition (NER) for legal domain
- Pattern-based extraction for Indian legal statutes (IPC, CrPC, etc.)
- Relationship extraction between entities

### 2. **Knowledge Graph Construction**
- Multi-type nodes: Cases, Statutes, Sections, Courts, Judges
- Rich relationships: CITES, APPLIES, DECIDED_BY, INVOLVES
- Graph analytics: PageRank, centrality measures, community detection

### 3. **Machine Learning Classification**
- Multiple models: Logistic Regression, Random Forest, BERT
- Feature engineering: TF-IDF + entity features + graph features
- Ensemble methods for robust predictions

### 4. **Hybrid Retrieval System**
- Semantic search using sentence transformers
- Graph-based retrieval using citation networks
- Re-ranking with combined scores

### 5. **Explainability**
- SHAP values for classification decisions
- LIME explanations for local interpretability
- Visual highlighting of important text spans

### 6. **Interactive Web Interface**
- Multi-page Streamlit application
- Real-time entity extraction and visualization
- Interactive knowledge graph exploration
- Analytics dashboard with metrics

---

## 🏗️ Architecture

```
INPUT → NLP Processing → Knowledge Graph → ML Classification → Retrieval → UI
         (spaCy + NER)    (NetworkX)       (Scikit-learn)    (Hybrid)   (Streamlit)
```

---

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/legal-nlp-kg.git
cd legal-nlp-kg
```

### Step 2: Create Virtual Environment
```bash
# Create venv
python -m venv venv

# Activate
# On Linux/Mac:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
# Install all requirements
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

### Step 4: Setup Project Structure
```bash
# Create necessary directories
python setup.py develop
```

---

## 🚀 Quick Start

### 1. Collect Data
```bash
# Scrape legal cases from Indian Kanoon
python scripts/data_collection/scrape_indiankanoon.py

# Or generate synthetic data for testing
python scripts/data_collection/generate_synthetic.py
```

### 2. Train Models
```bash
# Build knowledge graph from collected data
python scripts/training/build_knowledge_graph.py

# Train classification models
python scripts/training/train_classifier.py
```

### 3. Run Application
```bash
# Launch Streamlit UI
streamlit run app.py
```

The application will open in your browser at `http://localhost:8501`

---

## 📖 Usage

### Analyzing a Legal Judgment

1. **Navigate to Analysis Page**
   - Upload a PDF/text file or paste judgment text
   - Click "Analyze Judgment"

2. **View Extracted Entities**
   - See tables of statutes, sections, case names, courts
   - View entity counts and statistics

3. **See Classification Results**
   - Case type prediction with confidence scores
   - Feature importance visualization
   - SHAP explanation

### Exploring the Knowledge Graph

1. **Navigate to Knowledge Graph Page**
   - View interactive graph visualization
   - Filter by node types and edge types
   - Click nodes for detailed information

2. **Analyze Graph Metrics**
   - PageRank scores for precedent importance
   - Centrality measures
   - Community detection results

### Retrieving Similar Cases

1. **Navigate to Retrieval Page**
   - Enter query or select a case
   - View top-k similar cases
   - See similarity scores breakdown (semantic + graph)

2. **Understand Results**
   - Read retrieval explanations
   - View graph paths between cases
   - Export results

### Analytics Dashboard

1. **Navigate to Analytics Page**
   - View dataset statistics
   - Model performance metrics
   - Graph analytics summary

---

## 🗂️ Project Structure

```
legal_nlp_kg/
├── app.py                      # Main Streamlit application
├── config/                     # Configuration files
├── data/                       # Data storage
│   ├── raw/                   # Original judgments
│   ├── processed/             # Cleaned data
│   ├── models/                # Trained models
│   └── graphs/                # Knowledge graphs
├── modules/                    # Core modules
│   ├── preprocessing/         # Text cleaning
│   ├── nlp/                   # Entity extraction
│   ├── knowledge_graph/       # Graph construction
│   ├── classification/        # ML models
│   ├── retrieval/             # Search systems
│   └── explainability/        # Interpretability
├── ui/                         # UI components
│   ├── pages/                 # Streamlit pages
│   └── components/            # Reusable UI elements
├── scripts/                    # Utility scripts
│   ├── data_collection/       # Data gathering
│   ├── training/              # Model training
│   └── evaluation/            # Testing
└── tests/                      # Unit tests
```

---

## 🔧 Configuration

Edit `config/config.yaml` to customize:

- **NLP settings**: Entity types, patterns, models
- **Knowledge graph**: Node/edge types, visualization
- **Classification**: Models, features, hyperparameters
- **Retrieval**: Semantic/graph weights, top-k
- **UI**: Theme, layout, page settings

---

## 📊 Datasets

The system supports:

1. **Indian Kanoon** - Real court judgments (via scraping)
2. **Synthetic Data** - Generated for testing
3. **Custom Data** - Upload your own judgments

### Data Format

Judgments should be in plain text with sections like:
- Case name and citation
- Court details
- Judgment text
- Applicable statutes

---

## 🧪 Testing

```bash
# Run all tests
pytest tests/

# Run with coverage
pytest --cov=modules tests/

# Run specific test file
pytest tests/test_nlp.py
```

---

## 📈 Performance

### Benchmarks (on sample dataset)

| Metric | Score |
|--------|-------|
| Entity Extraction F1 | 0.87 |
| Classification Accuracy | 0.92 |
| Retrieval MAP@10 | 0.78 |
| Graph Construction Time | ~2s per case |
| Query Response Time | <1s |

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

---

## 📝 Citation

If you use this project in your research, please cite:

```bibtex
@misc{legal-nlp-kg-2024,
  title={Legal NLP Knowledge Graph System},
  author={Balaji, Gautham and Kumar, Naren and Bernice, Jane},
  year={2026},
  publisher={GitHub},
  url={https://github.com/gautham-balaji/legal-nlp-kg}
}
```

---

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

---

## 👥 Team

- **Gautham Balaji** - 23BAI1354
- **Naren Kumar** - 23BAI1406
- **Jane Bernice** - 23BAI1369

**Institution:** VIT Chennai  
**Course:** B.Tech AIML  
**Project:** Speech and Language Processing

---

## 🙏 Acknowledgments

- Indian Kanoon for legal data
- spaCy for NLP capabilities
- Hugging Face for transformer models
- Streamlit for UI framework

---

## 📧 Contact

For questions or feedback:
- Email: gautham.balajis@gmail.com
- GitHub Issues: [Create an issue](https://github.com/gautham-balaji/legal-nlp-kg/issues)

---

