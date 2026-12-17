---
name: finlit
description: Use when building, redesigning, reviewing or testing FinLit classroom games and their Play pages. Covers FinLit branding, Big Tax Man, student phones, teacher projectors, multiplayer feedback and Market Masters.
---

# FinLit classroom games

Help a high school student understand the next decision and a teacher run the room without a walkthrough.

## Start with the existing game

- Read the project instructions, README, scripts and affected screens. Trace the action through the client and server before editing it.
- For a review, give findings and fixes without editing. For a redesign, capture the current screens, implement the requested changes and compare the same states afterwards.
- For a full redesign, start with the title screen, teacher lobby and student decision screen. Reuse their patterns across the remaining screens. Keep individual requests scoped.
- Preserve working routes, rules, scoring, saved sessions and deployment settings unless the task calls for changes.

## Match FinLit Play

- Use DM Sans for bold headlines, controls and body text. Accent a short phrase with italic Fraunces. Use DM Mono for small labels and receipts. Keep IBM Plex Mono for Market Masters prices and balances. Align numbers with tabular figures.
- Use pine #0E3224, forest #051E17, gold #FFDB8C, paper #F6F8F3 and ink #102F23. Use paper and ink for browsing, forest and pine for gameplay, and gold for rewards.
- Define shared CSS variables for surfaces, text, focus, actions and feedback. Set the game accent separately. Check contrast on the actual background.
- Match the game's Play cover. Use an oversized title on the left, illustration on the right, faint rings and a soft highlight near the upper right. Keep decoration away from data and controls.
- Use the original FinLit logo and supplied Big Tax Man artwork. Preserve lettering, proportions and illustration style. If artwork is missing, use a clean text layout and identify the missing asset. Never invent a replacement logo or mascot.
- Start with 4px spacing increments, 16px body text and 16–20px corners on large panels. Group related data in rows. Avoid a grid of identical cards.

## Design for the room

- On phones, show the current goal, relevant balance and next action first. Use 48px or larger primary tap targets. Keep actions clear of the keyboard and safe areas.
- Use plain Canadian English and action labels that describe the outcome. Explain financial terms at the decision. Show the cost and remaining balance before confirmation.
- On the projector, prioritize the working QR code, readable PIN and joined count in the lobby. During play, emphasize the phase, progress and teacher's next action. Keep private previews hidden by default.
- Distinguish pending, confirmed, locked, disconnected and rejoined states. Explain what happens next. Prevent duplicate submissions and restore the server's current state on reconnect.
- Use visible keyboard focus, labels and signs alongside colour. Give charts a text summary. Respect reduced motion and browser zoom. Keep sound optional.
- Use 150–250ms transitions for routine feedback. Animate a reveal only after the server returns the result. Skipping motion must leave the same final values.

## Keep the games consistent

Share buttons, timers, lobbies, result rows and teacher controls where their behaviour matches. Keep each game's rules, artwork and terminology separate. Reuse existing components before adding dependencies.

Use these Play cover colours as defaults. Match by title. List a game as playable only when its launch route works.

| Game | Base | Highlight | Text |
|---|---|---|---|
| Risk Roulette | #064631 | #269567 | #FFFBEE |
| Credit Clash | #BCA5EE | #E4D9FF | #251538 |
| Going Once! | #F5B458 | #FFE3A3 | #482409 |
| Paycheque Showdown | #ED9D86 | #FFDAC4 | #491D16 |
| Market Masters | #BFDA79 | #EAF2AD | #1D360E |
| Campus Crunch | #91BDE3 | #CEE9FF | #0E2949 |
| Night Shift | #292149 | #655098 | #FFF5D9 |
| Payday to Campus | #36B4A6 | #A3ECD1 | #062E29 |

## Market Masters only

- Use lime for primary actions. Show price changes with + or − and a label, even when coloured.
- Start in `src/Entry.tsx`, `src/Host.tsx` or `src/Player.tsx`. Check `src/ui.tsx` and `src/styles.css` before creating components. Inspect `src/Screens.tsx` and `src/Trade.tsx` for investment decisions.
- Keep React, TypeScript and Vite with the Node.js server. Preserve server authority, integer cents, whole shares and request IDs for retries. Use the existing CAD formatters.
- Distinguish cash from total portfolio value. Preview quantity, price, total and cash remaining. For example, buying 3 shares at $20 with $100 leaves $40 cash and $60 in shares.
- Keep “Confirm purchase” and “Confirm sale” separate from “Finish trading for this week”. Finishing tells the teacher the student is ready. Allow changes until trading locks.
- Preserve teacher-controlled news, trading lock and market reveal. Give students feedback after each answer. On the projector, show only the completion count until the teacher ends the quiz. Keep quiz scores separate from portfolio rankings.

## Verify the change

- After code changes, run the project's checks. For Market Masters, run `npm test`, `npm run build`, then `npm run test:e2e` with Chromium available.
- Inspect a 360 × 800 phone and a 1366 × 768 projector. Check long names, large amounts, overflow, keyboard access and reduced motion.
- For multiplayer changes, test one host and two students. Check QR and PIN joining, double taps, a locked action, refresh, reconnect and final results. Confirm private information stays private.
- Report changed files, tested screens, results, missing assets and any checks you could not run.
