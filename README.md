# OpenProject Timesheet Automation

Upload your Excel file via the web UI to automatically log time entries in OpenProject.

## Excel Format Required

Sheet 1: `Login Details` — columns: `User Id`, `Password`
Sheet 2: `Time Sheet` — columns: `S.No`, `Project Name`, `Subject`, `Name`, `Date`, `Hour`, `Activity`, `Comment`

## Run Locally

```bash
pip install -r requirements.txt
playwright install chromium
uvicorn main:app --reload
```

* [ ] Open http://localhost:8000

## Deploy to Railway (Free Hosting)

1. Push this repo to GitHub
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Select your repo — Railway auto-detects the Procfile and deploys
4. Your app will be live at `https://<your-app>.railway.app`
