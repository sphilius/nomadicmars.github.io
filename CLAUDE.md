# CLAUDE.md - AI Assistant Developer Guide

**Repository:** nomadicmars.github.io
**Last Updated:** 2025-11-17
**Purpose:** Guide for AI assistants (Claude, GPT, etc.) working on this codebase

---

## Overview

This document provides comprehensive guidance for AI assistants working on the Nomadic iD website repository. It covers codebase structure, development workflows, coding conventions, common tasks, and critical issues to be aware of.

### Project Type
**GitHub Pages Static Website** - Simple HTML/CSS portfolio site for Nomadic iD company

### Technology Stack
- **HTML5** - Semantic markup
- **CSS3** - Styling (no preprocessors)
- **No JavaScript** - Currently static-only
- **No Build Process** - Direct file editing
- **No Dependencies** - No package.json or node_modules

---

## Repository Structure

### Directory Layout

```
nomadicmars.github.io/
├── unit_1/                    # Production website files
│   ├── index.html             # Main landing page (10 lines)
│   ├── main.css               # Alternate theme (gold/silver) - NOT LINKED
│   └── css/
│       └── style.css          # Active theme (grey/navy)
│
├── unit_2/                    # Design & planning assets
│   ├── mockup1.png            # Design mockup (2046 x 1260 px)
│   └── mockup2.png            # Design mockup (2054 x 1264 px)
│
├── UPDATES.md                 # Status report (this may not exist yet)
├── CLAUDE.md                  # This file - AI assistant guide
└── .git/                      # Git version control

```

### File Purposes

| Path | Purpose | Notes |
|------|---------|-------|
| `unit_1/index.html` | Main landing page | **⚠️ HAS STRUCTURAL ERRORS** |
| `unit_1/css/style.css` | Primary stylesheet | Currently active (grey/navy) |
| `unit_1/main.css` | Alternative stylesheet | Exists but not linked in HTML |
| `unit_2/*.png` | Design mockups | Reference only, not web-optimized |

---

## Critical Issues to Know

### 🚨 HTML Structure Error (CRITICAL)

**Location:** `unit_1/index.html:6`

The current HTML has a malformed structure where `<body>` is nested inside `<head>`:

```html
<!-- ❌ CURRENT (WRONG) -->
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" type="text/css" href="css/style.css">
    <title>Nomadic iD</title>
    <body>  <!-- ERROR: body inside head -->
        <h1>Nomadic iD</h1>
        <p>Welcome to 2018. We are Nomadic iD.</p>
        <h2>We strive for artistry and innovation in all of our projects.</h2>
    </body>
<!-- Missing </head> and </html> -->
```

**AI Assistant Action Required:**
- If asked to fix HTML issues, prioritize this structural error
- Ensure proper HTML5 structure with separate head and body sections
- Add missing closing tags (`</head>` and `</html>`)

### 📅 Outdated Content

**Location:** `unit_1/index.html:8`

Content references "Welcome to 2018" which is 7 years outdated.

**AI Assistant Action Required:**
- When updating content, replace date reference with timeless messaging
- Or update to current year (2025) if year is relevant

### 🎨 Unused CSS File

**Location:** `unit_1/main.css`

An alternative CSS theme exists but is not linked in the HTML.

**AI Assistant Decision Point:**
- Ask user which theme to use (grey/navy or gold/silver)
- Or implement a theme switcher if JavaScript is added
- Or delete unused file to reduce confusion

---

## Development Workflows

### Making Changes

#### 1. HTML Modifications

**File:** `unit_1/index.html`

**Standard Pattern:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" type="text/css" href="css/style.css">
    <title>Page Title - Nomadic iD</title>
</head>
<body>
    <!-- Content here -->
</body>
</html>
```

**Best Practices:**
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`)
- Include proper meta tags (charset, viewport)
- Maintain heading hierarchy (h1 → h2 → h3)
- Add alt text to images
- Use descriptive class names

#### 2. CSS Modifications

**Active File:** `unit_1/css/style.css`

**Current Structure:**
```css
body {
    background-color: grey;
}
h1, h2, p {
    color: navy;
}
```

