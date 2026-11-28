<p align="center">
  <a href="https://prep-pilot.pages.dev/">
    <img src="https://prep-pilot.pages.dev/brand/preppilot-3d-mark.png" alt="PrepPilot logo" width="88">
  </a>
</p>

<h1 align="center">PrepPilot 1.0</h1>
<p align="center"><strong>Prepare with structure. Practice with purpose.</strong></p>
<p align="center">
  <a href="https://prep-pilot.pages.dev/"><strong>Open the live app</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/saikiranavvaru/PrepPilot/issues/new?template=source-access.yml">Request source access</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/saikiranavvaru">Project owner</a>
</p>

<p align="center">
  <img alt="Version 1.0" src="https://img.shields.io/badge/version-1.0-F5A900">
  <img alt="React" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-22%2B-43853D?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-222222?logo=express&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white">
  <img alt="Cloudflare Pages" src="https://img.shields.io/badge/Cloudflare-Pages-F38020?logo=cloudflare&logoColor=white">
</p>

PrepPilot is an AI-assisted interview preparation platform that brings structured learning, technical practice, resume management, and progress tracking into one focused workspace.

## At a glance

| | |
|---|---|
| **Product** | PrepPilot 1.0 |
| **Live application** | [prep-pilot.pages.dev](https://prep-pilot.pages.dev/) |
| **Audience** | Engineering students, graduates, and early-career developers |
| **Code** | Kept in a separate private source repository; this repository contains presentation materials only |

## The problem

Interview preparation can become scattered across notes, question banks, mock interviews, and progress spreadsheets. PrepPilot gives learners one place to follow a track, practice technical topics, review feedback, and see their progress.

## What you can do

- **Follow learning tracks** with focused engineering topics and guides.
- **Practice with assessments** and review completed sessions and results.
- **Get AI-assisted answer feedback** through the interview evaluation flow.
- **Manage your resume** through authenticated personal features.
- **Track progress** across practice history, scores, and topic mastery.
- **Sign in** with email/password or Google; personal data and actions are protected by an authenticated session.

## How it fits together

```mermaid
flowchart LR
  Browser[React web client] -->|JSON API over HTTPS| API[Express API on Render]
  API --> DB[(PostgreSQL on Neon)]
  API --> R2[Private Cloudflare R2]
  API --> Gemini[Google Gemini]
  API --> Brevo[Brevo transactional email]
  Browser --> GIS[Google Identity Services]
```

The browser application is hosted on Cloudflare Pages. Its API is a versioned Express service. PostgreSQL stores application records, while private R2 objects hold uploaded files. Google Identity Services, Gemini, and Brevo support sign-in, AI feedback, and transactional email flows.

## Technology

| Layer | Technologies |
|---|---|
| Web client | React 19, React Router, Vite, Tailwind CSS |
| API | Node.js 22+, Express 5, REST/JSON |
| Database | PostgreSQL (Neon) |
| Object storage | Private Cloudflare R2 |
| Identity | Google Identity Services, JWT sessions |
| Integrations | Google Gemini, Brevo |
| Hosting | Cloudflare Pages (web), Render (API) |

## Product tour

- [Open PrepPilot](https://prep-pilot.pages.dev/)
- [View the project owner profile](https://github.com/saikiranavvaru)

No account-safe product screenshot set is published in this showcase yet. The linked application is the current product demonstration.

## Request source-code access

Developers, researchers, and potential collaborators may [submit a request for consideration](https://github.com/saikiranavvaru/PrepPilot/issues/new?template=source-access.yml). Requests are reviewed manually; submitting a request does not grant access.

GitHub issues are public. Do not include credentials, private user data, or other sensitive information. Read the [source access and approval guide](docs/SOURCE_ACCESS.md) for how access is evaluated and why no access is granted automatically.

## Roadmap

Potential future directions:

- Add more guided learning tracks and practice material.
- Expand progress insights and study recommendations.
- Continue improving accessibility and mobile usability.
- Broaden automated coverage for external integrations.

## Ownership and credits

Created and maintained by [Sai Kiran Avvaru](https://github.com/saikiranavvaru). Product names, logos, and third-party marks belong to their respective owners.

The actual application source is maintained privately. This public repository is for the PrepPilot product presentation and source-access requests; it does not contain the application code.
