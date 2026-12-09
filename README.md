# Web Servers — IT 3203 Project (Rico Burley)

A static, responsive research website about web servers, built with HTML, one CSS file and one JavaScript file.
Class project for IT 3203 at Kennesaw State University: https://ksuweb.github.io/IT3203/

## Pages
- `index.html` – homepage (title, abstract, key terms, table of contents)
- `basics.html`, `history.html`, `software.html`, `security.html` – topic pages
- `concepts.html` – 10 key concepts
- `quiz.html` – 10-question timed self-assessment quiz (Milestone 2)
- `references.html` – references and learning resources
- `about.html` – about me and the project
- `css/styles.css` – the single stylesheet
- `js/site.js` – the one script: mobile menu button (all pages) plus the quiz timer, grading, results and reset
- `images/` – SVG images used on the pages

## Deploy to GitHub Pages
1. Create a new public repository (for example `web-servers`).
2. Upload everything in this folder to the repository root (index.html must be at the top level).
3. Go to Settings > Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. The site will appear at `https://<your-username>.github.io/web-servers/`.

## Milestone 2: the quiz
- 10 questions: 3 fill-in-the-blank, 4 multiple choice (radio), 2 select-all (checkbox), 1 drop-down
- Press **Start quiz** to begin a 10-minute countdown; the quiz submits itself at 0:00
- On submit: pass/fail (70+ passes), total score, a row per question with your answer and the correct one, and time spent
- **Reset quiz** clears every answer and result

## Milestone 3: responsive and mobile friendly
- `css/styles.css` is written mobile first: base rules are the phone layout, and `min-width` media queries at **600px** (tablets) and **1100px** (desktops) add columns and the full menu
- Menu collapses behind a Menu button below 1100px (still fully visible without JavaScript)
- Tables with 3+ columns turn into stacked cards on phones (`class="stack"` + `data-label`)
- Basics diagram swaps to a vertical version on phones (`<picture>`), and images below the first screen lazy-load
- Quiz controls: 44px touch targets, 16px inputs (no iOS zoom), full-width buttons on phones
- Research finished: "Serving Phones and Slow Networks" (Security page), Conclusion (Home), new references
- Search the CSS and JS for `M3` to find every Milestone 3 change
