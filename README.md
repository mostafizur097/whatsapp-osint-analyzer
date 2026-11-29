# whatsapp-osint-analyzer
Privacy-Safe WhatsApp OSINT Analyzer - Python Toolkit




￼
WhatsApp OSINT Analyzer PRO
Privacy-Safe Intelligence Toolkit · v3.0.0
Analyze · Review · Protect
� � � �
A terminal-based toolkit for phone-number numbering-plan metadata, public business information review, and practical account-security checklists.

✨ Overview
WhatsApp OSINT Analyzer PRO is a privacy-first Python terminal toolkit. It provides a clean, menu-driven interface for reviewing limited phone-number metadata, organizing public business details supplied by the user, and completing a WhatsApp security best-practice checklist.
Important: This is not an account lookup, tracking, or WhatsApp data-extraction tool. It does not connect to WhatsApp or Meta.
🚀 Features
Module
What it does
Dashboard
Displays local report counts and recent report filenames
Phone Number Analyzer
Reviews numbering-plan metadata such as country calling code, region, number type and formatting
Public Business Review
Organizes business details entered by the user; does not independently verify them
Security Audit
Interactive checklist for common WhatsApp account-safety practices
Report Center
Lists and previews locally saved JSON reports
Language Settings
Switches the terminal interface between Bangla and English
Privacy Center
Explains the tool's scope and limitations
🖥️ Preview
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                              ┃
┃   WHATSAPP OSINT ANALYZER PRO                                ┃
┃   PROFESSIONAL PRIVACY-SAFE INTELLIGENCE                     ┃
┃                                                              ┃
┃   01  Dashboard                 Local report analytics        ┃
┃   02  Phone Number Analyzer     Numbering-plan metadata       ┃
┃   03  Public Business Review    User-provided public details   ┃
┃   04  WhatsApp Security Audit   Interactive safety checklist  ┃
┃   05  Report Center             Browse JSON reports            ┃
┃   06  Settings & Privacy        Language and safeguards        ┃
┃   00  Exit                                                    ┃
┃                                                              ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
📱 Installation — Android / Termux
1. Install the requirements
pkg update -y
pkg install python -y
2. Open the project directory
Extract the downloaded project ZIP, then navigate into the extracted folder:
cd whatsapp_osint_analyzer_pro
3. Install Python dependencies
pip install -r requirements.txt
4. Launch the toolkit
python main.py
🐧 Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
📂 Project Structure
whatsapp_osint_analyzer_pro/
├── main.py
├── requirements.txt
├── README.md
├── assets/
│   └── whatsapp_osint_analyzer_banner.png
├── analyzer/
│   ├── __init__.py
│   ├── phone.py
│   ├── business.py
│   ├── report.py
│   ├── analytics.py
│   ├── i18n.py
│   └── ui.py
└── reports/
📊 Reports
Reports are saved as JSON files in the local reports/ directory.
Reports remain on the device where the toolkit is running.
Phone-number output uses a masked number.
Report files may still contain information you entered; protect them accordingly.
Do not commit private reports, tokens, credentials, or personal information to a public repository.
🔐 Privacy, Safety & Limitations
This toolkit is intentionally limited to privacy-safe functions.
It does not connect to WhatsApp or Meta services.
It does not check whether a phone number is registered on WhatsApp.
It does not enumerate accounts or collect private profile, status, or last-seen data.
It does not reveal a person's identity, IP address, GPS position, live location, IMEI, or device details.
It does not scrape contacts or bypass privacy controls.
Carrier and location labels are based on numbering-plan metadata. They may be unavailable, incomplete, or outdated and are not live network intelligence.
Public business information is user-supplied and is not independently verified by this application.
Only analyze your own phone number or a number you have clear permission to review. Follow applicable laws and respect other people's privacy.
🧰 Dependencies
Python 3.10+
phonenumbers
rich
Install all dependencies with:
pip install -r requirements.txt
🗺️ Roadmap
[x]
Privacy-safe phone numbering metadata
[x]
Public business information review form
[x]
Interactive security checklist
[x]
Local JSON report saving
[x]
Dashboard and report analytics
[x]
Bangla / English interface
[x]
JSON report preview
[ ]
Optional HTML report export
[ ]
More accessibility and terminal display improvements
🤝 Contributing
Suggestions and code contributions are welcome. Before submitting changes:
Keep the project privacy-first.
Do not add account enumeration, tracking, scraping, or private-data collection.
Keep dependencies documented in requirements.txt.
Test changes on Termux or Linux where possible.
Never include real personal data, API keys, or private reports in commits.
📄 License
No open-source license has been declared yet. Unless a license is added to this repository, all rights remain with the copyright holder. Do not assume the project is available for redistribution or modification.

WhatsApp OSINT Analyzer PRO · v3.0.0
Analyze responsibly. Respect privacy. Stay secure.