# react-native-voice-recorder

Production-grade WhatsApp-style voice message recorder for React Native. Works with **Expo** and **bare CLI**, reusable on **iOS** and **Android**.

## Features

| Feature | Status |
|---|:---:|
| Tap to record | ✅ |
| Hold to record + release to send | ✅ |
| Swipe left to cancel | ✅ |
| Swipe up to lock (hands-free) | ✅ |
| Pause / Resume recording | ✅ |
| Draft preview (play before send) | ✅ |
| Real-time waveform visualization | ✅ |
| Seekable waveform (tap/drag) | ✅ |
| Playback speed (1x / 1.5x / 2x) | ✅ |
| Remember playback position | ✅ |
| Max duration progress bar | ✅ |
| Min duration enforcement | ✅ |
| Haptic feedback | ✅ |
| Single file output | ✅ |
| Auto-cleanup on delete | ✅ |
| Dark / Light / Custom themes | ✅ |
| Headless hook for custom UI | ✅ |
| Imperative ref API | ✅ |
| Expo + bare RN CLI | ✅ |

## Installation

```bash
npm install react-native-voice-recorder
```

### Expo

```bash
npx expo install expo-av expo-file-system expo-haptics
```

### Bare React Native CLI

```bash
npm install react-native-audio-recorder-player
cd ios && pod install
```

## Quick Start

```tsx
import { VoiceRecorder } from 'react-native-voice-recorder';

export default function Chat() {
  return (
    <VoiceRecorder
      onSend={(uri, durationMs, waveformData) => {
        uploadToServer(uri);
      }}
      onDelete={() => console.log('Deleted')}
      theme="dark"
      mode="both"
    />
  );
}
```

## Three Usage Patterns

### 1. Drop-in Component

```tsx
<VoiceRecorder
  onSend={(uri, duration, waveform) => upload(uri)}
  onCancel={() => console.log('Cancelled')}
  onLock={() => console.log('Locked')}
  theme="dark"
  mode="both"        // 'tap' | 'hold' | 'both'
  maxDurationMs={120000}
  playbackSpeeds={[1, 1.5, 2]}
  enableSeek
/>
```

### 2. Headless Hook (custom UI)

```tsx
import { useVoiceRecorder } from 'react-native-voice-recorder';

function MyRecorder() {
  const {
    state, durationMs, amplitudes, playbackProgress,
    startRecording, pauseRecording, stopRecording,
    play, pausePlayback, seekTo, cyclePlaybackSpeed,
    send, deleteRecording, reset,
    isRecording, isPlaying, hasRecording,
  } = useVoiceRecorder({ maxDurationMs: 60000 });

  // Build completely custom UI
}
```

### 3. Programmatic Ref

```tsx
const ref = useRef<VoiceRecorderRef>(null);

ref.current?.startRecording();
ref.current?.stopRecording();
ref.current?.play();
ref.current?.setPlaybackSpeed(2);
ref.current?.send();
ref.current?.cancel();
ref.current?.getState();
ref.current?.getFileUri();
ref.current?.getWaveformData();
```

### 4. Bare React Native CLI

```tsx
import { VoiceRecorder, NativeAudioEngine } from 'react-native-voice-recorder';

<VoiceRecorder audioEngine={new NativeAudioEngine()} onSend={handleSend} />
```

## Props

### Callbacks

| Prop | Type | Description |
|---|---|---|
| `onSend` | `(uri, durationMs, waveformData) => void` | User sends recording |
| `onDelete` | `() => void` | Recording deleted |
| `onCancel` | `() => void` | Swipe-to-cancel triggered |
| `onLock` | `() => void` | Swipe-up-to-lock triggered |
| `onStateChange` | `(state) => void` | State change |
| `onAmplitude` | `(amp) => void` | Real-time amplitude (0-1) |
| `onRecordStart` | `() => void` | Recording begins |
| `onPermissionDenied` | `() => void` | Mic permission denied |
| `onError` | `(error) => void` | Any error |

### Configuration

| Prop | Type | Default | Description |
|---|---|---|---|
| `mode` | `'tap' \| 'hold' \| 'both'` | `'both'` | Interaction mode |
| `theme` | `'light' \| 'dark' \| Theme` | `'dark'` | Theme |
| `maxDurationMs` | `number` | `300000` | Max recording (5 min) |
| `minDurationMs` | `number` | `1000` | Min recording (1 sec) |
| `waveformBars` | `number` | `50` | Waveform bar count |
| `playbackSpeeds` | `PlaybackSpeed[]` | `[1, 1.5, 2]` | Speed options |
| `audioConfig` | `AudioConfig` | — | Recording settings |
| `audioEngine` | `AudioEngine` | auto | Custom audio engine |
| `cancelThreshold` | `number` | `100` | Swipe cancel distance (px) |
| `lockThreshold` | `number` | `80` | Swipe lock distance (px) |
| `disabled` | `boolean` | `false` | Disable component |

### UI Options

| Prop | Default | Description |
|---|---|---|
| `showTimer` | `true` | Timer display |
| `showWaveform` | `true` | Waveform bars |
| `showLockIndicator` | `true` | Lock hint on hold mode |
| `showCancelHint` | `true` | Slide-to-cancel text |
| `showDurationProgress` | `true` | Max duration progress bar |
| `showSpeedControl` | `true` | Playback speed button |
| `enableSeek` | `true` | Touch-to-seek on waveform |

### Custom Render

| Prop | Type |
|---|---|
| `renderIdle` | `() => ReactNode` |
| `renderRecording` | `(props) => ReactNode` |
| `renderPreview` | `(props) => ReactNode` |
| `icons` | `Partial<VoiceRecorderIcons>` |

## State Machine

```
idle → recording ↔ paused → previewing → playing ↔ playPaused
  ↑                                                      |
  └──────────── send / delete / cancel ──────────────────┘
```

## Permissions

Add to `app.json` (Expo):

```json
{
  "plugins": [
    ["expo-av", {
      "microphonePermission": "Allow app to access microphone."
    }]
  ]
}
```

## Running the Example

```bash
cd example
npm install
npx expo start
```

> Audio recording requires a physical device or development build.
> iOS Simulator has no microphone.

## License

MIT
# react-native-voice-recorder
