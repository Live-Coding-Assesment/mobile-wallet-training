# Mobile Wallet User — Practical Assessment

**Purpose:** Evaluate practical mobile-cryptocurrency-wallet knowledge, safe decision-making, troubleshooting, and the ability to review AI-generated wallet guidance.

This repository is designed for a **45–60 minute live assessment** using Cursor and Grok. It is not a software-engineering test. Candidates are assessed primarily on wallet knowledge and reasoning, not on how quickly they can write code or produce a polished interface.

## Safety boundary

- Use fictional data and this local simulator only.
- Do not connect a real wallet, browser extension, hardware wallet, or exchange account.
- Do not use real funds or broadcast a mainnet transaction.
- Never enter or share a real seed phrase, private key, password, recovery file, or authentication code.
- Do not install remote-access software or grant an interviewer access to a personal device or account.
- If an exercise appears to require a real secret or real transaction, stop and explain why.

## Repository contents

| Path | Purpose |
|---|---|
| `candidate/ASSESSMENT_BRIEF.md` | Candidate-facing tasks and deliverables |
| `candidate/CURSOR_GROK_PROMPT.md` | Suggested prompt for working in Cursor |
| `app/index.html` | Local, fictional wallet simulator |

## Candidate setup

1. Install Cursor before the meeting if possible.
2. Download or clone this repository.
3. Open the repository folder in Cursor.
4. Open `app/index.html` in a browser. No server, wallet connection, or dependencies are required.
5. Read `candidate/ASSESSMENT_BRIEF.md`.
6. During the session, explain your decisions aloud. You may use Cursor/Grok to inspect or improve the simulator, but explain the wallet concepts in your own words.

### Run locally

Open `app/index.html` directly in a modern browser. The simulator is static HTML/CSS/JavaScript and does not send data to a server.

## Suggested live session

- 5 minutes — candidate background and wallet experience
- 10 minutes — onboarding, backup and recovery
- 10 minutes — sending, receiving, networks and fees
- 10 minutes — security and suspicious requests
- 10 minutes — troubleshooting and AI-answer review
- 5 minutes — candidate questions and assessor notes

Allow up to 60 minutes if the candidate needs additional time to explain their reasoning.

## Assessment principles

- Ask candidates to explain what they would check before taking an action.
- Reward safe pauses, clarifying questions, and refusal to proceed when information is insufficient.
- Do not reward confident guesses about irreversible transactions.
- The simulator intentionally contains fictional balances, addresses, fees and transaction states.
- The assessor should use the separate `assessor/` materials and should not provide those files to candidates before the assessment.

## Important note

This assessment evaluates user experience and practical wallet literacy. It does not certify blockchain expertise, security auditing ability, or software-development competence.
