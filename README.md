# KeyAttack 🎯

> A real-time keylogger built in Python that captures keystrokes and delivers them to your inbox.

**Author:** Zahra Aabidha  
**GitHub:** [Zahraaabidha](https://github.com/Zahraaabidha)  
**Language:** Python  
**Purpose:** Educational / Cybersecurity Learning

---

## What is KeyAttack?

KeyAttack is a Python-based keylogger tool built for educational purposes. It captures every keystroke made on the keyboard in real time and automatically sends the captured data to a specified Gmail address once a character limit is reached. This project demonstrates how keyloggers work at a fundamental level and is intended for cybersecurity students and enthusiasts.

---

## Features

- Real-time keystroke capture using `pynput`
- Automatically emails captured keystrokes every 300 characters
- Hidden password input using `stdiomask`
- Flushes and sends remaining buffer on ESC press
- Clean ASCII art banner and loading animation on startup

---

## Requirements

- Python 3.x
- A Gmail account with an App Password set up

Install dependencies:

```bash
pip install pynput stdiomask
```

---

## Gmail App Password Setup

This tool uses Gmail SMTP to send logs. You must use a **Gmail App Password** — not your real Gmail password.

1. Go to [myaccount.google.com/security](https://myaccount.google.com/security)
2. Enable **2-Step Verification**
3. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
4. Create a new app password and copy the 16-character code
5. Use that code as the password when running KeyAttack

---

## How to Run

```bash
python keylogger.py
```

You will be prompted for:
- Your Gmail address
- Your Gmail App Password

Once running, all keystrokes are captured. Every 300 characters, they are emailed to your address. Press **ESC** to stop and send any remaining captured data.

---

## Project Structure

```
KeyAttack/
├── keylogger.py       # Main keylogger script
├── logo.txt           # ASCII logo (reference)
├── anim.txt           # Animation reference
└── README.md          # Project documentation
```

---

## Disclaimer

This tool is built **strictly for educational purposes**. Only use it on your own machine with your own consent. Unauthorized use of keyloggers is illegal and unethical. The author takes no responsibility for misuse.

---

## License

See [LICENSE](LICENSE) for details.
