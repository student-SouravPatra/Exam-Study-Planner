# 📚 Exam-Study-Planner

> **Top 1% Software | Most Advanced Features | Real-Life Usable | Accessible for Developers Worldwide**

A professional-grade exam study planner with **10 days of features**: subject tracking, exam date countdown, progress bars, behind-schedule warnings, AI-powered syllabus planner, dark mode, CSV export, edit/delete, search, filtering, and full WCAG 2.1 accessibility. Built using the **Vibe Coding** one-feature-a-day method.

**Live Demo:** https://student-souravpatra.github.io/Exam-Study-Planner/
**Source Code:** https://github.com/student-SouravPatra/Exam-Study-Planner

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=GitHubPages&logoColor=white)](https://pages.github.com/)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-4CAF50?style=for-the-badge)](https://web.dev/progressive-web-apps/)
[![Accessibility WCAG 2.1](https://img.shields.io/badge/a11y-WCAG%202.1-blue?style=for-the-badge)](https://www.w3.org/WAI/WCAG21/quickref/)
[![MIT License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 🎯 Overview

**Exam-Study-Planner** is a production-ready, world-class exam study planning application designed for students and developers worldwide. It helps you track exam subjects, manage study tasks, visualize progress with progress bars, and get AI-powered study plans from your syllabus.

Whether you're preparing for board exams, competitive exams, or university assessments, this planner scales with you — from your first subject to your complete exam schedule.

**No server. No account. No tracking. Just open `index.html` and start planning.**

---

## 🚀 Features (Days 1-10 Complete)

| Day | Feature | Status | Description |
|-----|---------|--------|-------------|
| 1 | **Subject Management** | ✅ Complete | Add subjects with exam dates and total task counts |
| 2 | **Edit & Delete** | ✅ Complete | Full CRUD with professional modal dialogs and confirmation |
| 3 | **Progress Bars & Warnings** | ✅ Complete | Visual progress bars, days-left countdown, behind-schedule alerts |
| 4 | **AI Syllabus Planner** | ✅ Complete | Paste syllabus → get day-by-day study plan automatically |
| 5 | **Dark Mode** | ✅ Complete | Persisted light/dark theme with smooth transitions |
| 6 | **CSV Export** | ✅ Complete | Download all study data as CSV for backup or analysis |
| 7 | **Search & Filter** | ✅ Complete | Search by name, filter by status (ahead/on-track/behind/completed) |
| 8 | **Advanced Stats** | ✅ Complete | Total subjects, tasks, overall progress %, behind-schedule count |
| 9 | **Accessibility** | ✅ Complete | WCAG 2.1 compliant, ARIA labels, keyboard navigation, screen reader support |
| 10 | **Production Code** | ✅ Complete | Error handling, XSS protection, responsive design, print styles |

---

## 📋 End-to-End Field Documentation

### Add Subject Form

| Field | Type | Required | Description | Validation |
|-------|------|----------|-------------|------------|
| **Subject Name** | `text` | ✅ Yes | Name of the exam subject | Max 200 characters, cannot be empty |
| **Exam Date** | `date` | ✅ Yes | Date of the exam | Must be today or future date |
| **Total Tasks** | `number` | ❌ No | Total study tasks planned | Min 1, Max 500 |

### Edit Modal Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| **Subject Name** | `text` | ✅ Yes | Edit the subject name |
| **Exam Date** | `date` | ✅ Yes | Edit the exam date |
| **Total Tasks** | `number` | ❌ No | Update total task count |
| **Completed Tasks** | `number` | ❌ No | Update completed task count |

### Delete Confirmation

| Element | Description |
|---------|-------------|
| **Subject Name** | Shows the name of the subject to be deleted |
| **Warning Text** | Explains that the action cannot be undone |
| **Cancel Button** | Closes the dialog without deleting |
| **Delete Permanently Button** | Removes the subject from localStorage |

### Statistics Dashboard

| Stat | Description | Calculation |
|------|-------------|-------------|
| **Total Subjects** | Number of subjects being tracked | Count of all subject entries |
| **Study Tasks** | Total tasks across all subjects | Sum of all totalTasks |
| **Overall Progress** | Percentage of tasks completed | Completed ÷ Total × 100 |
| **Behind Schedule** | Subjects needing attention | Exam passed OR progress < 30% with < 7 days left |

### Progress Bar

| Element | Description |
|---------|-------------|
| **Visual Bar** | Shows completion percentage (0-100%) |
| **Tasks/Day Needed** | Calculates how many tasks per day to finish on time |
| **Color** | Green gradient for progress |

### AI Study Planner

| Feature | Description |
|---------|-------------|
| **Syllabus Input** | Paste topics (comma or newline separated) |
| **Exam Date** | Target exam date for the plan |
| **Auto-Calculation** | Topics per day based on days remaining |
| **Day-by-Day Plan** | Each day shows specific topics to study |
| **Apply Plan** | One-click to add generated subjects to your tracker |

---

## 🛠️ Tech Stack

```
Frontend:  HTML5 | CSS3 | Vanilla JavaScript (ES6+)
Storage:   Browser localStorage (per-user, no server needed)
Deployment: GitHub Pages (free, HTTPS)
Accessibility: WCAG 2.1 AA, ARIA, keyboard navigation, screen reader support
Methodology: Vibe Coding — One Feature a Day
License: MIT
```

---

## 📁 Project Structure

```
exam-study-planner/
├── index.html      # Semantic HTML5 with ARIA attributes, edit/delete modals
├── style.css       # Modular CSS with CSS variables, dark theme, responsive design
├── script.js       # All 10 days of logic with JSDoc, production-grade error handling
├── README.md       # Project documentation (this file)
└── .gitignore      # Git ignore rules
```

---

## 🏃‍♂️ Quick Start

### Run Locally

```bash
# Clone the repository
git clone https://github.com/student-SouravPatra/Exam-Study-Planner.git

# Navigate to project folder
cd Exam-Study-Planner

# Open in browser
start index.html          # Windows
open index.html           # macOS
xdg-open index.html       # Linux
```

Or simply double-click `index.html` — **no build step, no dependencies, no server required**.

### Live Demo

🌐 **https://student-souravpatra.github.io/Exam-Study-Planner/**

---

## 🧠 How It Works

### Subject Tracking
Add each exam subject with its exam date and total number of study tasks. The planner automatically calculates:
- Days left until the exam
- Progress percentage (completed ÷ total tasks)
- Tasks per day needed to finish on time
- Behind-schedule warnings

### Progress Bars
Each subject shows a visual progress bar with color gradient. The bar fills as you complete more tasks. Behind-schedule subjects get a red warning badge.

### AI Syllabus Planner
Paste your syllabus topics and select your exam date. The AI automatically:
- Calculates days until the exam
- Distributes topics evenly across days
- Generates a day-by-day study plan
- Lets you apply the plan with one click

### Data Persistence
All data is stored in your browser's `localStorage`. It survives page refreshes and browser restarts. No account needed, no server, no tracking.

### CSV Export
Export all your study data for backup, analysis, or importing into other tools. Includes: ID, Subject, Exam Date, Tasks, Progress, Dates.

---

## ♿ Accessibility Features (WCAG 2.1 AA)

| Feature | Implementation |
|---------|---------------|
| Color Contrast | Meets WCAG 2.1 AA contrast ratios in both light and dark themes |
| ARIA Labels | All interactive elements have descriptive aria-labels |
| Keyboard Navigation | Full Tab order, Enter to activate, Escape to close modals |
| Screen Reader | Live region announcements for dynamic changes (add, edit, delete, filter) |
| Skip to Content | Link at top of page for keyboard users |
| Focus Management | Focus traps in modals, visible focus indicators |
| Reduced Motion | Respects `prefers-reduced-motion` system preference |
| Print Styles | Optimized stylesheet for printing study plans |

---

## 🧪 Testing Checklist

- [ ] Add a subject → appears in list, stats update immediately
- [ ] Add multiple subjects → sorted by exam date (soonest first)
- [ ] Edit a subject → modal opens, changes saved and reflected
- [ ] Delete a subject → confirmation dialog, removed from list
- [ ] Clear all → bulk delete with confirmation dialog
- [ ] Search subjects → filters in real-time as you type
- [ ] Filter by status → Ahead/On Track/Behind/Completed
- [ ] Toggle dark mode → theme changes and persists on refresh
- [ ] Export CSV → downloads valid CSV file with all data
- [ ] Refresh page → data still there (localStorage persistence)
- [ ] Keyboard navigation → Tab, Enter, Escape all work
- [ ] Screen reader → ARIA announcements work for all actions
- [ ] Mobile responsive → works on all screen sizes (320px+)
- [ ] Past exam date → shows validation error
- [ ] Empty subject name → shows validation error, prevents submission
- [ ] Completed > total tasks → shows validation error

---

## 👨‍💻 Author

**Sourav Patra**  
Top 1% Developer | Coder | Builder | AI/ML Enthusiast

- 🌐 GitHub: [@student-SouravPatra](https://github.com/student-SouravPatra)
- 📱 Instagram: [@codingdil](https://instagram.com/codingdil)
- 📧 Email: patrasourav741@gmail.com

---

## 📄 License

MIT License — Free for personal and commercial use.

---

## 🏆 Why This Project Stands Out

| Typical Tutorial Project | Exam-Study-Planner |
|-------------------------|-------------------|
| Copied from a video | Built from scratch with full understanding of every line |
| Breaks on first bug | Tested edge cases, validation built-in |
| Not deployed | Live on GitHub Pages with HTTPS |
| No methodology | Follows proven One-Feature-a-Day method |
| Single feature | **10 days of complete, production-ready features** |
| Not accessible | WCAG 2.1 compliant, screen reader ready |
| No export | CSV export for data portability |
| No dark mode | Full light/dark theme with persistence |
| No AI planner | Syllabus-to-plan automation included |
| No documentation | Comprehensive end-to-end field documentation |

---

> *"Pick one idea and build day 1 today."* — @codingdil

**Built with ❤️ using Vibe Coding | Deployed on GitHub Pages | Top 1% Developer Implementation | Accessible for Developers Worldwide**