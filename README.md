# PALASH AI (पलाश)
### AI-Powered Vernacular Pedagogy and Real-Time Translation Tool for Mother Tongue-Based Primary Education
**Smart India Hackathon Problem Statement 26042 | Government of Jharkhand**

PALASH AI bridges the critical language gap between Hindi-medium teachers and tribal children in rural Jharkhand schools (Santhal Pargana, Dumka, Kolhan, Ranchi). It provides real-time voice translation (Hindi ➔ Santali Ol Chiki), NIPUN Bharat-aligned bilingual worksheets, visual flashcards, quizzes, learning analytics, and offline synchronization for low-resource environments.

---

## Key Capabilities
1. **Real-Time Indic Voice Translation**: Hindi ASR ➔ IndicTrans2 Neural Translation (Santali Ol Chiki `sat_Olck`) ➔ Santali TTS audio playback under 3 seconds.
2. **NIPUN Bharat Aligned Pedagogy**: Curriculum-grounded bilingual worksheets, visual flashcards, and quizzes.
3. **Offline-First Architecture**: Persistent storage, sync queue, retry mechanism, and cloud MongoDB Atlas synchronization.
4. **Calculated Concept Gap Analysis**: Dynamic weakness identification from actual student responses.
5. **Extensible Language Matrix**: Ready for Hindi ➔ Santali, Hindi ➔ Ho, Hindi ➔ Mundari.

---

## Monorepo Structure
- `/src`: Live interactive full-featured teacher dashboard with all 14 screens.
- `/backend`: Node.js + Express + TypeScript server with MongoDB Atlas Mongoose schemas.
- `/ai-service`: Python + FastAPI microservice with IndicTrans2, IndicConformer, and IndicTTS.
- `/mobile`: React Native + Expo + TypeScript mobile application.
- `/shared`: Shared TypeScript domain models and schemas.
- `/docker`: Dockerfiles and multi-container orchestrator.
- `/docs`: Architecture, API documentation, deployment, model setup, and demo guide.
