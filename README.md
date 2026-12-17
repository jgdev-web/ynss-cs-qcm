# YNSS CS QCM trainer

Practice quiz for the **Communications Systems (CS)** part of *Yacht Navigation Support Systems* (course 66396, Master Yacht Design, University of Genoa).

- 90 multiple-choice questions on Lectures 1–4 (Lecture 4 up to slide 62, the end of the exam scope), drawn 15 / 30 / 60 / all at random, options shuffled.
- 65 single-answer and 25 "select all that apply" questions, including short calculations (dB, noise, Carson, PCM, Shannon, delays, throughput, net-masks).
- ★ marks the 77 **core** questions (A points: definitions, comparisons, formulas likely on the exam). There are no POEQ in this part, so this ranking is an estimate.
- Draw from everything, core only, one lesson, or your weak spots.
- Exam mode (corrections at the end) or learn mode (correction after each question). Every option has an explanation and a slide reference.
- Progress is stored in the browser (`localStorage`), nothing is sent anywhere.

## Use it

Open `index.html` in a browser. It is a single self-contained file (only the Google Fonts are fetched online, with a system-font fallback).

## Edit the questions

Source lives in `src/`:

| File | Content |
|---|---|
| `src/data.js` | topics, questions, importance weights |
| `src/app.js` | quiz logic and rendering |
| `src/template.html` | page, CSS |

Question format (`src/data.js`):

```js
{ id: 1, t: "L1-SCEN", k: "s",     // t = topic id (lesson prefix L1–L4), k = 's' single / 'm' multiple answer
  q: "Question text with **bold**",
  o: ["option A", "option B", ...],  // 4 or 5 options (shuffled when displayed)
  a: [0],                            // indexes of the correct option(s)
  e: ["why A", "why B", ...],        // one explanation per option
  s: "L1-7" }                        // source: lecture-slide
```

Questions listed in `B_POINTS` are secondary details (lower weight, no star); all others are core.
IDs must be unique (gaps are fine, they key the saved progress in the browser).

```bash
node tools/validate.js   # checks the data (ids, answers, explanations, sources)
python3 tools/build.py   # rebuilds index.html from src/
```

Optional UI test (needs `pip install playwright` and `playwright install chromium`):

```bash
python3 tools/test_ui.py
```

## Note

Unofficial practice material, written from the lecture slides and class notes. It is not endorsed by the course or the professor, and some answers may contain mistakes: when in doubt, trust the slides.