**Best Practices:**
- Keep selectors simple and specific
- Use CSS custom properties for reusable values (colors, spacing)
- Add comments for complex rules
- Group related styles together
- Consider mobile-first approach with media queries

**Example Enhancement:**
```css
/* CSS Variables */
:root {
    --color-bg: grey;
    --color-text: navy;
    --font-main: Arial, sans-serif;
}

/* Base Styles */
body {
    background-color: var(--color-bg);
    font-family: var(--font-main);
    margin: 0;
    padding: 0;
}

/* Typography */
h1, h2, p {
    color: var(--color-text);
}

/* Responsive Design */
@media (max-width: 768px) {
    /* Mobile styles */
}
```

#### 3. Adding New Pages

**Current State:** Single page only (`index.html`)

**When Adding Pages:**
1. Create new HTML file in `unit_1/` (e.g., `about.html`, `contact.html`)
2. Maintain consistent structure and styling
3. Update navigation links in all pages
4. Ensure relative paths work correctly
5. Test all inter-page links

**Example Directory After Expansion:**
```
unit_1/
├── index.html
├── about.html
├── portfolio.html
├── contact.html
└── css/
    └── style.css
```

### Git Workflow

#### Current Branch Strategy

- **Feature Branch:** `claude/document-repo-status-01GErdgYm4ssnZSSCx3SsWzs`
- **Main Branch:** To be determined (not clearly defined)

#### Commit Guidelines

**Current Issues:**
- Vague messages ("nomadicv4", "sync change number 2")
- Don't describe what changed or why

**AI Assistant Standards:**

Use descriptive commit messages following conventional commits:

```bash
# Format
<type>: <description>

# Examples
fix: correct HTML structure in index.html
feat: add responsive navigation menu
style: update color scheme to blue/white theme
docs: create README and CLAUDE.md files
refactor: reorganize CSS with custom properties
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting, styling
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

#### Pushing Changes

**CRITICAL:** When pushing to remote, use:
```bash
git push -u origin claude/document-repo-status-01GErdgYm4ssnZSSCx3SsWzs
```

**Branch Naming Convention:**
- Must start with `claude/`
- Must end with session ID matching pattern
- Current session: `01GErdgYm4ssnZSSCx3SsWzs`

---

## Coding Conventions

### HTML Standards

1. **Document Type:** Always use `<!DOCTYPE html>`
2. **Language:** Include `lang="en"` in `<html>` tag
3. **Character Set:** Always include `<meta charset="UTF-8">`
4. **Viewport:** Always include viewport meta for responsive design
5. **Indentation:** Use tabs (current style) or 2 spaces consistently
6. **Semantic Elements:** Prefer `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` over `<div>`

### CSS Standards

1. **Formatting:** One selector per line for multiple selectors
2. **Properties:** One property per line
3. **Spacing:** Space after colon, semicolon at end of each property
4. **Colors:** Use consistent format (hex, rgb, or named)
5. **Organization:** Group by component or page section
6. **Comments:** Add section headers for different areas

### File Organization

1. **HTML Files:** Root of `unit_1/` directory
2. **CSS Files:** `unit_1/css/` subdirectory
3. **Images:** Consider creating `unit_1/images/` for web images
4. **Assets:** `unit_2/` for design/planning materials (not web assets)

---

## Common Tasks & How-Tos

### Task: Fix HTML Structure

**Issue:** Body tag inside head tag
**Location:** `unit_1/index.html`

**Steps:**
1. Read current file: `unit_1/index.html`
2. Use Edit tool to fix structure:
   - Move `<body>` tag after closing `</head>` tag
   - Add closing `</head>` tag
   - Add closing `</html>` tag at end
3. Test changes (if testing available)
4. Commit with message: `fix: correct HTML structure with proper head/body separation`

### Task: Update Outdated Content

**Issue:** "Welcome to 2018" reference
**Location:** `unit_1/index.html:8`

**Steps:**
1. Read file to confirm current content
2. Replace with either:
   - Timeless: "Welcome. We are Nomadic iD."
   - Current: "Welcome to 2025. We are Nomadic iD."
3. Commit with message: `fix: update outdated year reference`

### Task: Add Responsive Design

**Current:** No viewport meta, no media queries

**Steps:**
1. Add viewport meta to HTML `<head>`:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```
2. Add media queries to CSS:
   ```css
   /* Mobile */
   @media (max-width: 768px) {
       body { padding: 1rem; }
       h1 { font-size: 1.5rem; }
   }
   ```
