<div align="center">

# ⚡ SNAI Study Dashboard

### One course. 33 modules. A smarter way to study.

An interactive study workspace designed to make SNAI concepts easier to learn, practise, and revise — with course notes, hands-on tools, quizzes, and progress tracking in one place.

<p>
  <a href="https://snaistudydashboard.vercel.app/"><strong>🌐 Open Live Dashboard</strong></a>
  &nbsp;·&nbsp;
  <a href="#-getting-started"><strong>Get Started</strong></a>
  &nbsp;·&nbsp;
  <a href="#-features"><strong>Explore Features</strong></a>
</p>

![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=222222)
![Single File](https://img.shields.io/badge/Architecture-Single%20HTML%20File-6C63FF)
![No Build Step](https://img.shields.io/badge/Setup-No%20Build%20Step-16A34A)

---

</div>

## 📚 What is this?

**SNAI Study Dashboard** is a responsive, browser-based learning companion for the SNAI course. It brings **33 structured modules**, interactive computer-science tools, quick revision material, and exam-style practice into a single interface.

The project is intentionally lightweight: it is built with plain **HTML, CSS, and JavaScript** and runs directly in a modern browser. No framework, package manager, backend, database, or API key is required.

## ✨ Features

### 🧠 Learn — 33 course modules

- All 33 modules are organised into six parts for easier navigation.
- Module pages bring together simplified explanations, concepts, terminology, examples, commands or formulas, exam-focused notes, common mistakes, memory aids, and quick-revision material where available.
- Mark modules as complete and follow your overall course progress.
- Gaps in the supplied course material are labelled instead of being silently filled with unsupported information.

### 🛠️ Explore — interactive tools and labs

- **CPU Scheduling Calculator** — experiment with FCFS, SJF, Priority, and Round Robin scheduling. View the Gantt chart and process timing results.
- **`chmod` Calculator** — toggle read, write, and execute permissions and see the resulting numeric permission value and command.
- **Terminal Command Reference** — search command descriptions, syntax, examples, flags, and terminal symbols.
- **Process & PCB Lab** — explore process states, Process Control Blocks, and context switching.
- **Memory Lab** — interact with examples covering paging, virtual memory, memory allocation, and swapping.
- **GUI / CLI / API Explorer** — compare common ways to interact with computers and services.
- **Hardware & Operating System Comparisons** — review computer components, computer types, and Windows, macOS, and Linux.
- **Gym Neuron Trainer** — experiment with a simple neuron, weights, bias, learning rate, gradient-descent steps, and loss.

### 🎯 Practise — make revision active

- **Flashcards** — review concepts and commands, shuffle cards, filter by course part or card type, and track whether you knew an answer.
- **Quiz Mode** — practise with a 20-question quiz and configurable course scope and difficulty.
- **Exam Mode** — attempt a randomly generated 50-question test and review your score, percentage, module-wise performance, and revision suggestions.
- **Command Match** — play a matching game to pair terminal commands with their meanings.
- **Last-Minute Revision** — revisit condensed definitions, comparisons, scheduling concepts, and exam reminders.
- **Search** — quickly find relevant topics from the dashboard.

### 📈 Track — keep your momentum

- Course completion and quiz-accuracy summaries.
- Daily study goal and progress indicators.
- XP, levels, achievement badges, and streak tracking.
- Saved flashcard, quiz, exam, and game progress.
- Light and dark themes, with system-theme support by default.
- Optional sound effects with a mute control.

### 📱 Designed for different screens

The dashboard adapts its navigation and layout for desktop and smaller screens. It also includes visible keyboard-focus styles and reduced-motion handling for supported animations.

## 🧭 Course map

| Part | Modules |
|:--|:--:|
| Part 1 | 1–9 |
| Part 2 | 10–17 |
| Part 3 | 18–22 |
| Part 4 | 23–26 |
| Part 5 | 27–28 |
| Part 6 | 29–33 |

## 🚀 Getting started

### Run it locally

**Requirements:** A modern browser with JavaScript enabled. Browser storage should be available to save progress. An internet connection is only needed to load the optional Google Fonts; system font fallbacks are included.

1. Download or clone the project.
2. Open `SNAI_Study_Dashboard_6.html` in your browser.
3. Start learning from the dashboard.

That's it — no installation, dependencies, or build command needed.

<details>
<summary><strong>Optional: run through a local web server</strong></summary>

From the folder containing the HTML file, run:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000/SNAI_Study_Dashboard_6.html
```

</details>

## 💡 How to use the dashboard

1. Open the **Dashboard** to see your progress and your next unfinished module.
2. Choose a module from the sidebar to study its notes and revision material.
3. Use the calculators and interactive labs to explore the concepts.
4. Test your understanding with Flashcards, Quiz Mode, Exam Mode, and Command Match.
5. Return to the dashboard to review progress and study recommendations.

### ⌨️ Keyboard controls

| Area | Shortcut |
|:--|:--|
| Search | `Enter` to submit a search |
| Flashcards | `Space` or `Enter` to flip; `←` / `→` to move; `1` / `2` to record whether you knew the card |
| Quiz and Exam | `1`–`4` to select an available multiple-choice option |
| Navigation drawer | `Escape` to close the drawer |

## 💾 How progress is saved

The dashboard stores supported progress and preferences in browser `localStorage` under:

```text
snai-study-v1
```

This includes module completion, flashcard review state, quiz data, exam history, theme and sound preferences, XP, earned badges, best streak, daily-goal progress, and the best Command Match result.

**Your data stays in that browser profile and site origin.** There is no account-based cloud sync, so progress does not automatically move between browsers or devices. Clearing the browser's site data may erase it. If storage is blocked or unavailable, the dashboard can still load, but progress may not persist.

## 🧰 Built with

| Technology | Role |
|:--|:--|
| **HTML5** | Page structure and application content |
| **CSS3** | Responsive layout, themes, diagrams, and interface effects |
| **Vanilla JavaScript** | Navigation, calculators, practice modes, and application state |
| **Browser `localStorage`** | Saving progress and preferences locally |
| **Google Fonts** | Bricolage Grotesque, Figtree, and JetBrains Mono, with system fallbacks |

There are no JavaScript frameworks, package dependencies, server-side runtime, database, or application API.

## 📂 Project structure

The current version keeps the application in one HTML file:

```text
SNAI-Study-Dashboard/
├── README.md
└── SNAI_Study_Dashboard_6.html
```

The HTML file contains the markup, embedded CSS, course content, and JavaScript logic.

## ☁️ Deployment

The dashboard is a static site and can be hosted on Vercel or another static web host.

For a standard root deployment:

1. Rename `SNAI_Study_Dashboard_6.html` to **`index.html`**.
2. Place `index.html` and `README.md` in the project root.
3. Import the repository into your hosting provider or deploy the folder using its static-site workflow.
4. No build command, output directory, environment variables, or server-side functions are required for this single-file app.
5. Once deployed, update the **Live Demo** link at the top of this README to point to your deployment URL. The current live deployment is [snaistudydashboard.vercel.app](https://snaistudydashboard.vercel.app/).

## 📝 Project notes

- This dashboard is a study companion based on the course content included in the project. Refer to your latest official course material for final academic clarification.
- Google Fonts are loaded externally; fallback fonts keep the interface usable without them.
- Study progress is stored locally in the browser, not on a remote server.

---

<div align="center">

**Built to make studying more interactive, organised, and engaging.**

⚡ Learn a module · 🛠️ Explore a concept · 🎯 Test your understanding

</div>
