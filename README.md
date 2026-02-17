# 📬 Email Attachment → Google Drive Automation  
### email-attachment-drive-automation

> Production-grade automation service that ingests Gmail emails, extracts and renames attachments with human-readable timestamps, prevents duplicate processing using persistent state, and uploads files to Google Drive with scheduled background execution.

---

## 🚀 Features

- 📥 Automatically scans Gmail for emails containing attachments  
- 🧠 Message-level duplicate prevention using persistent database state  
- 🗂 Human-readable file naming:  
  **`December 30 2025 Invoice.pdf`**  
- 🧾 Organizes local files by sender (safe cross-platform paths)  
- ☁️ Uploads attachments to Google Drive  
- 🔁 Scheduled background execution every 3 minutes  
- 🧵 Safe against crashes, restarts, and concurrent execution  
- 🔐 Secure credential handling (no secrets committed)

---

## 🛠 Tech Stack

- **Language:** Python 3.11+  
- **Backend:** FastAPI  
- **Scheduling:** APScheduler  
- **Email API:** Gmail API  
- **Storage API:** Google Drive API  
- **Database:** MySQL  
- **Auth:** OAuth2  
- **Environment Management:** python-dotenv  

---

## 📦 Libraries Used
```txt
fastapi
uvicorn
google-api-python-client
google-auth-oauthlib
google-auth-httplib2
mysql-connector-python
python-dotenv
apscheduler
```

---

## 🧱 Project Structure
```
email-attachment-drive-automation/
│
├── main.py
├── gmail_service.py
├── drive_service.py
├── processor.py
├── database.py
├── .gitignore
├── .env                # not committed
├── credentials.json    # not committed
├── token.json          # not committed
└── attachments/        # local temp storage
```

---

## 🔐 Step 1 — Obtain Google API Credentials

### 1️⃣ Create Google Cloud Project  
https://console.cloud.google.com  
Create a new project (e.g. `email-drive-automation`)

### 2️⃣ Enable APIs  
Enable:
- Gmail API  
- Google Drive API  

### 3️⃣ Configure OAuth Consent Screen  
- User Type: **External**  
- App name: Email Drive Automation  
- User support email: your email  
- Developer contact email: your email  
- Add your Gmail as a **Test User**

### 4️⃣ Create OAuth Client  
APIs & Services → Credentials → Create Credentials → OAuth Client ID  
Application type: **Desktop App**

Download and rename to:
```
credentials.json
```

Place it in project root.

---

## 🛢 Step 2 — Database Setup

Create database:
```sql
CREATE DATABASE email_automation;
```

Create table:
```sql
USE email_automation;

CREATE TABLE processed_messages (
    message_id VARCHAR(255) PRIMARY KEY,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🧪 Step 3 — Local Environment Setup

Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
```

Install dependencies:
```bash
pip install fastapi uvicorn google-api-python-client google-auth-oauthlib google-auth-httplib2 mysql-connector-python python-dotenv apscheduler
```

Create `.env` file:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=email_automation
```

---

## ▶️ Step 4 — Run Application
```bash
uvicorn main:app --reload
```

Open:
```
http://127.0.0.1:8000/scan
```

First run will trigger Google login.  
Approve permissions → `token.json` is generated.

---

## ⏱ Automatic Background Processing

The service scans for new emails every **3 minutes** automatically.  
Manual scan available via `/scan`.

---

## 🧪 Duplicate Prevention Strategy

Each email message ID is stored after processing.  
If the message is seen again, it is skipped.  
This guarantees:

- No duplicate uploads
- Safe restarts
- Crash-safe execution

---

## 📂 File Naming Convention

**Google Drive:**
```
December 30 2025 Invoice.pdf
```

**Local machine:**
```
attachments/sender_email/December 30 2025 Invoice.pdf
```

---

## 🔐 Security

Sensitive files are excluded:
```
credentials.json
token.json
.env
attachments/
```

Never commit secrets.

---

## 🧠 Author Notes

This project demonstrates real-world backend automation concepts:

- OAuth2 authentication
- API integration
- Idempotent processing
- Persistent state
- Scheduled background jobs
- Production-grade reliability

---
