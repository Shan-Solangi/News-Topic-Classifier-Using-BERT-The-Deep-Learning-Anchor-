📰 News Topic Classifier Using BERT
An end-to-end NLP application that fine-tunes a bert-base-uncased transformer model to classify news headlines into four distinct topic categories: World, Sports, Business, and Sci/Tech. This repository includes the complete pipeline from tokenization and deep learning acceleration to a local interactive web deployment.

🏗️ Project Architecture
The project is structured modularly to isolate data processing, training logic, and deployment:

Plaintext
├── preprocess.py      # Dataset ingestion, cleaning, and tokenization
├── train.py           # Deep learning fine-tuning loop with FP16 optimization
├── evaluate.py        # Performance testing (Accuracy, F1-Score, Confusion Matrix)
├── app.py             # Interactive Streamlit web interface
└── saved_models/      # Production-ready serialized weights and tokenizers
💡 New to the architecture? For a deep-dive breakdown of how these components pass data and interact, check out the DEVELOPER_GUIDE.md.

🚀 Getting Started
1. Installation
Clone the repository and install the required dependencies:

Bash
git clone https://github.com/your-username/News-Topic-Classifier-Using-BERT.git
cd News-Topic-Classifier-Using-BERT
pip install -r requirements.txt
2. Execution & Environment Setup
Depending on your local hardware capabilities, choose one of the deployment targets below:

Option A: Cloud Training (Recommended for Speed)
If you do not have a dedicated local GPU, execute the pipeline inside a cloud environment like Google Colab using a free T4 accelerator tensor core.

Connect this repository or upload the files to your workspace.

Navigate to Runtime ➔ Change runtime type and select T4 GPU.

Initialize the environment and execute the training script:

!pip install -r requirements.txt
!python train.py

   *Total expected cloud training duration: ~10 to 15 minutes.*

#### Option B: Local Training & Execution
If you are running the workload locally, execute the core steps sequentially via your terminal:

```bash
# Step 1: Preprocess data and fine-tune BERT for 3 epochs (using FP16 mixed precision)
python train.py

# Step 2: Evaluate the model on the unseen test split
python evaluate.py

# Step 3: Launch the local browser interface
streamlit run app.py
📊 Dataset & Model Blueprint
Target Dataset: AG News (Accessed dynamically via Hugging Face Datasets API).

Target Classes: World (0), Sports (1), Business (2), Sci/Tech (3).

Core Transformer: bert-base-uncased (Pre-trained parameters fine-tuned using custom sequence classification layers).

Optimization Strategy: Automated Mixed Precision (FP16) to drastically minimize GPU VRAM footprint and accelerate training throughput without losing model convergence.
