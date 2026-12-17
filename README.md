<div align="center">

# AI/ML Kaggle Notebooks

### Applied machine learning experiments across NLP, computer vision, medical AI, and generative systems

[![GitHub](https://img.shields.io/badge/GitHub-Abu--Bakar--Rakib-181717?style=for-the-badge&logo=github)](https://github.com/Abu-Bakar-Rakib)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebooks-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

*A curated portfolio of Kaggle notebooks focused on reproducible research, strong baselines, and practical AI applications.*

</div>

---

## About This Repository

This repository documents hands-on experiments with real-world datasets and end-to-end machine learning workflows. The notebooks cover model design, data preparation, training, ablation studies, explainability, evaluation, and deployment-oriented applications.

> Most experiments are designed for Kaggle: enable **GPU (T4)**, turn **Internet ON** when required, and add the corresponding dataset before running.

## Research Areas

| Area | Highlights |
| :--- | :--- |
| **Natural Language Processing** | Bangla language understanding, summarization, transformer fine-tuning, hallucination detection, and LLM-as-judge evaluation |
| **Large Language Models & RAG** | BanglaDocs RAG, instruction-tuned models, retrieval pipelines, prompt engineering, and context intervention |
| **Computer Vision** | Medical, agricultural, facial, and object classification; disease detection; explainability; and generative models |
| **Medical Artificial Intelligence** | Thyroid imaging, bone fracture analysis, osteoporosis, ECG signal processing, and multimodal fusion |
| **Generative AI & Agents** | StyleGAN experiments, voice assistants, text-to-speech, VoiceStudio, and intelligent application workflows |
| **Applied Machine Learning** | Data analysis, classical baselines, hybrid architectures, ablation studies, and benchmark comparisons |

## Featured Projects

| Project | Focus |
| :--- | :--- |
| [ThyMambaNet](./thymambanet-proposed-ablation.ipynb) | Hybrid Mamba-based thyroid imaging research |
| [CBR-Net](./cbr-net-2-aug-wgan-gp.ipynb) | Augmented medical image classification with GAN-based training |
| [NailDCMNet](./nail-dcm-net.ipynb) | Deep medical nail analysis and ablation experiments |
| [FracAtlas](./final-fracatlas.ipynb) | Bone fracture detection and medical imaging evaluation |
| [BanglaDocs AI](./bangladocs-ai.ipynb) | Retrieval-augmented document question answering |
| [Bengali Hallucination Research](./halluciformer-bn-iut.ipynb) | Hallucination detection and mitigation for Bangla language models |
| [BanglaChem-T5](./banglachem-t5-advance.ipynb) | Advanced Bangla text-to-text transformation experiments |
| [Baba AI](./baba-ai-policy-added.ipynb) | Policy-aware voice assistant and conversational AI prototype |
| [FinSight](./finsight-notebook.ipynb) | Financial insight and data analysis application |
| [VoiceStudio](./voicestudio-omni-voice-run-in-kaggle.ipynb) | Omni voice synthesis and audio generation workflow |

## Notebook Collection

The repository contains notebooks organized across the following themes:

<details>
<summary><strong>NLP, LLMs, and Generative Language AI</strong></summary>

- Bangla summarization and T5/BART experiments
- Bangla proverb understanding and zero-shot reasoning
- Hallucination detection, filtering, and evaluation
- Gemma, Qwen, Llama, and transformer-based experiments
- RAG pipelines and document question answering
- Text generation, sentiment, dialect, and text classification

</details>

<details>
<summary><strong>Computer Vision and Medical Imaging</strong></summary>

- Banana, fish, jute, rose, and tea plant disease classification
- Facial expression and banknote recognition
- Nail, thyroid, bone fracture, osteoporosis, liver, MRI, and ECG analysis
- CNN, CBAM, GCN, attention, Mamba, hybrid, and ablation studies
- Explainable AI and model interpretability

</details>

<details>
<summary><strong>AI Applications and Multimodal Systems</strong></summary>

- Voice assistants and conversational agents
- Text-to-speech and voice studio workflows
- Financial analysis applications
- ECG-language fusion experiments
- 3D modeling and generative AI prototypes

</details>

## Getting Started

### Run on Kaggle

1. Open a notebook from this repository.
2. Upload or open it in Kaggle.
3. Enable **Internet** and a suitable accelerator if required.
4. Add the notebook's referenced Kaggle dataset.
5. Run the cells from top to bottom.

### Run Locally

```bash
git clone https://github.com/Abu-Bakar-Rakib/AI-ML-kaggle-Notebooks.git
cd AI-ML-kaggle-Notebooks
python -m venv .venv
source .venv/bin/activate
pip install jupyter
jupyter notebook
```

Dependencies vary by notebook. Install additional packages when prompted and update dataset paths to match your local environment.

## Typical Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

</div>

## Reproducibility Notes

- Begin with the Kaggle environment settings included in each notebook.
- Follow setup and dataset instructions at the top of the notebook.
- Keep a fixed random seed where reproducible results are reported.
- Compare baseline and proposed configurations using consistent splits and metrics.
- Review saved outputs and visualizations for training curves and ablation evidence.

## Contributing

Suggestions, fixes, and ideas are welcome. Please open an issue or submit a pull request with clear details about the proposed improvement.

## Author

**Abu Bakar Rakib**  
AI/ML Engineer (in preparation) · Computer Science and Engineering · IUBAT

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Abu-Bakar-Rakib)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abu-bakar-rakib-9182b9290/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://abu-bakar-rakib.github.io/Abu-Bakar-Rakib/)

---

<div align="center">

⭐ If this repository helped you, consider giving it a star.

</div>
