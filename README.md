# 🎤 Audio Recognition Model

A powerful web application that combines speech-to-text transcription, translation, and text-to-speech synthesis using cutting-edge AI technologies. Built with FastAPI and modern web technologies.

## ✨ Features

- **🎵 Audio Input Methods**: Upload audio files or record directly from microphone
- **🗣️ Speech-to-Text**: High-quality transcription using Groq's Whisper Large V3 model
- **🌍 Multi-Language Translation**: Support for 60+ languages using Google Gemini AI
- **🔊 Text-to-Speech**: Natural-sounding speech synthesis using Microsoft Edge TTS
- **🔒 Privacy-Focused**: Audio files are processed locally and not stored
- **📱 Responsive Design**: Modern, mobile-friendly interface with beautiful UI
- **⚡ Real-time Processing**: Fast and efficient audio processing pipeline

## 🛠️ Technology Stack

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **Groq**: High-performance AI inference for speech transcription
- **Google Gemini AI**: Advanced language model for translation
- **Microsoft Edge TTS**: High-quality text-to-speech synthesis
- **Uvicorn**: ASGI server for production deployment

### Frontend
- **HTML5/CSS3**: Modern web standards with responsive design
- **Bootstrap 5**: UI framework for beautiful, mobile-first design
- **JavaScript**: Interactive features and audio recording
- **Web Audio API**: Browser-based audio recording and playback

## 🚀 Quick Start

### Prerequisites

