<div align="center">

<img src="assets/talking_robot.gif" alt="Animated robot speaking Bangla text, ShobdoDrishti AI text-to-speech demo" width="480"/>

# 🔊 ShobdoDrishti AI - Bangla Text-to-Speech (Module A)

### Bangla TTS for visually impaired people: turn scene descriptions into natural spoken Bangla

<a href="https://github.com/"><img alt="Typing animation" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&center=true&vCenter=true&width=640&lines=Bangla+Text-to-Speech+(TTS);Scene+Understanding+%E2%86%92+Bangla+Voice;Built+for+visually+impaired+users;Jupyter+Notebook+%7C+PyTorch+%7C+Librosa"/></a>

![Python](https://img.shields.io/badge/Python-3.9--3.11-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ready-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Bangla%20(bn)-006A4E)
![Status](https://img.shields.io/badge/Status-In%20development-yellow)
![Accessibility](https://img.shields.io/badge/Focus-Accessibility-7B1FA2)

**[Overview](#-overview) · [Quick start](#-quick-start) · [Workflow](#-workflow-15-sections) · [Structure](#-project-structure) · [FAQ](#-faq) · [Limitations](#-known-limitations)**

</div>

---

## 📌 Overview

**ShobdoDrishti AI** (শব্দদৃষ্টি, "sound-sight") is a machine-learning system that understands a user's surroundings and speaks them aloud in Bangla. This repository holds **Module A: Bangla Text-to-Speech (TTS)**, which converts Bangla text from the scene-understanding module into a clear, natural WAV file.

> **Full title:** An Intelligent Machine Learning-Based Surrounding Scene Understanding and Bangla Voice Conversion System for Visually Impaired People.

```text
Input : "আপনার সামনে একটি গাড়ি রয়েছে।"   (There is a car in front of you.)
Output: outputs/generated_audio/<name>.wav  (spoken Bangla)
```

The whole pipeline lives in one notebook: `notebooks/Module_A_Bangla_TTS_Complete.ipynb`. It takes you from inspecting a ~24–25 GB Bangla voice dataset to training, evaluating and deploying a TTS model.

<div align="center">

```text
 Camera ──► Scene Understanding ──► Bangla Text ──► 🔊 Module A (TTS) ──► Earphone
   (Module B/C)                                       you are here
```

</div>

> 🤖 *Fun fact: the robot above is practising Bangla pronunciation. It has not yet been trained on your dataset, so it is mostly making mouth shapes.*

---

## ✨ Features

- 🗂️ **Safe dataset handling:** the raw data is never modified, deleted or loaded fully into RAM.
- 📊 **Audio analysis:** sample rate, duration, channels, waveform, mel spectrogram, MFCC, F0, RMS and more.
- 🧹 **Quality control:** flags noise, clipping, empty, duplicate and odd files for *manual review* (no automatic deletion).
- 📝 **Transcript workflow:** Unicode normalization, validation, and a verified-ASR route if transcripts are missing.
- ✂️ **Leakage-aware 80/10/10 split:** reproducible, grouped by speaker or duplicate where needed.
- 🧠 **Evidence-based model selection:** VITS, FastSpeech 2 and multilingual models are compared, with Bangla support verified rather than assumed.
- 📈 **Honest evaluation:** CER/WER, latency, RTF and *real* human MOS. No invented numbers.
- 🔌 **Simple integration:** `synthesize_bangla(text)` for Modules B/C.

---

## 🚀 Quick start

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Put your dataset at dataset/raw/bangla_voice/  (read-only; do not copy it elsewhere)

# 4. Launch the notebook
jupyter notebook notebooks/Module_A_Bangla_TTS_Complete.ipynb
```

For GPU training, install a PyTorch build that matches your CUDA version from the official PyTorch site. The TTS framework chosen in Section 10 may need its own environment; the notebook documents this.

### ⚙️ What you need to configure (Section 01)

| Setting | Meaning |
|---------|---------|
| `PROJECT_ROOT` | Path to the `ShobdoDrishti-AI` folder |
| `RAW_DATASET_DIR` | Raw Bangla dataset (default `dataset/raw/bangla_voice`) |
| `SEED` | Random seed for reproducibility |
| `TARGET_SAMPLE_RATE` | Set **after** model selection (Section 10) |
| Transcript location | Path and format of transcripts, if they exist (Section 07) |
| ASR model / credentials | Only if you generate draft transcripts with ASR |
| TTS checkpoint | Exact checkpoint, tokenizer/phonemizer and framework version |

All paths use `pathlib` and are relative to `PROJECT_ROOT`.

---

## 🧭 Workflow (15 sections)

| # | Section | What happens |
|---|---------|--------------|
| 01 | Setup and Configuration | Libraries, GPU check, directories, seeds |
| 02 | Dataset Exploration | File counts, formats, size, folders, transcripts, speakers |
| 03 | Audio Metadata Analysis | Sample rate, channels, duration, corrupt files |
| 04 | Visualization and Features | Waveform, spectrogram, mel, MFCC, RMS, ZCR, F0 |
| 05 | Audio Quality Assessment | QC report and manual-review queue |
| 06 | Audio Preprocessing | Resample, normalize, segment (pilot run first) |
| 07 | Bangla Transcript Preparation | Normalize and validate text; ASR drafts if needed |
| 08 | Alignment and Manifest | Audio-text manifest and validation |
| 09 | Dataset Splitting | 80/10/10 without leakage |
| 10 | Model Selection | VITS vs FastSpeech 2 vs multilingual, license-checked |
| 11 | Training / Fine-Tuning | Model-specific official training API |
| 12 | Evaluation | Listening tests, CER/WER, MOS, latency, RTF |
| 13 | Saving and Inference | Export model, `synthesize_bangla(text)` |
| 14 | Integration Interface | Python interface and optional lightweight API |
| 15 | Final Report | Reports, samples, checklist, limitations |

### ⏱️ What runs when

| Sections | Dataset | Transcripts | GPU | Model checkpoint |
|----------|:---:|:---:|:---:|:---:|
| 01 | – | – | – | – |
| 02–06 | ✅ | – | – | – |
| 07–09 | ✅ | ✅ (or reviewed ASR drafts) | – | – |
| 10 | ✅ (inspect first) | – | – | verify docs and license |
| 11 | ✅ | ✅ verified | Recommended | ✅ |
| 12 | ✅ test split | ✅ | Recommended | Trained model |
| 13–14 | – | – | Optional | Trained model |
| 15 | Aggregates earlier outputs | – | – | – |

---

## 🗺️ Project structure

```text
ShobdoDrishti-AI/
├── assets/                     # README images and animations
├── dataset/
│   ├── raw/bangla_voice/       # your dataset (read-only)
│   ├── metadata/               # manifests, QC tables, transcripts
│   └── processed/              # preprocessed audio (separate from raw)
├── notebooks/
│   └── Module_A_Bangla_TTS_Complete.ipynb
├── models/
│   ├── pretrained/
│   ├── checkpoints/
│   └── final_model/
├── outputs/
│   ├── reports/
│   ├── visualizations/
│   └── generated_audio/
├── src/
│   ├── preprocessing/
│   ├── transcription/
│   ├── training/
│   ├── evaluation/
│   └── inference/
├── configs/
├── requirements.txt
└── README.md
```

The notebook creates missing folders automatically.

---

## 🔌 Usage: inference

After training, the notebook provides:

```python
audio_path, metadata = synthesize_bangla("আপনার সামনে একটি গাড়ি রয়েছে।")
```

It validates the input, runs the trained model, saves a WAV to `outputs/generated_audio/`, and returns the path and metadata.

---

## 🛡️ Methodology principles

- **Raw data is read-only.** Processed files go to separate folders.
- **No fabricated results.** Metrics, CER/WER and MOS appear only if actually measured; MOS needs real human raters.
- **Supervised TTS needs paired audio-text.** ASR drafts are never trusted without manual verification.
- **Sample rate follows the model.** There is no universal setting.
- **No data leakage.** The test set stays untouched until final evaluation.
- **Features ≠ model inputs.** Section 04 features are for analysis, not all TTS inputs.

---

## ❓ FAQ

**What is Bangla text-to-speech?**
Software that reads Bangla text aloud as natural speech. Here it lets visually impaired users hear scene descriptions.

**Do I need a GPU?**
Not for Sections 01–09. Training and fast inference (Sections 11–13) are much better on an NVIDIA GPU.

**What if my dataset has no transcripts?**
Supervised TTS needs paired audio and text. The notebook shows how to produce draft transcripts with a Bangla ASR model, but you must review them by hand before training.

**Which TTS model will be used?**
It is chosen in Section 10, after the dataset has been inspected, by checking Bangla support, checkpoint, license and hardware fit.

**Does the repo include trained results?**
No. Results appear only after you run the notebook on your own data.

---

## ⚠️ Known limitations

To be filled in after running Section 15. Objective metrics such as CER/WER do not fully measure naturalness, so human listening evaluation is required.

---

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| Out of memory | Lower the batch size; files are processed one at a time or in batches |
| Unreadable audio | Logged in the QC report; check the codec and keep the original |
| CUDA not detected | Update the NVIDIA driver and install a CUDA-matched PyTorch |
| Package conflicts | Use a separate virtual environment for Section 11 |
| Run interrupted | Re-run the cell; intermediate results let it resume |

---

## 🏷️ Keywords

`bangla tts` · `bengali text to speech` · `bangla speech synthesis` · `vits` · `fastspeech2` · `pytorch` · `librosa` · `assistive technology` · `visually impaired` · `accessibility` · `scene understanding` · `jupyter notebook`

*Suggested GitHub topics: `bangla`, `bengali`, `text-to-speech`, `tts`, `speech-synthesis`, `accessibility`, `visually-impaired`, `pytorch`, `jupyter-notebook`.*

---

## 📄 License

Add your project license here. Check the licenses of your dataset and of any pretrained TTS checkpoint before redistributing or deploying.

<div align="center">

Made with ☕, 🎧 and a lot of Bangla sentences.

</div>
