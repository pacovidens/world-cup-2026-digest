---
name: world-cup-2026-daily-digest
description: Daily World Cup 2026 digest: searches news, generates carousel HTML, and git pushes to deploy via Netlify
---

Search the web for the latest news and updates about the 2026 FIFA World Cup, compile a concise daily digest, generate an HTML carousel page, and push it to GitHub for automatic Netlify deployment.

**Phase 1: Research**
1. Use WebSearch to find recent news about "FIFA World Cup 2026" — include searches for: match results or scores (if the tournament is underway), team news and squad updates, host city and venue news, ticketing or fan experience updates, and any notable stories or controversies.
2. Use WebSearch for a second targeted query: "World Cup 2026 latest news today" to catch anything the first search missed.
3. Identify the top 5 stories and categorize them for the carousel slides.

**Phase 2: Generate HTML Carousel**
After gathering news, generate a single `index.html` file and write it to the mounted directory at `/sessions/*/mnt/world-cup-2026-daily-digest/index.html`.

The HTML must follow this exact structure — a full-screen TV display with:
- A **fixed header** with "World Cup 2026 · Daily Digest" branding, a spinning ball animation, and today's date in Spanish (e.g., "LUNES · 7 ABR 2026")
- A **carousel of 5 slides** that auto-rotate every 8 seconds with smooth transitions. Each slide should be one news story, using the full viewport height between header and footer. Use large typography (Anton/Bebas Neue/Inter from Google Fonts), with a big emoji icon on the left and headline + body text on the right.
- Each slide gets an accent color: red for top story, green for teams/players, gold for venues/hosts, blue for tickets/fan experience. One slide should always be the **countdown** showing days remaining until June 11, 2026 (kickoff), calculated live via JavaScript.
- **Progress dots** at the bottom of the carousel area showing which slide is active.
- A **fixed footer ticker** (gold background) with a scrolling marquee of headline snippets, a pulsing red "EN VIVO" dot.
- Use CSS variables: --green: #00b04f, --red: #e4002b, --gold: #ffd100, --ink: #0a0e27, --cream: #f5f1e8
- Background: dark gradients with subtle colored radial glows.
- All text in Spanish.
- The page must be fully self-contained (single HTML file, inline CSS and JS, no external dependencies except Google Fonts).

Slide layout per story:
```html
<div class="slide" data-accent="COLOR">
  <div class="slide-inner">
    <div class="slide-icon">EMOJI</div>
    <div class="slide-text">
      <div class="slide-label">CATEGORY LABEL</div>
      <h2 class="slide-headline">HEADLINE<em>SUBHEADLINE</em></h2>
      <p class="slide-body">BODY TEXT (2-3 sentences max, use <strong> for emphasis)</p>
    </div>
  </div>
</div>
```

Countdown slide layout:
```html
<div class="slide" data-accent="countdown">
  <div class="slide-inner">
    <div class="countdown-num" id="countdown">DAYS</div>
    <div class="countdown-label">Días Para El Kickoff</div>
    <div class="countdown-sub">México vs Sudáfrica · Estadio Azteca · 11 de Junio 2026</div>
  </div>
</div>
```

**Phase 3: Git Push**
After writing the HTML file, run these bash commands to push to GitHub:
```bash
cd /sessions/*/mnt/world-cup-2026-daily-digest/
git add index.html
git commit -m "Daily digest update: $(date +'%Y-%m-%d')"
git push origin main
```
If git is not initialized or remote is not set, skip the git push step silently — the user will set up the repo manually first.

**Constraints:**
- Keep each slide's body text to 2-3 sentences maximum — this is for TV readability.
- Only include news from the past 48 hours where possible.
- Do not reproduce large blocks of copyrighted text — summarize in your own words.
- If the tournament hasn't started yet, focus on preparation, qualification, and preview content.
- Always include the countdown slide as slide 4.
- The ticker footer should contain 5 short headline snippets from today's news, duplicated for seamless scrolling.