# 🔐 CodeAlpha SQL Injection Detection & Prevention System

## 📌 Project Overview
This project is developed as part of the **CodeAlpha Cloud Computing Internship (Task 2)**.
The main objective is to design a secure system that detects and prevents SQL Injection attacks while protecting user data using encryption techniques.

## 🎯 Objectives
* Detect SQL Injection attacks in user input
* Prevent unauthorized database access
* Secure user credentials using AES-256 encryption
* Implement a double-layer security mechanism
* Ensure safe and reliable user authentication

## 🛠️ Technologies Used
* Python 🐍
* SQLite 🗄️
* Cryptography (Fernet - AES-256) 🔐
* Regular Expressions (Regex) 🔍
* Google Colab 💻

## ⚙️ System Workflow
1. User registers with username and password
2. Password is encrypted using AES-256
3. User attempts login
4. System checks for:

   * SQL Injection patterns
   * Correct credentials
5. Access is granted or denied based on validation

## 🔒 Security Features
* ✅ SQL Injection Detection using Regex
* ✅ Encrypted Password Storage (AES-256)
* ✅ Input Validation Mechanism
* ✅ Double-layer Security:

  * Injection Detection
  * Password Verification
* ✅ Protection against unauthorized access

## 📊 Output Demonstration
### ✔️ Successful Registration

```
✅ User Registered Successfully
```

### ✔️ Successful Login

```
✅ Login Successful
```

### ❌ Incorrect Password

```
❌ Incorrect Password (Attempt 1/3)
```

### 🚫 SQL Injection Attempt

```
🚨 ALERT: SQL Injection Attempt Detected!
⚠️ SQL Injection Attempt Blocked!
```

### ⛔ Account Lock (after multiple attempts)

```
⛔ Account Locked due to multiple failed attempts!
```

## ✅ Results
* Successfully detected SQL Injection attempts
* Secured user credentials using encryption
* Prevented unauthorized database access
* Demonstrated strong authentication system

## 📌 Conclusion
This project demonstrates how basic security mechanisms like SQL Injection detection and encryption can significantly improve the safety of cloud-based systems. It ensures data integrity, confidentiality, and secure access control.

## 🔗 Internship Details
* Internship: CodeAlpha Cloud Computing
* Task: Detecting Data Leaks Using SQL Injection
* Mode: Virtual Internship

## 🙌 Acknowledgment
I would like to thank **CodeAlpha** for providing this opportunity to work on real-world cloud security concepts and enhance my practical skills.

---