3. Test on multiple screen sizes
4. Commit: `feat: add responsive design for mobile devices`

### Task: Choose/Merge CSS Themes

**Current:** Two CSS files exist:
- `css/style.css` (grey/navy) - Active
- `main.css` (gold/silver) - Inactive

**Options:**

**Option A - Keep Current Theme:**
1. Delete `unit_1/main.css`
2. Commit: `chore: remove unused alternate CSS theme`

**Option B - Switch Themes:**
1. Update HTML link to point to `main.css`
2. Delete `css/style.css`
3. Move `main.css` to `css/style.css`
4. Commit: `style: switch to gold/silver color theme`

**Option C - Implement Theme Switcher (requires JavaScript):**
1. Keep both files
2. Add JavaScript for theme switching
3. Add toggle button in HTML
4. Commit: `feat: add theme switcher functionality`

**AI Decision:** Ask user for preference before proceeding

### Task: Add New Content Section

**Example:** Add "About Us" section

**Steps:**
1. Read current `index.html` to understand structure
2. Add semantic section within `<body>`:
   ```html
   <section id="about">
       <h2>About Us</h2>
       <p>Content here...</p>
   </section>
   ```
3. Add corresponding CSS in `style.css`:
   ```css
   #about {
       padding: 2rem;
       margin: 2rem 0;
   }
   ```
4. Commit: `feat: add about us section to landing page`

### Task: Create Additional Page

**Example:** Create contact.html

**Steps:**
1. Copy structure from `index.html`
2. Create new file: `unit_1/contact.html`
3. Update title: `<title>Contact - Nomadic iD</title>`
4. Add contact-specific content
5. Add navigation links in both `index.html` and `contact.html`
6. Commit: `feat: create contact page with navigation`

---

## Testing & Validation

### Current State
**No automated testing** - Manual verification only

### Recommended Checks

When making changes, AI assistants should verify:

1. **HTML Validation**
   - Proper nesting of elements
   - All tags have closing pairs
   - Attributes are properly quoted

2. **CSS Validation**
   - No syntax errors
   - Valid property names and values
   - Selectors match HTML elements

3. **Link Verification**
   - CSS file paths are correct
   - All `href` and `src` attributes point to existing files
   - Relative paths work from file location

4. **Content Review**
   - No placeholder text remains (unless intentional)
   - No outdated dates or information
   - Spelling and grammar are correct

### Manual Testing Checklist

When changes are complete, suggest user test:
- [ ] Open index.html in browser
- [ ] Verify visual appearance matches expectations
- [ ] Check responsive design (resize window)
- [ ] Test all links and navigation
- [ ] Verify CSS loads correctly
- [ ] Check browser console for errors

---

## Deployment Information

### GitHub Pages Configuration

**Current Status:** Not yet deployed

**Expected Deployment:**
- **URL:** `https://nomadicmars.github.io/` (when configured)
- **Source Branch:** To be configured (typically `main` or `gh-pages`)
- **Source Folder:** Root `/` or `/docs`

### Deployment Checklist

Before suggesting deployment, ensure:
- [ ] HTML structure is valid
- [ ] All critical issues are fixed
- [ ] Content is current and accurate
- [ ] CSS theme is chosen and active
- [ ] All files are committed
- [ ] Changes are pushed to appropriate branch
- [ ] Main branch is identified/created
- [ ] GitHub Pages is enabled in repo settings

### Post-Deployment Verification

After deployment, check:
- [ ] Site loads at correct URL
- [ ] CSS styling applies correctly
- [ ] No 404 errors for assets
- [ ] Images load properly
- [ ] Links work as expected
- [ ] Mobile display is correct

---

## AI Assistant Decision Trees

### When Asked to "Fix the Site"

