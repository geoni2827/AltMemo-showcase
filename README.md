# AltMemo

A voice-memo iOS app with on-device speech transcription and AI text
correction, built by an indie developer.

## What it does

- Record voice memos (M4A/AAC) with Live Activity support for recording
  and transcription
- Transcribe fully on-device with multiple engines:
  - Qwen3-ASR 1.7B (MLX, GPU)
  - Cohere Transcribe 2 Nano (Core ML, Neural Engine)
  - Cohere Transcribe 2 2B (Core ML, CPU)
- Cloud transcription fallback (Whisper Large-v3) with automatic
  on-device fallback when cloud limits are hit
- AI correction, summarization, and quiz generation with a choice of
  on-device and cloud text models (Apple Foundation Models, Gemma,
  EXAONE, Qwen, and more)
- Automatic note titles generated on-device
- Segment-level playback: tap a transcript segment to hear that part
- Model downloads with parallel threads, background continuation, and resume
- Offline/online mode separation: private recordings never leave the
  device unless cloud mode is chosen

## Tech

- Swift / SwiftUI, iOS 18+
- Core ML, MLX, llama.cpp (GGUF) for on-device models
- Firebase (Auth, Firestore) for sync
- Google Drive backup via manual OAuth (PKCE)
- Built and shipped as unsigned IPAs for personal testing via SideStore

## Status

Actively developed. Source is private while the app is being prepared
for a wider release; this page is a public overview of the project.
