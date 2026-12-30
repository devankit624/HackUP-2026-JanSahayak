::: {align="center"}
# 🇮🇳 JanSahayak AI

### Your multilingual AI guide to Indian government services

**Discover schemes · Understand eligibility · Prepare documents · Apply
with confidence**

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Hackathon-Hack%20Uttar%20Pradesh%202026-orange?style=for-the-badge" alt="Hack Uttar Pradesh 2026" />`{=html}
`<img src="https://img.shields.io/badge/Track-AI%20for%20Bharat%20%26%20Vernacular%20Tech-blue?style=for-the-badge" alt="AI for Bharat and Vernacular Tech" />`{=html}
`<img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" alt="In Development" />`{=html}
```{=html}
</p>
```
```{=html}
<p>
```
`<a href="#-overview">`{=html}Overview`</a>`{=html} •
`<a href="#-key-features">`{=html}Features`</a>`{=html} •
`<a href="#-technology-stack">`{=html}Tech Stack`</a>`{=html} •
`<a href="#-architecture">`{=html}Architecture`</a>`{=html} •
`<a href="#-getting-started">`{=html}Getting Started`</a>`{=html} •
`<a href="#-responsible-ai">`{=html}Responsible AI`</a>`{=html}
```{=html}
</p>
```
:::

------------------------------------------------------------------------

## 🌟 Overview

**JanSahayak AI** is a voice-first, multilingual government-services
assistant designed to make public information easier to understand and
access. It helps people explore potentially relevant government schemes,
understand published eligibility criteria, prepare document checklists,
and find official application portals through natural-language
conversations.

The initial experience focuses on **Hindi, English, and Hinglish**, with
an architecture that can be extended to additional Indian languages.

> **Our mission:** Make government-service information more
> understandable, accessible, and actionable for every citizen.

## 🎯 Problem

Government scheme information is spread across multiple portals and is
often difficult to navigate. Citizens may struggle to:

-   Discover schemes relevant to their circumstances.
-   Understand eligibility rules written in formal or technical
    language.
-   Identify the documents required for an application.
-   Follow the correct application process.
-   Find and distinguish official portals from unofficial sources.

## 💡 Our Solution

JanSahayak AI turns complex public-service information into clear,
conversational guidance. It is intended to:

1.  Understand a citizen's question in their preferred language.
2.  Ask relevant follow-up questions when information is missing.
3.  Find potentially relevant schemes from a curated, verified
    information base.
4.  Explain eligibility and benefits in simple language.
5.  Generate a scheme-specific document checklist.
6.  Guide the citizen through the application process.
7.  Link to the relevant official government source.

## ✨ Key Features

  -----------------------------------------------------------------------
  Feature                             What it does
  ----------------------------------- -----------------------------------
  🗣️ Multilingual assistant           Conversational support in Hindi,
                                      English, and Hinglish.

  🔎 Scheme discovery                 Helps users find potentially
                                      relevant government schemes.

  ✅ Eligibility guidance             Compares user-provided details with
                                      published scheme criteria and
                                      explains what still needs
                                      verification.

  📄 Document checklist               Organizes the documents listed by
                                      the relevant scheme.

  🧭 Application navigator            Provides step-by-step guidance and
                                      official portal links.

  🎙️ Voice-first interaction          Designed for speech-based questions
                                      and spoken responses.

  👤 Citizen dashboard                Planned space for saved schemes,
                                      checklists, and conversation
                                      history.

  🔗 Source transparency              Shows official sources and
                                      verification dates where available.
  -----------------------------------------------------------------------

## 🧰 Technology Stack

The following is the **proposed project stack**. Update this section as
each component is actually implemented.

### Application and AI

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Google%20AI%20Studio-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google AI Studio" />`{=html}
`<img src="https://img.shields.io/badge-Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API" />`{=html}
`<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />`{=html}
`<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />`{=html}
`<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />`{=html}
```{=html}
</p>
```
-   **Google AI Studio** --- application prototyping and development
    workflow.
-   **Gemini API** --- natural-language understanding and response
    generation.
-   **React + TypeScript** --- proposed frontend application.
-   **Tailwind CSS** --- proposed responsive UI styling.

### Backend, data and deployment

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />`{=html}
`<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />`{=html}
`<img src="https://img.shields.io/badge/Firestore-FF6F00?style=for-the-badge&logo=firebase&logoColor=white" alt="Cloud Firestore" />`{=html}
`<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />`{=html}
`<img src="https://img.shields.io/badge/Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Run" />`{=html}
```{=html}
</p>
```
-   **Node.js server runtime** --- proposed server-side API layer.
-   **Firebase Authentication** --- planned user sign-in.
-   **Cloud Firestore** --- planned storage for profiles, saved schemes,
    checklists, and conversations.
-   **Google Cloud Run** --- proposed deployment target.

### Dataset development and evaluation

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Adaption_Labs-Adaptive_Data-7B61FF?style=for-the-badge" alt="Adaption Labs Adaptive Data" />`{=html}
`<img src="https://img.shields.io/badge/AI_Dataset-Instruction_Tuning-0A7B83?style=for-the-badge" alt="Instruction dataset" />`{=html}
```{=html}
</p>
```
-   **Adaption Labs --- Adaptive Data** --- being explored to create and
    refine Hindi, English, and Hinglish instruction examples for
    government-service conversations.