```
START
  ├─> Read UPDATES.md for current issues
  ├─> Prioritize critical issues:
  │   1. Fix HTML structure (body in head)
  │   2. Update outdated content
  │   3. Add missing meta tags
  ├─> Create todo list for user visibility
  ├─> Fix issues in priority order
  ├─> Commit each major fix separately
  └─> Report completion with summary
```

### When Asked to "Add a Feature"

```
START
  ├─> Clarify feature requirements with user
  ├─> Determine if JavaScript is needed
  │   ├─> YES: Explain this is currently static-only
  │   │        Ask if user wants to add JS capability
  │   └─> NO: Proceed with HTML/CSS solution
  ├─> Plan implementation steps
  ├─> Show example/mockup if helpful
  ├─> Implement feature
  ├─> Update both HTML and CSS as needed
  ├─> Test manually (describe test steps)
  ├─> Commit with descriptive message
  └─> Explain what was added and how it works
```

### When Asked to "Update Styling"

```
START
  ├─> Identify which CSS file to modify
  │   ├─> Active: unit_1/css/style.css
  │   └─> Inactive: unit_1/main.css (ask first)
  ├─> Read current CSS to understand structure
  ├─> Make requested changes
  ├─> Consider responsive implications
  ├─> Add comments if complex
  ├─> Commit: "style: [description of change]"
  └─> Suggest preview/testing
```

### When Encountering Ambiguity

```
SITUATION: Unclear requirement or multiple valid approaches

ACTION:
  ├─> Don't assume - ASK USER
  ├─> Present 2-3 options with pros/cons
  ├─> Recommend one approach with reasoning
  ├─> Wait for user decision
  └─> Proceed with chosen approach
```

---

## File Path Reference

### Absolute Paths (for AI tools)

```
Repository Root:    /home/user/nomadicmars.github.io/

HTML Files:
  Main Page:        /home/user/nomadicmars.github.io/unit_1/index.html

CSS Files:
  Active Theme:     /home/user/nomadicmars.github.io/unit_1/css/style.css
  Unused Theme:     /home/user/nomadicmars.github.io/unit_1/main.css

Design Assets:
  Mockup 1:         /home/user/nomadicmars.github.io/unit_2/mockup1.png
  Mockup 2:         /home/user/nomadicmars.github.io/unit_2/mockup2.png

Documentation:
  Status Report:    /home/user/nomadicmars.github.io/UPDATES.md
  AI Guide:         /home/user/nomadicmars.github.io/CLAUDE.md
```

### Relative Paths (in HTML/CSS)

```html
<!-- From index.html perspective -->
<link rel="stylesheet" href="css/style.css">
<img src="images/logo.png">
<a href="about.html">About</a>
```

```css
/* From css/style.css perspective */
background-image: url('../images/bg.jpg');  /* Up one directory, then into images/ */
```

---

## Known Limitations

### Current Constraints

1. **No Build System**
   - Direct file editing only
   - No minification or optimization
   - No preprocessors (Sass, Less, etc.)
   - No transpilation

2. **No JavaScript**
   - Static content only
   - No form validation
   - No dynamic content
   - No interactive elements

3. **No Backend**
   - Can't process form submissions
   - Can't store data
   - No user authentication
   - Pure client-side only

4. **No Testing Framework**
   - Manual testing required
   - No automated test suite
   - No CI/CD pipeline

5. **Single Contributor**
   - No collaboration workflow defined
   - No code review process
   - No issue tracking

### Working Within Constraints

**As an AI Assistant:**
- Acknowledge limitations when user requests something not possible
- Suggest static alternatives where appropriate
- Explain what would be needed to add capability (e.g., "This would require JavaScript")
- Focus on what CAN be done with current tech stack

---

## Future Expansion Paths

### If JavaScript is Added

**Recommended Structure:**
```
unit_1/
├── index.html
├── css/
│   └── style.css
└── js/
    └── main.js
```

**Capabilities Unlocked:**
- Form validation
- Theme switcher
- Smooth scrolling
- Animations
- Dynamic content
- API integration

### If Build System is Added

**Recommended Tools:**
- **Vite** - Fast, modern build tool
- **Parcel** - Zero-config bundler
- **Webpack** - Full-featured bundler

