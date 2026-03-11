# AI-Powered Applicant Tracking System (ATS)

This project is an automated resume screening system built using **n8n** and **Google Gemini AI**.

## Features

- Resume parsing and analysis
- Compatibility score calculation
- Automated candidate routing
- AI-generated resume feedback
- HR email notification
- Talent pool storage

## Workflow

1. Candidate uploads resume
2. System extracts resume text
3. AI calculates compatibility score
4. If score ≥ 70 → HR notified
5. If score < 70 → AI generates resume feedback
6. Candidate receives improvement suggestions

## Tech Stack

- n8n (workflow automation)
- Google Gemini API
- Email automation
- JSON workflow export

## Setup

1. Import the workflow JSON into n8n
2. Configure Gemini API credentials
3. Configure email node
4. Run the workflow

## Author

Vaishnavi G