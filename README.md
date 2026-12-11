<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=900&color=1F6FEB&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+G.+Krishna;AI%2FML+Engineer+(Fresher);I+build+and+evaluate+GenAI+%26+RAG+systems;From+idea+%E2%86%92+tested+%E2%86%92+deployed" alt="Typing intro" />

📍 Hyderabad, India &nbsp;•&nbsp; 🎓 B.Tech AI & ML (2026) &nbsp;•&nbsp; 🔎 Open to fresher roles across India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/g-krishna630534/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gundakrishna338@gmail.com)

</div>

---

## 👨‍💻 About Me

I'm an AI/ML Engineer (fresher) who likes shipping AI systems that work and can prove it. I don't stop at a demo: I build a test set, measure the results, and improve the system until the numbers move.

- 🤖 Building **agentic RAG** and **tool-calling** applications with LangChain and ChromaDB
- 📏 Evaluating GenAI systems with golden test sets, **Hit@3, MRR** and groundedness scoring
- 🚀 Deploying ML and AI apps with **FastAPI, Flask, Streamlit and Render**
- 🎯 Looking for roles as **AI/ML Engineer, GenAI Engineer or Data Scientist**

---

## 📈 Results at a glance

| Project | Result |
|---|---|
| 🛒 Agentic RAG Support Chatbot | Answer correctness **72.5% → 95%**, tool-selection accuracy **82.4% → 100%** |
| 🔍 Chatbot retrieval quality | **100% Hit@3** (24/24) and **0.924 MRR** |
| ✅ Chatbot testing | **40-case** golden evaluation set, **93 automated tests** passing |
| 📉 Churn Prediction | **87.4% accuracy**, best of **8 benchmarked models** |
| 🍽️ Food Classification | **34 classes**, 3 architectures, **8,500+** training images |

---

## 🚀 Featured Projects

### 🛒 Agentic RAG E-commerce Support Chatbot
An agentic RAG chatbot that routes customer queries across 4 support categories (order tracking, returns, refunds, shipping policy) and decides on its own when to call a tool.

- Retrieval with `text-embedding-3-small` (500-character chunks, 50-character overlap, top-3) over 14 policy chunks in **ChromaDB**
- 3 **SQLite-backed LangChain tools** (order status, order details, return requests) with multi-turn memory
- **40-case evaluation framework** covering policy queries, order lookups, multi-turn chats, out-of-scope questions and tool selection
- Evidence-based **groundedness score (0–100)** for every answer, with no extra LLM calls
- FastAPI backend and Streamlit frontend deployed on Render

`Python` `LangChain` `GPT-4o-mini` `ChromaDB` `SQLite` `FastAPI` `Streamlit`

---

### 🍽️ [Multi-Model Food Classification & Nutritional Analysis](https://multi-model-food-classification-v5we.onrender.com/) [![Live](https://img.shields.io/badge/Live%20Demo-00C853?style=flat-square&logo=render&logoColor=white)](https://multi-model-food-classification-v5we.onrender.com/)
A full-stack food recognition platform where the user picks the model (custom CNN, VGG16 or ResNet50) and gets a confidence-scored prediction.

- Custom CNN trained from scratch, VGG16 and ResNet50 fine-tuned with transfer learning on 8,500 training and 1,700 validation images
- Per-class precision, recall and confidence tracked for live model comparison
- **Redis** serves calories, carbs, fats, protein and fiber instantly after prediction
- Deployed on Render with UptimeRobot monitoring

`PyTorch` `TensorFlow` `CNN` `VGG16` `ResNet50` `Redis` `Flask`

---

### 📉 [AI-Powered Customer Churn Prediction System](https://ai-powered-customer-retention-prediction-ld42.onrender.com/) [![Live](https://img.shields.io/badge/Live%20Demo-00C853?style=flat-square&logo=render&logoColor=white)](https://ai-powered-customer-retention-prediction-ld42.onrender.com/)
An end-to-end churn pipeline with explainable predictions.

- Imputation, encoding, outlier capping, Z-score scaling and hypothesis testing, with **SMOTE** for class imbalance
- Benchmarked **8 classifiers** (KNN, Naive Bayes, Logistic Regression, Decision Tree, Random Forest, AdaBoost, Gradient Boosting, XGBoost) and picked the best by AUC-ROC
- **SHAP** for feature-level explanations and **GridSearchCV** for tuning; deployed as a Flask app

`Python` `Scikit-learn` `XGBoost` `SHAP` `SMOTE` `Flask`

---

### 🏦 Multi-Agent Banking Assistant (RAG)
A RAG question-answering app across 7 banking departments (account opening, credit cards, customer service, fraud detection, insurance, loans and reception).

- Document ingestion, chunking, **Hugging Face embeddings**, ChromaDB storage and top-K semantic retrieval with **Groq (LLaMA 3.1)**
- Flask web app with voice support: Groq Whisper for speech-to-text and gTTS for text-to-speech

`Python` `LangChain` `ChromaDB` `Groq` `Hugging Face` `Flask`

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21F?style=flat-square&logo=huggingface&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6f42c1?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EA4335?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Also working with:** LangGraph · FAISS · Groq (LLaMA 3.1) · SHAP · SMOTE · GridSearchCV · SQLite · Render

---

## 🎓 Background

- **AI/ML Trainee**, Vihara Tech, Hyderabad (Jan 2026 – Jul 2026): 6-month program covering ML, Deep Learning, NLP, Generative AI and RAG, with end-to-end project work from preprocessing to deployment
- **B.Tech in AI & ML**, Joginpally B.R. Engineering College (2022 – 2026), CGPA 8.2 / 10
- **Certifications:** AI/ML Trainee Program Certificate (Vihara Tech, 2026) · Data Analytics Virtual Simulation (Deloitte via Forage)

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=krishna-gunda&show_icons=true&theme=github_dark&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=krishna-gunda&layout=compact&theme=github_dark&hide_border=true)

</div>

---

<div align="center">

**Open to fresher roles in AI/ML, GenAI and Data Science. Let's talk!** 📩 gundakrishna338@gmail.com

![Profile Views](https://komarev.com/ghpvc/?username=krishna-gunda&color=1f6feb&style=flat-square)

</div>
