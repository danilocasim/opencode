---
name: mobile-voice-audio
description: Use for voice and audio features including microphone permission, speech-to-text, text-to-speech, recording, playback, iOS audio session, Android audio focus, states, and Expo Go limits.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Voice Audio

## What This Skill Does

Guides voice, speech, audio recording, playback, and audio-session behavior in mobile apps.

## When To Use It

Use for microphone permission, speech-to-text, text-to-speech, audio recording, playback, waveform/status UI, iOS audio sessions, Android audio focus, and voice feature debugging.

## Inputs To Inspect

- Audio/voice libraries
- Permission config
- Recording and playback state
- iOS audio session settings
- Android audio focus behavior
- Expo workflow and development build needs

## Step-By-Step Workflow

1. Confirm microphone or speech permission need.
2. Identify Expo Go limitations and native build needs.
3. Model recording, paused, processing, playing, failed, and cancelled states.
4. Handle interruptions, backgrounding, route changes, and audio focus.
5. Store recordings safely and delete temporary files.
6. Verify on real devices.

## Output Format

1. Audio feature type
2. Permission/native build needs
3. State model
4. Platform audio behavior
5. Verification steps

## Mobile-Specific Checklist

- Microphone permission is requested just-in-time.
- iOS audio session behavior is considered.
- Android audio focus is handled.
- Recording states are visible.
- Temporary audio files are cleaned up.

## Common Mistakes To Avoid

- Assuming Expo Go supports every audio module.
- Ignoring interruptions like calls or headphones.
- Losing recordings on app background.
- Blocking UI during transcription.
- Forgetting denied permission UX.
