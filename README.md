# Smart Classroom Note Generator

A classroom transcription prototype exploring speech recognition and note capture with separate student and teacher workflows.

**Stack:** Flask · Flask-SocketIO · Whisper · SpeechRecognition · PyTorch

## Repository layout

- `app.py` — Flask application, speech-processing and workflow logic
- `templates/`, `static/` — web interface
- `requirements.txt` — Python dependencies
- `design/` — design material

## Local development

Install a Python version compatible with the dependencies and FFmpeg for audio processing. Create a virtual environment, install the requirements and run the application:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Whisper may download the configured model on first run. Local audio permissions and compatible drivers may be necessary.

## Privacy and status

Development prototype, not a production classroom platform. Record only with permission. Use synthetic accounts and non-sensitive audio; do not commit user records or recordings. Review authentication and storage before sharing any deployment.
