# 🤖 Jarvis – AI Voice Assistant

Jarvis is a Python-based voice assistant that listens to voice commands, recognizes speech, and performs tasks such as opening websites and playing music. It uses speech recognition and text-to-speech technologies to provide a hands-free user experience.

## ✨ Features

- **Voice Activation:** Activates when the user says "Jarvis".
- **Speech Recognition:** Converts spoken commands into text using Google Speech Recognition.
- **Text-to-Speech:** Responds verbally using `pyttsx3`.
- **Website Navigation:** Opens popular websites through voice commands.
- **Music Playback:** Plays songs using predefined links stored in a custom music library.

## 🛠️ Tech Stack

- Python
- SpeechRecognition
- PyAudio
- pyttsx3
- OpenAI Python SDK
- Webbrowser

## 📁 Project Structure

```text
Jarvis/
│
├── main.py             # Main voice assistant program
├── client.py           # OpenAI client configuration
├── musiclibrary.py     # Music links and library
├── requirements.txt    # Project dependencies
├── .gitignore          # Files excluded from Git
└── README.md           # Project documentation
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/sanjana-991/Jarvis.git
cd Jarvis
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

If using OpenAI API integration, create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

Never upload your `.env` file or expose your API key.

### 6. Run the assistant

```bash
python main.py
```

## 🎤 Available Voice Commands

| Voice Command | Action |
|---|---|
| Jarvis | Activates the assistant |
| Open Google | Opens Google |
| Open Facebook | Opens Facebook |
| Open YouTube | Opens YouTube |
| Open LinkedIn | Opens LinkedIn |
| Play [song name] | Opens the corresponding music link |

## 📦 Dependencies

Main libraries used:

- `SpeechRecognition` – Speech-to-text conversion.
- `PyAudio` – Microphone input.
- `pyttsx3` – Text-to-speech conversion.
- `openai` – AI integration.
- `python-dotenv` – Environment variable management.

## 🚀 Future Improvements

- Add more natural conversational capabilities using OpenAI.
- Implement weather and news updates.
- Add system-level controls through voice commands.
- Improve wake-word detection.
- Add reminders and task management.
- Develop a graphical user interface.

## 👩‍💻 Author

**Sanjana Biyani**

GitHub: [sanjana-991](https://github.com/sanjana-991)

---

*Jarvis is an ongoing project built to explore Python automation, speech recognition, and AI-powered voice interaction.*
