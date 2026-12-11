README
 · MD
MLT Medical AI Assistant

An AI-powered study assistant for Medical Laboratory Technology (MLT) students. It explains laboratory tests in simple language, creates MCQs and viva questions, prepares revision notes and gives educational explanations of laboratory report values.

Live demo: https://mlt-assistant.streamlit.app
Developer: Zeeshan Ali, Medical Laboratory Technology student and AI enthusiast

Educational use only. This is not a medical device and does not provide diagnosis or treatment advice.

Why this project

MLT students often need quick, clear explanations while revising. This project combines laboratory science knowledge with large-language-model technology to give focused, student-friendly answers, while keeping strict medical-safety boundaries.

Features
Subject-focused AI tutor: hematology, microbiology, clinical chemistry, serology, histopathology, molecular diagnostics, quality control and more.
Exam practice: MCQs with the correct answer and a short reason, viva questions and revision notes.
Laboratory result explainer: educational interpretation that relies on the reference interval printed on the user's own report.
Safety by design: no diagnosis, no prescriptions, emergency-warning guidance and reminders not to share personal identifiers.
Conversation history: a recent-chats list to continue earlier study sessions.
Multilingual replies: answers in the language the learner uses (English, Urdu, Roman Urdu).
Reliable responses: automatic fallback between several language models.
Optional modules (in the code, switched off on the public demo)

Set REQUIRE_LOGIN = "true" in Streamlit secrets to enable them:

Account system with scrypt password hashing, signed session tokens, login lockout after repeated failures
Daily usage quotas for free members and paid-member access
Admin dashboard (members, paid access, feedback) and a payment-approval workflow
Chat history stored per user in Supabase (PostgreSQL)
Tech stack
Area	Technology
Language	Python
Web app	Streamlit with a custom CSS design system
AI inference	Groq API (open-weight models), optional OpenAI API
Database (optional)	Supabase / PostgreSQL via REST
Hosting	Streamlit Community Cloud
Run it locally
bash
git clone <your-repository-url>
cd <your-repository-folder>
pip install -r requirements.txt

Create .streamlit/secrets.toml:

toml
GROQ_API_KEY = "your-groq-key"

Then start the app:

bash
streamlit run app.py
Optional settings (Streamlit secrets)
Key	Purpose
REQUIRE_LOGIN	"true" switches on sign-in, quotas and admin features
SUPABASE_URL, SUPABASE_SERVICE_KEY	Database for accounts, chats and payments
FREE_DAILY_LIMIT	Free questions per day (with login on)
ADMIN_EMAILS	Comma-separated admin accounts
OPENAI_API_KEY	Enables OpenAI for paid members
LINKEDIN_URL, GITHUB_URL, CONTACT_EMAIL	Contact buttons on the About page
Responsible AI

The assistant is instructed to stay within education: it does not diagnose, prescribe or claim certainty, it directs users to qualified clinicians and emergency care when appropriate, and it avoids inventing references or laboratory ranges. The interface repeats these limits wherever medical content appears.

Roadmap
Saved study notes and exportable MCQ sets
Subject-wise practice modes with progress tracking
Source-grounded answers from curated MLT material
Automatic online payments through a payment gateway
Author

Zeeshan Ali: (https://www.linkedin.com/in/zeeshan-ali-67a7242b6/), zee596923@gmail.com.
