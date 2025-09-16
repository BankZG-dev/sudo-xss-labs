# Cross-Site Scripting (XSS) Labs – sudo.co.il

📌 Educational project from **DES489: Ethical Hacking and Cybersecurity in Practice** @ SIIT, Thammasat University.  
Platform: [sudo.co.il XSS Challenges](http://www.sudo.co.il/xss/)

## 🧪 Content
- Completed 20 XSS challenges covering:
  - Reflected XSS
  - DOM-based XSS
  - Filter evasion & encoding (Base36, Base64, XOR)
  - Obfuscation techniques
- Payload crafting examples:
  - `<script>alert(document.domain)</script>`
  - Encoded payloads (Base36 / atob / URL fragment bypass)
- Demonstrated real-world impacts:
  - Session hijacking
  - Phishing injection
  - Malware delivery
- Documented secure coding defenses:
  - Proper output encoding
  - Input sanitization
  - CSP (Content Security Policy)

## 📄 Write-up
See full details in [xss-labs-writeup.pdf](./xss-labs-writeup.pdf)

## ⚠️ Disclaimer
This repository is for **educational purposes only**.  
All challenges were solved in a controlled lab environment, **not** on production systems.

---
📌 Originally completed as part of **DES489: Ethical Hacking and Cybersecurity in Practice**  
Sirindhorn International Institute of Technology, Thammasat University (2025).
