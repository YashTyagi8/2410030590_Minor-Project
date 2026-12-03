
# 🎓 CampusCare

### Smart Online University Complaint Management System Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

> Your voice matters. We make it heard.

## 🌐 Live Website

[![Visit Website](https://img.shields.io/badge/Visit-CampusCare-2563EB?style=for-the-badge)](http://127.0.0.1:5000/)

## 📖 About the Project

CampusCare is a web-based university complaint management system that uses machine learning to automatically categorize student complaints.

The platform allows students to submit campus-related issues, track complaint status and access their complaint history. Administrators can review submitted complaints, update their progress and monitor category-wise statistics.

The system integrates natural language processing, supervised machine learning, web development and database management into a single application.

## ✨ Key Features

- Student registration and login
- Online complaint submission
- Automatic ML-based complaint classification
- Student complaint history
- Complaint status tracking
- Administrator dashboard
- Category-wise complaint statistics
- Persistent SQLite database storage
- Password hashing and session-based authentication

## 🧠 Machine Learning Implementation

CampusCare uses supervised machine learning to predict complaint categories from textual descriptions.

| Component | Implementation |
|---|---|
| Learning Type | Supervised Learning |
| Feature Extraction | TF-IDF |
| Classification Algorithm | Multinomial Naive Bayes |
| ML Library | Scikit-learn |
| Training Samples | 400 |
| Total Categories | 8 |
| Samples per Category | 50 |
| Model Storage | Joblib |

### Complaint Categories

| Category | Training Samples |
|---|---:|
| Academics | 50 |
| Infrastructure | 50 |
| Hostel | 50 |
| Transport | 50 |
| IT Services | 50 |
| Administration | 50 |
| Canteen | 50 |
| Library | 50 |
| **Total** | **400** |

The dataset consists of manually prepared, labelled complaint examples based on common university-related issues.

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[Student Registration / Login] --> B[Submit Complaint]
    B --> C[Flask Backend]
    C --> D[TF-IDF Vectorization]
    D --> E[Multinomial Naive Bayes]
    E --> F[Predicted Complaint Category]
    F --> G[(SQLite Database)]
    G --> H[Admin Dashboard]
    H --> I[Update Complaint Status]
    I --> G
    G --> J[Student Status Tracking]
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend and machine learning |
| Flask | Web application framework |
| HTML | Website structure |
| CSS | User interface design |
| SQLite | Database management |
| Scikit-learn | Model training and prediction |
| TF-IDF | Text feature extraction |
| Naive Bayes | Complaint classification |
| Joblib | Model serialization |
| Werkzeug | Password hashing |
| VS Code | Development environment |

## 📂 Project Structure

```text
university_complaint_system/
│
├── app.py
├── train_model.py
├── complaints_dataset.csv
├── complaint_model.joblib
├── complaints.db
├── requirements.txt
├── README.md
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── login.html
│   ├── register.html
│   ├── student_dashboard.html
│   ├── submit.html
│   └── admin_dashboard.html
│
└── static/
    └── style.css
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_LINK
cd university_complaint_system
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment on Windows

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Train the machine learning model

```bash
python train_model.py
```

### 6. Run the application

```bash
python app.py
```

### 7. Open the application

Visit http://127.0.0.1:5000 in your browser.

## 🗄️ Database Implementation

The application uses SQLite to maintain two main tables:

- **Users:** Stores student information, email addresses, password hashes and user roles.
- **Complaints:** Stores complaint titles, descriptions, predicted categories, student IDs, timestamps and complaint statuses.

A student can submit multiple complaints, and the records remain stored after restarting the application.

## 📸 Application Screenshots

### Homepage

![Homepage](screenshots/homepage.png)

### Student Login

![Login](screenshots/login.png)

### Complaint Submission

![Complaint Submission](screenshots/submit.png)

### Student Dashboard

![Student Dashboard](screenshots/student-dashboard.png)

### Administrator Dashboard

![Admin Dashboard](screenshots/admin-dashboard.png)

### Complaint Analytics

![Analytics](screenshots/analytics.png)

## 📊 Results and Observations

The application was functionally tested using different university-related complaints.

The initial training dataset was expanded from 80 to 400 labelled examples to improve coverage of different complaint descriptions.

During the recorded demonstration:

| Parameter | Observed Result |
|---|---:|
| Total Complaints | 10 |
| Pending | 8 |
| In Progress | 0 |
| Resolved | 2 |

The system successfully classified several complaints related to academics, transport, canteen, hostel and IT services.

Independent quantitative model accuracy evaluation remains future work.

## 🔮 Future Scope

- Larger and more diverse training datasets
- Quantitative model performance evaluation
- Automatic department assignment
- Email notifications
- Complaint category correction
- Mobile application integration
- Secure cloud deployment

## 📄 Research and Documentation

A research manuscript and detailed minor project report have been prepared covering the system architecture, machine learning methodology, implementation and observed results.

## 👨‍💻 Developer

**Yash Tyagi**

- B.Tech – Computer Science and Engineering
- IILM University, Greater Noida
- Minor Project
- Academic Session: 2026–27

---

<p align="center">
  <b>CampusCare — Smarter Complaints. Better Campus.</b>
</p>
