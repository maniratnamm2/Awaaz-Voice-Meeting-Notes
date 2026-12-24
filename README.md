# 🎙️ Awaaz — Voice Meeting Notes

**Record meetings. Convert conversations into transcripts. Turn discussions into actionable notes.**

Awaaz is a cross-platform mobile app for recording office meetings, turning speech into a transcript, and organizing the result as editable notes. It is built with React Native, Expo SDK 58, and TypeScript.

The app focuses on a practical meeting workflow: capture audio, transcribe it with a selected provider, edit notes, review timestamped transcript segments, and export or share the result. 

## ✨ Features

## 📱 Application Screenshots

Explore the Awaaz interface and its core meeting workflows.

### Home — Meeting Dashboard
Browse, search, and manage recorded meetings.

<img width="250" alt="Home Screen" src="https://github.com/user-attachments/assets/806393d9-7645-46ce-86b7-bc0fb564b4aa" />

### Meeting Notes
Edit notes, review meeting details, and manage action items.

<img width="250" alt="Note Detail Screen" src="https://github.com/user-attachments/assets/0e34e1a0-0a17-42c3-8d6e-594cc18d1275" />

### Audio Recording
Record meetings with a live timer and waveform visualization.

<img width="250" alt="Recorder Screen" src="https://github.com/user-attachments/assets/56298922-49a6-42f5-ac7c-ad514a3dbe39" />


- **Voice recording:** mono, 16 kHz AAC audio with a live timer and waveform, plus pause, resume, finish, and discard controls.
- **Transcription providers:**
  - **Groq Whisper:** cloud transcription with timestamped segments using a user-supplied API key.
  - **Google Gemini:** cloud transcription, with optional summary and action-item generation using a user-supplied API key.
  - **Demo mode:** generates sample meeting content locally to preview the notes workflow without a key. It does not transcribe the captured audio.
  - **On-device STT:** provider option is listed, but its speech-recognition adapter is not implemented in this project yet.
- **Notes and transcript:** edit notes and summary, browse timestamped segments, jump to a segment in the audio, or append it to notes.
- **Audio playback:** play/pause, seek by 10 seconds, and view playback progress.
- **Meeting management:** search meetings, view recording details, and delete notes along with their associated audio file.
- **Export and sharing:** copy notes as plain text or Markdown, or open the device share sheet.
- **Language selection:** choose a supported language or use auto-detect.

## AI and API integration

This project integrates third-party AI services into a complete mobile workflow:

- **Groq Whisper API:** sends recorded audio for AI speech recognition and maps the response into timestamped transcript segments.
- **Google Gemini API:** sends audio for transcription and can optionally return a meeting summary and extracted action items. Requests include language guidance and ask Gemini for structured JSON output.
- **Provider integration:** builds provider-specific requests, validates required keys and audio size limits, parses responses, and reports actionable errors such as invalid keys and rate limits.
- **Credential handling:** users can enter their own API keys in Settings. Keys are stored with SecureStore on iOS/Android and AsyncStorage on web; no real key is required or included in the repository.
- **Demo mode:** provides sample meeting content locally to preview the workflow. It is not an AI model and does not transcribe the recording.


### 🎤 Audio Recording
- Record mono audio in 16 kHz AAC format.
- Live recording timer and audio waveform visualization.
- Pause, resume, finish, and discard recording controls.
- Local audio file management.

### 🤖 Multiple Transcription Providers

| Provider | Capabilities |
|---|---|
| Groq Whisper | Cloud transcription with timestamped segments. |
| Google Gemini | Cloud transcription with optional meeting summaries and action items. |
| Demo Mode | Generates sample meeting content locally without requiring an API key. |
| On-device STT | Provider option available; speech recognition adapter is not yet implemented. |

Users can configure their own API keys through application settings.

### 📝 Meeting Notes & Transcript
- Edit meeting notes and generated summaries.
- Browse timestamped transcript segments.
- Jump to specific segments in the audio.
- Append selected transcript segments to notes.

### 🔊 Audio Playback
- Play and pause recorded audio.
- Seek forward and backward by 10 seconds.
- View playback progress.

### 📂 Meeting Management
- Browse and search saved meetings.
- View recording details and transcripts.
- Delete meetings along with their associated audio files.

### 📤 Export & Sharing
- Copy notes as plain text.
- Export notes in Markdown format.
- Share meeting notes through the native device share sheet.

### 🌐 Language Support
- Select from supported transcription languages.
- Use automatic language detection.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Framework | React Native 0.88, Expo SDK 58 |
| Language | TypeScript |
| State Management | React Hooks |
| Audio Recording & Playback | expo-audio |
| File Management | expo-file-system |
| Local Persistence | AsyncStorage |
| Secure Storage | Expo SecureStore |
| Clipboard | Expo Clipboard |
| Sharing | React Native Share |
| APIs | Groq Whisper API, Google Gemini API |
| Development | Expo CLI, npm |

---

## 🏗️ Application Architecture

Awaaz follows a component-based architecture with a centralized application state and service-based separation.

```text
index.ts
└── App.tsx
    ├── HomeScreen
    │   ├── Search meetings
    │   ├── Browse saved meetings
    │   └── Start recording
    │
    ├── RecorderScreen
    │   ├── Audio recording
    │   ├── Recording controls
    │   └── Transcription workflow
    │
    ├── NoteDetailScreen
    │   ├── Audio playback
    │   ├── Transcript review
    │   ├── Notes editing
    │   └── Export and sharing
    │
    └── SettingsModal
        ├── Provider configuration
        ├── API key management
        ├── Language preferences
        └── Summary settings

src/
├── components/
├── constants/
├── screens/
├── services/
├── styles/
├── theme/
├── types/
└── utils/
```

