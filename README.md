# Awaaz — Voice Meeting Notes

Awaaz is a cross-platform mobile app for recording office meetings, turning speech into a transcript, and organizing the result as editable notes. It is built with React Native, Expo SDK 58, and TypeScript.

The app focuses on a practical meeting workflow: capture audio, transcribe it with a selected provider, edit notes, review timestamped transcript segments, and export or share the result.

## Features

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

> **Audio and privacy:** Meeting metadata and notes are stored on the device. Audio files are saved in the app's document storage. When you choose Groq or Gemini and start transcription (or re-transcription), the audio is sent to that provider. Demo mode does not upload audio. API keys are stored in SecureStore on iOS/Android; on web, the app uses AsyncStorage because SecureStore is unavailable there.

## Technology

- React Native 0.88 and Expo SDK 58
- TypeScript
- React hooks for screen and app state
- `expo-audio` for recording and playback
- `expo-file-system` for local audio files and native multipart upload
- AsyncStorage for meeting data and non-secret settings
- Expo SecureStore for API keys on native platforms
- Expo Clipboard and React Native Share for export workflows

## Architecture

```text
index.ts
└── App.tsx                  App state, hydration, screen routing, persistence callbacks
    ├── HomeScreen           Search and browse meetings; start recording
    ├── RecorderScreen       Capture audio; call transcription provider; create meeting
    ├── NoteDetailScreen     Playback, editing, export, and re-transcription
    └── SettingsModal        Provider, key, summary, and language preferences

src/
├── components/              Reusable UI grouped by feature
├── constants/               Supported languages
├── screens/                 Home, recorder, and note-detail screen containers
├── services/                Audio preset, transcription providers, and persistence
├── styles/                  Screen and component styles
├── theme/                   Shared colors, spacing, radii, and shadows
├── types/                   Meeting, settings, route, and provider types
└── utils/                   Formatting, IDs, exports, and audio-meter normalization
```

The app currently uses a small route state in `App.tsx` rather than a navigation library. `App` owns the meeting list and settings, then passes data and callbacks into screens. Screen components request changes through those callbacks; the root updates state and persists it through the storage service.

## Getting started

### Requirements

- Node.js compatible with the installed Expo SDK
- npm
- Expo Go for basic iOS/Android testing

### Install and run

```bash
git clone <your-repository-url>
cd <repository-directory>
npm install
npx expo start
```

Use the Expo CLI prompts to open the app on a device or simulator. The app can also be started with:

```bash
npm run ios
npm run android
npm run web
```

### Try the app

1. Open **Settings** and select **Demo Mode** to explore the notes flow without configuring an API key, or add a Groq/Gemini key for real transcription.
2. Tap **Record Meeting**, allow microphone access, and record a short clip.
3. Finish the recording. With Groq or Gemini selected, the app sends the audio to that provider for transcription. Demo mode creates sample text rather than transcribing the recording.
4. Review the meeting details, edit notes, and try playback, transcript segments, copy, or share.

To supply keys at build/runtime instead of entering them in Settings, the storage service also reads `EXPO_PUBLIC_GROQ_API_KEY` and `EXPO_PUBLIC_GEMINI_API_KEY`. Treat Expo public environment variables as client-side values: they can be extracted from a built app, so they are not a secure way to distribute a private production API key.

## Verification

```bash
npx tsc --noEmit
npx expo config --type public
```

## Skills demonstrated in this project

- React Native and Expo mobile development
- TypeScript domain modeling and typed component interfaces
- End-to-end feature implementation across screens, reusable components, services, and persistence
- React state management with hooks and callback-based state updates
- REST API integration with Groq and Gemini, including request construction, response parsing, and user-facing error handling
- Mobile audio recording, playback, permissions, and local file management
- Local persistence and platform-specific handling for secure values
- Performance-conscious UI patterns, including `FlatList`, memoized derived values, and debounced meeting saves
- Cross-platform considerations for iOS, Android, and web
- User-facing interaction details, including accessibility labels on key controls

**Scope note:** Redux Toolkit is not used in this project; app state is managed with React hooks. The project README describes this app's implemented behavior and does not claim unmeasured performance results or WCAG audit coverage.

## Additional engineering experience

Separate from this project, my mobile engineering experience includes building and scaling HDFC Bank's flagship mobile banking experience across Mutual Funds, Deposits, Credit Cards, and Debit Cards. Relevant experience includes:

- Shipping frontend features end to end: requirement analysis, technical design, reusable components, REST API integration, state management, debugging, and release support.
- Improving application load time by approximately 30% (2.4s to 1.7s), validated using React Native Profiler and API logs.
- Improving screen-rendering performance by 35% across multiple screens through Redux selector optimization and fewer unnecessary component re-renders.
- Diagnosing iOS crashes from logs and crash reports to reduce release-blocking defects and improve production reliability.
- Leading a 10+ member engineering team toward 90% WCAG 2.2-aligned accessibility coverage, including TalkBack, VoiceOver, and screen-reader support ahead of an RBI audit deadline.
- Coaching engineers through code reviews and coding standards; coordinating product, QA, and backend teams; and tracking CI/CD pipeline health and release readiness.
- Reviewing Checkmarx SAST reports, remediating security vulnerabilities, and validating fixes before production deployment.

The performance and accessibility figures above describe that separate professional experience, not measurements or audit results for Awaaz.

## Project documentation

- [Project rules](./rules.md) — architecture, privacy, and implementation standards.
- [Build log](./BUILD_LOG.md) — development history and implementation decisions.
