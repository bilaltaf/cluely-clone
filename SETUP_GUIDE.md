# Cluely Clone - Complete Setup & Usage Guide

## What is Cluely Clone?

A transparent overlay desktop application that provides **real-time AI-powered answers during interviews**. It records your questions via microphone, transcribes them, and displays intelligent answers based on your resume.

---

## Features

- **Transparent Overlay**: Always-on-top window that you can see through
- **Voice Recording**: Press spacebar to record questions
- **AI Transcription**: OpenAI Whisper converts speech to text
- **Smart Answers**: ChatGPT generates answers based on your resume context
- **Global Hotkey**: `Ctrl+Shift+O` to toggle overlay visibility
- **Cross-Platform**: Works on Windows, macOS, and Linux

---

## Setup Instructions

### 1. Prerequisites

- Node.js 18+ installed
- OpenAI API key (get from https://platform.openai.com/api-keys)
- Microphone access

### 2. Install Dependencies

```bash
npm install
```

This installs:
- `electron@28.2.3` - Desktop app framework
- `electron-builder@24.6.0` - For building installers

### 3. Get OpenAI API Key

1. Go to https://platform.openai.com/api-keys
2. Sign up or log in
3. Create a new API key
4. Copy it (you'll need it when using the app)

---

## How to Use

### Starting the Application

```bash
npm start
```

This launches the transparent overlay window.

### Using the Interview Assistant

1. **Enter Your Resume**
   - Paste your resume text in the top textarea
   - This gives context for generating relevant answers

2. **Enter OpenAI API Key**
   - Paste your API key in the password field
   - Required for Whisper (transcription) and ChatGPT (answers)

3. **Click "Start Interview"**
   - The app enters overlay mode
   - The window becomes click-through (transparent to mouse clicks)
   - Controls hide, answer display area appears

4. **Ask Questions**
   - Press and hold **SPACEBAR** to record a question
   - Release SPACEBAR to stop recording
   - OR click the microphone button to toggle recording

5. **View Answers**
   - The app transcribes your question
   - Generates an answer using ChatGPT + your resume context
   - Displays the answer in the overlay

6. **Stop Interview**
   - Click the "Stop Interview" button
   - Exit overlay mode and return to controls

### Keyboard Shortcuts

- **SPACEBAR**: Start/stop recording (when interview is active)
- **Ctrl+Shift+O**: Toggle overlay window visibility (global hotkey)

### Tips for Best Results

- Speak clearly when recording questions
- Keep questions concise (under 10 seconds works best)
- Make sure your resume is comprehensive
- Position the overlay window where it won't obstruct your video call

---

## How It Works (Technical Flow)

```
User presses SPACEBAR
        ↓
Record audio from microphone
        ↓
Send audio → OpenAI Whisper API
        ↓
Receive transcribed text
        ↓
Send "Resume + Question" → ChatGPT API
        ↓
Receive AI-generated answer
        ↓
Display answer in overlay
        ↓
Ready for next question
```

### Architecture

**Frontend (Electron + Vanilla JS)**
- `main.js` - Electron main process, window management
- `renderer.js` - UI logic, audio recording, API calls
- `preload.js` - IPC bridge for secure communication
- `index.html` - User interface

**External APIs**
- OpenAI Whisper - Speech-to-text transcription
- OpenAI ChatGPT (gpt-3.5-turbo) - Answer generation

**No Backend**
- Purely client-side application
- No database or server required
- All data processing happens locally

---

## Building Installers

### For Your Current OS

```bash
npm run build
```

Output in `dist/` folder:
- **macOS**: `.dmg` installer
- **Windows**: `.exe` installer
- **Linux**: `.AppImage` file

### Customizing Build

Edit `package.json` to configure build options:
- App name, description, version
- Icons and installer settings
- Target platforms

---

## Code Structure

### Key Files

**`renderer.js`** (248 lines) - Main application logic
- Audio recording with Web Audio API
- OpenAI Whisper integration (line 60)
- ChatGPT integration (line 80)
- UI event handlers
- Status management

**`main.js`** (70 lines) - Electron configuration
- Creates transparent window (800x400)
- Registers global hotkey (Ctrl+Shift+O)
- IPC message handling
- Window visibility toggle

**`index.html`** (72 lines) - User interface
- Resume input textarea
- API key input field
- Start/Stop buttons
- Mic toggle button
- Answer display container

**`preload.js`** - Security bridge
- Exposes `setOverlayMode()` function
- Enables safe IPC communication

### Important Code Sections

**Starting Interview** (`renderer.js` lines 167-223):
```javascript
- Validates inputs
- Requests microphone permission
- Enables overlay mode
- Sets up MediaRecorder
- Adds keyboard listeners
```

**Recording Audio** (`renderer.js` lines 127-164):
```javascript
- Captures audio chunks
- Creates blob on stop
- Sends to Whisper API
```

**Getting Answer** (`renderer.js` lines 76-101):
```javascript
- Creates prompt with resume context
- Calls ChatGPT API
- Returns formatted answer
```

---

## Troubleshooting

### "Microphone permission denied"
- Grant microphone access in OS settings
- macOS: System Preferences → Security & Privacy → Microphone
- Windows: Settings → Privacy → Microphone

### "API key invalid"
- Verify your OpenAI API key is correct
- Check you have API credits available
- Generate a new key if needed

### "No audio detected"
- Check microphone is working in system settings
- Try a different microphone
- Ensure no other app is using the microphone

### "Window not visible"
- Press `Ctrl+Shift+O` to toggle visibility
- Check if window is hidden behind other windows
- Restart the application

### "Build fails"
- Ensure Node.js 18+ is installed
- Delete `node_modules` and run `npm install` again
- Check internet connection for downloading build tools

---

## Customization Ideas

### Change AI Model
Edit `renderer.js` line 91:
```javascript
model: "gpt-4" // Instead of gpt-3.5-turbo
```

### Adjust Window Size
Edit `main.js` line 9:
```javascript
width: 1000,  // Change from 800
height: 600,  // Change from 400
```

### Change Hotkey
Edit `main.js` line 40:
```javascript
globalShortcut.register('Alt+Q', () => {
```

### Add More Context
Edit `renderer.js` line 84 to include:
- Job description
- Company information
- Interview type (behavioral, technical, etc.)

---

## Security & Privacy

- **API Key**: Stored only in memory during session
- **Audio Data**: Sent to OpenAI, not stored locally
- **Resume**: Stays in your computer, sent to OpenAI with each request
- **No Tracking**: No analytics or telemetry
- **Open Source**: You can audit all code

---

## FAQ

**Q: Is this free?**
A: The app is free, but OpenAI API charges apply for Whisper and ChatGPT usage.

**Q: Can I use it offline?**
A: No, requires internet for OpenAI APIs.

**Q: Does it work with all video platforms (Zoom, Teams, etc.)?**
A: Yes! The overlay works on top of any application.

**Q: Can the interviewer see the overlay?**
A: No, the overlay is only on your screen, not shared in screen sharing.

**Q: How much does it cost per interview?**
A: Typical 1-hour interview costs ~$0.50-$2.00 depending on API usage.

**Q: Can I customize the answers?**
A: Yes, edit the system prompt in `renderer.js` line 84-89.

---

## Next Steps

1. Run `npm start` to test the application
2. Practice with sample interview questions
3. Customize the UI/styling to your preference
4. Build an installer with `npm run build`
5. Consider adding features like:
   - Answer history
   - Different AI models
   - Custom prompts
   - Keyboard shortcuts for answer visibility

---

## Support & Resources

- OpenAI API Docs: https://platform.openai.com/docs
- Electron Documentation: https://www.electronjs.org/docs
- Report Issues: Create issues in your repository

---

**Happy Interviewing! 🎤**
