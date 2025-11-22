# Gemini Live API - HR Interview Simulator

This project sets up the Gemini Live API as an **HR Interviewer** for conducting mock job interviews with real-time audio and video interaction.

## Setup Complete ✅

- ✅ Gemini API key configured: `AIzaSyCDeQM1inZ4pFR9rt2HJPmojKR52do1pfA`
- ✅ All dependencies installed (google-genai, opencv-python, pyaudio, pillow, mss)
- ✅ Script compatibility fixed for google-genai v1.4.0

## Usage

Run the script with different modes:

```bash
# Audio-only mode (no camera/screen capture)
python gemini_live_api.py --mode none

# Camera mode (captures webcam feed)
python gemini_live_api.py --mode camera

# Screen capture mode (shares your screen)
python gemini_live_api.py --mode screen
```

## How it works

1. **HR Interviewer Role**: Gemini acts as an experienced HR professional conducting a job interview
2. **Real-time Interaction**: Connects to Gemini's Live API using WebSocket for live conversation
3. **Audio & Video Input**: Captures your voice through microphone and video through camera/screen
4. **Professional Interview**: Gemini asks relevant questions about experience, skills, and background
5. **Structured Format**: Covers work experience, technical skills, behavioral questions, and career goals
6. **Audio Responses**: Gemini responds with both text and voice (using Zephyr voice)
7. **Type "q" to quit** the interview session

## HR Interview Features

**Gemini will:**
- ✅ Introduce themselves as an HR professional
- ✅ Ask relevant questions about your experience and skills
- ✅ Provide professional feedback on your responses
- ✅ Ask follow-up questions based on your answers
- ✅ Cover typical interview topics (technical, behavioral, cultural fit)
- ✅ Maintain a professional and encouraging tone
- ✅ Keep the interview structured yet conversational

**Perfect for:**
- Practice interviews
- Mock technical interviews
- Behavioral question preparation
- Improving interview skills
- Getting feedback on responses

## Requirements

- Python 3.11+
- Working microphone (for voice input)
- Camera (for camera mode - visual interview practice)
- Speakers/headphones (to hear Gemini's responses)
- Internet connection

## Usage Tips

1. **Camera Mode**: Use for visual interviews where body language matters
2. **Speak Clearly**: Gemini can hear your voice through the microphone
3. **Be Professional**: Respond as you would in a real interview
4. **Take Notes**: Gemini's feedback can help improve your interview skills

## Note

The Live API is experimental and may change in future versions. The script has been modified to work with the current google-genai library version.
