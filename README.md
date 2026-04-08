# Contributing to StudentFund

Thank you for your interest in contributing to **StudentFund**! 🎉

We believe great software is built by diverse teams. Whether you are a student, alumni, professional developer, designer, or technical writer — there is a meaningful place for you here. This document explains everything you need to know to make your first (or hundredth) contribution.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Who Can Contribute](#who-can-contribute)
- [Ways to Contribute](#ways-to-contribute)
- [Branch Strategy](#branch-strategy)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Commit Message Convention](#commit-message-convention)
- [Code Style Guidelines](#code-style-guidelines)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Contributor Recognition](#contributor-recognition)
- [Need Help?](#need-help)

---

## Code of Conduct

By participating in this project, you agree to uphold our community standards:

- Be respectful and inclusive in all interactions
- Welcome contributors of all skill levels
- Give constructive feedback — critique code, not people
- Assume good intent; ask questions before making assumptions
- Zero tolerance for harassment, discrimination, or abusive language

Violations can be reported to the maintainers at **zenz.developers@gmail.com**.

---

## Who Can Contribute

**StudentFund is open to everyone.** There are no prerequisites beyond a willingness to learn and contribute. Here is who we actively welcome:

| Who | How They Contribute |
|---|---|
| **CS Students** | Features, bug fixes, UI components, testing |
| **Non-CS Students** | Documentation, content, UX feedback, translations |
| **College Alumni** | Code reviews, architecture guidance, mentorship |
| **Designers** | UI/UX improvements, Figma mockups, illustrations |
| **Security Researchers** | Vulnerability reporting, auth hardening |
| **Technical Writers** | Documentation, API guides, tutorials |
| **Beginners** | Good First Issues, documentation fixes, typo corrections |

> No contribution is too small. Fixing a typo or improving a sentence in the docs is just as valued as shipping a new feature.

---

## Ways to Contribute

### Code Contributions
- Implement new features from the roadmap
- Fix open bugs listed in [GitHub Issues](https://github.com/zenz-developers/student-fund/issues)
- Write or improve unit and integration tests
- Improve performance and optimize queries

### Design Contributions
- Improve UI components and layouts
- Create or refine Figma prototypes
- Improve accessibility (WCAG compliance)
- Design assets like logos, banners, and illustrations

### Documentation Contributions
- Improve the README or this contributing guide
- Write tutorials or how-to guides
- Add inline code comments for complex logic
- Translate documentation to other languages

### Community Contributions
- Answer questions in GitHub Discussions
- Review open Pull Requests
- Report bugs with detailed reproduction steps
- Suggest new features through Feature Requests

---

## Branch Strategy

We follow a structured branching model to keep the codebase clean and stable.

```
main
│   └── Production-ready code only. Never commit directly.
│
develop
│   └── Active development base. All feature branches merge here first.
│
├── feature/<short-description>
│   └── New features or enhancements
│   └── Example: feature/trust-score-algorithm
│
├── fix/<short-description>
│   └── Bug fixes
│   └── Example: fix/login-redirect-bug
│
├── docs/<short-description>
│   └── Documentation-only changes
│   └── Example: docs/api-reference-update
│
├── design/<short-description>
│   └── UI/UX and styling changes
│   └── Example: design/dashboard-redesign
│
├── test/<short-description>
│   └── Adding or updating tests
│   └── Example: test/payment-integration
│
└── chore/<short-description>
    └── Maintenance tasks (dependencies, configs)
    └── Example: chore/upgrade-mongoose
```

### Rules
- **Never push directly to `main` or `develop`**
- Always branch off from `develop`
- Keep branch names lowercase and hyphen-separated
- Delete your branch after it has been merged

---

## Getting Started

### 1. Fork the Repository

Click the **Fork** button on the top right of the [StudentFund GitHub page](https://github.com/zenz-developers/student-fund).

### 2. Clone Your Fork

```bash
git clone https://github.com/<your-username>/student-fund.git
cd student-fund
```

### 3. Add the Upstream Remote

```bash
git remote add upstream https://github.com/zenz-developers/student-fund.git
```

### 4. Install Dependencies

```bash
# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### 5. Set Up Environment Variables

```bash
cp .env.example .env
# Fill in your values in the .env file
```

### 6. Run the Project Locally

```bash
# Start backend (from /server)
npm run dev

# Start frontend (from /client)
npm run dev
```

---

## Development Workflow

Follow these steps every time you work on a contribution:

```bash
# Step 1 — Sync your fork with the latest changes
git checkout develop
git pull upstream develop

# Step 2 — Create your branch
git checkout -b feature/your-feature-name

# Step 3 — Make your changes
# ... write code, fix bugs, update docs ...

# Step 4 — Stage and commit
git add .
git commit -m "feat: add trust score calculation logic"

# Step 5 — Push to your fork
git push origin feature/your-feature-name

# Step 6 — Open a Pull Request on GitHub
# Go to your fork → Click "Compare & pull request" → Target: develop
```

---

## Pull Request Guidelines

A good Pull Request makes the review process faster for everyone. Please follow these standards:

### Before Opening a PR
- [ ] Your branch is up to date with `develop`
- [ ] Code runs without errors locally
- [ ] You have tested your changes manually
- [ ] No unnecessary files are included (build artifacts, `.env`, `node_modules`)

### PR Title Format

Use the same prefix as your commit messages:

```
feat: add milestone approval notification email
fix: resolve payment verification race condition
docs: update API reference for /milestones endpoint
```

### PR Description Template

When opening a PR, fill in the following:

```markdown
## Summary
Brief description of what this PR does.

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Design / UI change
- [ ] Refactor / cleanup

## How to Test
Step-by-step instructions to test your changes.

## Screenshots (if applicable)
Add before/after screenshots for UI changes.

## Related Issue
Closes #<issue-number>
```

### Review Process
- Every PR requires at least **1 approval** from a maintainer before merging
- Address all review comments before requesting re-review
- PRs with merge conflicts will not be reviewed until conflicts are resolved
- Maintainers may close PRs that are inactive for more than 30 days

---

## Commit Message Convention

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Format

```
<type>: <short description>

[optional body]

[optional footer]
```

### Types

| Type | When to Use |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation changes only |
| `style` | Formatting, whitespace (no logic change) |
| `refactor` | Code restructuring (no feature or fix) |
| `test` | Adding or updating tests |
| `chore` | Build process, dependency updates |
| `perf` | Performance improvements |

### Examples

```bash
feat: add investor milestone approval flow
fix: correct JWT expiry calculation
docs: add environment variable descriptions to README
style: format controllers with Prettier
refactor: extract payment utility functions
test: add unit tests for trust score algorithm
chore: upgrade express to v5
```

---

## Code Style Guidelines

### JavaScript / Node.js
- Use `const` and `let` — never `var`
- Use `async/await` over `.then()` chains
- Always handle errors with `try/catch`
- Use meaningful variable and function names

### React / Next.js
- One component per file
- Use functional components with hooks
- Keep components small and focused
- Use Tailwind utility classes — avoid inline `style` props

### MongoDB / Mongoose
- Always validate data at the schema level
- Use indexes for frequently queried fields
- Never store plain-text passwords — always use bcrypt

### General
- No commented-out code in PRs
- No `console.log` statements in production code (use a logger)
- Write self-documenting code; add comments only when logic is non-obvious

---

## Reporting Bugs

Found a bug? Please help us fix it by opening a [GitHub Issue](https://github.com/zenz-developers/student-fund/issues/new).

Include the following in your bug report:

```markdown
**Describe the bug**
A clear description of what the bug is.

**Steps to Reproduce**
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What you expected to happen.

**Actual Behavior**
What actually happened.

**Screenshots**
If applicable, add screenshots.

**Environment**
- OS: [e.g. Windows 11, macOS 14]
- Browser: [e.g. Chrome 124]
- Node.js version: [e.g. v18.20]
```

> For security vulnerabilities, do **not** open a public issue. Email us directly at **zenz.developers@gmail.com**.

---

## Suggesting Features

Have an idea that could make StudentFund better? We would love to hear it.

Open a [Feature Request Issue](https://github.com/zenz-developers/student-fund/issues/new) and include:

- **Problem Statement** — What problem does this solve?
- **Proposed Solution** — How do you envision it working?
- **Alternatives Considered** — Any other approaches you thought of?
- **Additional Context** — Mockups, examples, or references

---

## Contributor Recognition

Every contributor matters to us. Here is how we say thank you:

- Your name and GitHub profile will be listed in our **Contributors** section in the README
- Consistent contributors may be invited as **project maintainers**
- Active contributors will receive a **StudentFund Contributor** badge for their GitHub profile
- Top contributors each semester will be featured on our project page

---

## Need Help?

If you are stuck, have questions, or just want to say hello:

- Open a [GitHub Discussion](https://github.com/zenz-developers/student-fund/discussions)
- Email the maintainers at **zenz.developers@gmail.com**
- Check existing [Issues](https://github.com/zenz-developers/student-fund/issues) — your question may already be answered

We are happy to help first-time contributors get started. Look for issues tagged **`good first issue`** — these are specifically picked for newcomers.

---

## Thank You

Every line of code, every bug report, every documentation fix makes StudentFund better for every student who uses it. We are grateful for the time and energy you invest in this project.

**Happy contributing!** 🚀

---

*Made with ❤️ by ZenZ Developers*
