
# AI-Powered Meeting Summarizer

## Overview

The AI-Powered Meeting Summarizer is a web application that converts **audio recordings of meetings into transcripts** using **Assemble API** and provides **concise summaries and action items** using **Gemini API**. This tool is ideal for quickly extracting key points, decisions, and tasks from meetings.

---

## Features

- **Audio-to-Text Conversion:** Uses **Assemble API** to convert audio files into accurate transcripts.  
- **Text Summarization:** Uses **Gemini API** to summarize transcripts into key decisions and actionable tasks.  
- **Multiple Models Support:** Assemble API supports multiple transcription models and languages.  
- **Action Item Extraction:** Automatically highlights tasks and decisions from the meeting.  
- **Frontend Interface:** Provides a user-friendly interface to upload audio files, view summaries, and download transcripts.  

---

## Requirements

- Python 3.x  
- FFmpeg (for audio processing)  
- Assemble API key (for audio transcription)  
- Gemini API key (for summarization)  
- FastAPI or Gradio (for the web interface)  
- Requests (for handling API calls to APIs)  

---

## Pre-Installation

Before running the application:

1. Ensure you have **Assemble API** access.  
2. Ensure **Gemini API** is accessible for text summarization.  
3. Install **FFmpeg** for audio processing.  

---

## Installation

Follow the steps below to set up and run the application:

### Step 1: Clone the Repository

```bash
git clone https://github.com/Jogendra04/Meeting-Summarizer
cd Meeting-Summarizer/backend
Step 2: Create and Activate Virtual Environment
bash
Copy code
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
Step 3: Install Dependencies
bash
Copy code
pip install -r requirements.txt
Step 4: Set Environment Variables
Create a .env file in the backend/ folder:

ini
Copy code
ASSEMBLE_API_KEY=your_assemble_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///meetings.db
Step 5: Run the Backend
bash
Copy code
uvicorn main:app --reload --host 0.0.0.0 --port 8000
Open http://localhost:8000/docs to access the API documentation and test endpoints.
```

Usage
Uploading an Audio File
Upload an audio file in supported formats (.wav, .mp3).

(Optional) Provide context for better summarization (e.g., "Project Kickoff Meeting").

Select transcription options if needed (Assemble API model).

Gemini API generates a summary and action items from the transcript.

Viewing Results
Transcript: Full text from Assemble ASR.

Summary: Key decisions and actionable tasks from Gemini LLM.

Download: Option to download full transcript as a text file.

Example LLM Prompt
csharp
Copy code
Summarize this meeting transcript into key decisions and action items.
Example Output
Input: 1-hour meeting audio

Transcript:

"We discussed project timelines, assigned tasks, reviewed sprint goals, and budget planning..."

Summary:

Reviewed project timelines and task assignments.

Sprint goals finalized and responsibilities assigned.

Budget adjustments discussed and approved.

Action Items:

Complete assigned tasks before next sprint.

Communicate updated timelines to the team.

Follow up on budget adjustments by Friday.

Customization
Change Transcription Model: Modify the Assemble API model used for transcription in asr.py.

Change Summarization Model: Adjust Gemini API parameters or model for different output styles.

Audio Preprocessing: Customize FFmpeg options for normalization, trimming, or filtering.

Multi-language Support: Assemble API supports transcription in multiple languages; Gemini API can summarize or translate as needed.

Project Structure
graphql
Copy code
Meeting-Summarizer/
│
├── backend/                
│   ├── main.py             # API entry point
│   ├── asr.py              # Assemble API transcription logic
│   ├── summarizer.py       # Gemini API summarization logic
│   ├── db.py               # Database models and functions
│   └── requirements.txt    # Python dependencies
│
├── frontend/               # Optional Gradio or web interface
├── tests/                  # Unit and integration tests
├── .env                    # Environment variables (API keys, DB URL)
└── README.md               # Documentation
Future Enhancements
Real-time transcription and summarization.

Multi-language summarization and translation.

Visual dashboard for meeting analytics.

Sentiment analysis and participant tracking.

License
MIT License – See LICENSE for details.

Connect
Developed by Jogendra V. Abhishek – GitHub Profile

⭐ If you find this project useful, give it a star!

yaml
Copy code

---

