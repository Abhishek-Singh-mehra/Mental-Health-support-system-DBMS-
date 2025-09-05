# 🧠 Mental Health Support System

A DBMS-driven project designed to provide timely support for individuals facing stress, anxiety, and depression.  
The system integrates journaling, mood tracking, coping strategies, and anonymous counselor connections to create a safe and data-driven mental health support platform.

---

## 📌 Table of Contents
- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Proposed System](#proposed-system)
- [System Architecture](#system-architecture)
- [Database Design](#database-design)
- [Software & Hardware Requirements](#software--hardware-requirements)
- [Testing Strategies](#testing-strategies)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Conclusion](#conclusion)
- [Contributors](#contributors)
- [Acknowledgements](#acknowledgements)
- [References](#references)

## 🔹 Introduction
Mental health is a critical part of overall well-being, often overlooked due to stigma and lack of accessible resources.  
This project leverages technology and DBMS to:
- Track user moods and journals
- Detect emotional patterns
- Provide coping strategies
- Enable anonymous counseling with certified professionals

---

## ❗ Problem Statement
Students and professionals often face stress, anxiety, and depression silently.  
Traditional counseling is underutilized due to stigma and accessibility issues.  
A **DBMS-driven system** is needed to **store, analyze, and track** emotional data while providing proactive mental health support.

---

## 🎯 Objectives
- Develop a **DBMS-based application** for daily mood and journal entries.  
- Analyze emotional patterns to detect prolonged negativity.  
- Suggest coping strategies based on stored data.  
- Enable **anonymous connections** with counselors.  
- Track mental health progress over time.

---

## 🛠️ Proposed System
The system consists of:
1. **User Interaction** → Daily mood/journal input.  
2. **Database Layer** → Stores mood logs, strategies, and counselor data.  
3. **Analysis Engine** → Detects negative mood trends via SQL queries.  
4. **Recommendation Engine** → Suggests coping strategies.  
5. **Anonymous Counseling** → Secure chat/call with professionals.  
6. **Progress Tracking** → Generates reports for users.  

---

## 🏗️ System Architecture
**Data Flow Diagram (DFD):**
- **Level 0:** User → System → DB → Suggestions  
- **Level 1:** Input → Storage → Analysis → Recommendations → Counseling  
- **Level 2:** Journaling → Pattern Recognition → Strategy Retrieval → Counselor Connection → Reports  

---

## 🗄️ Database Design
**Entities & Tables:**
- **Users** (UserID, Name/AnonymousID, Age, Profession, Contact)  
- **MoodLogs** (EntryID, UserID, Date, MoodScore, Notes)  
- **Strategies** (StrategyID, Condition, Suggestion)  
- **Counselors** (CounselorID, Expertise, Availability)  
- **Sessions** (SessionID, UserID, CounselorID, Date, Feedback)  
- **ProgressReports** (ReportID, UserID, Duration, ImprovementIndex)  

**Relationships:**
- One-to-Many → User → MoodLogs  
- Many-to-Many → Users ↔ Counselors via Sessions  

---

## 💻 Software & Hardware Requirements

### Software
- **Frontend:** React.js / Angular / Mobile Interface  
- **Backend:** Python (Flask/Django) or Node.js  
- **Database:** MySQL / PostgreSQL  
- **IDE:** VS Code / PyCharm  
- **OS:** Windows/Linux  

### Hardware
- **Processor:** Intel i5 or above  
- **RAM:** 8 GB minimum  
- **Storage:** 500 GB (optional)  
- **Cloud Server (Optional):** AWS / Azure / Heroku  

### Security
- End-to-end encryption for communications  
- Role-based access control  
- Encrypted database storage  
- Anonymous unique IDs for users  

---

## 🧪 Testing Strategies
- **Unit Testing:** Journal entry, strategy retrieval  
- **Integration Testing:** DB interaction with UI  
- **Security Testing:** Encryption, anonymity validation  
- **User Acceptance Testing (UAT):** End-user usability  

---

## ⚠️ Limitations
- Dependent on user honesty in mood reporting  
- Not a replacement for clinical diagnosis  
- Requires internet connectivity  
- Limited language/cultural adaptability  

---

## 🚀 Future Enhancements
- AI/ML-based mood prediction (sentiment analysis)  
- Multi-language support  
- Integration with wearables for stress tracking  
- Gamification for engagement  

---

## ✅ Conclusion
The **Mental Health Support System** bridges the gap between traditional therapy and digital solutions by combining **journaling, pattern recognition, coping strategies, and counseling support** in one secure platform.

---

## 👥 Contributors
- Vijay Singh Bisht (2461007)  
- Siddhart Agarwal (2461006)  
- Komal Rauthan (2361277)  
- Abhishek Mehra (2361024)  

---

## 🙏 Acknowledgements
Special thanks to **Ms. Senam Pandey (Professor, CSE Dept.)**, for guidance and supervision.  

---

## 📚 References
1. WHO – *Mental Health: Strengthening Our Response*  
2. APA – *Stress in America Survey*  
3. Silberschatz, Korth & Sudarshan – *Database System Concepts*  
4. BMJ Mental Health Journal Articles on digital mental health  

---
