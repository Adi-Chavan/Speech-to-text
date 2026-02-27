# Lecture Voice-to-Notes Generator

Upload or record a lecture, get **AI-generated study notes**, **quiz questions**, and a **downloadable PDF** — powered by Whisper + Gemini.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-1.41-red?logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green)

## Features

- **Audio Upload** — Upload mp3, wav, or m4a lecture recordings
- **Live Recording** — Record audio directly in the browser
- **Transcription** — Whisper converts speech to text locally
- **Study Notes** — Gemini AI produces structured headings and bullet points
- **Quiz Questions** — 5 multiple-choice questions auto-generated
- **Key Concepts** — Top concepts with one-line explanations
- **PDF Export** — One-click download of notes as a PDF
- **Session State** — Results persist without reprocessing

## Project Structure

```
Speech-to-text/
├── .streamlit/
│   └── config.toml          # Streamlit theme & upload limits
├── modules/
│   ├── transcriber.py        # Whisper speech-to-text
│   ├── gemini_ai.py          # Gemini API integration
│   ├── pdf_generator.py      # PDF export with fpdf2
│   └── audio_recorder.py     # In-browser mic recording
├── prompts/
│   └── templates.py          # Prompt templates for Gemini
├── app.py                    # Main Streamlit application
├── requirements.txt
├── .env.example
└── README.md
```

## Setup

### Prerequisites

- **Python 3.10+** ([download](https://www.python.org/downloads/))
- **FFmpeg** (required by Whisper)
  - Windows: `winget install ffmpeg`
  - macOS: `brew install ffmpeg`
  - Linux: `sudo apt install ffmpeg`
- **Google Gemini API key** — free at https://aistudio.google.com/app/apikey

### Install

```bash
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

> GPU users: replace the PyTorch line with the CUDA version from https://pytorch.org/get-started/locally/

### Configure

Copy `.env.example` to `.env` and set:

```
GEMINI_API_KEY=your-actual-gemini-api-key
WHISPER_MODEL=base
MAX_UPLOAD_MB=50
```

### Run

```bash
streamlit run app.py
```

Opens at **http://localhost:8501**.

## Usage

1. Upload a lecture audio file or use the Record tab.
2. Click **Transcribe & Generate Notes**.
3. View the transcript, study notes, key concepts, and quiz questions.
4. Click **Download Notes as PDF** to save.
5. Use **Start Over** in the sidebar to reset.

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `GEMINI_API_KEY` | *(required)* | Google Gemini API key |
| `WHISPER_MODEL` | `base` | Whisper model: `tiny`, `base`, `small`, `medium`, `large` |
| `MAX_UPLOAD_MB` | `50` | Max upload size in MB |

You can also paste the API key in the sidebar at runtime.

## Architecture

```
Audio Input --> Whisper (local STT) --> Gemini AI (cloud API)
                     |                        |
                 transcript              study notes
                                       quiz + concepts
                     |                        |
                     v                        v
                  Streamlit UI + PDF Generator
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `FileNotFoundError: ffmpeg` | Install FFmpeg and add to PATH |
| `GEMINI_API_KEY is not set` | Add to `.env` or paste in sidebar |
| Whisper is slow | Use `WHISPER_MODEL=tiny` |
| Upload size error | Increase `MAX_UPLOAD_MB` in `.env` and `.streamlit/config.toml` |
| `ModuleNotFoundError` | Activate venv and run `pip install -r requirements.txt` |

## License

MIT License. Free for personal and educational use.

## Acknowledgements

- [OpenAI Whisper](https://github.com/openai/whisper) — speech recognition
- [Google Gemini](https://ai.google.dev/) — generative AI
- [Streamlit](https://streamlit.io/) — web-app framework
- [fpdf2](https://py-pdf.github.io/fpdf2/) — PDF generation
