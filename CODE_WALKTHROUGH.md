# Cluely Clone - Code Walkthrough

## Quick Start Guide

### To Run the App:
```bash
npm install
npm start
```

Then:
1. Paste your resume in the text area
2. Enter your OpenAI API key
3. Click "Start Interview"
4. Press SPACEBAR to record questions
5. See AI-generated answers appear in the overlay!

---

## Code Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER INTERACTION                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  index.html (Line 58-64)                                        │
│  • Resume input textarea                                        │
│  • API key input field                                          │
│  • Start/Stop Interview buttons                                │
│  • Mic toggle button                                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  renderer.js - Event Handler (Line 167-219)                     │
│                                                                 │
│  startBtn.onclick:                                              │
│  ✓ Validate API key & resume exist                             │
│  ✓ Request microphone permission                               │
│  ✓ Enable overlay mode (click-through)                         │
│  ✓ Hide controls, show answer display                          │
│  ✓ Setup MediaRecorder                                         │
│  ✓ Add spacebar event listener                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  main.js - IPC Handler (Line 32-40)                            │
│                                                                 │
│  ipcMain.on('set-overlay-mode'):                               │
│  • When enabled: setIgnoreMouseEvents(true)                    │
│  • When disabled: setIgnoreMouseEvents(false)                  │
│                                                                 │
│  This makes the window transparent to clicks!                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  renderer.js - Recording Handler (Line 146-156)                │
│                                                                 │
│  handleSpacebar(e):                                             │
│  • If SPACE pressed and not recording → startRecording()       │
│  • If SPACE pressed and recording → stopRecording()            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  renderer.js - Audio Capture (Line 127-144)                    │
│                                                                 │
│  startRecording():                                              │
│  • mediaRecorder.start()                                        │
│  • Collects audio chunks via ondataavailable                   │
│                                                                 │
│  stopRecording():                                               │
│  • mediaRecorder.stop()                                         │
│  • Triggers onstop callback (Line 202)                         │
│  • Creates audio Blob from chunks                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  renderer.js - Process Audio (Line 103-125)                    │
│                                                                 │
│  processAudioChunk(blob):                                       │
│  1. Send blob → sendToWhisper()                                │
│  2. Get transcript text back                                   │
│  3. If new question → sendToGPT()                              │
│  4. Display answer in container                                │
└─────────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
┌──────────────────────┐         ┌─────────────────────────┐
│  OpenAI Whisper API  │         │   OpenAI ChatGPT API    │
│  (Line 54-74)        │         │   (Line 76-101)         │
│                      │         │                         │
│  sendToWhisper():    │         │  sendToGPT():           │
│  • POST audio blob   │         │  • POST with resume +   │
│  • Get transcript    │         │    question             │
│  • Return text       │         │  • Get AI answer        │
└──────────────────────┘         └─────────────────────────┘
         │                                    │
         └───────────────┬────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  index.html - Answer Display (Line 66-68)                      │
│                                                                 │
│  #answer-container:                                             │
│  • Shows AI-generated answer                                   │
│  • Semi-transparent background                                 │
│  • Positioned center-screen                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Code Sections Explained

### 1. **Electron Window Setup** (main.js:6-24)

```javascript
// Creates transparent, always-on-top window
mainWindow = new BrowserWindow({
  width: 800,
  height: 400,
  transparent: true,     // See-through background
  frame: false,          // No title bar
  alwaysOnTop: true,     // Stays above all windows
  skipTaskbar: true,     // Hidden from taskbar
})
```

**What this does:** Creates a frameless window that floats above everything else.

---

### 2. **Global Hotkey** (main.js:46-61)

```javascript
globalShortcut.register('CommandOrControl+Shift+O', () => {
  if (!mainWindow.isVisible()) {
    mainWindow.show();
  } else {
    mainWindow.hide();
  }
});
```

**What this does:** Press `Ctrl+Shift+O` anywhere to show/hide the overlay.

---

### 3. **Start Interview Flow** (renderer.js:167-219)

```javascript
startBtn.onclick = async () => {
  // 1. Validate inputs
  const apiKey = apiKeyInput.value.trim();
  const resume = resumeInput.value.trim();
  if (!apiKey || !resume) {
    setStatus('Please enter your OpenAI API key and paste your resume.', 'error');
    return;
  }

  // 2. Enable overlay mode (click-through)
  window.electronAPI.setOverlayMode(true);

  // 3. Hide controls, show answer area
  controlsSection.style.display = 'none';
  showAnswerContainer(true);

  // 4. Request microphone access
  stream = await navigator.mediaDevices.getUserMedia({ audio: true });

  // 5. Setup MediaRecorder
  mediaRecorder = new MediaRecorder(stream, { mimeType: 'audio/webm' });

  // 6. Listen for spacebar
  window.addEventListener('keydown', handleSpacebar);
}
```

**Critical:** This is where the app transitions to "interview mode"

---

### 4. **Recording Audio** (renderer.js:127-144)

```javascript
function startRecording() {
  audioChunks = [];
  mediaRecorder.start();          // Begin recording
  isRecording = true;
  setStatus('Recording...', 'recording');
}

function stopRecording() {
  mediaRecorder.stop();           // Stop recording
  isRecording = false;
  setStatus('Processing...', '');
}
```

When you stop recording, `mediaRecorder.onstop` fires (Line 202):
```javascript
mediaRecorder.onstop = async () => {
  const blob = new Blob(audioChunks, { type: 'audio/webm' });
  await processAudioChunk(blob);  // Send to APIs
};
```

---

