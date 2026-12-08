# PALASH AI - Demo Acceptance Test Walkthrough
Smart India Hackathon Problem Statement 26042 Acceptance Checklist

Follow this sequential flow to verify every requirement:

1. **Teacher Login**: View authenticated teacher profile: Suman Murmu, Dumka, Class 1-3.
2. **Select Class & Lesson**:
   - Class: Class 3
   - Subject: Environmental Studies (पर्यावरण और प्रकृति)
   - Topic: "Needs of Living Plants & Water" (EVS-3.2 NIPUN Outcome)
3. **Language Selection**:
   - Hindi → Santali (Ol Chiki)
4. **Live Voice Translation**:
   - Speak or type: *"बच्चों, पौधों को पानी क्यों चाहिए?"*
   - Real Hindi ASR displays transcript.
   - Real Neural Machine Translation generates authentic Santali in Ol Chiki script (`ᱫᱟᱨᱮ ᱡᱤᱣᱤᱫ ᱛᱟᱦᱮᱸᱱ ᱞᱟᱹᱜᱤᱫ ᱫᱟᱜ ᱟᱹᱰᱤ ᱞᱟᱹᱠᱛᱤᱜ-ᱟ᱾`) and Devanagari transliteration (`दारे जीविद ताहेन लागिद दाग आडी लाकतिग-आ`).
   - Listen to Santali voice synthesis.
   - Latency gauge displays exact calculated breakdown: ASR ms, MT ms, TTS ms, Total ms.
5. **AI Teaching Assistant**:
   - Teacher inputs pedagogical queries; receives vernacular classroom teaching guidance.
6. **Bilingual Worksheet Generator**:
   - Select Class 3, EVS-3.2, difficulty basic.
   - Generates authentic Hindi + Santali Ol Chiki printable worksheet with visual prompts.
   - Click "प्रिंट / डाउनलोड (Print/Download)" to view printable format.
7. **Visual Flashcards**:
   - Generates 6 bilingual cards with native words (`ᱫᱟᱜ` / पानी, `ᱫᱟᱨᱮ` / पेड़, `ᱦᱟᱥᱟ` / मिट्टी, `ᱥᱟᱠᱟᱢ` / पत्ता).
   - Click audio speaker to hear pronunciation.
8. **Interactive Quiz**:
   - Take the 4-question student quiz.
   - Submit answers; observe real grading (e.g. 3/4, 75%).
9. **Student Progress & Concept Gap Analysis**:
   - See dynamically computed accuracy rate.
   - Review automatically identified concept gaps and recommended vernacular pedagogical actions.
10. **Offline-First & Sync Queue Verification**:
   - Toggle "Offline Mode" switch to simulate network disconnection.
   - Complete an offline quiz.
   - Notice badge: *"1 activity waiting to sync"*.
   - Toggle back to "Online Mode".
   - Watch automatic sync queue process: *"Syncing 1 activity..."* → *"1 activity synced"*.
   - View updated records synchronized with cloud MongoDB store.