-   **Dataset validation** --- examples should be checked against
    official sources before being used to teach factual scheme
    information.
-   **AutoScientist/model training** --- optional future
    experimentation; not required for the first working version.

### Voice capabilities

-   Speech-to-text for voice input.
-   Text-to-speech for spoken answers.
-   A voice interface designed for users who prefer speaking over
    typing.

*Select and document the actual speech service once it is integrated.*

## 🏗️ Architecture

``` mermaid
flowchart TD
    A[Citizen: Voice or Text] --> B[React + TypeScript Interface]
    B --> C[Server-side API]
    C --> D[Gemini API]
    C --> E[Verified Scheme Knowledge Base]
    E --> F[Official Government Sources]
    C --> G[Firebase Authentication]
    C --> H[Cloud Firestore]
    D --> I[Grounded, Multilingual Response]
    I --> B
    B --> J[Eligibility Guidance and Document Checklist]
    J --> K[Official Application Portal]
```

The AI layer should answer from a curated knowledge base and provide
source references. The model should not be treated as the authority for
current eligibility rules, deadlines, or application status.

## 📚 Information Sources

The project is intended to prioritize official government sources, such
as:

-   [myScheme](https://www.myscheme.gov.in/)
-   [National Portal of India](https://www.india.gov.in/)
-   [Uttar Pradesh Government](https://up.gov.in/)

Before importing or redistributing information, review each source's
terms, access rules, and available APIs. Record the source URL and the
date each scheme record was last checked.

## 🚀 Getting Started

This project is under active development. Setup instructions will be
updated when the repository's application structure and environment
variables are finalized.

### Prerequisites

-   Node.js (version required by the project)
-   npm
-   A Google AI Studio / Gemini API key
-   A Firebase project, if Firebase features are enabled

### Local setup

``` bash
# Clone the repository
git clone https://github.com/<your-username>/hack-uttar-pradesh-2026-jansahayak-ai.git

# Enter the project directory
cd hack-uttar-pradesh-2026-jansahayak-ai

# Install dependencies
npm install

# Start the development server
npm run dev
```

### Environment variables

Create a `.env.local` file in the project root. Use the variable names
required by the actual app; never commit real keys.

``` env
GEMINI_API_KEY=your_gemini_api_key
```

If Firebase is configured, add only the required Firebase configuration
values using the naming convention in the app. Keep private server
credentials on the server and out of browser code.

## 🗺️ Roadmap

-   [ ] Build the responsive citizen-facing application.
-   [ ] Integrate Gemini through a secure server-side endpoint.
-   [ ] Curate an initial set of verified government schemes.
-   [ ] Create and review Hindi-English-Hinglish instruction examples
    with Adaption Adaptive Data.
-   [ ] Implement scheme discovery and eligibility guidance.
-   [ ] Add document checklists and official application links.
-   [ ] Add voice input and spoken responses.
-   [ ] Add Firebase authentication and saved user information.
-   [ ] Test factual accuracy, language quality, accessibility, and
    failure cases.
-   [ ] Deploy a public demo.

## 🛡️ Responsible AI

JanSahayak AI is an informational assistant, not a government authority.

-   It does **not** approve applications or guarantee eligibility.
-   It must not invent scheme details, benefits, deadlines, documents,
    or URLs.
-   It should identify the official source and show a last-verified date
    where available.
-   If a source is missing, outdated, or unclear, it should say so and
    direct the user to the relevant official department.
-   It should not ask users to share Aadhaar numbers, OTPs, passwords,
    bank credentials, or unnecessary sensitive personal information.
-   Users should verify important details on the official portal before
    applying.

## 🤝 Contributing

Contributions, suggestions, bug reports, and feedback are welcome.

1.  Fork the repository.
2.  Create a feature branch: `git checkout -b feat/your-feature`.
3.  Commit your changes with clear messages.
4.  Push your branch and open a pull request.

Please do not commit API keys, credentials, private citizen data, or
unverified scheme information.

## 🏆 Hackathon

Built for **Hack Uttar Pradesh 2026**\
**Track:** AI for Bharat & Vernacular Tech

The project aims to improve access to public-service information through
responsible, multilingual AI.

## 📄 License

A license has not yet been selected. Add a `LICENSE` file before
presenting this project as open source.

------------------------------------------------------------------------

::: {align="center"}
**Made with 🇮🇳 for a more accessible Digital India**

*JanSahayak AI --- Sahi jaankari, sahi disha.*
:::
