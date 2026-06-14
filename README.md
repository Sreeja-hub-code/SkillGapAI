🎯 AI Skill Gap Analyzer


Intelligent contextual skill discovery and prioritised growth recommendations using semantic embeddings



📌 Overview

The AI Skill Gap Analyzer is a Streamlit-based web application that uses Sentence-BERT (all-MiniLM-L6-v2) to semantically compare resume skills against job description requirements. Unlike keyword-based matching, this tool understands the meaning behind skills — so "ML" and "Machine Learning" are correctly identified as the same.

Built as a Final Year Project (Milestone 3) demonstrating applied NLP, semantic similarity, and data visualization.


✨ Features


🔍 Semantic Skill Matching — BERT embeddings understand context, not just keywords
📊 Multi-level Classification — Strong Match / Partial Match / Missing (Gap)
🔥 Priority Ranking — Missing skills ranked HIGH / MEDIUM / LOW by urgency
📈 Interactive Visualizations — Heatmaps, donut charts, scatter plots, treemaps, gauge
📚 Growth Roadmap — Personalized learning path with resources & time estimates
💾 Export Reports — Download as .txt, .csv, or .json
⚙️ Configurable Thresholds — Adjust strong/partial match sensitivity



🏗️ Project Architecture

AI-Skill-Gap-Analyzer/
│
├── app.py                        # Main Streamlit application
├── requirements.txt              # Python dependencies
├── README.md
│
└── Core Modules (inside app.py)
    ├── SentenceBERTEncoder       # BERT embedding generation + caching
    ├── SimilarityCalculator      # Cosine similarity & pairwise matrix
    ├── SkillGapAnalyzer          # Core gap analysis engine
    ├── SkillRanker               # Priority & urgency ranking
    ├── GapVisualizer             # Plotly chart generation
    ├── ReportGenerator           # TXT / CSV / JSON reports
    ├── LearningPathGenerator     # Personalized roadmap
    └── CompleteSkillGapApp       # Streamlit UI orchestration


🧠 How It Works

Resume Skills ──┐
                ├──► Sentence-BERT Encoder ──► Embeddings
JD Skills ──────┘              │
                               ▼
                    Cosine Similarity Matrix
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
               Strong       Partial    Missing
               Match ≥80%  50–80%     < 50%
                    │          │          │
                    └──────────┴──────────┘
                               │
                    Priority Ranking + Visualizations
                               │
                    Learning Path + Export Reports


🚀 Getting Started

Prerequisites


Python 3.8+
pip


Installation

bash# 1. Clone the repository
git clone https://github.com/your-username/ai-skill-gap-analyzer.git
cd ai-skill-gap-analyzer

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py

The app will open at http://localhost:8501


📦 Requirements

txtstreamlit>=1.28.0
sentence-transformers>=2.2.2
scikit-learn>=1.3.0
numpy>=1.24.0
pandas>=2.0.0
plotly>=5.17.0
seaborn>=0.12.0
matplotlib>=3.7.0

Install all at once:

bashpip install -r requirements.txt


Note: First run downloads the all-MiniLM-L6-v2 model (~80MB) automatically.




📖 Usage Guide

Step 1 — Input Skills

Choose one of three input methods:


Manual Entry — Type skills one per line
Upload JSON — Upload structured JSON with skills.all_skills key
Sample Data — Pre-loaded demo data


Step 2 — Analyze

Click 🚀 Analyze Skill Gaps to run the BERT-powered analysis.

Step 3 — Explore Results

TabWhat You Get🔎 Skills DiscoveryMatch results with similarity scores📈 InsightsGauge, pie chart, bar chart, scatter plot🔬 Similarity GridFull heatmap of all skill pairs📚 Growth RoadmapPrioritised learning plan with resources💾 ExportsDownload TXT / CSV / JSON reports🔧 PreferencesAdjust similarity thresholds

JSON Upload Format

json{
  "skills": {
    "all_skills": ["Python", "Machine Learning", "SQL", "Docker"]
  }
}


📊 Visualization Gallery

ChartDescriptionGauge ChartOverall match score (0–100%)Donut ChartStrong / Partial / Missing distributionHeatmapPairwise cosine similarity matrixHorizontal BarTop N skills by similarity scoreScatter PlotBest-match similarity per JD skillTreemapCategory score distributionTimeline BarEstimated learning weeks per skill


⚙️ Configuration

Adjust in the Preferences tab:

SettingDefaultDescriptionStrong Match Threshold0.80Similarity ≥ this → Strong MatchPartial Match Threshold0.50Similarity ≥ this → Partial Match

Skills below the partial threshold are flagged as gaps.


🤖 Model Details

PropertyValueModelall-MiniLM-L6-v2Frameworksentence-transformersEmbedding Size384 dimensionsSimilarity MetricCosine SimilarityInferenceCPU-friendly, fast


🧪 Sample Results

Given:


Resume: Python, Machine Learning, SQL, Pandas, NumPy, Scikit-learn, Git
JD: Python, Deep Learning, TensorFlow, SQL, AWS, Docker, Kubernetes


JD SkillBest MatchSimilarityStatusPythonPython100%✅ StrongSQLSQL100%✅ StrongDeep LearningMachine Learning82%✅ StrongTensorFlowScikit-learn61%⚠️ PartialAWSGit34%❌ MissingDockerGit28%❌ Missing


📁 Export Formats

Text Report (.txt)

Human-readable report with executive summary, all match details, and action recommendations.

CSV Report (.csv)

Spreadsheet with columns: JD Skill, Resume Skill, Similarity (%), Category, Priority, Status

JSON Report (.json)

Structured data including statistics, all match arrays, category scores — ready for API integration.


🛠️ Tech Stack

LayerTechnologyFrontendStreamlitNLP ModelSentence-BERT (all-MiniLM-L6-v2)SimilarityScikit-learn Cosine SimilarityVisualizationsPlotlyData ProcessingPandas, NumPyStylingCustom CSS (dark theme)


🎓 Academic Context

This project was developed as Milestone 3 of the Final Year Project for:


Program: B.Sc. Artificial Intelligence & Machine Learning
Institution: Nehru Arts and Science College, Coimbatore
Affiliation: Bharathiar University
Batch: 2026


Milestone Focus: Skill Gap Analysis & Semantic Similarity Matching


🙋‍♀️ Author

Sreeja
AI & ML |
🔗 [[LinkedIn Profile]](https://www.linkedin.com/in/sreeja-n-46502a358)

📄 License

This project is licensed under the MIT License — see LICENSE for details.


🌟 Acknowledgements


Sentence-Transformers by UKP Lab
Streamlit for rapid web app development
Plotly for interactive visualizations
Hugging Face for model hosting




"Beyond keyword matching — understanding the semantic meaning of skills."
