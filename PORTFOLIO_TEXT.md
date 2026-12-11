Portfolio text for your CV, LinkedIn and interviews

Fill in the [brackets] with real facts only. Remove any line that is not true for you.

1. CV: Projects section

MLT Medical AI Assistant | Python, Streamlit, LLM APIs (Groq/OpenAI), Supabase | mlt-assistant.streamlit.app

Designed and deployed an AI study assistant for Medical Laboratory Technology students that explains lab tests, generates MCQs and viva questions, and gives educational explanations of report values.
Wrote a structured system prompt defining subject scope, answer style and medical-safety rules (no diagnosis or prescriptions, emergency guidance, personal-data reminders).
Built a responsive web interface with a custom design system, conversation history and a laboratory result explainer.
Implemented reliability features: automatic fallback between language models and visible error handling.
Developed an optional account module: scrypt password hashing, signed session tokens, login lockout, daily usage quotas, admin dashboard and payment-approval workflow on Supabase (PostgreSQL).
[Optional, only if true] Shared with [number] MLT students; collected feedback with thumbs-up/down ratings.
2. CV: shorter version (2 lines)

Built and deployed MLT Medical AI Assistant, a Streamlit web app using large language models to support MLT students with test explanations, MCQs and revision notes, with built-in medical-safety guardrails.

3. LinkedIn: project description

I built MLT Medical AI Assistant, a free web app that helps Medical Laboratory Technology students study. It explains tests such as CBC and Gram staining in simple language, creates MCQs and viva questions, and gives educational explanations of laboratory results.

As an MLT student, I wanted to combine laboratory science with AI. I designed the safety rules myself: the assistant does not diagnose or prescribe and points users to qualified professionals.

Tech: Python, Streamlit, Groq/OpenAI APIs, prompt engineering, Supabase. Try it: https://mlt-assistant.streamlit.app

4. LinkedIn: "About" line to add

Medical Laboratory Technology student building AI tools for healthcare education.

5. 30-second interview answer

"I'm an MLT student, and I noticed that students need quick, clear explanations while revising. So I built a web app that uses language models to explain lab tests, create MCQs and viva questions, and explain report values for educational use. I wrote the safety rules into the system prompt so it never diagnoses or prescribes. I also built an optional account system with password hashing, usage limits and an admin dashboard. It shows how I can combine my laboratory background with software and AI."

6. Questions you may be asked, and honest answers
How do you stop wrong medical answers? The assistant is limited to education, tells users to rely on the reference interval printed on their own report, does not invent references or ranges, and advises clinician review. It can still make mistakes, so it is not for clinical decisions.
Why Streamlit? It lets one developer build and deploy a working web app quickly in Python.
What would you improve? Answers grounded in curated MLT sources, saved study notes, progress tracking and automatic online payments.
What did you learn? Prompt design, API integration, authentication basics, database design and deploying a real app for real users.
7. Before you use this for applications
Add your LinkedIn, GitHub and email in Streamlit Secrets (LINKEDIN_URL, GITHUB_URL, CONTACT_EMAIL) so they appear on the About page.
Put the code in a public GitHub repository, with README.md and requirements.txt in the main folder, and never commit your API keys.
Keep screenshots of the app and the Admin Dashboard (hide any real member emails) for your portfolio.
Do not claim numbers you cannot show, such as user counts or accuracy.
