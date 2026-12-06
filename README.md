# Programming Learner

This repository is where I'll keep the code I write programming.

I'm mainly following Corey Schafer's Python tutorials. For web development, I'll learn HTML, CSS and JavaScript separately.

I don't want this repository to contain only finished projects. Even small programs, practice files and mistakes are part of the learning process, so I'll keep them here too.

---

## What I'm Learning

### 1. Python

**Main resource:** Corey Schafer's YouTube tutorials.

I'll follow the lectures in order and maintain a separate folder for each lecture.

Topics I'll cover:

- Python installation and setup
- Variables and data types
- Strings and numbers
- Lists, tuples, sets and dictionaries
- Conditions and loops
- Functions
- File handling
- Modules and packages
- Error and exception handling
- Object-oriented programming
- Iterators and generators
- Decorators
- Regular expressions
- Working with APIs
- Virtual environments and pip
- Flask
- NumPy and Pandas
- Introduction to Machine Learning

**Python folder structure:**

```text
Python/
│
├── README.md
│
├── 01_Basics/
│   ├── Lecture_01/
│   │   └── first_program.py
│   ├── Lecture_02/
│   │   └── variables.py
│   ├── Lecture_03/
│   │   └── data_types.py
│   └── Lecture_04/
│       └── strings.py
│
├── 02_Control_Flow/
│   ├── Lecture_01/
│   ├── Lecture_02/
│   └── Practice/
│
├── 03_Functions/
│   ├── Lecture_01/
│   └── Practice/
│
├── 04_Data_Structures/
│   ├── Lists/
│   ├── Tuples/
│   ├── Sets/
│   └── Dictionaries/
│
├── 05_OOP/
│   ├── Classes/
│   ├── Objects/
│   └── Inheritance/
│
├── 06_Intermediate/
├── 07_Advanced/
├── 08_Flask/
├── 09_NumPy_Pandas/
├── 10_Machine_Learning/
│
└── Projects/
```

I'll update the lecture folders as I progress. The folder names and topics may change depending on the actual tutorial.

### 2. HTML

Learning HTML from the beginning and practising each topic separately.

Topics:

- HTML document structure
- Headings and paragraphs
- Links and images
- Lists and tables
- Forms and input fields
- Semantic HTML
- Audio and video
- Basic accessibility

```text
HTML/
│
├── README.md
├── Lecture_01/
├── Lecture_02/
├── Lecture_03/
├── Lecture_04/
├── Forms/
├── Tables/
└── Projects/
```

### 3. CSS

Learning how to style web pages and make them responsive.

Topics:

- CSS syntax and selectors
- Colours and backgrounds
- Margins and padding
- Box model
- Display and positioning
- Flexbox
- CSS Grid
- Transitions and animations
- Responsive design
- Media queries

```text
CSS/
│
├── README.md
├── Lecture_01/
├── Lecture_02/
├── Lecture_03/
├── Box_Model/
├── Flexbox/
├── Grid/
├── Animations/
└── Projects/
```

### 4. JavaScript

I'll start JavaScript after building a foundation in HTML and CSS.

Topics:

- Variables and data types
- Operators
- Conditions and loops
- Functions
- Arrays and objects
- DOM manipulation
- Events
- Async JavaScript
- Fetch API

```text
JavaScript/
│
├── README.md
├── Lecture_01/
├── Lecture_02/
├── Basics/
├── DOM/
├── Events/
└── Projects/
```

---

## Learning Git and GitHub

I'm also learning Git and GitHub alongside programming.

I want to understand how version control works, how to maintain repositories, how to track changes and how developers collaborate on projects.

### Git vs GitHub

- **Git:** A version control system that tracks changes in code on my computer.
- **GitHub:** An online platform where I can store Git repositories and share or collaborate on code.

### Git Commands and Their Uses

| Command | What it does |
|---|---|
| `git --version` | Checks whether Git is installed |
| `git config --global user.name "Name"` | Sets my Git username |
| `git config --global user.email "email"` | Sets my Git email |
| `git init` | Creates a Git repository |
| `git status` | Shows changed and untracked files |
| `git add .` | Stages all changes |
| `git add filename` | Stages one specific file |
| `git commit -m "message"` | Saves a snapshot of staged changes |
| `git log` | Shows commit history |
| `git diff` | Shows unstaged changes |
| `git branch` | Lists branches |
| `git branch branch-name` | Creates a new branch |
| `git switch branch-name` | Switches to another branch |
| `git merge branch-name` | Merges another branch into the current one |
| `git clone URL` | Downloads an existing repository |
| `git remote -v` | Shows connected remote repositories |
| `git remote add origin URL` | Connects a remote repository |
| `git push -u origin main` | Pushes the branch to GitHub and sets its upstream |
| `git push` | Uploads committed changes |
| `git pull` | Fetches and integrates remote changes |
| `git fetch` | Downloads remote updates without merging |
| `git restore filename` | Discards unstaged changes in a file |
| `git rm filename` | Removes a tracked file |
| `git mv old new` | Renames or moves a tracked file |
| `git reset` | Unstages changes or moves the current branch pointer, depending on options |
| `git stash` | Temporarily stores uncommitted changes |
| `git tag` | Creates or lists version tags |

### My Regular Git Workflow

Whenever I finish a lecture or make some progress, I'll use this basic workflow:

```bash
git status
git add .
git commit -m "Completed Python lecture 03"
git push
```

This will become my regular habit.

### GitHub Topics I'll Learn

- Creating repositories
- Public and private repositories
- Writing README files
- Uploading projects
- Understanding commits
- Branches and merging
- Forking repositories
- Pull requests
- Issues
- `.gitignore`
- GitHub profile management
- Basic collaboration and open source

---

## How I'll Organise Each Lecture

Every lecture will have its own folder. I'll keep the code and practice files inside it.

Example:

```text
Python/
└── 01_Basics/
    └── Lecture_03/
        ├── variables.py
        ├── data_types.py
        ├── practice.py
        └── notes.md
```

In `notes.md`, I'll write a few things:

- What I learned in this lecture
- Important concepts
- Commands or syntax worth remembering
- Questions I still have
- Small experiments I tried myself

I won't try to make every file perfect. The idea is to keep track of how my understanding improves over time.

---

## My Study Routine

**College days:** Around 2–3 hours.

**Weekends and holidays:** More time for practice and projects.

My target is around two lectures per day, depending on their length and difficulty.

Watching a tutorial isn't enough. I'll try to write the code myself, change things, break them and understand why they work.

---

## Progress Tracker

### Python
- [ ] Python setup
- [ ] Basics
- [ ] Control flow
- [ ] Functions
- [ ] Data structures
- [ ] OOP
- [ ] Intermediate Python
- [ ] Advanced Python
- [ ] Flask
- [ ] NumPy and Pandas
- [ ] Machine Learning

### Web Development
- [ ] HTML
- [ ] CSS
- [ ] Responsive design
- [ ] JavaScript
- [ ] DOM manipulation
- [ ] Frontend projects

### Git and GitHub
- [ ] Git installation and configuration
- [ ] Basic Git commands
- [ ] Commits and branches
- [ ] GitHub repositories
- [ ] Push and pull
- [ ] Merge and pull requests
- [ ] `.gitignore`
- [ ] Open-source contribution basics

---

## The Goal

By the end of this journey, I want to be comfortable writing code without depending on tutorials for every little thing.

I want to understand the fundamentals, build applications, work with data and eventually explore AI and Machine Learning.

This repository will grow as I learn. Some code might be simple, some might be messy, and some might not work on the first try. That's fine.

**December 2026 — September 2027**

*One lecture, one concept and one step at a time.*
