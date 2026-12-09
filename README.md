<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=200&section=header&text=ShobdoDrishti%20AI&fontSize=58&fontAlignY=38&desc=Bangla%20Text-to-Speech%20%E2%80%A2%20Module%20A&descAlignY=60&animation=fadeIn" alt="ShobdoDrishti AI banner" width="100%"/>

<img src="assets/talking_robot.gif" alt="Animated robot speaking Bangla text, ShobdoDrishti AI text-to-speech demo" width="420"/>

### 🔊 Turn scene descriptions into natural spoken Bangla, built for visually impaired people

<a href="https://huggingface.co/datasets/EMTIAZZ/bangladeshi-bangla-tts-dataset-part01"><img alt="Typing animation" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=006A4E&center=true&vCenter=true&width=700&lines=Bangla+Text-to-Speech+(TTS);Scene+Understanding+%E2%86%92+Bangla+Voice;123%2C970+clips+%C2%B7+35+parts+%C2%B7+~24+GB;Jupyter+%7C+PyTorch+%7C+Librosa+%7C+Hugging+Face"/></a>

![Python](https://img.shields.io/badge/Python-3.9--3.11-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ready-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Dataset-Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![Language](https://img.shields.io/badge/Language-Bangla%20(bn)-006A4E)
![License](https://img.shields.io/badge/Data%20license-CC%20BY%204.0-lightgrey)
![Status](https://img.shields.io/badge/Status-In%20development-yellow)
![Accessibility](https://img.shields.io/badge/Focus-Accessibility-7B1FA2)

**[Overview](#-overview) · [Dataset](#-dataset) · [Quick start](#-quick-start) · [Pipeline](#-pipeline) · [Structure](#-project-structure) · [Inference](#-usage-inference) · [Roadmap](#-roadmap) · [FAQ](#-faq)**

</div>

---

## 📌 Overview

**ShobdoDrishti AI** (শব্দদৃষ্টি, "sound-sight") is a machine-learning system that understands a user's surroundings and speaks them aloud in Bangla. This repository holds **Module A: Bangla Text-to-Speech (TTS)**, which converts Bangla text from the scene-understanding module into a clear, natural WAV file.

> **Full title:** An Intelligent Machine Learning-Based Surrounding Scene Understanding and Bangla Voice Conversion System for Visually Impaired People.

```text
Input : "আপনার সামনে একটি গাড়ি রয়েছে।"   (There is a car in front of you.)
Output: outputs/generated_audio/<name>.wav  (spoken Bangla)
```

The whole pipeline lives in one notebook: [`notebooks/Module_A_Bangla_TTS_Complete.ipynb`](notebooks/Module_A_Bangla_TTS_Complete.ipynb). It takes you from inspecting the Bangla voice dataset to training, evaluating and deploying a TTS model.

### 🧩 Where Module A fits

```mermaid
flowchart LR
    A[📷 Camera] --> B[🧠 Scene Understanding<br/>Modules B / C]
    B --> C[📝 Bangla Text]
    C --> D[🔊 Module A<br/>Bangla TTS]
    D --> E[🎧 Earphone]
    style D fill:#006A4E,color:#fff,stroke:#003d2d,stroke-width:3px
```

> 🤖 *Fun fact: the robot above is practising Bangla pronunciation. It has not yet been trained on your dataset, so it is mostly making mouth shapes.*

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🗂️ | **Safe dataset handling** | Raw data is never modified, deleted or fully loaded into RAM |
| 📊 | **Audio analysis** | Sample rate, duration, channels, waveform, mel spectrogram, MFCC, F0, RMS and more |
| 🧹 | **Quality control** | Flags noise, clipping, empty, duplicate and odd files for *manual review* (no automatic deletion) |
| 📝 | **Transcript workflow** | Reads `audio_mapping.csv`, Unicode normalization, validation, and skips clips without text |
| ✂️ | **Leakage-aware 80/10/10 split** | Reproducible, grouped by duplicate where needed |
| 🧠 | **Evidence-based model choice** | VITS, FastSpeech 2 and multilingual models compared; Bangla support verified, not assumed |
| 📈 | **Honest evaluation** | CER/WER, latency, RTF and *real* human MOS. No invented numbers |
| 🔌 | **Simple integration** | `synthesize_bangla(text)` for Modules B/C |

---

## 📦 Dataset

This project uses the **Bangladeshi Bangla TTS dataset** by [EMTIAZZ](https://huggingface.co/EMTIAZZ) on Hugging Face.

<div align="center">

<a href="https://huggingface.co/datasets/EMTIAZZ/bangladeshi-bangla-tts-dataset-part01"><img alt="Open dataset on Hugging Face" src="https://img.shields.io/badge/🤗%20Open%20dataset-part01-FFD21E?style=for-the-badge&logoColor=black"/></a>
<a href="https://huggingface.co/spaces/EMTIAZZ/bangladeshi-bangla-tts-hub"><img alt="Dataset hub" src="https://img.shields.io/badge/🏠%20Dataset%20hub-all%20parts-006A4E?style=for-the-badge"/></a>

</div>

🔗 **Part 1:** <https://huggingface.co/datasets/EMTIAZZ/bangladeshi-bangla-tts-dataset-part01>

| Property | Value |
|----------|-------|
| Total clips | **123,970** split into **35 repositories** of 3,542 clips each |
| Total size | about **24 GB** |
| Audio format | WAV, mono, 16-bit, **22,050 Hz** |
| Transcripts | `audio_mapping.csv`, one line per clip: `audio_file.wav\|bangla_text` |
| Transcript coverage | 109,982 transcripts for 123,970 clips; **13,988 clips have no transcript** and are left out of TTS training |
| Part 1 | 3,542 clips, 3,542 transcripts, 0.71 GB |
| License | **CC BY 4.0** (keep the attribution, see [Acknowledgements](#-acknowledgements)) |

<details>
<summary><b>⬇️ Download part 1 (click to expand)</b></summary>

```bash
pip install -U "huggingface_hub[cli]"
huggingface-cli download EMTIAZZ/bangladeshi-bangla-tts-dataset-part01 \
    --repo-type dataset --local-dir dataset/raw/bangla_voice/part01
```

</details>

<details>
<summary><b>📚 Download all 35 parts and build one metadata file</b></summary>

```python
from huggingface_hub import snapshot_download

for i in range(1, 36):
    snapshot_download(
        f"EMTIAZZ/bangladeshi-bangla-tts-dataset-part{i:02d}",
        repo_type="dataset",
        local_dir=f"dataset/raw/bangla_voice/part{i:02d}",
    )
```

```python
import glob, os

root = "dataset/raw/bangla_voice"
with open("dataset/metadata/metadata.csv", "w", encoding="utf-8") as out:
    for part in sorted(glob.glob(f"{root}/part*")):
        for line in open(f"{part}/audio_mapping.csv", encoding="utf-8"):
            name, text = line.rstrip("\n").split("|", 1)
            out.write(f"{os.path.join(part, 'audio', name)}|{text}\n")
```

File names are unique across parts, and clips without a transcript are skipped. The metadata folder is outside `raw/`, so the raw data stays untouched.

</details>

<details>
<summary><b>🔍 Peek at one clip</b></summary>

```python
import soundfile as sf

rows = [l.rstrip("\n").split("|", 1)
        for l in open("dataset/raw/bangla_voice/part01/audio_mapping.csv", encoding="utf-8")]
wav, sr = sf.read(f"dataset/raw/bangla_voice/part01/audio/{rows[0][0]}")
print(rows[0][1], sr)   # sr should be 22050
```

</details>

---

## 🚀 Quick start

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset (see the Dataset section) into dataset/raw/bangla_voice/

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
| `TARGET_SAMPLE_RATE` | Set **after** model selection (Section 10); the source audio is 22,050 Hz |
| Transcript location | `audio_mapping.csv` in each part folder (format `file.wav\|text`) |
| ASR model / credentials | Only if you want draft transcripts for the clips that have none |
| TTS checkpoint | Exact checkpoint, tokenizer/phonemizer and framework version |

All paths use `pathlib` and are relative to `PROJECT_ROOT`.

---

## 🧭 Pipeline

```mermaid
flowchart TD
    S1[01 Setup] --> S2[02 Dataset exploration]
    S2 --> S3[03 Metadata analysis]
    S3 --> S4[04 Visualization and features]
    S4 --> S5[05 Quality assessment]
    S5 --> S6[06 Preprocessing]
    S6 --> S7[07 Transcript preparation]
    S7 --> S8[08 Manifest]
    S8 --> S9[09 80/10/10 split]
    S9 --> S10[10 Model selection]
    S10 --> S11[11 Training]
    S11 --> S12[12 Evaluation]
    S12 --> S13[13 Inference]
    S13 --> S14[14 Integration]
    S14 --> S15[15 Final report]
    style S11 fill:#006A4E,color:#fff
    style S13 fill:#006A4E,color:#fff
```

| # | Section | What happens |
|---|---------|--------------|
| 01 | Setup and Configuration | Libraries, GPU check, directories, seeds |
| 02 | Dataset Exploration | File counts, formats, size, folders, transcripts |
| 03 | Audio Metadata Analysis | Sample rate, channels, duration, corrupt files |
| 04 | Visualization and Features | Waveform, spectrogram, mel, MFCC, RMS, ZCR, F0 |
| 05 | Audio Quality Assessment | QC report and manual-review queue |
| 06 | Audio Preprocessing | Resample, normalize, segment (pilot run first) |
| 07 | Bangla Transcript Preparation | Read `audio_mapping.csv`, normalize and validate text, drop untranscribed clips |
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
| 07–09 | ✅ | ✅ (`audio_mapping.csv`) | – | – |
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
│   ├── raw/bangla_voice/       # downloaded dataset parts (read-only)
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

- 🔒 **Raw data is read-only.** Processed files go to separate folders.
- 🚫 **No fabricated results.** Metrics, CER/WER and MOS appear only if actually measured; MOS needs real human raters.
- 🔗 **Supervised TTS needs paired audio-text.** Clips without a transcript are excluded, and any ASR draft is reviewed by hand before use.
- 🎚️ **Sample rate follows the model.** There is no universal setting.
- 🧪 **No data leakage.** The test set stays untouched until final evaluation.
- 🧬 **Features ≠ model inputs.** Section 04 features are for analysis, not all TTS inputs.

---

## 🛣️ Roadmap

- [x] Project structure and notebook outline
- [x] Dataset source identified and documented
- [ ] Run dataset exploration and quality checks (Sections 02–05)
- [ ] Preprocess audio and build the manifest (Sections 06–08)
- [ ] Split the data and select a model (Sections 09–10)
- [ ] Train or fine-tune the TTS model (Section 11)
- [ ] Evaluate with CER/WER, latency, RTF and human MOS (Section 12)
- [ ] Export the model and `synthesize_bangla(text)` (Sections 13–14)
- [ ] Publish the final report and limitations (Section 15)

---

## ❓ FAQ

<details>
<summary><b>What is Bangla text-to-speech?</b></summary>

Software that reads Bangla text aloud as natural speech. Here it lets visually impaired users hear scene descriptions.

</details>

<details>
<summary><b>Do I need a GPU?</b></summary>

Not for Sections 01–09. Training and fast inference (Sections 11–13) are much better on an NVIDIA GPU.

</details>

<details>
<summary><b>Do I have to download all 35 parts?</b></summary>

No. Part 1 (3,542 clips, about 0.71 GB) is enough to run the exploration and pilot steps. Add more parts when you are ready for full training.

</details>

<details>
<summary><b>What about clips with no transcript?</b></summary>

Supervised TTS needs paired audio and text, so the 13,988 untranscribed clips are left out. The notebook can produce draft transcripts with a Bangla ASR model if you want to recover them, but you must review them by hand before training.

</details>

<details>
<summary><b>Which TTS model will be used?</b></summary>

It is chosen in Section 10, after the dataset has been inspected, by checking Bangla support, checkpoint, license and hardware fit.

</details>

<details>
<summary><b>Does the repo include trained results?</b></summary>

No. Results appear only after you run the notebook on your own data.

</details>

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
| Missing transcript lines | Expected for some parts; those clips are skipped by design |
| Run interrupted | Re-run the cell; intermediate results let it resume |

---

## 🏷️ Keywords

`bangla tts` · `bengali text to speech` · `bangla speech synthesis` · `vits` · `fastspeech2` · `pytorch` · `librosa` · `assistive technology` · `visually impaired` · `accessibility` · `scene understanding` · `jupyter notebook`

*Suggested GitHub topics: `bangla`, `bengali`, `text-to-speech`, `tts`, `speech-synthesis`, `accessibility`, `visually-impaired`, `pytorch`, `jupyter-notebook`.*

---

## 🙏 Acknowledgements

- **Dataset:** [Bangladeshi Bangla TTS dataset](https://huggingface.co/datasets/EMTIAZZ/bangladeshi-bangla-tts-dataset-part01) by EMTIAZZ, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the author when you share work built on it.
- Open-source tools: PyTorch, Librosa, Jupyter and Hugging Face.

---

## 📄 License

Add your project license here. The dataset is CC BY 4.0, so check its terms and the license of any pretrained TTS checkpoint before redistributing or deploying.

<div align="center">

Made with ☕, 🎧 and a lot of Bangla sentences.

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer" alt="footer wave" width="100%"/>

</div>
