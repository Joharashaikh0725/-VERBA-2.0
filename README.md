 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:090B2B,35:30206B,70:713D9C,100:C06BCB&text=VERBA&fontSize=80&fontColor=FFFFFF&fontAlignY=40&desc=CONNECTING%20LANGUAGES%20%7C%20CONNECTING%20PEOPLE&descAlignY=62&descSize=15&animation=fadeIn" width="100%" alt="VERBA – Connecting Languages, Connecting People" />

<br/>

### 🌍 नमस्ते · Hello · Hola · Bonjour · こんにちは · 안녕하세요

**ONE WORLD. MANY LANGUAGES. ENDLESS CONNECTIONS.**

<br/>

<img src="https://img.shields.io/badge/PROJECT-VERBA%202.0-7554C8?style=for-the-badge&labelColor=171638" />
<img src="https://img.shields.io/badge/AI-NLLB--200-9B72CF?style=for-the-badge&labelColor=171638" />
<img src="https://img.shields.io/badge/RAG-CHROMADB-BA83D9?style=for-the-badge&labelColor=171638" />
<img src="https://img.shields.io/badge/INTERFACE-GRADIO-DBA6F0?style=for-the-badge&labelColor=171638" />

</div>

---

## ◈ THE IDEA

**VERBA** is an academic multilingual translation prototype designed to make communication across languages easier.

Powered by Meta AI's **NLLB-200 Distilled 600M** model, VERBA translates text across 22 configured language options.

It also integrates **Retrieval-Augmented Generation (RAG)** with ChromaDB to retrieve similar translation examples from configured datasets.

> Different languages. One connected world.

---

## ✦ WHAT MAKES VERBA DIFFERENT?

<table>
<tr>
<td width="50%" valign="top">

### 🌍 Multilingual Translation

Translate text between 22 configured language options.

</td>
<td width="50%" valign="top">

### 🧠 NLLB-200 Model

Uses Meta AI's pretrained multilingual translation model.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔎 RAG Retrieval

Find similar translation examples using ChromaDB vector search.

</td>
<td width="50%" valign="top">

### 📚 Translation References

View retrieved source sentences and their corresponding translations.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔄 Language Swap

Switch source and target languages through the interface.

</td>
<td width="50%" valign="top">

### ⚡ GPU / CPU Support

Automatically selects CUDA when available, otherwise uses CPU.

</td>
</tr>
</table>

---

## 🌐 EXPLORE THE LANGUAGE UNIVERSE

VERBA currently provides 22 configured language options.

| 🌏 Category | Languages |
|:---|:---|
| 🇮🇳 Indian | English, Hindi, Marathi, Gujarati, Bengali, Tamil, Telugu, Punjabi, Kannada, Malayalam, Urdu |
| 🌸 Asian | Japanese, Chinese, Korean, Thai, Indonesian |
| 🌍 European | Spanish, French, German, Italian, Portuguese, Russian |

---

## 🪐 HOW VERBA WORKS

<div align="center">

```mermaid
flowchart TD
    A["✍️ Enter Text"] --> B["🌐 Select Languages"]
    B --> C["🔎 RAG Retrieval"]
    C --> D["📚 ChromaDB Vector Search"]
    D --> E["📖 Similar Translation References"]
    E --> F{"Exact Dataset Match?"}
    F -->|Yes| G["Verified Dataset Translation"]
    F -->|No| H["🤖 NLLB-200 Translation"]
    G --> I["✨ Display Translation"]
    H --> I
    I --> J["📋 Show Retrieved References"]

    style A fill:#30206B,color:#fff
    style B fill:#493080,color:#fff
    style C fill:#65409A,color:#fff
    style D fill:#7554C8,color:#fff
    style E fill:#8658AD,color:#fff
    style F fill:#9B72CF,color:#fff
    style G fill:#493080,color:#fff
    style H fill:#65409A,color:#fff
    style I fill:#7554C8,color:#fff
    style J fill:#30206B,color:#fff
```

</div>

### Translation logic

