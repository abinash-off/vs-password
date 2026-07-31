# 🔐 VS Password

A Python-based password strength checker and password utility designed to evaluate password security based on commonly accepted cybersecurity best practices. This project helps users create stronger passwords by analyzing their complexity and identifying weak patterns.

---

## 📌 Features

- Check password strength
- Detect weak passwords
- Validate password length
- Check uppercase and lowercase characters
- Check numeric digits
- Check special characters
- Simple command-line interface
- Fast and beginner-friendly

---

## 🛠️ Technologies Used

- Python 3
- Regular Expressions (Regex)
- String Processing

---

## 📂 Project Structure

```
vs-password/
│
├── password_checker.py      # Main application
├── requirements.txt         # Dependencies (if required)
├── README.md
└── screenshots/             # Output screenshots (optional)
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/abinash-off/vs-password.git
```

Navigate into the project

```bash
cd vs-password
```

Install dependencies (if any)

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the application

```bash
python password_checker.py
```

Example

```text
Enter Password:
MyPassword@123

Password Strength: Strong ✅

Length          ✔
Uppercase       ✔
Lowercase       ✔
Numbers         ✔
Special Symbols ✔
```

---

## 🔍 Password Evaluation Criteria

The password is evaluated based on:

- Minimum length (8+ characters)
- Uppercase letters
- Lowercase letters
- Numeric digits
- Special characters
- Overall complexity

---

## 📊 Example Results

### Weak Password

```text
Password: hello

Strength: Weak ❌

Suggestions:
- Increase password length
- Add uppercase letters
- Include numbers
- Add special characters
```

### Strong Password

```text
Password: Cyber@2026!

Strength: Strong ✅
```

---

## 🎯 Learning Objectives

This project demonstrates:

- Python Programming
- Regular Expressions (Regex)
- Input Validation
- Password Security Principles
- Cybersecurity Best Practices

---

## 🔮 Future Improvements

- Password entropy calculation
- Password breach checking (Have I Been Pwned API)
- Password generator
- Password history analysis
- GUI version using Tkinter
- Web version using Flask
- Export password reports

---

## ⚠️ Disclaimer

This project is intended for **educational purposes only**.

Do not store or transmit users' passwords. Always follow secure password handling practices.

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 👨‍💻 Author

**Abinash**

- GitHub: https://github.com/abinash-off
- LinkedIn: *(Add your LinkedIn profile here)*

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
