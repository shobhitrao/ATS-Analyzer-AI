# 🚀 ATS Analyzer AI

\<p align="center">
&#x20; \<strong>AI-Powered Resume Intelligence & ATS Optimization Platform\</strong>
\</p>

\<p align="center">   Analyze resumes, match job descriptions, identify missing skills, and improve your chances of passing Applicant Tracking Systems. \</p>

\<p align="center">   \<a href="[https://ats-analyzer-ai-1.onrender.com](https://ats-analyzer-ai-1.onrender.com)">     \<img src="[https://img.shields.io/badge/🌐\_LIVE_DEMO-Visit_Application-6C63FF?style=for-the-badge](https://img.shields.io/badge/🌐_LIVE_DEMO-Visit_Application-6C63FF?style=for-the-badge)" />   \</a>   \<a href="[https://github.com/shobhitrao/ATS-Analyzer-AI](https://github.com/shobhitrao/ATS-Analyzer-AI)">     \<img src="[https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge\&logo=github)" />   \</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge\&logo=flask\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge\&logo=sqlite\&logoColor=white)" /> \</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/NLP-spaCy-09A3D5?style=flat-square](https://img.shields.io/badge/NLP-spaCy-09A3D5?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=flat-square\&logo=scikitlearn\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/OCR-Tesseract-4285F4?style=flat-square](https://img.shields.io/badge/OCR-Tesseract-4285F4?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Deployment-Render-46E3B7?style=flat-square&logo=render&logoColor=black](https://img.shields.io/badge/Deployment-Render-46E3B7?style=flat-square\&logo=render\&logoColor=black)" />
\</p>

---

## 🌐 Live Demo

\<blockquote>
&#x20; \<strong>Try ATS Analyzer AI:\</strong>

