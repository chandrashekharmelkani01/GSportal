# Pahad Pathshala

A lightweight, browser-based Uttarakhand General Studies learning portal. The interface takes inspiration from the subject-led learning and current-affairs sections of Jardhari Classes, with its own visual design and a free, login-free practice flow.

## Run it

Open `index.html` in a browser. No build step, account or server is required. Quiz progress is saved in the browser's local storage on the current device.

## What is included

- Responsive overview with topic cards, study progress, quiz accuracy and answered-question counts.
- Topic-wise MCQs for history and statehood, geography and rivers, polity, culture, environment and economy.
- A mixed five-question quiz, immediate answer feedback and short explanations.
- A small current-affairs selection with links to the source material.

## Content notes

Current-affairs cards are dated and linked to their source. The current set is a selected December 2026 sample, not a live news feed. Review and update it regularly before using it as an exam-preparation digest. Core static GS questions should also be checked against the teacher's preferred syllabus and reference material.

## Update content

Edit the `topics` and `affairs` arrays near the top of `app.js`. Each MCQ stores four options, a zero-based correct answer index and an explanation.
