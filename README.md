# TOC (Theory of Computation) FAT Prep

Theory of Computation (BCSE304L): module priorities and FAT question papers.

## Features

| Page | What you get |
| --- | --- |
| **toc** (home) | The seven syllabus modules with contact hours and topic priorities (counted from the papers). A topic card opens its topic-wise page. |
| **fat** | The six question papers (B1 and B2 of 2023-24, F1 2024-25, B1, B2 and E1 of 2025-26), one tab per paper, transcribed as printed, with the automata diagrams. A **paper** button opens the scanned page at that question. Double-click a tab to open the original PDF. |
| **topic-wise** | Pick a module, then **All** or a single topic to see every question asked on it. **Open** jumps to the paper. |
| **imp** | Important-notes pictures (empty until you add some). |
| **distr** | Contact hours per module. |

Also: floating `M` (notes) / `N` (contact hours) panels, View / Study toggle (ticks and progress saved in your browser), search (`/`), light / dark theme, offline after the first visit.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `←` `→` | Home / fat: previous / next module or paper. Topic-wise: previous / next topic. |
| `J` `K` | Home: next / previous topic card. |
| `Esc` or `Backspace` | Back to the home page. |
| `/` | Focus search. |
| `M` / `N` | Toggle the floating notes / contact-hours panel. |

## Project Structure

```
toc-fat/
├── public/
│   ├── index.html
│   ├── css/styles.css
│   ├── js/ (app.js, api.js, panel.js)
│   ├── data/ (modules.json, papers.json, topics.json)
│   ├── papers/ (pdf/ originals, pages/ scans, fig/ diagrams)
│   ├── sw.js
│   └── favicon.svg
├── scripts/ (dev-server.js, check.js, stamp-version.js)
├── vercel.json
└── package.json
```

## How to Run

Requires Node.js 16 or newer. Nothing to install.

```bash
npm start      # http://localhost:3000
npm test       # checks every topic reference, figure, scan and PDF exists
```

## Editing the Data

- `papers.json`: the papers. Ids look like `B1-25-26`. Question text may contain `{{fig:NAME}}` (image in `papers/fig/NAME.jpg`) and `| a | b |` table rows.
- `modules.json`: module titles, hours, syllabus note and topic priorities. A topic's `link` names the topic-wise topic it opens.
- `topics.json`: topic-wise mapping. Each topic lists references like `B1-25-26-Q9(a)(i)`.
