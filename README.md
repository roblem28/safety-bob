# Safety Bob — OSHA 1926 Voice Assistant

Voice-powered OSHA 29 CFR 1926 construction safety assistant using ElevenLabs Conversational AI.

## Features
- Live voice Q&A on OSHA 1926 construction standards
- Character switching (Safety Bob, Engineer Eva, Inspector Mike, Foreman Frank)
- 8 languages (English, Spanish, French, Portuguese, Chinese, Hindi, Arabic, German)
- OSHA subpart filtering (A–CC)
- Real-time transcript

## Setup

### 1. Create ElevenLabs Agent
1. Go to https://elevenlabs.io/app/conversational-ai
2. Create a new agent
3. Set the system prompt:
   ```
   You are a knowledgeable OSHA 1926 construction safety assistant.
   Answer questions about OSHA 29 CFR 1926 regulations.
   Always cite specific standard numbers (e.g., 1926.501(b)(1)).
   Keep answers practical and construction-worker friendly.
   ```
4. Under **Knowledge Base**, upload the OSHA 1926 PDF (see below)
5. Enable **RAG** toggle
6. Copy the **Agent ID**

### 2. Upload OSHA 1926 Knowledge Base
Download the full OSHA 1926 text:
- https://www.osha.gov/laws-regs/regulations/standardnumber/1926
- Or use the PDF: https://www.osha.gov/sites/default/files/publications/osha3252.pdf

Upload to your ElevenLabs agent's Knowledge Base section (max 20MB / 300k chars for non-enterprise).

For larger coverage, split by subpart and upload multiple documents.

### 3. Run Locally
```bash
npm run dev
# Opens at http://localhost:3000
```
Enter your Agent ID in the setup modal on first load.

### 4. Deploy to Netlify
```bash
# Push to GitHub, then connect repo in Netlify
# Or drag-drop the /public folder at https://app.netlify.com/drop
```
Netlify config is already in `netlify.toml`.

## Architecture
```
safety-bob/
├── public/
│   └── index.html      # Full app (HTML + CSS + JS)
├── netlify.toml         # Netlify deploy config
├── package.json
└── README.md
```

## Security Note
The Agent ID is public-facing. For production, use a signed URL endpoint
to keep your ElevenLabs API key server-side. The app supports this via
the "Signed URL Endpoint" field in setup.

## Roadmap
- [ ] Mobile app (React Native / Capacitor)
- [ ] Offline OSHA reference cache
- [ ] Voice ID per character
- [ ] Toolbox talk generator
- [ ] Incident report assistant
