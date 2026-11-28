<p align="center">
  <a href="https://prep-pilot-bice-three.vercel.app">
    <img src="https://prep-pilot-bice-three.vercel.app/brand/preppilot-3d-mark.png" alt="PrepPilot logo" width="96">
  </a>
</p>

<h1 align="center">PrepPilot 1.0</h1>

<p align="center"><strong>Prepare with structure. Practice with purpose.</strong></p>

<p align="center">
  <a href="https://prep-pilot-bice-three.vercel.app"><strong>Open PrepPilot</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/saikiranavvaru">Project owner</a>
</p>

<p align="center">
  <img alt="Version 1.0" src="https://img.shields.io/badge/version-1.0-F5A900">
  <img alt="React" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-22%2B-43853D?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-222222?logo=express&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white">
</p>

PrepPilot is an AI-powered interview preparation platform that brings structured learning, technical practice, and progress tracking into one focused workspace.

## The problem

Interview preparation can become scattered across notes, question banks, mock interviews, and progress spreadsheets. PrepPilot gives learners one place to follow a learning track, practice technical topics, review feedback, and see where to focus next.

## Who it is for

- Students preparing for technical interviews
- Graduates and early-career software engineers
- Self-directed learners building confidence across engineering topics

## What you can do

- **Learn by track:** Explore engineering learning tracks and topic guides.
- **Practice with assessments:** Work through focused technical assessments and review completed sessions.
- **Get AI-assisted feedback:** Submit written answers for Gemini-powered scoring and actionable feedback.
- **Prepare with your resume:** Upload and manage a personal resume in the application.
- **Track progress:** Review practice history, scores, topic mastery, and learning activity.
- **Sign in securely:** Use email-based authentication or Google sign-in; account routes and personal features require an authenticated session.

## Technology

| Layer | Technologies |
|---|---|
| Web client | React 19, React Router, Vite, Tailwind CSS |
| API | Node.js 22+, Express 5, versioned JSON REST API |
| Data | PostgreSQL |
| File storage | Cloudflare R2 |
| Identity and email | Google Identity Services, JWT sessions, Brevo transactional email |
| AI evaluation | Google Gemini |
| Hosting | Vercel (web), Render (API), Neon (PostgreSQL) |

## Architecture

- The learner uses a React web client hosted on Vercel.
- The client sends HTTPS JSON requests to the versioned Express REST API hosted on Render.
- The API stores application data in PostgreSQL managed with Neon.
- Resume files are stored in Cloudflare R2.
- Google Identity Services supports sign-in; the API uses Gemini for answer evaluation and Brevo for transactional email.

## Screenshots

The public showcase does not yet include account-safe product screenshots. Visit the [live application](https://prep-pilot-bice-three.vercel.app) to see PrepPilot.

## Roadmap

Ideas for future iterations:

- Add more guided topic tracks and practice material
- Expand progress insights and personalized study recommendations
- Continue improving accessibility and mobile usability
- Broaden automated coverage for external integrations

## Project ownership

PrepPilot is created and maintained by [Sai Kiran Avvaru](https://github.com/saikiranavvaru).

This repository is a public product showcase. The application source code is maintained separately and is not included here. Product names, logos, and third-party marks belong to their respective owners.