- Python 3.11 or higher
- API keys for:
  - [Groq](https://console.groq.com/) (for speech transcription)
  - [Google AI Studio](https://aistudio.google.com/) (for translation)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Audio-Recognition-Model
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Run the application**
   ```bash
   uvicorn app:app --reload --host 0.0.0.0 --port 8000
   ```

5. **Open your browser**
   Navigate to `http://localhost:8000`

## 📖 Usage Guide

### 1. Audio Input
- **File Upload**: Click "Upload File" and select an audio file (supports all common audio formats)
- **Microphone Recording**: Click "Record Audio" and use your microphone to record directly

### 2. Language Selection
Choose from 60+ supported languages for translation and text-to-speech:
- European: English, French, German, Spanish, Italian, Portuguese, etc.
- Asian: Chinese, Japanese, Korean, Hindi, Thai, Vietnamese, etc.
- Middle Eastern: Arabic, Hebrew, Persian, Turkish, etc.
- African: Swahili, Zulu, Afrikaans, etc.

### 3. Processing
1. Select your target language
2. Click "Process Audio"
3. Wait for transcription and translation
4. Listen to the translated audio output

## 🔧 API Endpoints

### POST `/transcribe`
Transcribes audio files to text using Groq's Whisper model.

**Request:**
- `file`: Audio file (multipart/form-data)

**Response:**
- `text`: Transcribed text

### POST `/translate-tts`
Translates text and generates speech in the target language.

**Request:**
- `text`: Text to translate (form data)
- `target_language`: Target language name (form data)

**Response:**
- Audio file (WAV format) with translated speech

## 🌍 Supported Languages

The application supports 60+ languages including:

| Language | Code | Language | Code |
|----------|------|----------|------|
| English | en-US | French | fr-FR |
| Spanish | es-ES | German | de-DE |
| Italian | it-IT | Portuguese | pt-PT |
| Chinese | zh-CN | Japanese | ja-JP |
| Korean | ko-KR | Hindi | hi-IN |
| Arabic | ar-SA | Russian | ru-RU |
| Turkish | tr-TR | Dutch | nl-NL |
| Swedish | sv-SE | Norwegian | nb-NO |
| Danish | da-DK | Finnish | fi-FI |
| Polish | pl-PL | Czech | cs-CZ |
| Hungarian | hu-HU | Romanian | ro-RO |
| Bulgarian | bg-BG | Croatian | hr-HR |
| Serbian | sr-RS | Slovenian | sl-SI |
| Slovak | sk-SK | Lithuanian | lt-LT |
| Latvian | lv-LV | Estonian | et-EE |
| Greek | el-GR | Hebrew | he-IL |
| Thai | th-TH | Vietnamese | vi-VN |
| Indonesian | id-ID | Malay | ms-MY |
| Filipino | fil-PH | Bengali | bn-BD |
| Tamil | ta-IN | Telugu | te-IN |
| Kannada | kn-IN | Malayalam | ml-IN |
| Gujarati | gu-IN | Marathi | mr-IN |
| Punjabi | pa-IN | Urdu | ur-PK |
| Persian | fa-IR | Kazakh | kk-KZ |
| Uzbek | uz-UZ | Mongolian | mn-MN |
| Ukrainian | uk-UA | Belarusian | be-BY |
| Georgian | ka-GE | Armenian | hy-AM |
| Azerbaijani | az-AZ | Albanian | sq-AL |
| Macedonian | mk-MK | Bosnian | bs-BA |
| Catalan | ca-ES | Galician | gl-ES |
| Basque | eu-ES | Welsh | cy-GB |
| Irish | ga-IE | Icelandic | is-IS |
| Maltese | mt-MT | Amharic | am-ET |
| Swahili | sw-KE | Zulu | zu-ZA |
| Afrikaans | af-ZA | Xhosa | xh-ZA |
| Yoruba | yo-NG | Igbo | ig-NG |
| Hausa | ha-NG | Somali | so-SO |
| Oromo | om-ET | Tigrinya | ti-ET |
| Kinyarwanda | rw-RW | Kirundi | rn-BI |
| Malagasy | mg-MG | Sesotho | st-LS |
| Setswana | tn-BW | Chichewa | ny-MW |
| Kinyarwanda | rw-RW | Kirundi | rn-BI |
| Malagasy | mg-MG | Sesotho | st-LS |
| Setswana | tn-BW | Chichewa | ny-MW |

## 🔒 Privacy & Security

- **No Data Storage**: Audio files are processed in memory and deleted immediately
- **Local Processing**: All processing happens on your server
- **Secure API Keys**: Environment variables keep your API keys secure
- **CORS Support**: Configurable cross-origin resource sharing

## 🚀 Deployment

### Using Docker (Recommended)

1. **Build the Docker image**
   ```bash
   docker build -t audio-recognition-model .
   ```

2. **Run the container**
   ```bash
   docker run -p 8000:8000 --env-file .env audio-recognition-model
   ```

### Production Deployment

For production deployment, consider:
- Using a reverse proxy (Nginx)
- Setting up SSL/TLS certificates
- Configuring proper CORS origins
- Using a process manager (PM2, Supervisor)
- Setting up monitoring and logging

## 🐛 Troubleshooting

### Common Issues

1. **API Key Errors**
   - Ensure your `.env` file contains valid API keys
   - Check that the keys have sufficient credits/quota

2. **Audio Format Issues**
   - Supported formats: MP3, WAV, M4A, OGG, FLAC
   - Maximum file size: 25MB (Groq limit)

3. **Microphone Access**
   - Ensure your browser has permission to access the microphone
   - Use HTTPS in production (required for microphone access)

4. **Translation Errors**
   - Check your Gemini API key and quota
   - Ensure the target language is supported

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Groq](https://groq.com/) for high-performance AI inference
- [Google Gemini AI](https://ai.google.dev/) for advanced language models
- [Microsoft Edge TTS](https://github.com/rany2/edge-tts) for text-to-speech synthesis
- [FastAPI](https://fastapi.tiangolo.com/) for the web framework
- [Bootstrap](https://getbootstrap.com/) for the UI framework

## 📞 Support

If you encounter any issues or have questions:
- Open an issue on GitHub
- Check the troubleshooting section above
- Review the API documentation

---

**Made with ❤️ for the AI community**