### 5. **OpenAI Whisper Integration** (renderer.js:54-74)

```javascript
async function sendToWhisper(blob, apiKey) {
  const formData = new FormData();
  formData.append('file', blob, 'audio.webm');
  formData.append('model', 'whisper-1');

  const response = await fetch('https://api.openai.com/v1/audio/transcriptions', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${apiKey}` },
    body: formData
  });

  const data = await response.json();
  return data.text;  // Returns transcribed text
}
```

**What this does:** Converts your audio recording into text.

---

### 6. **ChatGPT Answer Generation** (renderer.js:76-101)

```javascript
async function sendToGPT(question, resume, apiKey) {
  const systemPrompt = `You are helping in a live interview. Use the following resume to answer as if you are the candidate.

Resume:
${resume}`;

  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      model: 'gpt-3.5-turbo',
      messages: [
        { role: 'system', content: systemPrompt },
        { role: 'user', content: question }
      ]
    })
  });

  const data = await response.json();
  return data.choices[0].message.content.trim();  // Returns AI answer
}
```

**What this does:** Generates an answer based on:
- The transcribed question
- Your resume context
- Using GPT-3.5-turbo model

---

### 7. **Process and Display** (renderer.js:103-125)

```javascript
async function processAudioChunk(blob) {
  // Get transcript from audio
  const transcript = await sendToWhisper(blob, apiKey);

  // Avoid duplicate questions
  if (transcript && transcript !== lastTranscript) {
    lastTranscript = transcript;

    // Get AI answer
    const answer = await sendToGPT(transcript, resume, apiKey);

    // Display in overlay
    if (answer) answerContainer.innerText = answer;
    else answerContainer.innerText = 'No answer.';
  }
}
```

**Smart feature:** Prevents re-processing the same question twice.

---

## File Responsibilities

| File | Purpose | Key Functions |
|------|---------|---------------|
| **main.js** | Electron app setup | Window creation, global shortcuts, IPC handling |
| **renderer.js** | Core logic | Audio recording, API calls, UI updates |
| **preload.js** | IPC bridge | Exposes `setOverlayMode()` safely |
| **index.html** | User interface | Input fields, buttons, answer display |

---

## How to Customize

### Change AI Model (renderer.js:87)
```javascript
model: 'gpt-4'  // Upgrade from gpt-3.5-turbo
```

### Modify System Prompt (renderer.js:78)
```javascript
const systemPrompt = `You are a senior software engineer answering technical interview questions. Be concise and confident.

Resume:
${resume}`;
```

### Adjust Window Size (main.js:8-9)
```javascript
width: 1000,   // Make wider
height: 600,   // Make taller
```

### Change Hotkey (main.js:46)
```javascript
globalShortcut.register('Alt+Q', () => {  // Use Alt+Q instead
```

### Add Answer History
After line 117 in renderer.js, add:
```javascript
// Store answers in an array
if (!window.answerHistory) window.answerHistory = [];
window.answerHistory.push({ question: transcript, answer: answer });
console.log('Answer history:', window.answerHistory);
```

---

## Debugging Tips

### Check if APIs are being called:
Open DevTools (add to main.js line 28):
```javascript
mainWindow.webContents.openDevTools();
```

### Log transcripts:
Add to renderer.js line 113:
```javascript
console.log('Transcript received:', transcript);
```

### Test without recording:
Replace line 113 with a test question:
```javascript
const transcript = "Tell me about your experience with JavaScript";
```

---

## Common Issues & Fixes

### Issue: "Microphone permission denied"
**Fix:** Check System Preferences → Privacy → Microphone

### Issue: "Whisper API error"
**Possible causes:**
- Invalid API key
- No internet connection
- Audio file too large (>25MB)

### Issue: "Window not clickable"
**Fix:** Press `Ctrl+Shift+O` or click "Stop Interview" to exit overlay mode

### Issue: "No answer appears"
**Debug:**
```javascript
// Add to renderer.js line 116
console.log('Question:', transcript);
console.log('Answer:', answer);
```

---

## Cost Estimation

**Whisper API:** ~$0.006 per minute of audio
**GPT-3.5-turbo:** ~$0.002 per request (average)

**1-hour interview estimate:**
- 20 questions × 5 seconds each = ~1.5 minutes audio
- Whisper: $0.01
- GPT: $0.04
- **Total: ~$0.05 per interview**

---

## Next Steps

1. **Test it:** Run `npm start` and try recording
2. **Customize:** Modify the system prompt for your needs
3. **Build:** Run `npm run build` to create installer
4. **Share:** The app works on any computer!

---

## Architecture Summary

```
┌───────────────────────────────────────────────────────┐
│                   Electron App                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │            Main Process (main.js)               │  │
│  │  • Creates transparent window                   │  │
│  │  • Handles global shortcuts                     │  │
│  │  • IPC communication                            │  │
│  └─────────────────────────────────────────────────┘  │
│                         │                             │
│                         ▼                             │
│  ┌─────────────────────────────────────────────────┐  │
│  │        Renderer Process (renderer.js)           │  │
│  │  • Web Audio API (microphone recording)         │  │
│  │  • Fetch API (OpenAI calls)                     │  │
│  │  • DOM manipulation (UI updates)                │  │
│  └─────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────┐
│              External Services                        │
│  • OpenAI Whisper (speech-to-text)                    │
│  • OpenAI ChatGPT (answer generation)                 │
└───────────────────────────────────────────────────────┘
```

**No backend needed!** Everything runs locally on your computer.

---

**Ready to use Cluely Clone!** 🎤✨
