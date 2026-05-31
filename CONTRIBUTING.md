# Contributing to Mostafa Faried's Cybersecurity Portfolio

Thank you for your interest in contributing! This is a personal portfolio project, but feedback, bug reports, and suggestions are always welcome.

---

## 📋 How to Contribute

### 🐛 Reporting Bugs

If you spot a visual glitch, broken link, or accessibility issue:

1. **Search existing issues** to avoid duplicates.
2. **Open a new issue** with the label `bug`.
3. Include:
   - Browser name and version
   - Operating system
   - Steps to reproduce
   - Screenshot (if applicable)

### 💡 Suggesting Improvements

Have an idea to improve the design, SEO, or content?

1. Open a new issue with the label `enhancement`.
2. Describe the improvement clearly and why it would be valuable.

### 🔧 Submitting a Pull Request

For code contributions (layout fixes, accessibility improvements, typo corrections):

1. **Fork** the repository.
2. **Create a branch** with a descriptive name:
   ```bash
   git checkout -b fix/mobile-nav-overflow
   # or
   git checkout -b feat/add-dark-light-toggle
   ```
3. **Make your changes** — keep them focused and minimal.
4. **Test** in at least two browsers (Chrome + Firefox recommended).
5. **Commit** using a clear message:
   ```bash
   git commit -m "fix: correct mobile nav overflow on 375px viewport"
   ```
6. **Push** and open a Pull Request against the `main` branch.

---

## ✅ Code Style Guidelines

- **HTML**: Use semantic elements. Preserve existing `id` attributes (used for nav anchoring). Add `aria-*` attributes where helpful.
- **CSS**: Follow the existing CSS custom property (variable) system. Do not introduce inline styles unless strictly necessary. Add comments for any new sections using the existing `/* ─── SECTION ─── */` format.
- **JavaScript**: Keep it vanilla — no frameworks. Comment non-obvious logic. Use `const`/`let`, arrow functions, and modern APIs.

---

## 🚫 What NOT to Change

- Personal content (name, contact details, project descriptions, certifications) — these are the owner's actual credentials.
- The core color palette and design tokens in `:root{}`.
- External links to live project demos.

---

## 🙏 Thank You

Even a star ⭐ on the repository is a meaningful contribution and helps the portfolio get noticed by recruiters!