If you want, I can make a **version with workflow diagrams and screenshots** just like Recall.ai’s README so your project **stands out visually for recruiters**.  

Do you want me to do that next?  change exactly
---

# AI-Powered Meeting Summarizer

## Overview

The AI-Powered Meeting Summarizer converts meeting audio into transcripts using Assemble API and generates concise summaries and action items using Gemini API. It’s useful for extracting key points, decisions, and tasks from meetings quickly.

## Features

- Audio-to-text conversion via Assemble API
- Transcript summarization and action item extraction using Gemini API
- Support for multiple transcription models and languages (via Assemble)
- Exportable transcripts and summaries
- Frontend interface to upload audio, view summaries, and download transcripts

## Requirements

- Python 3.x (or your preferred backend language/runtime)
- FFmpeg (for audio processing)
- Assemble API key (for transcription)
- Gemini API key (for summarization)
- FastAPI or Gradio (or another web framework) for the web interface
- requests (or httpx) for API calls

## Pre-installation

1. Ensure you have Assemble API access.
2. Ensure Gemini API access for LLM summarization.
3. Install FFmpeg (for audio preprocessing).

## Installation

Follow these steps to set up the backend (example uses Python/virtualenv):

1) Clone the repository

```bash
git clone https://github.com/Jogendra04/Meeting-Summarizer
cd Meeting-Summarizer/backend
```

2) Create and activate a virtual environment

Windows (PowerShell):
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

Linux/macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

3) Install dependencies

```bash
pip install -r requirements.txt
```

4) Create a `.env` file in `backend/` and set the API keys and DB URL:

```env
ASSEMBLE_API_KEY=your_assemble_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///meetings.db
```

5) Run the backend (example using Uvicorn / FastAPI)

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000/docs` to access API docs and test endpoints (if using FastAPI).

## Usage

Uploading an audio file (typical flow):

- Upload an audio file (.wav, .mp3) via the frontend or API endpoint.
- Optionally provide a short context (e.g., "Project kickoff meeting").
- Choose transcription options (model, language) if supported.
- The server sends audio to Assemble, receives the transcript, then sends the transcript to Gemini for summarization and action-item extraction.
- Results include the full transcript, a concise summary, and a list of action items.

### Example LLM prompt

Summarize this meeting transcript into key decisions and action items.

### Example output (shortened)

Transcript excerpt:
"We discussed project timelines, assigned tasks, reviewed sprint goals, and budget planning..."

Summary:
- Project timelines reviewed and tasks assigned.
- Sprint goals finalized and responsibilities set.
- Budget adjustments discussed and approved.

Action Items:
- Complete assigned tasks before next sprint.
- Communicate updated timelines to the team.
- Follow up on budget adjustments by Friday.

## Customization

- Change transcription model by updating `asr.py` (or the transcription module).
- Change summarization parameters (Gemini model and prompt) in `summarizer.py`.
- Adjust FFmpeg preprocessing in the audio pipeline for normalization, trimming, or filtering.
- Add multi-language support by selecting appropriate Assemble models and prompting Gemini accordingly.

## Project structure (example)

```
Meeting-Summarizer/
│
├── backend/
│   ├── main.py             # API entry point
│   ├── asr.py              # Assemble API transcription logic
│   ├── summarizer.py       # Gemini API summarization logic
│   ├── db.py               # Database models and functions
│   └── requirements.txt    # Python dependencies
│
├── frontend/               # Optional Gradio or web interface
├── tests/                  # Unit and integration tests
├── .env                    # Environment variables (API keys, DB URL)
└── README.md               # Documentation
```

## Future enhancements

- Real-time transcription and summarization.
- Multi-language summarization and translation.
- Visual dashboard for meeting analytics.
- Sentiment analysis and participant tracking.

## License

MIT License – see `LICENSE` for details.

## Contact

Developed by Jogendra V. Abhishek — [GitHub profile](https://github.com/Jogendra04)

If you want, I can create a version with workflow diagrams and screenshots (like Recall.ai’s README) so the project stands out visually for recruiters. Would you like me to add that next?
---

This README contains only the features and files I implemented, per your request.
	- Response (success): { status: 'ok', message: 'Plan generated', data: { plan, saved, cached }, requestId }
