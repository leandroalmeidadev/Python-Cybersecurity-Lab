# Python Cybersecurity Lab

**Educational Malware Simulation with Python: Ransomware and Keylogger Analysis**

Ransomware Simulation · Keylogger Simulation · Encryption · Decryption · Malware Detection · Security Prevention

> **Disclaimer:** This project is intended strictly for educational purposes and controlled testing. All experiments were performed using test files in a controlled environment. Do not use these scripts on devices or data without explicit authorization.

---

## Project Objectives

- Understand the basic behavior of ransomware.
- Demonstrate file encryption and recovery using Python.
- Understand how keylogging can capture keyboard input.
- Explore email communication using captured test data.
- Identify security risks and discuss prevention and detection techniques.

## Technologies

- Python
- Cryptography (Fernet)
- Pynput
- SMTP
- Linux
- Visual Studio Code

## Project Structure

```text
Python-Malware-Simulation-Lab/
│
├── ransomware/
│   ├── ransomware.py
│   ├── descriptografar.py
│   └── teste_files/
│
├── keylogger/
│   ├── keylogger_email.pyw
│   ├── keylogger.pyw
│   |── test_files/
│
├── defense/
│   ├── prevention.md
│   └── detection.md
│
├── images/
│
├── README.md
├── requirements.txt
```

---

## 1. Ransomware Simulation

The ransomware experiment demonstrates how files can be encrypted using the Fernet implementation from the `cryptography` library.

### Features

- Symmetric key generation.
- Reading files from a dedicated test directory.
- Encryption of test file contents.
- Creation of a simulated ransom note.
- Recovery of original files using the corresponding key.

### Evidence

**Original Test Files**

![Original confidential file](images/ransomware-original-files1.png)

![Original passwords file](images/ransomware-original-files2.png)

**Encryption Process**

![Ransomware execution](images/ransomware-encryption.png)

![Encrypted confidential file](images/ransomware-encryption1.png)

![Encrypted passwords file](images/ransomware-encryption2.png)

**File Recovery**

![Decryption execution](images/ransomware-descryption.png)

![Restored test file](images/ransomware-descryption1.png)

---

## 2. Keylogger Simulation

The keylogger experiment demonstrates how keyboard events can be captured in a controlled test environment.

### Features

- Keyboard event monitoring using `pynput`.
- Recording test input.
- Handling special keys such as Enter and Space.
- Exploring email communication using Python's SMTP library.

### Evidence

**Controlled Keyboard Input**

![Keylogger test input](images/keylogger-files.png)

**Email Integration Test**

![Keylogger email test](images/email-integration-test.png)

---

## 3. Security Considerations

The experiments demonstrate risks associated with malicious software:

- Unauthorized access to sensitive information.
- Loss of access to files through encryption.
- Exposure of credentials and personal data.
- Transmission of captured information to external destinations.

### Defensive Documentation

- [Malware Prevention](defense/prevention.md)
- [Malware Detection](defense/detection.md)

---

## Author

**Leandro Almeida**

- GitHub: [@leandroalmeidadev](https://github.com/leandroalmeidadev)
- LinkedIn: [Leandro Almeida](https://www.linkedin.com/in/leandroalmeidajr/)

## Disclaimer

This repository is an educational cybersecurity project.

All experiments are intended for controlled laboratory use only. No unauthorized systems, accounts, or personal data should be targeted.

The scripts are not production-ready security tools.
