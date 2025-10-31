🧠 AI Resume Analyzer

An AI-powered Resume Analyzer web application built using Python, Streamlit, and Natural Language Processing (NLP).
It analyzes resumes, extracts key information, and evaluates them against job descriptions or skill sets — helping recruiters and job seekers identify strengths and areas of improvement.

🚀 Features

🧾 Resume Upload: Upload resumes in PDF format.

🧠 AI-Powered Analysis: Uses NLP to extract and analyze key skills, experience, and education.

📊 Score Calculation: Automatically evaluates resumes based on required job skills.

💡 Skill Gap Insights: Highlights missing or weak skill areas.

🗄️ Database Integration: Stores analyzed data in MySQL for future reference.

🌐 Streamlit Web App: Interactive user interface accessible through a browser.

🛠️ Technologies Used
Category	Tools / Libraries
Frontend	Streamlit
Backend	Python
Database	MySQL
Libraries	NLTK, PyMySQL, Pandas, Scikit-learn
Environment	Virtualenv (venvapp)
⚙️ Installation & Setup
Step 1: Clone the Repository
git clone https://github.com/<your-username>/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer/App

Step 2: Create and Activate Virtual Environment
python -m venv venvapp
venvapp\Scripts\activate

Step 3: Install Required Packages
pip install -r requirements.txt

Step 4: Setup MySQL Database

Start your MySQL Server.

Open MySQL Shell:

mysqlsh --sql -u root -p


Create the database:

CREATE DATABASE ai_resume_data;


Update the connection details in App.py:

connection = pymysql.connect(
    host='localhost',
    user='root',
    password='root',
    database='ai_resume_data'
)

Step 5: Run the Streamlit App
streamlit run App.py

🧩 Folder Structure
AI-Resume-Analyzer/
│
├── App/
│   ├── App.py              # Main Streamlit Application
│   ├── resume_parser.py    # (if separate NLP logic used)
│   ├── requirements.txt    # Dependencies
│   ├── assets/             # Images or icons
│   └── database/           # SQL scripts or setup files
│
└── README.md

🧠 How It Works

User uploads a PDF resume.

The system extracts text using NLP.

The text is analyzed for skills, education, experience, etc.

It compares extracted skills with a predefined job description.

Finally, it displays a score and suggestions for improvement.

📸 Sample Output

Resume Score: 85/100

Missing Skills: TensorFlow, Power BI

Strengths: Python, Data Analysis, Communication

💡 Future Improvements

Integration with OpenAI API for advanced resume insights.

Add ATS (Applicant Tracking System) score prediction.

Support for multiple file formats (DOCX, TXT).

Admin dashboard for bulk resume analysis.

👨‍💻 Developed By

Ajay Kumar Nani
B.Tech Student | Web Developer & ML Enthusiast