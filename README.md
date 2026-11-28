# PhishGuard AI

PhishGuard AI is a Flask web app for checking suspicious messages, links, and `.eml` email files. It assigns a Low, Medium, or High risk rating and highlights the warning signs behind the result. Scans can be saved, organized into investigations, and exported as reports.

## Features

- Rule-based checks for suspicious wording, links, and brand impersonation
- Optional machine-learning scoring layer
- Scan history and investigation tracking
- Report exports
- Links are analyzed as text and are never opened or fetched

## Run locally

From the workspace folder, create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Then install the dependencies and start the app:

```powershell
cd .\phishguard
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

## Run tests

From the `phishguard` folder:

```powershell
python -m unittest
```

## Optional configuration

- Set `PHISHGUARD_SECRET` to use a stable Flask session secret across restarts.
- Set `PHISHGUARD_DB` to store the SQLite database at a different path.
- The machine-learning layer requires the optional packages listed in `phishguard/requirements.txt`. See [`phishguard/README.md`](phishguard/README.md) for model training details.

## Project files

- [`phishguard/`](phishguard/) - Flask app, detector, tests, templates, and static assets
- [`PhishGuard_AI_Presentation.pptx`](PhishGuard_AI_Presentation.pptx) - project presentation
- [`PhishGuard_AI_Project_Report.docx`](PhishGuard_AI_Project_Report.docx) - project report

## Limitations

Detection is heuristic and may produce false positives or miss phishing attempts. A Low risk rating is not a guarantee that a message or link is safe.
