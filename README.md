GITHUB WEBHOOK LISTENER PROJECT
===============================

This project demonstrates how to receive GitHub webhook events,
process them using a Flask backend, store the data, and display
recent repository activity in a simple UI.

--------------------------------------------------
PROJECT OVERVIEW
--------------------------------------------------

The project consists of two repositories:

1. action-repo
   - Used to trigger GitHub events such as:
     - Push
     - Pull Request
     - Merge
   - GitHub sends webhook data from this repository.

2. webhook-repo (This repository)
   - Receives GitHub webhook events
   - Processes and stores the data
   - Displays recent activity on a UI

--------------------------------------------------
TECH STACK
--------------------------------------------------

- Python
- Flask
- MongoDB (Atlas)
- GitHub Webhooks
- Cloudflare Tunnel (for public access)
- HTML (UI)

--------------------------------------------------
FEATURES
--------------------------------------------------

- Receives GitHub webhook events
- Handles:
  - Push events
  - Pull request events
- Stores event data in MongoDB
- Displays recent activity in a web UI
- UI refreshes automatically every 15 seconds

--------------------------------------------------
PROJECT STRUCTURE
--------------------------------------------------

webhook-repo/
|
|-- app.py
|-- requirements.txt
|-- templates/
|     |-- index.html
|-- .env
|-- README.txt

--------------------------------------------------
HOW IT WORKS
--------------------------------------------------

1. A push or pull request is made in the action-repo.
2. GitHub sends a webhook payload to this application.
3. Flask receives the webhook at /webhook.
4. Important data is extracted:
   - Author
   - Action type
   - Branch information
   - Timestamp
5. Data is stored in MongoDB.
6. UI fetches and displays the latest events.

--------------------------------------------------
SETUP INSTRUCTIONS
--------------------------------------------------

1. Clone the repository
   git clone https://github.com/itsvarshapillai/webhook-repo

2. Create virtual environment
   python -m venv venv
   venv\Scripts\activate

3. Install dependencies
   pip install -r requirements.txt

4. Create a .env file
   MONGO_URI=mongodb+srv://webhookuser:webhook123@webhooks.tyawjn2.mongodb.net/?appName=webhooks

5. Run the application
   python app.py

6. Expose using Cloudflare
   cloudflared tunnel --url http://localhost:5000

--------------------------------------------------
GITHUB WEBHOOK CONFIGURATION
--------------------------------------------------

Go to:
Repository → Settings → Webhooks → Add Webhook

Payload URL:
https://<cloudflare-url>/webhook

#example: https://accommodation-richards-bubble-correlation.trycloudflare.com/webhook

Content Type:
application/json

Events:
- Push
- Pull Request

--------------------------------------------------
OUTPUT FORMAT
--------------------------------------------------

Example output displayed in UI:

UserA pushed to main on 29 Jan 2026 - 10:30 AM
UserA submitted a pull request from dev to main

--------------------------------------------------
NOTES
--------------------------------------------------

- MongoDB Atlas is used as the database.
- Cloudflare tunnel is used for exposing local server.
- .env and venv folders are not committed to GitHub.
- This project focuses on backend logic and webhook handling.

--------------------------------------------------
END OF FILE
--------------------------------------------------