[https://ats-analyzer-ai-1.onrender.com](https://ats-analyzer-ai-1.onrender.com)

Upload your resume, provide a Job Description, and discover how well your profile matches the opportunity.

\</blockquote>

---

## 📌 Project Overview

**ATS Analyzer AI** is an intelligent resume analysis platform that evaluates resumes against job descriptions using Natural Language Processing (NLP), machine learning techniques, and automated document processing.

The platform extracts important information from uploaded resumes, identifies technical skills, evaluates different resume sections, and calculates an ATS compatibility score.

It also provides actionable suggestions to help candidates improve their resumes and align them with specific job requirements.

### 🎯 Problem Statement

Many candidates apply for jobs without knowing whether their resumes properly match the job requirements.

Common problems include:

- Missing important technical skills.
- Poor resume structure and formatting.
- Weak project and experience descriptions.
- Lack of relevant keywords.
- Difficulty identifying gaps between a resume and a Job Description.

### 💡 Solution

ATS Analyzer AI automates resume evaluation and provides:

- Resume parsing and information extraction.
- ATS score calculation.
- Job Description matching.
- Matched and missing skill identification.
- Section-wise resume evaluation.
- AI-generated improvement suggestions.
- Downloadable PDF analysis reports.

---

## ✨ Key Features

### 📄 Resume Intelligence

- PDF Resume Upload
- Automated Resume Text Extraction
- OCR Support for Scanned PDFs
- Name, Email & Phone Extraction
- Experience Detection
- Project Detection
- Education Information Analysis
- NLP-Based Skill Extraction

### 📊 ATS Analysis

- Overall ATS Score
- Section-Wise ATS Scores
- Resume Structure Evaluation
- Contact Information Validation
- Resume Completeness Analysis
- Visual ATS Score Meter

### 🎯 Job Description Matching

- Job Description Input
- JD Match Score
- Matched Skills Identification
- Missing Skills Detection
- Resume Compatibility Analysis
- Skill Gap Identification

### 🤖 AI-Powered Suggestions

- Smart Resume Improvement Suggestions
- Missing Keyword Recommendations
- Resume Optimization Guidance
- AI-Generated Summary

### 📑 Report Management

- PDF Report Generation
- Downloadable Analysis Reports
- Saved Reports / History
- Previous Report Management
- Delete Reports

### 🔐 User Authentication

- User Registration
- Login & Logout
- Forgot Password
- OTP Verification
- Password Reset
- Change Password
- User-Specific Report History

### 🖥️ User Experience

- Responsive Dashboard
- Interactive Score Visualization
- Clean User Interface
- Resume Analysis Workflow
- Mobile-Friendly Layout

---

## 🏗️ System Architecture

```text
                 ┌────────────────────────┐
                 │        USER            │
                 │   Upload Resume PDF    │
                 │   Enter Job Description│
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │     FRONTEND LAYER     │
                 │                        │
                 │ HTML + CSS + JavaScript│
                 │       Jinja2           │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │     FLASK BACKEND      │
                 │                        │
                 │ Authentication         │
                 │ Resume Processing      │
                 │ Analysis Coordination  │
                 │ Report Management      │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │   RESUME PARSER        │
                 │                        │
                 │ pdfplumber             │
                 │ PyPDF2                 │
                 │ Tesseract OCR          │
                 │ pdf2image              │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │    NLP & ANALYSIS      │
                 │                        │
                 │ spaCy                  │
                 │ Scikit-learn           │
                 │ Skill Extraction       │
                 │ JD Matching            │
                 │ ATS Score Calculation  │
                 └───────────┬────────────┘
                             │
                 ┌───────────┴────────────┐
                 ▼                        ▼
       ┌──────────────────┐     ┌──────────────────┐
       │   PDF REPORT     │     │   DATABASE       │
       │                  │     │                  │
       │ Analysis Results │     │ SQLite           │
       │ ATS Score        │     │ User Accounts    │
       │ Suggestions      │     │ Saved Reports    │
       └──────────────────┘     └──────────────────┘
```

---

## 🔄 How It Works

The application follows a structured resume analysis pipeline.

| Step | Process         | Description                                             |
| ---- | --------------- | ------------------------------------------------------- |
| 01   | Upload Resume   | User uploads a PDF resume.                              |
| 02   | Text Extraction | Extracts text using PDF parsing tools.                  |
| 03   | OCR Processing  | Uses OCR when scanned PDFs require it.                  |
| 04   | Resume Parsing  | Identifies skills, education, experience, and projects. |
| 05   | JD Analysis     | Processes the provided Job Description.                 |
| 06   | Skill Matching  | Compares resume skills against job requirements.        |
| 07   | ATS Evaluation  | Calculates overall and section-wise scores.             |
| 08   | Recommendations | Generates improvement suggestions.                      |
| 09   | PDF Report      | Generates a downloadable analysis report.               |

---

## 📊 ATS Scoring Engine

ATS Analyzer AI evaluates resumes using multiple dimensions to provide a structured overview of resume quality and job compatibility.

| Section          | Evaluation Criteria                          |
| ---------------- | -------------------------------------------- |
| Technical Skills | Technical skills detected in the resume      |
| Experience       | Work experience and internships              |
| Projects         | Practical projects and development work      |
| Education        | Academic qualifications and details          |
| Format           | Resume structure and completeness            |
| Contact          | Email, phone, and contact information        |
| JD Match         | Alignment between resume and Job Description |

### 📈 Score Visualization

The final ATS score is displayed through a visual score meter, accompanied by individual section scores.

**Analysis Output:**

- Overall ATS Score
- Section-Wise Performance
- Resume Strengths
- Missing Skills
- Improvement Suggestions

*Note: The ATS score is an application-generated evaluation, not an official score from any particular employer's ATS software.*

---

## 🔍 Job Description Matching

One of the key capabilities is comparing a candidate's resume with a specific job opportunity.

The system analyzes the Job Description and compares its requirements against the extracted resume information.

### Example Analysis

| Metric          | Result                       |
| --------------- | ---------------------------- |
| Job Description | Python Developer             |
| Matched Skills  | Python, Flask, SQL           |
| Missing Skills  | Docker, AWS                  |
| JD Match        | Application-calculated score |

### Matching Workflow

```text
       Job Description
              │
              ▼
       JD Skill Extraction
              │
              ▼
        Skill Comparison
              ▲
              │
       Resume Skill Extraction
              ▲
              │
         Resume PDF
              │
              ▼
       Matching Results
              │
       ┌──────┴──────┐
       ▼             ▼
  Matched Skills  Missing Skills
```

---

## 🧠 Resume Parsing & NLP

The platform uses NLP and document processing technologies to convert unstructured resume content into useful information.

### Supported Technologies

| Technology   | Purpose                            |
| ------------ | ---------------------------------- |
| spaCy        | NLP and text processing            |
| Scikit-learn | Machine learning and text analysis |
| pdfplumber   | PDF text extraction                |
| PyPDF2       | PDF processing                     |
| pytesseract  | Optical Character Recognition      |
| pdf2image    | PDF-to-image conversion            |

### OCR Fallback

For scanned PDF documents where normal text extraction is insufficient, OCR can be used to extract readable text from document images.

```text
       Resume PDF
            │
            ▼
    Normal Text Extraction
            │
       ┌────┴────┐
       ▼         ▼
    Success    Insufficient
       │         │
       ▼         ▼
   Extracted    OCR
      Text    Processing
       │         │
       └────┬────┘
            ▼
       Resume Text
            │
            ▼
       NLP Analysis
```

---

## 📑 PDF Report Generation

After resume evaluation, users can generate a downloadable PDF report containing their analysis results.

### Report Includes

- Overall ATS Score
- Section-Wise Scores
- Job Description Match
- Matched Skills
- Missing Skills
- Resume Analysis
- Improvement Suggestions

Users can save reports and access previous analyses through the History section.

---

## 🔐 Authentication & User Management

The application provides an account-based authentication system.

| Feature          | Description                          |
| ---------------- | ------------------------------------ |
| Signup           | Create a new user account            |
| Login            | Authenticate existing users          |
| Logout           | End the active session               |
| Forgot Password  | Initiate password recovery           |
| OTP Verification | Verify the password recovery request |
| Reset Password   | Set a new password                   |
| Change Password  | Update the existing password         |
| Report History   | Access saved user reports            |

User reports are associated with the logged-in account.

---

## 🛠️ Technology Stack

### Backend

- Python
- Flask
- SQLAlchemy

### Frontend

- HTML5
- CSS3
- JavaScript
- Jinja2

### NLP & Machine Learning

- spaCy
- Scikit-learn
- NLP-Based Skill Extraction

### PDF Processing & OCR

- pdfplumber
- PyPDF2
- pytesseract
- pdf2image

### Database

- SQLite

### Development & Deployment

- Git
- GitHub
- Visual Studio Code
- Render

---

## 📸 Application Screenshots

Add actual application screenshots in a `screenshots/` directory and update the image paths below.

### 01. Resume Analysis Dashboard



### 02. ATS Score & Section Analysis



### 03. Job Description Matching



### 04. Saved Reports & History



---

## ⚙️ Installation & Setup

Follow these steps to run ATS Analyzer AI locally.

### Prerequisites

Make sure you have installed:

- Python 3.x
- Git
- pip
- Tesseract OCR
- Poppler (for PDF-to-image conversion)

### 1. Clone Repository

```bash
git clone https://github.com/shobhitrao/ATS-Analyzer-AI.git
```

### 2. Navigate to Project

```bash
cd ATS-Analyzer-AI
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file if the application uses environment-based configuration.

Add the required configuration according to your project setup.

### 7. Run Application

```bash
python app.py
```

### 8. Open in Browser

```text
http://127.0.0.1:5000
```

---

## 🚀 Deployment

The application is deployed using **Render**.

**Live Application:** [https://ats-analyzer-ai-1.onrender.com](https://ats-analyzer-ai-1.onrender.com)

---

## 🔮 Future Enhancements

Potential improvements for future development:

- [ ] DOCX Resume Support
- [ ] Advanced Semantic Job Matching
- [ ] Resume Template Recommendations
- [ ] Multiple Resume Comparison
- [ ] LinkedIn Profile Analysis
- [ ] Resume Keyword Optimization
- [ ] Industry-Specific ATS Evaluation
- [ ] Advanced Analytics Dashboard
- [ ] AI-Based Resume Rewriting
- [ ] Multi-Job Compatibility Analysis

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a Pull Request.

---

## 📄 License

Refer to the repository's LICENSE file for licensing information.

---

\<p align="center">
&#x20; \<strong>🚀 ATS Analyzer AI\</strong>
&#x20; \<br/>
&#x20; \<sub>Build Better Resumes. Discover Skill Gaps. Prepare for Opportunities.\</sub>
&#x20; \<br/>\<br/>
&#x20; Made with ❤️ using Python, Flask & NLP.
\</p>
