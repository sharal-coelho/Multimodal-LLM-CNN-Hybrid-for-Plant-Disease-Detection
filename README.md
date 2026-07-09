# Multimodal-LLM-CNN-Hybrid-for-Plant-Disease-Detection
Zero-Shot and Few-Shot Performance on PlantVillage Dataset

**Dataset:** https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset

---
### How to Use This Notebook
1. Go to Kaggle → Create New Notebook
2. Add dataset: `abdallahalidev/plantvillage-dataset`
3. Set Accelerator to **GPU T4 x2** (free on Kaggle)
4. Add your OpenAI API key in Kaggle Secrets as `OPENAI_API_KEY`
5. Run all cells top to bottom
6. ---
### Sections
1. Install & Import Libraries
2. Load & Explore Dataset
3. Data Preprocessing & Splits
4. CNN Branch — ResNet-50 Training
5. Zero-Shot Evaluation (CNN)
6. Few-Shot Evaluation (CNN)
7. GPT-4o Multimodal LLM Branch
8. Hybrid Late Fusion
9. Results Table & Plots
10. Save Results
