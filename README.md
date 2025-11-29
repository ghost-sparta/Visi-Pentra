🌐 VisiPentra – AI-Powered Pentesting & Surveillance Platform
Advanced Computer Vision • Real-Time Security • Ethical Hacking Automation • Modular AI Engine

VisiPentra is an intelligent surveillance, analytics, and ethical-hacking automation framework built with Python, OpenCV, PyQt5, and modular AI components.
Designed to deliver real-time detection, adaptive monitoring, escalation alerts, system security, and integrated pentesting tools, VisiPentra aims to be a next-generation hybrid platform for both security monitoring and automated analysis.

⚠️ Note: The project is still under active development.
This repo includes the full vision, structure, and partial implementation of the upcoming engine and core modules.

🚀 Key Features (Current & Upcoming)
🧠 AI & Computer Vision System

Modular Detection Engine

Face Detection

Human Detection

Object Detection

Motion Detection

Adaptive frame processing for high FPS on CPU

Automatic performance tuning

Multi-threaded pipeline

Smart event filtering

Built-in replay & logging system

🎥 Camera & Stream Management

Multi-camera support (RTSP, Webcam, IP Camera)

Auto-reconnect on crash/reboot

Session persistence (resume tasks if power outage happens)

Tampering detection (camera blocked, unplugged, or frozen)

📡 Alert & Escalation Engine

Email notifications (Brevo, SMTP providers)

Automatic screenshot + event packaging

Multi-level escalation (warning → alert → critical)

Pluggable channels (SMS, Telegram, Discord coming soon)

🔐 Pentesting Automation (Work in Progress)

Structured execution engine for tools categorized by mode

Pentesting AI assistant for analysis

Automated reporting

Tool sandboxing

Threat modeling assistant

🖥 Desktop Application (PyQt5)

Modern dashboard with:

Analytics

Camera tiles

Real-time events

System performance monitor

Integrated Admin Panel

User authentication & role system

Dark/Light themes

🗄 Configuration System

JSON-based dynamic configuration

ConfigManager with auto-load/auto-save

Environment-based profiles

Encrypted sensitive values (optional)

📁 Database System

SQLite for user management & logs

Automatic backup rotation

Cleanup policies

Detection event storage

🛡 Security

Anti-reverse-engineering recommendations

Encrypted application settings

Secure session restoration

System locking on tampering

📦 Project Structure
VisiPentra/
│
├── app/
│   ├── main.py               # Main launcher
│   ├── dashboard.py          # PyQt5 dashboard
│   ├── gui/                  # UI components
│   ├── core/                 # Upcoming core engine
│   ├── detection/            # AI modules (face, object, human)
│   ├── system/               # Config, sessions, backup
│   ├── utils/                # AlertManager, EscalationManager, helpers
│   └── database/             # DB files & managers
│
├── data/
│   ├── users.db              # Auth database
│   └── logs/                 # Event logs
│
├── config/
│   └── app_config.json       # Main configuration file
│
├── docs/
│   └── roadmap.md            # Development progress
│
├── requirements.txt
└── README.md

🧪 Usage
1️⃣ Install dependencies
pip install -r requirements.txt

2️⃣ Configure the application

Edit config/app_config.json:

{
    "version": "2.0.0",
    "database": {
        "file": "data/users.db",
        "backup_enabled": true
    },
    "camera": {
        "default_rtsp_url": "",
        "adaptive_processing": true
    },
    "email": {
        "enabled": true,
        "provider": "brevo",
        "smtp_server": "",
        "username": "",
        "password": ""
    }
}

3️⃣ Run the app
python app/main.py

🛠 Requirements (requirements.txt)
opencv-python
numpy
PyQt5
pillow
sqlalchemy
pydantic
python-dotenv
smtplib-client
requests
scikit-image
imutils


(Add more as you continue development — this is a safe baseline.)

🛣 Roadmap (Planned Features)
🔥 Short-Term

AI model improvements

Detection event timeline

Complete pentesting module integration

Dashboard redesign (2025 UI refresh)

⚡ Mid-Term

Cloud sync (optional)

Mobile companion app

Multi-user remote dashboard

Web interface

🌐 Long-Term Vision

Complete autonomous security assistant

AI pentesting engine with natural-language tool execution

Enterprise license with support SLAs

🤝 Contributing

Contributions will be accepted after the core system is finalized.
For now, feel free to open issues or feature suggestions.

📝 License

To be added. (MIT recommended unless commercial version planned.)

⭐ Support the Project

If you find the project interesting, leave a star ⭐
This motivates active development and upcoming improvements!
