# admitted.dk (source)

Single-page app behind [admitted.dk](https://admitted.dk). Portfolio, two CV pages, and a set of hand-written ML explainers.

## Routes

| Route | Content |
|---|---|
| `/` | Portfolio: bachelor's thesis, TrafficPulse and the products I run. |
| `/ml` | Interactive explainers, one static HTML file per post. |
| `/cv`, `/cv-eng` | Danish and English CV with a language switch. |

## The explainers

Self-contained pages in `public/ml/` with custom SVG figures and no build step per post.

- L1 vs L2 vs no regularization
- Optimizers: SGD, Momentum, Nesterov, RMSProp, Adam, Prodigy
- Why a neural network layer needs a nonlinearity
- tanh, sigmoid, ReLU and SiLU compared by their derivatives

## Products linked from the portfolio

[Catscribe](https://catscribe.admitted.dk): audio transcription. [Catlog](https://catlog.admitted.dk): meeting transcription and summaries. [SpecSeek](https://specseek.admitted.dk): semantic search over spec-heavy catalogs. All three are built and run by me.

## Stack

React 18, Vite, Tailwind CSS, React Router, Framer Motion, Relume UI components. Vercel and Netlify configs are included and both rewrite all routes to `index.html`.

## Commands

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # output in dist/
npm run preview
```

## Layout

```
src/admitteddk/   home, portfolio, contact pages, shared components
src/              entry, routing, theme, link config
public/ml/        explainers
public/cv/, public/cv-eng/   CV pages
scripts/          image compression, favicons, background removal
CLAUDE.md         notes for working on the site with Claude Code
```

## Tooling note

I use Claude Code day to day. `CLAUDE.md` holds the notes I keep for it.
