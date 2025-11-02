# Cluely Clone - Quick Start

## 🚀 Get Started in 3 Minutes

### Step 1: Install & Run
```bash
npm install
npm start
```

### Step 2: Setup
1. Get OpenAI API key: https://platform.openai.com/api-keys
2. Paste your resume in the text area
3. Enter your API key
4. Click **"Start Interview"**

### Step 3: Use It
- Press **SPACEBAR** to record a question
- Release **SPACEBAR** to stop
- See the AI answer appear!

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **SPACEBAR** | Start/stop recording |
| **Ctrl+Shift+O** | Show/hide overlay |

---

## 📋 What You Need

✅ Node.js 18+
✅ OpenAI API key
✅ Microphone access
✅ Internet connection

---

## 💡 How It Works

```
You speak → Whisper transcribes → ChatGPT answers → Display
```

1. **Record** your question via microphone
2. **Transcribe** using OpenAI Whisper
3. **Generate** answer using ChatGPT + your resume
4. **Show** answer in transparent overlay

---

## 🏗️ Build Installer

```bash
npm run build
```

Creates installer in `dist/` folder:
- Windows: `.exe`
- macOS: `.dmg`
- Linux: `.AppImage`

---

## 💰 Cost Per Interview

~$0.05 per 1-hour interview

- Whisper: $0.006/minute
- GPT-3.5: $0.002/request

---

## 🔧 Customization

### Change AI Model
**File:** `renderer.js` line 87
```javascript
model: 'gpt-4'  // Upgrade from gpt-3.5-turbo
```

### Adjust Window Size
**File:** `main.js` line 8-9
```javascript
width: 1000,
height: 600,
```

### Modify System Prompt
**File:** `renderer.js` line 78
```javascript
const systemPrompt = `Your custom prompt here...`;
```

---

## 🐛 Troubleshooting

**No microphone access?**
→ Check system privacy settings

**API error?**
→ Verify API key is correct

**Window not clickable?**
→ Press Ctrl+Shift+O or click "Stop Interview"

---

## 📚 Full Documentation

- **Setup Guide:** `SETUP_GUIDE.md`
- **Code Walkthrough:** `CODE_WALKTHROUGH.md`
- **Main Code:** `renderer.js` (248 lines)

---

## 🎯 Pro Tips

✓ Speak clearly and pause briefly before/after questions
✓ Keep questions under 10 seconds for best results
✓ Test with sample questions before real interview
✓ Position overlay where it won't block your video
✓ Have API key ready before starting

---

**Happy interviewing!** 🎤
