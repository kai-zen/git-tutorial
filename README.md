# Cursor Prompts — Git Presentation

These are the prompts used during the live coding demonstration.

---

## 1. Create the Initial Website

**What I'll explain:**

Let's create a simple landing page for our Git command cheat sheet. We'll use Tailwind for styling and keep everything in one HTML file.

**Prompt:**

Create an `index.html` file for a Git command cheat sheet.

Use Tailwind CSS via CDN, the Inter font from Google Fonts, and Lucide icons.

Create a clean, modern, dark-themed hero section with:

- Title: Git Cheat Sheet
- Subtitle: Essential Git commands for everyday development.
- A small Developer Toolkit badge.

Make it responsive and visually polished. Keep all code in this single HTML file. Don't add any command sections yet.

---

## 2. Add Git Initialization Commands

**What I'll explain:**

Now that we have our first Git commands, let's display them on our website.

**Prompt:**

Add a section called "Getting Started" to the page.

Include these three commands:

- `git init` — Initialize a Git repository.
- `git add .` — Stage all changes.
- `git commit -m "Initial project setup"` — Save changes as a commit.

Display each command in its own card with a short explanation and a copy button.

Keep the existing design consistent.

---

## 3. Add Status and Log Commands

**What I'll explain:**

We also need commands to inspect our repository and see its history.

**Prompt:**

Add a new section called "Inspecting Your Repository".

Include:

- `git status` — Check the current state of the repository.
- `git log --oneline` — View commit history in a compact format.

Use the same card design and working copy buttons as the previous section.

---

## 4. Add GitHub Commands

**What I'll explain:**

Our project is currently local. Let's add the commands needed to connect it to GitHub and upload it.

**Prompt:**

Add a section called "Working with Remote Repositories".

Include:

- `git remote add origin YOUR_REPOSITORY_URL` — Connect to a remote repository.
- `git remote -v` — Check configured remotes.
- `git push -u origin main` — Push the project to GitHub.
- `git push` — Push future changes.

Use the existing card design. Keep all copy buttons functional.

---

## 5. Add Git Tag Commands

**What I'll explain:**

Finally, let's learn how to mark a specific version of our project using Git tags.

**Prompt:**

Add a section called "Versioning with Tags".

Include:

- `git tag` — List existing tags.
- `git tag v1` — Create a tag named v1.
- `git push origin v1` — Push the tag to GitHub.

Follow the existing design and reuse the same card structure.

---

## Final Check (Only if Needed)

**What I'll explain:**

Let's quickly make sure everything works before publishing.

**Prompt:**

Review the existing HTML page.

Fix any broken copy buttons or layout issues. Make sure the page is responsive and all command sections look consistent.

Don't redesign the page or add new features.
