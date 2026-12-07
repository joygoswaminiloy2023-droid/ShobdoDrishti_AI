 <div align="center">

# 🔊 ShobdoDrishti AI

### Making the world more accessible with AI.

**An Intelligent Machine Learning-Based Surrounding Scene Understanding and Bangla Voice Conversion System for Visually Impaired People.**

<img src="https://media.giphy.com/media/JIX9t2j0ZTN9S/giphy.gif" width="280" alt="Funny coding cat">

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=750&lines=Teaching+AI+to+understand+the+world;Converting+Bangla+text+into+natural+speech;Building+technology+for+everyone;Accessibility+powered+by+Artificial+Intelligence" alt="Typing animation">

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-AI-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)

</div>

---

## 🌟 About the Project

**ShobdoDrishti AI** is an assistive technology project designed to help visually impaired people understand their surroundings using Artificial Intelligence and Bangla speech.

The system aims to analyze surrounding scenes, generate meaningful Bangla descriptions, and convert those descriptions into natural spoken audio.

### 💡 Our Mission

Make environmental information more accessible through intelligent scene understanding and Bangla voice technology.

## 🎯 Project Objectives

- Develop a Bangla Text-to-Speech system.
- Analyze surrounding environments using AI.
- Identify relevant objects and environmental information.
- Generate understandable Bangla descriptions.
- Provide spoken information through speakers or earphones.
- Build an accessible and practical assistive AI solution.

---

## ⚙️ How It Works

<div align="center">

```text
       📷 Camera / Image Input
                 |
                 ▼
      🧠 Scene Understanding
                 |
                 ▼
       📝 Bangla Text Generation
                 |
                 ▼
       🔤 Text Processing
                 |
                 ▼
       🔊 Bangla TTS Model
                 |
                 ▼
          🎧 Audio Output
```

</div>

## 🧩 Project Modules

<details open>
<summary><b>🔊 Module A — Bangla Text-to-Speech</b></summary>

Converts Bangla text into clear and understandable spoken audio.

**Example:**

Input:

```text
আপনার সামনে একটি গাড়ি রয়েছে।
```

Output:

A natural Bangla WAV audio file.

**Main workflow:**

- Dataset exploration (approximately 24–25 GB).
- Audio metadata analysis.
- Audio preprocessing.
- Bangla transcript preparation.
- Audio-text alignment.
- TTS model selection.
- Model training / fine-tuning.
- Speech evaluation.
- WAV generation and inference.

</details>

<details>
<summary><b>👁️ Module B — Surrounding Scene Understanding</b></summary>

Designed to analyze surrounding environments and extract useful information.

**Planned workflow:**

- Image input.
- Image preprocessing.
- Object and scene understanding.
- Relevant information extraction.
- Bangla description generation.

</details>

<details>
<summary><b>🔗 Module C — System Integration</b></summary>

Connects the scene-understanding system with the Bangla TTS model.

**Expected workflow:**

- Receive generated Bangla text.
- Process text.
- Send text to Module A.
- Generate speech.
- Deliver audio through speakers or earphones.

</details>

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch |
| Data Analysis | NumPy, Pandas |
| Audio Processing | Librosa, SoundFile, SciPy |
| Visualization | Matplotlib |
| Development | Jupyter Notebook, Google Colab |
| AI | Machine Learning, Deep Learning |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
ShobdoDrishti-AI/
│
├── dataset/
│   ├── raw/
│   │   └── bangla_voice/
│   ├── metadata/
│   └── processed/
│
├── notebooks/
│   └── Module_A_Bangla_TTS_Complete.ipynb
│
├── models/
│   ├── pretrained/
│   ├── checkpoints/
│   └── final_model/
│
├── outputs/
│   ├── reports/
│   ├── visualizations/
│   └── generated_audio/
│
├── src/
│   ├── preprocessing/
│   ├── transcription/
│   ├── training/
│   ├── evaluation/
│   └── inference/
│
├── configs/
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd ShobdoDrishti-AI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Module_A_Bangla_TTS_Complete.ipynb
```

---

## 📊 Development Roadmap

Track the development progress here!

- [ ] Dataset exploration
- [ ] Audio metadata analysis
- [ ] Audio visualization
- [ ] Audio quality assessment
- [ ] Audio preprocessing
- [ ] Bangla transcript preparation
- [ ] Audio-text alignment
- [ ] Dataset splitting
- [ ] TTS architecture selection
- [ ] Model training / fine-tuning
- [ ] Model evaluation
- [ ] Bangla speech generation
- [ ] Module integration
- [ ] Final testing and documentation

---

## 🧪 Example TTS Interface

The planned inference interface:

```python
audio_path, metadata = synthesize_bangla(
    "আপনার সামনে একটি গাড়ি রয়েছে।"
)
```

The function will:

1. Validate Bangla text.
2. Process the input.
3. Generate speech using the trained model.
4. Save the generated audio as WAV.
5. Return audio path and metadata.

*This is the intended interface, not a claim that model training is complete.*

---

## 📌 Important Notes

- Original dataset files must remain unchanged.
- Processed audio should be stored separately.
- Supervised TTS requires verified audio-text pairs.
- ASR-generated transcripts require manual verification.
- Model compatibility and licensing must be checked.
- Training and evaluation results must come from actual experiments.

---

## 🤝 Contributions

Ideas, suggestions, and improvements are always welcome!

If you find a bug or have an idea to improve the project, feel free to open an issue or submit a pull request.

---

## 📜 License

The project license will be specified before public distribution. Dataset and pretrained-model licenses must also be respected.

---

<div align="center">

### ❤️ Technology should be accessible to everyone.

**ShobdoDrishti AI**

*Built with Python, Machine Learning, and a little bit of debugging pain.*

<img src="https://img.shields.io/badge/Keep-Learning-success?style=for-the-badge" />
<img src="https://img.shields.io/badge/Keep-Building-blue?style=for-the-badge" />

</div>
