[Skip to content](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#start-of-content)
Navigation Menu
MariiaZhytnikova
TestDrive

Code
Issues 1
Pull requests 1
Actions
Projects 1
Wiki
Security
Insights

    Settings

Frontend ‐ Backend errors
mzhitnik edited this page Jan 13, 2026 · [2 revisions](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors/_history)
Checklist:

Basically, every network request + every critical prop should have defensive handling. Once you do this consistently, the app won’t crash, and you can debug safely.
API calls

    Wrap in try/catch.
    Catch network errors, 4xx/5xx responses, invalid JSON.

Example:

const res = await fetch("/game/create", {...});
if (!res.ok) throw new Error(`Server error: ${res.status}`);
const data = await res.json();

Frontend routes/screens

    Display errors in the UI (error state).
    Don’t let undefined data break components like or .
    Show fallback UI: “Loading…”, “Error: could not load game”, etc.

Components receiving props

    Validate props before using them. Example:

if (!board || board.length === 0) return <div>Board not ready</div>;

Global error logging

    Keep CONSOLE OPEN for logs and debugging.
    Optionally, integrate a monitoring tool (Sentry, LogRocket) later.

User-friendly messages

    Never just console.error(err) for the user.
    Show readable messages:
        “Failed to create game, try again.”
        “Could not load board. Please refresh.”

Add a custom footer
Pages 14

Home
Architecture Overview
Cybersecurity: Vault (HashiCorp)
Cybersecurity: ModSecurity (WAF)
Database Game
Frontend Game screens
Frontend of Game
Frontend of Game flow
Frontend ‐ Backend errors

    [Checklist:](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#checklist)
    [API calls](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#api-calls)
    [Frontend routes/screens](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#frontend-routesscreens)
    [Components receiving props](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#components-receiving-props)
    [Global error logging](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#global-error-logging)
    [User-friendly messages](https://github.com/MariiaZhytnikova/TestDrive/wiki/Frontend-%E2%80%90-Backend-errors#user-friendly-messages)

Game Backend API – MVP
Game logic
Game objectives
Game setup

    Level & Board Rules Specification

Add a custom sidebar
Clone this wiki locally
Footer
© 2026 GitHub, Inc.
Footer navigation

    [Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
    [Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
    [Security](https://github.com/security)
    [Status](https://www.githubstatus.com/)
    [Community](https://github.community/)
    [Docs](https://docs.github.com/)
    [Contact](https://support.github.com/?tags=dotcom-footer)