### State Management & Data Flow

- `App.tsx` acts as the application-level state owner.
- Meeting data and settings are hydrated from local storage.
- Screen components receive data and callbacks through typed props.
- Screen-level actions communicate changes through callbacks.
- The root component updates application state and persists changes through the storage service.
- A lightweight route state handles screen transitions without requiring a navigation library.

---

## 🚀 Getting Started

### Prerequisites

- Node.js compatible with the installed Expo SDK.
- npm.
- Expo Go for basic iOS and Android testing.

### Installation

```bash
git clone https://github.com/maniratnamm2/Awaaz-Voice-Meeting-Notes.git

cd Awaaz-Voice-Meeting-Notes

npm install
```

### Run the Application

```bash
npx expo start
```

Platform-specific commands:

```bash
npm run ios
npm run android
npm run web
```

Use the Expo CLI prompts to launch the application on your preferred platform.

### Configure Transcription Providers

1. Open the application.
2. Navigate to **Settings**.
3. Select Demo Mode, Groq Whisper, or Google Gemini.
4. For cloud transcription, provide the corresponding API key.
5. Select a preferred transcription language or enable auto-detection.

### Try Demo Mode

Demo Mode allows you to explore the meeting workflow without configuring external API credentials.

1. Select Demo Mode.
2. Record a short meeting.
3. Finish the recording.
4. Review the generated sample meeting content.
5. Explore editing, playback, transcript navigation, and sharing.

**Note:** Demo Mode generates sample content locally. It does not transcribe the recorded audio.

---

## 🔐 Data Storage & Privacy

Awaaz uses local storage and external transcription providers depending on the selected workflow.

| Data | Storage |
|---|---|
| Meeting metadata | AsyncStorage |
| Meeting notes and transcripts | AsyncStorage |
| Recorded audio | App document storage |
| API keys on iOS/Android | Expo SecureStore |
| API keys on Web | AsyncStorage |
| Application preferences | AsyncStorage |

### Audio Processing

- Meeting metadata and notes remain stored locally.
- Audio recordings are saved in the application's document storage.
- When Groq or Gemini is selected and transcription is initiated, the recorded audio is uploaded to the selected provider.
- Demo Mode does not upload audio.

### API Key Configuration

The application supports API keys through Settings or Expo environment variables:

```env
EXPO_PUBLIC_GROQ_API_KEY=your_groq_api_key
EXPO_PUBLIC_GEMINI_API_KEY=your_gemini_api_key
```

**Security consideration:** Expo public environment variables are bundled into client-side application code and must not be treated as secure production secrets. For production deployments, a backend proxy with appropriate authentication and secret management is recommended.

---

## ⚡ Engineering Considerations

The application incorporates several practical React Native engineering patterns:

- **Efficient list rendering:** Uses `FlatList` for meeting collections.
- **Memoized computations:** Uses React memoization patterns for derived values.
- **Debounced persistence:** Reduces unnecessary meeting-data writes during editing.
- **Typed domain models:** Uses TypeScript interfaces and types for meetings, settings, routes, and providers.
- **Platform-specific storage:** Uses SecureStore on native platforms and AsyncStorage on web.
- **Service separation:** Keeps audio configuration, transcription integrations, and persistence logic outside screen components.
- **Error handling:** Handles transcription failures and user-facing API errors.

---

## 🧪 Verification

Run TypeScript validation:

```bash
npx tsc --noEmit
```

Inspect the public Expo configuration:

```bash
npx expo config --type public
```

---

## 💡 Skills Demonstrated

- React Native and Expo application development.
- TypeScript and strongly typed component interfaces.
- React Hooks and application-level state management.
- REST API integration with Groq and Google Gemini.
- Audio recording, playback, permissions, and file handling.
- Local persistence and platform-specific secure storage.
- Component-based architecture and reusable UI development.
- Performance-conscious rendering and debounced persistence.
- Cross-platform development for iOS, Android, and Web.
- Accessibility labels and user-focused interaction design.
- API integration, response parsing, and error handling.

---

## 💼 Additional Professional Engineering Experience

Separate from the Awaaz project, my professional experience includes building and scaling HDFC Bank's flagship mobile banking application.

**Key engineering contributions:**

- Delivered frontend features across Mutual Funds, Deposits, Credit Cards, and Debit Cards.
- Improved application load time by approximately **30%**, from 2.4 seconds to 1.7 seconds, validated using React Native Profiler and API logs.
- Improved screen-rendering performance by approximately **35%** through Redux selector optimization and reducing unnecessary component re-renders.
- Diagnosed iOS crashes using application logs and crash reports to improve production reliability.
- Led a 10+ member engineering team toward 90% WCAG 2.2-aligned accessibility coverage, including TalkBack, VoiceOver, and screen-reader support.
- Reviewed Checkmarx SAST reports and remediated security vulnerabilities before production releases.
- Mentored engineers through code reviews, coding standards, and release-readiness practices.

*These achievements represent separate professional experience and are not measurements or audit results for Awaaz.*

---

## 👨‍💻 Author

**Mani Ratna M.**

Frontend Engineer | React Native Developer | Technical Engineering Manager

- GitHub: https://github.com/maniratnamm2
- Portfolio: https://mani-portfolio-mu-dun.vercel.app/
- LinkedIn: https://linkedin.com/in/mani-ratna-a8b419346
