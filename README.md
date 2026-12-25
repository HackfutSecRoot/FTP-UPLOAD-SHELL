markdown
<!-- ============================================================ -->
<!--                    FTP UPLOAD SHELL — README                 -->
<!-- ============================================================ -->

<div align="center">

# ⚡ FTP UPLOAD SHELL

**Advanced FTP Credential Checker & Web Shell Uploader**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-8b5cf6?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-3fb950?style=for-the-badge)](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-58a6ff?style=for-the-badge)](https://github.com/HackfutSecRoot)

<br/>

```
         .-.
       .'   `.          ----------------------------
       :g g   :         | GHOST — FTP UPLOAD SHELL   |
       : o    `.        |      @CODE BY HackFut      |
      :         ``.     ----------------------------
     :             `.
    :  :         .   `.
    :   :          ` . `.
     `.. :            `. ``;
        `:;             `:'
           :              `.
            `.              `.     . 
              `'`'`'`---..,___`;.-'
```

**Multi-format parser • Web shell uploader • Telegram alerts • Auto web-root detection**

<br/>

[📥 Download](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/archive/refs/heads/main.zip) •
[📖 Docs](docs/) •
[🐛 Issues](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/issues) •
[💬 Telegram](https://t.me/+gsrpvshwGUc5MzI0)

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🚀 Quick Start](#-quick-start)
- [📦 Installation](#-installation)
- [🔧 Usage](#-usage)
- [📥 Supported Formats](#-supported-formats)
- [📂 Output Files](#-output-files)
- [🤖 Telegram Integration](#-telegram-integration)
- [⚙️ Configuration](#️-configuration)
- [🧪 Examples](#-examples)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [👤 Author & Links](#-author--links)
- [⚠️ Disclaimer](#️-disclaimer)
- [📜 License](#-license)

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎯 Core
- ✅ **Multi-format parser** (8+ input formats)
- ✅ **Auto-detection** of credential format
- ✅ **FTP port scanning** (21, 2121, 2221, 14147)
- ✅ **Web shell upload** (`manager.php`)
- ✅ **Auto web-root detection**
- ✅ **Shell accessibility verification**

</td>
<td width="50%">

### 🚀 Advanced
- ✅ **Telegram alerts** (real-time)
- ✅ **Secure domain detection** (`.gov`, `.edu`, `.mil`)
- ✅ **Recursive directory scan**
- ✅ **Multi-protocol check** (HTTP/HTTPS)
- ✅ **Detailed file permissions**
- ✅ **Structured output logs**

</td>
</tr>
</table>

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL.git
cd FTP-UPLOAD-SHELL

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run
python ftp_upload_shell.py
```

---

## 📦 Installation

### Requirements

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Python** | 3.8+ | Runtime |
| **requests** | latest | HTTP/HTTPS checks |
| **rich** | latest | Beautiful console |
| **pystyle** | latest | Banner styling |

### Install

```bash
pip install requests rich pystyle
```

### One-liner

```bash
git clone https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL.git && \
cd FTP-UPLOAD-SHELL && \
pip install -r requirements.txt && \
python ftp_upload_shell.py
```

---

## 🔧 Usage

```bash
python ftp_upload_shell.py
```

### Interactive flow

```
[?] Use Telegram notifications? (y/n): y
[?] Enter Telegram Bot Token: 123456:ABC-DEF...
[?] Enter Telegram Chat ID: -100123456789
[?] Enter path to FTP credentials file: creds.txt
```

### CLI mode (non-interactive)

```bash
python ftp_upload_shell.py \
  --input creds.txt \
  --telegram-token "YOUR_BOT_TOKEN" \
  --chat-id "YOUR_CHAT_ID" \
  --timeout 10 \
  --workers 5
```

---

## 📥 Supported Formats

| # | Format | Example |
|---|--------|---------|
| 1 | `host:user:pass` | `example.com:admin:secret` |
| 2 | `host:port:user:pass` | `example.com:2121:admin:secret` |
| 3 | `host - user;pass - port` | `example.com - admin;secret - 21` |
| 4 | `ftp://host;user;pass` | `ftp://example.com;admin;secret` |
| 5 | `Host:... User:... Password:...` | `Host: example.com User: admin Password: secret` |
| 6 | `url\|user\|pass` | `example.com\|admin\|secret` |
| 7 | `url#user@pass` | `example.com#admin@secret` |
| 8 | `AUTO` | Mix all formats — auto-detected |

---

## 📂 Output Files

```
ftps_Results/
├── Good_Ftp.txt          ← Valid FTP logins
├── Bad_Ftp.txt           ← Failed FTP logins
└── ShellAccess.txt       ← Accessible shells

cPanel_Results/
└── ShellAccess.txt       ← cPanel shells
```

### `Good_Ftp.txt` format

```
host:port|username|password|shell_url_1|shell_url_2|timestamp
example.com:21|admin|secret|http://example.com/manager.php|2026-12-15 14:30:22
```

### `ShellAccess.txt` format

```
url|username|password|timestamp
http://example.com/manager.php|admin|secret|2026-12-15 14:30:22
```

---

## 🤖 Telegram Integration

### Setup

1. **Create a bot** — [@BotFather](https://t.me/BotFather)
2. **Get chat ID** — [@userinfobot](https://t.me/userinfobot)
3. **Add bot to your chat/group**
4. **Run the tool** and enter credentials

### Notifications

The tool sends **two types** of alerts:

#### 🔐 Secure Domain Alert
```
🔐 [SECURITY ALERT] FTP login on secure domain .gov
Host: example.gov
User: admin
Pass: secret
```

#### 🐚 Shell Uploaded
```
🐚 SHELL UPLOADED
🔗 URL: http://example.com/manager.php
👤 User: admin
🔑 Pass: secret
```

---

## ⚙️ Configuration

### Environment variables (optional)

```bash
export FTP_TELEGRAM_TOKEN="your_bot_token"
export FTP_CHAT_ID="your_chat_id"
export FTP_TIMEOUT=15
```

### CLI arguments

| Flag | Description | Default |
|------|-------------|---------|
| `--input` | Credentials file | interactive |
| `--telegram-token` | Telegram bot token | none |
| `--chat-id` | Telegram chat ID | none |
| `--timeout` | Connection timeout (s) | `10` |
| `--workers` | Concurrent workers | `5` |
| `--no-telegram` | Disable Telegram | `false` |
| `--output-dir` | Output folder | `ftps_Results` |
| `--verbose` | Verbose logs | `false` |

---

## 🧪 Examples

### Single target

```bash
python ftp_upload_shell.py --input single.txt
```

`single.txt`:
```
example.com:admin:secret
```

### Mass scan (AUTO format)

```bash
python ftp_upload_shell.py --input targets.txt --workers 10
```

`targets.txt`:
```
example1.com|admin|pass1
example2.com:2121|user|pass2
example3.com - admin;pass3 - 21
ftp://example4.com;user;pass4
```

### With Telegram

```bash
python ftp_upload_shell.py \
  --input targets.txt \
  --telegram-token "123456:ABC" \
  --chat-id "-100123456789"
```

---

## 🛠️ Troubleshooting

<details>
<summary><b>❌ "ModuleNotFoundError: No module named 'rich'"</b></summary>

```bash
pip install rich pystyle requests
```
</details>

<details>
<summary><b>❌ FTP connection timeout</b></summary>

- Check your firewall
- Try a different port (`2121`, `2221`)
- Some servers block FTP from unknown IPs
</details>

<details>
<summary><b>❌ Shell uploaded but not accessible</b></summary>

- Web root might not be in the detected directories
- Try manual path: `http://target.com/public_html/manager.php`
- Check `.htaccess` restrictions
</details>

<details>
<summary><b>❌ Telegram alerts not received</b></summary>

- Verify bot token is correct
- Verify bot is **member** of your chat
- Chat ID must be negative for groups (`-100...`)
</details>

<details>
<summary><b>❌ "Permission denied" on output files</b></summary>

```bash
chmod +w ftps_Results cPanel_Results
```
</details>

---

## 👤 Author & Links

<div align="center">

### Hackfut

**Developer • Security Researcher • Red Team Enthusiast**

<br/>

### 🔗 All My Links

<table>
<tr>
<td align="center" width="33%">

**📦 GitHub**

[![GitHub](https://img.shields.io/badge/HackfutSecRoot-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HackfutSecRoot)

</td>
<td align="center" width="33%">

**▶️ YouTube**

[![YouTube](https://img.shields.io/badge/@HackfutSec-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@HackfutSec)

</td>
<td align="center" width="33%">

**📝 Pastebin**

[![Pastebin](https://img.shields.io/badge/hackfut-02456C?style=for-the-badge&logo=pastebin&logoColor=white)](https://pastebin.com/u/hackfut)

</td>
</tr>
<tr>
<td align="center" width="33%">

**📢 Main Channel**

[![Telegram](https://img.shields.io/badge/Telegram-+gsrpvshwGUc5MzI0-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+gsrpvshwGUc5MzI0)

</td>
<td align="center" width="33%">

**💬 LinxProdXs404**

[![Telegram](https://img.shields.io/badge/LinxProdXs404-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/LinxProdXs404)

</td>
<td align="center" width="33%">

**☁️ ULP Cloud**

[![Telegram](https://img.shields.io/badge/@ulp_CLOUD1-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ulp_CLOUD1)

</td>
</tr>
</table>

<br/>

### 📌 Featured Posts

- [🔗 Post #249](https://t.me/LinxProdXs404/249)
- [🔗 Post #541](https://t.me/LinxProdXs404/541)

<br/>

### 💬 Direct Contact

[![DM](https://img.shields.io/badge/DM-@HackfutS3c-8b5cf6?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/HackfutS3c)

</div>

---

## ⚠️ Disclaimer

<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║                                                                  ║
║   ⚠️  EDUCATIONAL & AUTHORIZED SECURITY TESTING ONLY  ⚠️         ║
║                                                                  ║
║   This tool is provided for:                                     ║
║                                                                  ║
║   ✅ Penetration testing on YOUR OWN systems                     ║
║   ✅ Authorized security audits (with written permission)        ║
║   ✅ Educational purposes (learning FTP security)                ║
║   ✅ Bug bounty programs (respecting scope)                      ║
║                                                                  ║
║   ❌ Unauthorized access is ILLEGAL                              ║
║   ❌ Using on systems you don't own is a CRIME                   ║
║   ❌ Violating computer fraud laws (CFAA, GDPR, etc.)             ║
║                                                                  ║
║   The author assumes NO responsibility for misuse.               ║
║   You are solely responsible for your actions.                   ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

</div>

By using this tool, you agree to:
- ✅ Only test systems you **own** or have **written permission** to test
- ✅ Respect all applicable **laws and regulations**
- ✅ Not use for **illegal purposes**
- ✅ Accept **full responsibility** for your actions

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Hackfut

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Support

If this project helped you:

- ⭐ **Star** the repo
- 🐛 **Report** bugs via [Issues](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/issues)
- 💡 **Suggest** features via [Discussions](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/discussions)
- 📢 **Share** with your network
- 📺 **Subscribe** on [YouTube](https://www.youtube.com/@HackfutSec)
- 💬 **Join** the [Telegram community](https://t.me/+gsrpvshwGUc5MzI0)

---

<div align="center">

### 🔐 Stay Legal. Stay Ethical. Stay Safe.

**Made with 💜 by [Hackfut](https://github.com/HackfutSecRoot)**

[![Telegram](https://img.shields.io/badge/Telegram-@HackfutS3c-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/HackfutS3c)
[![GitHub](https://img.shields.io/badge/GitHub-HackfutSecRoot-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HackfutSecRoot)
[![YouTube](https://img.shields.io/badge/YouTube-@HackfutSec-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@HackfutSec)

</div>
```

---

## 📄 `requirements.txt`

```txt
requests>=2.31.0
rich>=13.7.0
pystyle>=1.0.0
urllib3>=2.0.0
```

---

## 📄 `LICENSE`

```
MIT License

Copyright (c) 2026 Hackfut

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📄 `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
.venv/
env/
ENV/

# Outputs
ftps_Results/
cPanel_Results/
*.log

# Config
config.json
.env
.env.local

# IDE
.vscode/
.idea/
*.swp
*.swo
.DS_Store

# Distribution
build/
dist/
*.egg-info/
```

---

## 📄 `.github/workflows/python-check.yml`

```yaml
name: Python Check

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.8", "3.9", "3.10", "3.11"]

    steps:
    - uses: actions/checkout@v4

    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v5
      with:
        python-version: ${{ matrix.python-version }}

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Syntax check
      run: |
        python -m py_compile ftp_upload_shell.py

    - name: Import check
      run: |
        python -c "import requests, rich, pystyle"
```

---

## 📄 `docs/INSTALLATION.md`

```markdown
# 📦 Installation Guide

## Requirements

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.8+ | Runtime |
| pip | latest | Package manager |
| Git | latest | Version control |

## Step-by-Step

### 1. Clone the repository

```bash
git clone https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL.git
cd FTP-UPLOAD-SHELL
```

### 2. Create a virtual environment (recommended)

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify installation

```bash
python -c "import requests, rich, pystyle; print('✅ All dependencies installed')"
```

### 5. Run the tool

```bash
python ftp_upload_shell.py
```

## Troubleshooting

### `ModuleNotFoundError: No module named 'rich'`

```bash
pip install rich pystyle requests
```

### `Permission denied` on Linux/macOS

```bash
chmod +x ftp_upload_shell.py
```

### Windows: `python` not found

Use `py` instead:

```bash
py ftp_upload_shell.py
```

## Support

- 🐛 [Issues](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/issues)
- 💬 [Telegram](https://t.me/+gsrpvshwGUc5MzI0)
- 📩 [DM](https://t.me/HackfutS3c)
```

---

## 📄 `docs/USAGE.md`

```markdown
# 🔧 Usage Guide

## Interactive Mode

```bash
python ftp_upload_shell.py
```

You will be prompted for:

1. **Telegram notifications** (optional)
2. **Bot token** (if Telegram enabled)
3. **Chat ID** (if Telegram enabled)
4. **Credentials file path**

## CLI Mode

```bash
python ftp_upload_shell.py --input creds.txt \
  --telegram-token "123456:ABC" \
  --chat-id "-100123456789"
```

## Input Formats

The tool supports 8+ credential formats — see [README](../README.md#-supported-formats).

## Output

All results are saved to:

- `ftps_Results/Good_Ftp.txt` — valid logins
- `ftps_Results/Bad_Ftp.txt` — failed logins
- `ftps_Results/ShellAccess.txt` — accessible shells
- `cPanel_Results/ShellAccess.txt` — cPanel shells

## Telegram Alerts

When enabled, the tool sends:

- 🔐 **Secure domain alerts** (`.gov`, `.edu`, `.mil`)
- 🐚 **Shell uploaded** notifications

## Tips

- Use `--workers 10` for faster mass scans
- Use `--timeout 15` for slow servers
- Use `--verbose` for detailed logs
```

---

## 📄 `docs/TROUBLESHOOTING.md`

```markdown
# 🛠️ Troubleshooting

## Common Issues

### FTP connection timeout

**Symptom**: `socket.timeout` or `ConnectionRefusedError`

**Fix**:
- Check your firewall
- Try a different port: `--timeout 15`
- Some servers block FTP from unknown IPs

### Shell uploaded but not accessible

**Symptom**: `Shell not accessible: manager.php`

**Fix**:
- Web root might not be in detected directories
- Try manual path: `http://target.com/public_html/manager.php`
- Check `.htaccess` restrictions

### Telegram alerts not received

**Symptom**: No message in Telegram

**Fix**:
- Verify bot token is correct
- Verify bot is **member** of your chat
- Chat ID must be negative for groups (`-100...`)

### Permission denied on output files

**Symptom**: `PermissionError`

**Fix**:
```bash
chmod +w ftps_Results cPanel_Results
```

### `ModuleNotFoundError`

**Symptom**: Missing dependency

**Fix**:
```bash
pip install -r requirements.txt
```

## Getting Help

- 🐛 [Open an issue](https://github.com/HackfutSecRoot/FTP-UPLOAD-SHELL/issues)
- 💬 [Join Telegram](https://t.me/+gsrpvshwGUc5MzI0)
- 📩 [DM Hackfut](https://t.me/HackfutS3c)
```

---

## 🏷️ GitHub Topics to Add

**Settings → Topics**:

```
ftp, ftp-cracker, ftp-upload, security, pentest,
penetration-testing, web-shell, ethical-hacking,
python, hacking-tool, telegram-bot, security-tools,
bug-bounty, red-team, ctf, shell-uploader
```

---

## 📝 Repository Description

```
⚡ Advanced FTP credential checker & web shell uploader with Telegram alerts, multi-format parser, and auto web-root detection. By Hackfut.
```

---

## 🚀 Release v1.0.0

**Title**: `v1.0.0 — Initial Release`

**Description**:

```markdown
## 🎉 First Release

### ✨ Features
- Multi-format credential parser (8 formats)
- FTP port scanner (21, 2121, 2221, 14147)
- Web shell uploader with auto web-root detection
- Telegram notifications for secure domains & shells
- Structured output logs (`Good_Ftp.txt`, `Bad_Ftp.txt`, `ShellAccess.txt`)

### 🔧 Usage
```bash
pip install -r requirements.txt
python ftp_upload_shell.py
```

### 🔗 Links
- 📦 [GitHub](https://github.com/HackfutSecRoot)
- 📺 [YouTube](https://www.youtube.com/@HackfutSec)
- 📝 [Pastebin](https://pastebin.com/u/hackfut)
- 📢 [Telegram Channel](https://t.me/+gsrpvshwGUc5MzI0)
- 💬 [LinxProdXs404](https://t.me/LinxProdXs404)
- ☁️ [ULP Cloud](https://t.me/ulp_CLOUD1)
- 📌 [Post #249](https://t.me/LinxProdXs404/249) • [Post #541](https://t.me/LinxProdXs404/541)
- 📩 DM: [@HackfutS3c](https://t.me/HackfutS3c)

### 📜 License
MIT © Hackfut
```
