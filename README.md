# ET Study Space — Expanded A/L Engineering Technology platform

## Included in this build
- NIE 2017 syllabus map: Grade 12 (9 competencies) and Grade 13 (8 competencies)
- Sinhala-first topic map and learning notes
- 17 lesson modules across the Grade 12 and 13 syllabus areas
- 25 original practice MCQs with explanations (clearly not official past-paper questions)
- Interactive DC Ohm's-law circuit (voltage/resistance controls, switch, current and power calculations)
- Four-stroke engine teaching sequence
- Pump flow diagram and hydroelectric energy conversion sequence
- Sinhala AI tutor UI with Express backend endpoint
- AI tutor instructions: Sinhala, English technical terms in brackets, step-by-step calculations, uncertainty handling
- Personal notes, lesson completion, bookmarks, local browser persistence, JSON backup
- Responsive pastel-pink interface and dark mode

## Important verification note
The syllabus map is based on the NIE A/L Engineering Technology syllabus (2017 implementation) and its Grade 13 teacher guide. The Grade 12 and Grade 13 units/competencies shown are sourced from the official NIE document, but the 17 teaching modules and 25 MCQs are original study-support content, not NIE-published lesson text or official examination questions. A subject teacher should review the teaching explanations and question answers before using them as authoritative exam material.

## Official source documents
- NIE Engineering Technology syllabus, Grades 12–13 (implemented from 2017): https://nie.lk/pdffiles/tg/sALSyl%20EngTec.pdf
- NIE Grade 13 Engineering Technology Teacher Guide (2017): https://nie.lk/pdffiles/tg/sGr13TG%20EngiTech.pdf
- NIE other materials page (includes Grade 12 and Grade 13 Engineering Technology practical activity manuals): https://nie.lk/showom2
- Department of Examinations evaluation reports and question-paper resources: https://www.doenets.lk/evaluationreports
- Example Department of Examinations ET past paper (2019 old syllabus): https://www.doenets.lk/documents/past-papers/65E1-2%28OLD%29.pdf

The syllabus file itself states it is the 2017 implementation. Always check NIE for a newer revision before relying on it for a future exam year.

## Requirements
- Node.js 18+ (current LTS recommended)
- npm
- OpenAI API key for the AI tutor (optional; other website features work without it)

## Install and run
1. Extract the ZIP.
2. Open the project folder in VS Code or a terminal.
3. Install packages:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env`.
5. Put your API key in `.env`:

   ```env
   OPENAI_API_KEY=your_real_api_key
   OPENAI_MODEL=gpt-4.1-mini
   API_PORT=8787
   ```

6. Run both frontend and tutor backend:

   ```bash
   npm run dev
   ```

7. Open `http://localhost:5173`.

If you do not configure the API key, the website still runs; the tutor page explains that the AI service is not configured. Never commit `.env` or expose your API key in frontend code.

## Build
```bash
npm run build
npm run preview
```
For deployment, host the built `dist/` frontend and the Express server separately (or configure a single Node host to serve both). Set the same environment variables securely on the server.

## Edit content
- `src/content.json`: syllabus competencies, lesson content and question bank.
- `src/App.jsx`: interface and interactions.
- `src/styles.css`: design.
- `server/index.js`: AI tutor API and tutor instructions.

## Limitations / next production tasks
This is an expanded working educational starter, not yet a complete official content archive. It does not include scanned or reproduced past-paper PDFs, official marking schemes, student login/cloud sync, admin publishing workflow, or a full question bank for every competency level. Add past papers only from authorized sources and preserve their year/paper identifiers. Have a qualified ET teacher verify all lesson content and answer keys. Local notes/bookmarks/progress are stored in the browser; export a backup regularly.
