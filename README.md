# SNAI Study Dashboard

A responsive, browser-based study workspace for the SNAI course. The dashboard brings together **33 structured learning modules**, interactive computer-science tools, revision material, and practice modes in one place.

Built with **vanilla HTML, CSS, and JavaScript**. The application is delivered as a single HTML file and does not require a framework, package installation, build process, backend, or API key.

## Features

### Course modules

- **33 modules** organised into six parts for easier navigation.
- Each module provides a simple explanation, key concepts, terminology, examples, commands or formulas, exam-focused points, common mistakes, memory aids, and a quick-revision section where available.
- Module completion and overall course progress are reflected on the dashboard.
- Missing details in the source material are explicitly labelled rather than silently filled in.

### Interactive tools and labs

| Tool | What it does |
|---|---|
| CPU Scheduling Calculator | Simulates FCFS, SJF, Priority, and Round Robin scheduling. Displays a Gantt chart and process completion, waiting, and turnaround times, including averages. |
| `chmod` Calculator | Build and understand three-digit file permissions using read, write, and execute bits. Generates the corresponding `chmod` command. |
| Terminal Command Reference | Search and review command syntax, descriptions, examples, flags, terminal symbols, and common command-selection drills. |
| Process & PCB Lab | Explore process states, Process Control Blocks, and context switching. |
| Memory Lab | Learn about paging, virtual memory, memory allocation, and swapping through interactive examples. |
| GUI / CLI / API | Compare the ways people and programs interact with computers and services. |
| Hardware Comparison | Review the roles and characteristics of common computer components. |
| Windows / macOS / Linux | Compare operating systems using the course material. |
| Types of Computers | Review computer categories and practise classifying examples. |
| Gym Neuron Trainer | Experiment with a simple linear neuron, gradient-descent steps, learning rates, weights, bias, and loss. |

### Practice and revision

- **Flashcards:** Review concept and command cards, filter by course part or card type, shuffle the deck, and mark whether you knew an answer.
- **Quiz Mode:** Take a 20-question practice quiz with selectable course scope and difficulty. Question formats include multiple choice, true/false, fill-in-the-blank, command, CPU-scheduling, and scenario questions.
- **Exam Mode:** Attempt a randomly generated 50-question test with easy, medium, and hard questions. Review the score, percentage, module-wise performance, and suggested topics for revision.
- **Command Match:** Play a matching game that pairs terminal commands with their meanings.
- **Last-Minute Revision:** Use a condensed overview of important definitions, comparisons, scheduling concepts, and exam reminders.
- **Search:** Find relevant material from the dashboard search bar.

### Study tracking and interface

- Dashboard summary for module completion and quiz accuracy.
- Daily study goal and progress indicators.
- XP, levels, achievement badges, and streak tracking.
- Dark and light themes, with system-theme support by default.
- Optional sound effects with a mute control.
- Responsive navigation for desktop and smaller screens.
- Keyboard shortcuts in supported practice views and visible keyboard-focus styles.
- Reduced-motion preferences are respected for supported animations.

## Getting started

### Requirements

- A modern browser with JavaScript enabled.
- Browser storage enabled for saved progress and preferences.
- An internet connection is only needed to load the optional Google Fonts. System font fallbacks are included.

### Run locally

1. Download or clone the project.
2. Open `SNAI_Study_Dashboard_6.html` in a modern browser.

No installation or build command is required.

For a local HTTP preview, run the following command from the directory containing the HTML file:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/SNAI_Study_Dashboard_6.html
```

If you rename the HTML file to `index.html`, the local site can instead be opened at `http://localhost:8000/`.

## Using the dashboard

1. Start on the **Dashboard** to review your progress and find the next unfinished module.
2. Select a module from the sidebar to open its notes and revision material.
3. Use the calculators and labs to work through the relevant concepts interactively.
4. Practise with flashcards, Quiz Mode, Exam Mode, and Command Match.
5. Check the dashboard again to review your progress and study recommendations.

Use the search field in the top bar and press **Enter** to search the study content. The theme and sound controls are also available in the top bar.

### Keyboard controls

| View | Keyboard control |
|---|---|
| Search | `Enter` to submit a search. |
| Flashcards | `Space` or `Enter` to flip; `←` / `→` to move; `1` / `2` to mark whether you knew the card. |
| Quiz and Exam | `1`–`4` to select an available multiple-choice option. |
| Navigation drawer | `Escape` to close the drawer. |

## Saving progress

The dashboard saves supported progress and preferences in the browser's `localStorage` under the key:

```text
snai-study-v1
```

This includes module completion, flashcard review state, quiz data, exam history, theme and sound preferences, XP, earned badges, best streak, daily-goal progress, and the best Command Match result.

Saved data is local to the browser profile and site origin. It is not an account-based sync system, so it will not automatically transfer between browsers or devices. Clearing the browser's site data may erase the saved progress. If browser storage is unavailable or blocked, the dashboard can still load, but progress may not persist.

## Technology

- **HTML5** for the page structure and application content.
- **CSS3** for layout, responsive behaviour, themes, diagrams, and interface effects.
- **Vanilla JavaScript** for navigation, calculations, practice flows, and local state.
- **Browser `localStorage`** for persistence.
- **Google Fonts** for Bricolage Grotesque, Figtree, and JetBrains Mono, with local system fallbacks.

The application does not use a JavaScript framework, package manager, database, server-side runtime, or application API.

## Project structure

The current application is intentionally kept in one file:

```text
SNAI Study Dashboard/
├── README.md
└── SNAI_Study_Dashboard_6.html
```

The HTML file contains the page markup, embedded styles, course data, and JavaScript application logic. There is no separate build output or dependency directory.

## Deployment

The dashboard is a static site and can be hosted on any static web host that serves HTML files.

For hosts that expect a default document at the site root, rename `SNAI_Study_Dashboard_6.html` to `index.html` before publishing. No build step or environment variables are required. Ensure the host serves the HTML file with a standard `text/html` content type.

## Notes

- The dashboard is a study companion built around the content included in the project. Use your course's latest official material for final clarification where needed.
- Google Fonts are an optional external resource; the interface includes fallback fonts if they cannot be reached.
- Progress is stored locally in the browser rather than on a remote server.
