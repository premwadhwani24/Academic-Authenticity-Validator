# 🎓 Academic Authenticity Validator
Where Academic Integrity Meets Blockchain
A comprehensive blockchain-based system for verifying and managing academic credentials with AI-powered forgery detection and government integration.

`Python` `Flask` `Blockchain` `HTML` `CSS` `JavaScript` `Tesseract-OCR`

## ✨ Features
### 🔐 Core Features
| Feature | Description |
| :--- | :--- |
| **Blockchain Integration** | Real SHA-256 proof-of-work blockchain for immutable record-keeping |
| **Certificate Generation** | Support for 8 professional academic and government certificate types |
| **Verification System** | Instant verification via unique alphanumeric codes tied to blockchain records |
| **Institution Database** | Built-in support for 45+ higher education institutions in Tamil Nadu |
| **Manual Mining** | Full interactive control over the blockchain mining process |

### 🤖 Advanced AI & Security
| Feature | Description |
| :--- | :--- |
| **OCR & Forensics** | Automated Tesseract OCR analysis to extract text from physical documents |
| **ML Forgery Detection** | AI-powered fraud detection to identify tampered or fake certificates |
| **PKI Digital Signing** | Government-compliant digital signatures and cryptographic verification |
| **DigiLocker Integration** | Demo mode supporting National Academic Depository (NAD) workflows |
| **Email Notifications** | Automated status alerts and delivery of generated credentials |
| **Analytics Dashboard** | Real-time monitoring and processing statistics for administrative overview |

### 📜 Supported Certificates
| Feature | Description |
| :--- | :--- |
| **Educational Certificates** | SSLC (10th), HSC First Year (11th), HSC Second Year (12th), First Graduate, Transfer Certificate |
| **Government/Identity** | Income Certificate, Community Certificate, Nativity Certificate |

## 🏗️ Tech Stack
```text
Academic-Authenticity-Validator/
├── academic_app.py          # Main Flask application and API routing
├── enhanced_blockchain.py   # Core SHA-256 blockchain implementation
├── certificate_database.py  # JSON-based local database management
├── certificate_generator.py # PDF/HTML generation of digital credentials
├── ml_forensics_engine.py   # Machine learning based forgery detection
├── ocr_forensics.py         # Optical Character Recognition logic
├── pki_digital_signing.py   # Public Key Infrastructure and signing
├── digilocker_integration.py# NAD and DigiLocker mock integration
├── analytics_engine.py      # System analytics and statistics
├── templates/               # HTML templates for UI components
└── static/                  # CSS styles, JS scripts, and images
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Tesseract OCR (installed locally on your machine)

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/Academic-Authenticity-Validator.git
cd Academic-Authenticity-Validator
```

### 2. Application Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Start the server
python academic_app.py
```
App runs at `http://localhost:5123`

## 📡 API Reference
### Main Endpoints
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/issue-credential` | Issue a new credential to the blockchain |
| `POST` | `/api/verify-certificate` | Verify a certificate's authenticity |
| `GET` | `/api/blockchain-explorer` | Fetch current blockchain state and blocks |
| `POST` | `/api/mine-block` | Mine pending transactions into a new block |
| `POST` | `/api/generate-*-certificate` | Generate specific certificate formats |
| `GET` | `/api/certificate-stats` | Retrieve system usage statistics |

## 🚢 Deployment
| Component | Platform |
| :--- | :--- |
| **Backend** | Flask Server |
| **Database** | Local JSON (Extendable) |
| **Frontend** | HTML5 / Jinja2 Templates |

## 🤝 Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

Made with ❤️ by Prem Wadhwani
