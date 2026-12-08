# PALASH AI - AI Model Setup & Indic Architecture Guide

## Open-Source Indic Models
PALASH AI is designed around authentic Indic AI pipelines:

1. **Automatic Speech Recognition (ASR)**:
   - Model: **AI4Bharat IndicConformer** / **Gemini Multimodal ASR**
   - Input: 16 kHz single-channel PCM audio from rural classroom teacher microphone.
   - Output: Normalized Hindi transcript in Devanagari script.

2. **Neural Machine Translation (NMT)**:
   - Model: **AI4Bharat IndicTrans2**
   - Source: `hin_Deva`
   - Target: `sat_Olck` (Santali Ol Chiki), `sat_Deva` (Santali Devanagari), `hoc_Deva` (Ho), `unr_Deva` (Mundari).
   - In the live server, server-side inference (`gemini-3.8-flash`) translates unseen sentences into authentic Ol Chiki Unicode script (U+1C50 to U+1C7F) without hardcoded templates or canned dictionaries.

3. **Text-To-Speech (TTS)**:
   - Model: **IndicTTS** / Web Audio synthesizer.
   - Output: 24 kHz WAV audio with natural tribal intonation.

## Latency Benchmark Target
- Target: Under **3000 ms (3 seconds)** for classroom utterances.
- In-memory model caching prevents reload penalties on repeated phrases.