1. The user enters text and selects source and target languages.
2. VERBA searches the configured translation dataset using ChromaDB.
3. Similar translation references are retrieved.
4. If an exact normalized source-text match exists, its stored translation is reused.
5. Otherwise, NLLB-200 generates the translation.
6. The result and retrieved references are displayed in the interface.

<sub>Note: Retrieved examples are displayed as references. They are not injected into NLLB as natural-language prompts.</sub>

---

## ⚙️ TECHNOLOGY CONSTELLATION

<div align="center">

| Technology | Purpose |
|:---|:---|
| Python | Core programming |
| PyTorch | Model execution |
| Hugging Face Transformers | Model loading and inference |
| NLLB-200 Distilled 600M | Translation engine |
| Gradio | Interactive interface |
| ChromaDB | Vector database |
| Sentence Transformers | Text embeddings |
| Pandas | Dataset processing |
| SentencePiece | Tokenization |
| Google Colab | Development environment |

</div>

---

## 🔬 THE TECHNOLOGY BEHIND THE TRANSLATION

<details>
<summary><b>🤖 NLLB-200 Distilled 600M</b></summary>

VERBA uses Meta AI's `facebook/nllb-200-distilled-600M` pretrained sequence-to-sequence translation model.

The notebook loads the tokenizer and model through Hugging Face Transformers and runs inference using PyTorch.

</details>

<details>
<summary><b>🔎 Retrieval-Augmented Generation (RAG)</b></summary>

VERBA uses ChromaDB to store and retrieve translation examples.

- Translation datasets are loaded from configured CSV files.
- Sentence Transformers generate text embeddings.
- ChromaDB stores source sentences and translation metadata.
- Similar examples are retrieved according to the selected language pair.

</details>

<details>
<summary><b>⚡ Hardware Execution</b></summary>

The notebook checks hardware availability and selects:

- CUDA when a compatible GPU is available.
- CPU when GPU execution is unavailable.

</details>

---

## 🚀 GETTING STARTED

VERBA is implemented as a Google Colab notebook.

### 01 — Open the notebook

Open `VERBA_NLLB_RAG_Integration.ipynb` using Google Colab.

### 02 — Select a runtime

For faster model execution, select a GPU runtime if available.

### 03 — Install dependencies

Run the installation cell:

```bash
pip install -q "transformers<5" sentencepiece accelerate gradio chromadb sentence-transformers pandas
```

### 04 — Connect Google Drive

Run the notebook's Google Drive mounting cell and allow access when prompted.

### 05 — Execute notebook cells

Run the cells in order to install dependencies, load the model, configure RAG datasets, build the vector database and launch the Gradio interface.

### 06 — Configure translation datasets

Set `RAG_DATASET_CONFIG` to your CSV dataset files.

Each configured dataset requires the appropriate source and target columns and language-pair settings.

### 07 — Start translating

Enter your text, select the source and target languages, and click **Translate Now**.

---

## 📂 PROJECT STRUCTURE

```text
VERBA/
│
└── VERBA_NLLB_RAG_Integration.ipynb
```

The notebook contains the model setup, language configuration, dataset indexing, retrieval functions, translation wrapper and Gradio interface.

---

## ⚠️ IMPORTANT NOTES

- VERBA is an academic translation prototype.
- RAG functionality depends on correctly configured and indexed translation datasets.
- Similarity retrieval does not guarantee translation correctness.
- Exact-match dataset reuse and NLLB-generated translation are separate operations.
- Translation quality can vary across languages and contexts.
- Verify translations before using them in important communication.

---

## 🔭 WHAT'S NEXT?

Some possible directions for future development:

- Expand verified regional-language datasets.
- Improve translation consistency with larger datasets.
- Add translation history and export functionality.
- Explore additional language support.
- Develop a standalone application.

---

<div align="center">

## ✦ WORDS CONNECT WORLDS ✦

### भाषा अलग, भावना एक।

**Different scripts. Different voices. One connected world.**

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:713D9C,50:30206B,100:090B2B&height=130&section=footer" width="100%" alt="VERBA purple galaxy footer" />

</div>
