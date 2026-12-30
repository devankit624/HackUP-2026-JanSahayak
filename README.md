<div align="center">

# 🇮🇳 JanSahayak AI

### Your multilingual AI guide to Indian government services

**Discover schemes · Understand eligibility · Prepare documents · Apply with confidence**

<p>
  <img src="https://img.shields.io/badge/Hackathon-Hack%20Uttar%20Pradesh%202026-orange?style=for-the-badge" alt="Hack Uttar Pradesh 2026" />
  <img src="https://img.shields.io/badge/Track-AI%20for%20Bharat%20%26%20Vernacular%20Tech-blue?style=for-the-badge" alt="AI for Bharat and Vernacular Tech" />
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" alt="In Development" />
</p>

<p>
  <a href="https://github.com/devankit624">GitHub Profile</a> ·
  <a href="https://www.myscheme.gov.in/">myScheme</a> ·
  <a href="https://www.india.gov.in/">National Portal of India</a>
</p>

**Maintained and managed by [@devankit624](https://github.com/devankit624)**

</div>

---

## 🌟 Overview

**JanSahayak AI** is a proposed voice-first, multilingual government-services assistant designed to make public information easier to understand and access. It aims to help citizens discover potentially relevant government schemes, understand published eligibility criteria, prepare document checklists, and find official application portals through natural-language conversations.

The initial experience is planned around **Hindi, English, and Hinglish**, with an architecture that can be extended to additional Indian languages.

> **Our mission:** Make government-service information more understandable, accessible, and actionable for every citizen.

> **Project status:** This repository documents the project direction and planned implementation. Features and integrations should be considered in development until they are implemented and tested in the application.

## 🎯 Problem Statement

Government scheme information is spread across multiple portals and can be difficult to navigate. Citizens may struggle to:

- Discover schemes relevant to their circumstances.
- Understand eligibility rules written in formal or technical language.
- Identify the documents required for an application.
- Follow the correct application process.
- Find and distinguish official portals from unofficial sources.
- Access information comfortably in their preferred language.

## 💡 Proposed Solution

JanSahayak AI aims to turn complex public-service information into clear, conversational guidance. The intended user journey is:

1. A citizen asks a question using text or voice.
2. The assistant understands the preferred language and intent.
3. It asks relevant follow-up questions when important information is missing.
4. It searches a curated knowledge base built from verified public sources.
5. It explains potentially relevant schemes and published eligibility criteria.
6. It prepares a scheme-specific document checklist.
7. It provides step-by-step guidance and links to official portals.

The assistant provides **guidance only**. It does not make government decisions, submit applications, or guarantee eligibility.

## ✨ Planned Features

| Feature | Description | Status |
|---|---|---|
| 🗣️ Multilingual assistant | Hindi, English and Hinglish conversations | Planned |
| 🔎 Scheme discovery | Find potentially relevant public schemes | Planned |
| ✅ Eligibility guidance | Compare user-provided details with published criteria | Planned |
| 📄 Document checklist | Organize scheme-specific document requirements | Planned |
| 🧭 Application navigator | Explain steps and link to official portals | Planned |
| 🎙️ Voice interaction | Speech input and spoken responses | Planned |
| 👤 Citizen dashboard | Saved schemes, checklists and conversation history | Planned |
| 🔗 Source transparency | Show official references and verification dates | Planned |

Update this table as features are implemented, tested, and deployed. Do not mark a feature complete based only on a mock-up.

## 🧰 Technology Stack

The following is the **proposed technology stack**. It is not a claim that every service is already integrated.

### Application and AI

<p>
  <img src="https://img.shields.io/badge/Google%20AI%20Studio-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google AI Studio" />
  <img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

- **Google AI Studio** — development and prototyping environment.
- **Gemini API** — proposed language understanding and response generation layer.
- **React + TypeScript** — proposed frontend application.
- **Tailwind CSS** — proposed responsive interface styling.

### Backend, database and deployment

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Firestore-FF6F00?style=for-the-badge&logo=firebase&logoColor=white" alt="Cloud Firestore" />
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Run" />
</p>

- **Node.js server runtime** — proposed server-side API layer.
- **Firebase Authentication** — planned user authentication, if enabled.
- **Cloud Firestore** — planned storage for profiles, saved schemes, checklists and conversations.
- **Google Cloud Run** — possible deployment target.

### Dataset development and evaluation

<p>
  <img src="https://img.shields.io/badge/Adaption_Labs-Adaptive_Data-7B61FF?style=for-the-badge" alt="Adaption Labs Adaptive Data" />
  <img src="https://img.shields.io/badge/AI_Dataset-Instruction_Tuning-0A7B83?style=for-the-badge" alt="Instruction dataset" />
</p>

- **Adaption Labs — Adaptive Data** — being explored to create and refine Hindi, English and Hinglish instruction examples for government-service conversations.
- **Dataset validation** — examples containing factual scheme information must be checked against official sources.
- **Adaptive Intelligence / AutoScientist** — optional future model experimentation; not required for the first working version.
- **Adaptive Interfaces** — may be used to inspect or visualize datasets and evaluation results.

### Voice capabilities

Speech-to-text and text-to-speech are planned capabilities. The specific provider and implementation should be documented after integration and testing.

## 🏗️ Proposed Architecture

```mermaid
flowchart TD
    A[Citizen: Voice or Text] --> B[React + TypeScript Interface]
    B --> C[Server-side API]
    C --> D[Gemini API]
    C --> E[Verified Scheme Knowledge Base]
    E --> F[Official Government Sources]
    C --> G[Firebase Authentication]
    C --> H[Cloud Firestore]
    D --> I[Grounded Multilingual Response]
    I --> B
    B --> J[Eligibility Guidance and Document Checklist]
    J --> K[Official Application Portal]
```

The AI layer should answer from a curated knowledge base and provide source references. The model must not be treated as the authority for current eligibility rules, deadlines, benefit amounts, or application status.

## 📚 Intended Information Sources

The project intends to prioritize official government sources, including:

- [myScheme — Government schemes](https://www.myscheme.gov.in/)
- [National Portal of India](https://www.india.gov.in/)
- [Uttar Pradesh Government](https://up.gov.in/)
- [National Scholarship Portal](https://scholarships.gov.in/) — where relevant to scholarship guidance.

Before collecting, importing, or redistributing information, review each source's terms, access rules, and available APIs. Store the source URL and the date each scheme record was last checked. Never imply that a source has been verified unless it has actually been reviewed.

## 🧪 Dataset Plan

The initial dataset is intended to contain realistic instruction-response examples covering:

- Scheme discovery and user intent.
- Eligibility questions and clarifying follow-ups.
- Document checklist requests.
- Application process guidance.
- Hindi, English and Hinglish phrasing.
- Unclear, incomplete, or out-of-scope questions.
- Privacy-preserving responses and safe refusal behaviour.

Dataset examples should teach the assistant how to communicate responsibly. **Do not use generated examples as the source of truth for scheme facts.** Verify names, criteria, benefits, documents, deadlines and URLs against official sources before using them in factual responses.

## 🚀 Getting Started

This project is under active development. The commands below are a typical React/Vite workflow; confirm that the generated application uses these scripts before relying on them.

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Gemini API key, if Gemini integration is enabled
- A Firebase project, if Firebase features are enabled

### Local setup

```bash
# Clone the repository
git clone https://github.com/devankit624/hack-uttar-pradesh-2026-jansahayak-ai.git

# Enter the project directory
cd hack-uttar-pradesh-2026-jansahayak-ai

# Install dependencies
npm install

# Start the development server (if the project defines this script)
npm run dev
```

### Environment variables

Create a `.env.local` file in the project root and use the variable names expected by the actual application.

Example placeholder:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep real API keys and private credentials out of source control. Add `.env.local` to `.gitignore`. For production, use server-side environment variables or a secrets manager. Never expose a private Gemini key in client-side code.

## 🗺️ Development Roadmap

- [ ] Build the responsive citizen-facing application.
- [ ] Integrate Gemini through a secure server-side endpoint.
- [ ] Curate an initial collection of verified government schemes.
- [ ] Create and review Hindi-English-Hinglish instruction examples using Adaption Adaptive Data.
- [ ] Implement scheme discovery and eligibility guidance.
- [ ] Add document checklists and official application links.
- [ ] Add voice input and spoken responses.
- [ ] Add Firebase authentication and saved user information, if required.
- [ ] Test factual accuracy, language quality, accessibility and failure cases.
- [ ] Deploy a public demo and record a short walkthrough.

## 🛡️ Responsible AI, Privacy and Limitations

JanSahayak AI is an informational assistant, **not a government authority**.

- It does not approve applications or guarantee eligibility.
- It must not invent scheme details, benefits, deadlines, document requirements or URLs.
- It should cite the official source and show a last-verified date where available.
- If a source is missing, outdated or unclear, it should say so and direct users to the relevant official department.
- It should not ask users to share Aadhaar numbers, OTPs, passwords, bank credentials or unnecessary sensitive personal information.
- Users should verify important details on the official portal before applying.
- Do not store personal information unless it is necessary, disclosed and appropriately protected.

## 🤝 Contributing

Suggestions, bug reports and contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Make focused changes and test them.
4. Commit with a clear message.
5. Push your branch and open a pull request.

Please do not commit API keys, credentials, private citizen data, or unverified scheme information.

## 👨‍💻 Maintainer

**[devankit624](https://github.com/devankit624)**

- GitHub: [github.com/devankit624](https://github.com/devankit624)
- Project: [JanSahayak AI](https://github.com/devankit624/hack-uttar-pradesh-2026-jansahayak-ai)

For project questions, bug reports or suggestions, please open an issue in the repository.

## 🏆 Hackathon

Built for **Hack Uttar Pradesh 2026**  
**Track:** AI for Bharat & Vernacular Tech

The project aims to improve access to public-service information through responsible, multilingual AI.

## 📄 License

A license has not yet been selected. Add a `LICENSE` file before presenting this project as open source. Until then, all rights remain with the respective copyright holder(s).

---

<div align="center">

**Made with 🇮🇳 for a more accessible Digital India**

*JanSahayak AI — Sahi jaankari, sahi disha.*

**Maintained by [@devankit624](https://github.com/devankit624)**

</div>
