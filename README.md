# Three-Question Quiz (EdBytes FSD-03)

A clean, responsive three-question quiz web application built with vanilla HTML, CSS, and JavaScript using the official EdBytes **TASK-FSD-03** starter pack.

## Project Overview

This project implements an interactive educational quiz that reads the exact three-question array supplied in the starter pack (`questions` in `app.js`), displays one question at a time, validates each selected answer with immediate feedback, prevents duplicate scoring or answer changes once scored, and displays a clear final results summary out of 3.

- **Live Demo:** https://ragul-gunasekaran.github.io/edbytes-fsd-task-03-three-question-quiz/
- **Source Repository:** https://github.com/Ragul-Gunasekaran/edbytes-fsd-task-03-three-question-quiz

## Features

- **Uses supplied question data:** Reads the original `questions` array directly (`h1`, `CSS`, `7`) without altering or hardcoding separate scores.
- **Single-question flow:** Shows one question at a time with interactive answer buttons (`A`, `B`, `C`), a progress badge (`Question 1 of 3`), and a progress bar.
- **Immediate answer feedback:** Displays `Correct!` or `Incorrect! The correct answer is ...` along with green/red visual highlighting and `aria-pressed` state updates.
- **Duplicate-click & completion protection:** Uses `answered` and `completed` guards plus disabled choice buttons so each question is scored only once and post-completion actions cannot modify the final score.
- **Unanswered guard:** Clicking **Next question** before choosing an option shows an inline reminder (`Please select an answer before continuing.`) and keeps the user on the current question.
- **Final results summary & restart:** After Question 3, hides the question panel and displays the dynamic score out of 3, correct count, incorrect count, completion message, and a **Restart quiz** button that resets all quiz state cleanly.
- **Safe rendering & accessibility:** Renders question and choice text via `textContent`, uses semantic headings and `role="status"` live regions, and manages keyboard focus across questions and restart.
- **Responsive layout:** Clean white-and-navy interface verified at desktop (`1440px`), tablet (`768px`), and mobile (`375px`) resolutions with zero horizontal overflow.

## How Scoring Works

Each question in `questions` specifies `choices` and the zero-based `answer` index. When the user clicks an option in `selectAnswer(choiceIndex)`, `answered` is checked so each question can be scored only once; if `choiceIndex === current.answer`, `score` increments by `1`. After the third question, `showResults()` sets `completed = true` and dynamically computes `incorrect = totalQuestions - score`, displaying `${score}/3`, correct count, and incorrect count.

## Project Structure

```text
edbytes-fsd-task-03-three-question-quiz/
├── index.html                            # Application markup for quiz and results panels
├── style.css                             # Clean white-and-navy responsive styling
├── app.js                                # Supplied question array, quiz state, validation, and scoring
├── README.md                             # Project documentation and test report
├── screenshots/
│   ├── test-run-1-all-correct.png        # Evidence for all-correct (3/3) test run
│   └── test-run-2-mixed-answers.png      # Evidence for mixed-answer (2/3) test run
├── LICENSE.txt                           # Starter pack CC0 1.0 license notice
├── START-HERE.md                         # Official starter pack instructions
├── EXAMPLE-OUTPUT.md                     # Starter pack target output notes
├── PASS-CHECKLIST.md                     # Required checks checklist
└── guide.md                              # Starter pack reference guide
```

## Installation & Running Locally

No package installation or build tools are required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Ragul-Gunasekaran/edbytes-fsd-task-03-three-question-quiz.git
   cd edbytes-fsd-task-03-three-question-quiz
   ```

2. Open `index.html` directly in a modern browser, **or** serve it locally:

   ```bash
   python -m http.server 4174 --bind 127.0.0.1
   ```

   Then visit `http://127.0.0.1:4174/`.

## Test Report

Automated browser tests were executed in Google Chrome (`159.0.8154.113`) via Chrome DevTools Protocol against `http://127.0.0.1:4174/`:

| Test Scenario | Selections / Action | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| Test Run 1 (All correct) | `h1`, `CSS`, `7` | `3/3` (3 correct, 0 incorrect) | `3/3` (3 correct, 0 incorrect) — Pass |
| Test Run 2 (Mixed answers) | Restart, then `h1`, `SQL`, `7` | `2/3` (2 correct, 1 incorrect) | `2/3` (2 correct, 1 incorrect) — Pass |
| Test Run 3 (All incorrect, keyboard `Enter`) | Restart, then `p`, `C++`, `5` | `0/3` (0 correct, 3 incorrect) | `0/3` (0 correct, 3 incorrect) — Pass |
| Unanswered Next guard | Click **Next question** before answering on Q1 & Q2 | Stay on current question with warning | Stayed with inline reminder — Pass |
| Duplicate click & answer lock | Click buttons again after answering Q1; click `#next` after completion | Score and selection remain locked | Score unchanged (`3/3`) — Pass |
| Desktop (`1440px`) | Inspect Q1 & results at `1440x900` | Readable layout, `0px` horizontal overflow | `scrollWidth` 1440 / `innerWidth` 1440 — Pass |
| Tablet (`768px`) | Inspect Q1 at `768x1024` | Readable layout, `0px` horizontal overflow | `scrollWidth` 768 / `innerWidth` 768 — Pass |
| Mobile (`375px`) | Inspect Q1 & results at `375x812` | Full-width buttons, `0px` horizontal overflow | `scrollWidth` 375 / `innerWidth` 375 — Pass |
| Console & network | Inspect runtime exceptions, console errors, and HTTP responses | `0` console/JS errors, `0` failed requests | `0` errors, `0` failed requests — Pass |

### Test Run Screenshots

#### Test Run 1 – All Correct Answers (`3/3`)
![Test Run 1 - All Correct Answers](screenshots/test-run-1-all-correct.png)

#### Test Run 2 – Mixed Answers (`2/3`)
![Test Run 2 - Mixed Answers](screenshots/test-run-2-mixed-answers.png)

## What I Learned

I learned how to drive a multi-step quiz directly from a supplied data array, enforce single-answer scoring using `answered` and `completed` state guards plus disabled option buttons, and separate the question panel from the results summary so scores calculate dynamically and remain protected from duplicate submissions.
