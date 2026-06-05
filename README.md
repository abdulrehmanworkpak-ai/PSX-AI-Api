# PSX-AI-Api 🇵🇰

Pakistan Stock Exchange (PSX) API - Improved & Secure Version

## Improvements Over Original
- Removed hardcoded credentials
- Using .env file for secrets
- Better error handling

## Setup

1. Clone the repo
2. Install dependencies:
   pip install -r requirements.txt
   pip install python-dotenv
3. Create .env file:
   SECRET_KEY=your_secret_key
   USERNAME=your_username
   PASSWORD=your_password
4. Run:
   python main.py

## Endpoints
- GET /volume - Total market volume
- GET /status - Market status
- GET /sectors - All sectors
- GET /allindices - All indices
- POST /{company}/getalldata - Company data