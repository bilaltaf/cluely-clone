# Cluely Clone

> A transparent overlay desktop application that provides **real-time AI-powered answers during interviews** using OpenAI Whisper and ChatGPT.

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Electron](https://img.shields.io/badge/electron-28.2.3-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- 🎯 **Transparent Overlay** - Always-on-top window that floats above all applications
- 🎤 **Voice Recording** - Press spacebar to capture interview questions
- 🤖 **AI Transcription** - OpenAI Whisper converts speech to text
- 💡 **Smart Answers** - ChatGPT generates contextual answers based on your resume
- ⌨️ **Global Hotkeys** - `Ctrl+Shift+O` to toggle visibility anywhere
- 🌐 **Cross-Platform** - Works on Windows, macOS, and Linux

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- Working microphone

### Installation

```bash
# Install dependencies
npm install

# Run the application
npm start
```

### Usage

1. **Enter your resume** in the text area
2. **Paste your OpenAI API key**
3. **Click "Start Interview"**
4. **Press SPACEBAR** to record questions
5. **View AI-generated answers** in the overlay

---

## 📖 Documentation

| Guide | Description |
|-------|-------------|
| [QUICK_START.md](QUICK_START.md) | Get up and running in 3 minutes |
| [SETUP_GUIDE.md](SETUP_GUIDE.md) | Complete setup and usage instructions |
| [CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md) | Detailed code explanation and customization |

---

## 🎮 Controls

| Input | Action |
|-------|--------|
| **SPACEBAR** | Start/stop recording (during interview) |
| **Ctrl+Shift+O** | Toggle overlay visibility (global) |
| **Mic Button** | Alternative to spacebar for recording |
| **Close Button** | Hide overlay window |

---

## 🏗️ How It Works

```
┌──────────────┐     ┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ Press Space  │ --> │   Record    │ --> │   Whisper    │ --> │   ChatGPT   │
│              │     │   Audio     │     │  Transcribe  │     │   Answer    │
└──────────────┘     └─────────────┘     └──────────────┘     └─────────────┘
                                                                       │
                                                                       ▼
                                                               ┌───────────────┐
                                                               │  Display in   │
                                                               │   Overlay     │
                                                               └───────────────┘
```

### Technical Architecture

**Frontend:** Electron 28.2.3 + Vanilla JavaScript
**APIs:** OpenAI Whisper (transcription) + ChatGPT (answers)
**No Backend:** Purely client-side application
**No Database:** All processing happens in memory

---

## 🛠️ Building Installers

```bash
npm run build
```

Output in `dist/` folder:
- **Windows:** `.exe` installer
- **macOS:** `.dmg` installer
- **Linux:** `.AppImage` file

---

## 💰 Cost Estimate

**Per 1-hour interview:** ~$0.05 - $0.10

- OpenAI Whisper: $0.006 per minute of audio
- GPT-3.5-turbo: $0.002 per request

Example: 20 questions in 1 hour
- Audio: 2 minutes → $0.012
- GPT: 20 requests → $0.040
- **Total: ~$0.05**

---

## 🎨 Customization

### Change AI Model
Edit `renderer.js` line 87:
```javascript
model: 'gpt-4'  // Upgrade from gpt-3.5-turbo
```

### Modify System Prompt
Edit `renderer.js` line 78-79:
```javascript
const systemPrompt = `You are a senior engineer. Answer confidently and concisely.

Resume:
${resume}`;
```

### Adjust Window Size
Edit `main.js` line 8-9:
```javascript
width: 1000,
height: 600,
```

---

## 📁 Project Structure

```
cluely-clone/
├── main.js              # Electron main process (window setup, shortcuts)
├── renderer.js          # UI logic, audio recording, API calls
├── preload.js           # IPC bridge for secure communication
├── index.html           # User interface
├── package.json         # Dependencies and build config
├── QUICK_START.md       # 3-minute quickstart guide
├── SETUP_GUIDE.md       # Complete setup instructions
└── CODE_WALKTHROUGH.md  # Detailed code explanation
```

### Key Files

| File | Lines | Purpose |
|------|-------|---------|
| **renderer.js** | 248 | Core application logic, API integration |
| **main.js** | 70 | Electron window configuration, IPC handling |
| **index.html** | 72 | User interface layout and styling |
| **preload.js** | ~10 | Security bridge for IPC |

---

## 🔒 Security & Privacy

✅ **API Key:** Stored only in memory during session
✅ **Audio Data:** Sent to OpenAI, not stored locally
✅ **Resume:** Stays on your computer, sent with each request
✅ **No Tracking:** No analytics or telemetry
✅ **Open Source:** Full code available for audit

**Note:** This app sends your resume and questions to OpenAI APIs. Review their [privacy policy](https://openai.com/privacy/) before use.

---

## 🐛 Troubleshooting

### Microphone not working
- Check system privacy settings
- macOS: System Preferences → Security & Privacy → Microphone
- Windows: Settings → Privacy → Microphone

### API errors
- Verify OpenAI API key is correct
- Check you have available credits at https://platform.openai.com/account/usage
- Ensure internet connection is stable

### Window not clickable
- Press `Ctrl+Shift+O` to exit overlay mode
- Click "Stop Interview" button

### Build fails
- Ensure Node.js 18+ is installed
- Delete `node_modules/` and run `npm install` again

---

## 🚦 Tech Stack

- **Runtime:** Electron 28.2.3
- **Language:** JavaScript (ES6+)
- **APIs:**
  - OpenAI Whisper API (speech-to-text)
  - OpenAI ChatGPT API (gpt-3.5-turbo)
- **Build:** electron-builder 24.6.0
- **CI/CD:** GitHub Actions (Windows builds)

---

## 🎯 Use Cases

✓ **Job Interviews** - Technical, behavioral, or general interviews
✓ **Mock Interviews** - Practice with AI-generated answers
✓ **Interview Coaching** - Learn how to structure answers
✓ **Resume Review** - See how your resume translates to answers

---

## ⚠️ Disclaimer

This tool is designed for **practice and preparation purposes**. Using it to cheat during actual interviews is:
- Unethical
- May violate interview policies
- Could harm your professional reputation

**Recommended use:** Practice sessions, mock interviews, and learning.

---

## 📝 License

MIT License - See LICENSE file for details

---

## 🤝 Contributing

Contributions welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

---

## 📞 Support

- **Documentation:** See guides in this repository
- **Issues:** Create an issue on GitHub
- **OpenAI Docs:** https://platform.openai.com/docs

---

## 🌟 Inspiration

Inspired by Cluely, an interview preparation tool. This is an open-source implementation built with Electron and OpenAI APIs.

---

**Built with ❤️ using Electron and OpenAI**

*Star ⭐ this repo if you find it useful!*
