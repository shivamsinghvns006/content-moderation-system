# 🛡️ Automated Content Moderation System

A Python Flask-based application that automatically detects inappropriate text and images, classifies content, and helps moderators review flagged submissions.

## ✨ Features

- **Text Moderation:** Detects profanity, toxic keywords, and spam patterns.
- **Image Moderation:** Checks image format, corruption, dimensions, and file size.
- **Moderation Dashboard:** Allows moderators to review flagged content.
- **User Reporting:** Enables users to report inappropriate content.
- **Audit Logging:** Maintains records of moderation decisions.
- **REST API:** Provides endpoints for content moderation and reporting.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite, SQLAlchemy |
| Text Moderation | better-profanity, Custom Rules |
| Image Processing | Pillow |
| Frontend | HTML, CSS, JavaScript |
| Templates | Jinja2 |
| Testing | Python unittest |
| Deployment | Render |

## 📁 Project Structure

```text
content-moderation-system/
├── moderation/       # Text and image moderation
├── routes/           # API and dashboard routes
├── static/           # CSS and JavaScript
├── templates/        # HTML templates
├── tests/            # Unit tests
├── database/         # SQLite database
├── uploads/          # Uploaded images
├── app.py            # Application entry point
├── config.py         # Configuration
├── models.py         # Database models
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/content-moderation-system.git
cd content-moderation-system
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/moderate/text` | Moderate text |
| POST | `/api/moderate/image` | Moderate images |
| POST | `/api/report` | Report inappropriate content |
| GET | `/api/records` | View moderation records |
| GET | `/api/stats` | View moderation statistics |

## ⚙️ How It Works

1. User submits text or an image.
2. The system analyzes the submitted content.
3. Content receives one of three decisions:
   - ✅ **Approved** – Content passes checks.
   - ⚠️ **Flagged** – Requires human review.
   - ❌ **Rejected** – Blocked automatically.
4. Decisions are recorded in the audit log.

## 🧪 Run Tests

```bash
python -m unittest discover tests
```

## 🔮 Future Improvements

- Azure AI integration.
- Machine learning-based toxicity detection.
- Advanced image recognition.
- Multi-language moderation.
- Improved moderation accuracy.

## 👨‍💻 Author

**Shivam Kumar Singh**  
B.Tech – Computer Science and Engineering  
VIT Bhopal University

---

⭐ If you find this project useful, consider giving it a star!
