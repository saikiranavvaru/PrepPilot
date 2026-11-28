<p align="center">
  <a href="https://prep-pilot.pages.dev/">
    <img src="https://prep-pilot.pages.dev/brand/preppilot-3d-mark.png" alt="PrepPilot logo" width="96">
  </a>
</p>

<h1 align="center">PrepPilot 1.0</h1>
<p align="center"><strong>Prepare with structure. Practice with purpose.</strong></p>
<p align="center">
  <a href="https://prep-pilot.pages.dev/"><strong>Open PrepPilot</strong></a>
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

PrepPilot is an AI-powered interview preparation platform that brings structured learning, technical practice, and progress tracking into one focused workspace.

## The problem

Interview preparation often gets scattered across notes, question banks, mock interviews, and progress spreadsheets. PrepPilot helps learners follow a learning track, practice technical topics, review feedback, and see what to work on next.

## Who it is for

- Engineering students preparing for technical interviews
- Graduates and early-career software developers
- Self-directed learners building confidence across engineering topics

## Product features

- **Learning tracks and topic guides** — explore focused engineering subjects and explanations.
- **Technical assessments** — practice with structured sessions and review completed results.
- **AI-assisted interview evaluation** — get Gemini-powered scoring and actionable feedback on written answers.
- **Resume management** — upload and manage a personal resume through authenticated application features.
- **Progress tracking** — review scores, practice history, topic mastery, and learning activity.
- **Authentication** — use email/password or Google sign-in; personal features require an authenticated session.

## Technology stack

| Layer | Technologies |
|---|---|
| Web client | React 19, React Router, Vite, Tailwind CSS |
| API | Node.js 22+, Express 5, versioned JSON REST API |
| Data | PostgreSQL |
| File storage | Cloudflare R2 |
| Identity and email | Google Identity Services, JWT sessions, Brevo |
| AI evaluation | Google Gemini |
| Hosting | Cloudflare Pages (web), Render (API), Neon (PostgreSQL) |

## Architecture overview

1. The learner opens the React application on Cloudflare Pages.
2. The client sends HTTPS JSON requests to the versioned Express API on Render.
3. The API reads and writes application data in PostgreSQL managed with Neon.
4. Private resume and question-bank objects are stored in Cloudflare R2.
5. Google Identity Services, Gemini, and Brevo provide sign-in, AI evaluation, and transactional email integrations.

## Screenshots

This showcase does not yet include account-safe product screenshots. Visit the [live application](https://prep-pilot.pages.dev/) to see PrepPilot.

## Future roadmap

Potential next steps include:

- Add more guided topic tracks and practice material
- Expand progress insights and personalized study recommendations
- Continue improving accessibility and mobile usability
- Broaden automated coverage for external integrations

## Project ownership and credits

PrepPilot is created and maintained by [Sai Kiran Avvaru](https://github.com/saikiranavvaru).

This public repository contains product presentation materials only. The application source code is maintained separately in a private repository and is not included here. Product names, logos, and third-party marks belong to their respective owners.