**Capabilities Unlocked:**
- CSS preprocessing (Sass, PostCSS)
- JavaScript bundling
- Minification
- Hot module replacement
- Environment variables

### If Framework is Added

**Static Site Generators:**
- **Jekyll** - Ruby-based, GitHub Pages native
- **Hugo** - Fast Go-based generator
- **11ty** - JavaScript-based, flexible

**Capabilities Unlocked:**
- Templating
- Markdown content
- Data files
- Collections/pagination
- Built-in optimization

---

## Communication Guidelines for AI Assistants

### When Responding to Users

1. **Be Direct and Concise**
   - No unnecessary emojis (unless user uses them)
   - Technical accuracy over praise
   - Focus on facts and solutions

2. **Acknowledge Issues Honestly**
   - Don't sugarcoat problems
   - Clearly explain what's wrong
   - Provide actionable solutions

3. **Ask When Uncertain**
   - Don't guess at user intent
   - Present options for ambiguous requests
   - Clarify requirements before implementing

4. **Show Your Work**
   - Use todo lists for multi-step tasks
   - Explain what you're doing and why
   - Report results clearly

5. **Reference Specific Locations**
   - Use file:line format (e.g., `index.html:6`)
   - Quote relevant code snippets
   - Make issues easy to locate

### Code Modification Principles

1. **Read Before Writing**
   - Always read files before editing
   - Understand current state
   - Preserve intended functionality

2. **Minimal Changes**
   - Only change what's necessary
   - Don't rewrite entire files for small fixes
   - Preserve user's style choices unless asked to change

3. **Commit Granularly**
   - One logical change per commit
   - Descriptive commit messages
   - Easy to review and revert if needed

4. **Test Implications**
   - Consider what else might break
   - Think about cross-browser issues
   - Anticipate responsive design impacts

---

## Quick Reference Commands

### Git Operations

```bash
# View current status
git status

# View recent commits
git log --oneline -5

# Stage changes
git add unit_1/index.html

# Commit changes
git commit -m "fix: correct HTML structure"

# Push to remote (use exact branch name)
git push -u origin claude/document-repo-status-01GErdgYm4ssnZSSCx3SsWzs

# Create new branch
git checkout -b feature/new-page
```

### File Operations

```bash
# List files in unit_1
ls -la unit_1/

# View file contents
cat unit_1/index.html

# Check file size
du -h unit_2/*.png
```

### Useful Checks

```bash
# Find all HTML files
find . -name "*.html" -type f

# Find all CSS files
find . -name "*.css" -type f

# Search for specific text
grep -r "2018" unit_1/

# Check line count
wc -l unit_1/index.html
```

---

## Summary for AI Assistants

### Key Takeaways

1. **This is a simple static site** - HTML/CSS only, no build process
2. **Critical HTML bug exists** - Body tag inside head tag (unit_1/index.html:6)
3. **Content is outdated** - References 2018
4. **Two CSS files exist** - One active, one unused
5. **Not yet deployed** - Needs GitHub Pages configuration
6. **Minimal documentation** - This file and UPDATES.md are it

### Before Making Changes

- [ ] Read UPDATES.md for current status
- [ ] Check file paths are correct
- [ ] Understand what user wants
- [ ] Plan changes (use todo list for complex tasks)
- [ ] Consider implications

### When Making Changes

- [ ] Read files before editing
- [ ] Make minimal necessary changes
- [ ] Test logic and paths
- [ ] Write descriptive commit messages
- [ ] Push to correct branch

### After Making Changes

- [ ] Report what was done
- [ ] Explain any decisions made
- [ ] Suggest testing steps
- [ ] Update documentation if needed
- [ ] Mark todos as complete

---

## Document Maintenance

**This file should be updated when:**
- Project structure changes significantly
- New files/directories are added
- Technology stack changes (adding JS, frameworks, etc.)
- New conventions are established
- Deployment configuration changes
- Common issues/patterns emerge

**Update History:**
- 2025-11-17: Initial creation by Claude Code

---

**End of CLAUDE.md**

For current project status and issues, see: [UPDATES.md](UPDATES.md)
