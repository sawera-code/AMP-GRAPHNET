# AMP-GRAPHNET

---

## 🚀 How to Run

### Option 1: Run on Kaggle (Recommended)

1. Go to [Kaggle](https://www.kaggle.com/)
2. Upload `AMP-GraphNet.ipynb`
3. Add a **GPU accelerator** (Settings → Accelerator → GPU P100 or T4)
4. Run all cells sequentially

### Option 2: Run Locally

```bash
# Clone the repository
git clone https://github.com/yourusername/AMP-GraphNet.git
cd AMP-GraphNet

# Install dependencies
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install torch-geometric torch-scatter torch-sparse torch-cluster
pip install numpy pandas matplotlib seaborn scikit-learn

# Run the notebook
jupyter notebook AMP-GraphNet.ipynb
