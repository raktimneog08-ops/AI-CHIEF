# Run


```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r backend\requirements.txt
python backend\server.py
```

Then open: `http://localhost:8000/`

The browser asks for your Gemini API key. The backend forwards it to Gemini for this request only.

