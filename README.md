# Expense Tracker MCP Server

This project is a **Model Context Protocol (MCP) server** built using **FastMCP**.
It allows AI assistants (like Claude Desktop) to **track, edit, delete, and analyze expenses** through tool calls.

---

# Project Structure

Your folder contains the following files:

```
.gitignore
.python-version
README.md
categories.json
expenses.db
main.py
pyproject.toml
uv.lock
```

⚠️ **Important:**
The file `expenses.db` **should NOT be uploaded to GitHub** because it is a database file generated during runtime.

---

# Step 1 — Add `expenses.db` to `.gitignore`

Open `.gitignore` and add:

```
expenses.db
.env
.venv/
```

Example `.gitignore`:

```
.venv/
.env
expenses.db
__pycache__/
```

Save the file.

---

# Step 2 — Initialize Git (already done)

Run:

```
git init
```

---

# Step 3 — Add Files

Run:

```
git add .
```

Check:

```
git status
```

Now `expenses.db` should **not appear**.

---

# Step 4 — Commit

Run:

```
git commit -m "Initial commit: Expense Tracker MCP Server"
```

---

# Step 5 — Create GitHub Repository

Go to GitHub and create a repository:

```
expense-tracker-mcp
```

⚠️ **Do NOT initialize with README** because the project already contains one.

---

# Step 6 — Connect GitHub Repository

Run:

```
git remote add origin https://github.com/KaustavWayne/expense-tracker-mcp.git
```

Check:

```
git remote -v
```

---

# Step 7 — Rename Branch

Your branch is `master`. Change it to `main`.

```
git branch -M main
```

---

# Step 8 — Push to GitHub

Run:

```
git push -u origin main
```

---

# Final Git Command List

You can remember it like this:

```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repo-url>
git push -u origin main
```

---

# After This

Your project will appear here:

```
https://github.com/KaustavWayne/MCP-Expense-Tracker-Project.git
```

---

# Portfolio Recommendation

Since you built **two MCP projects**, your GitHub should contain:

```
expense-tracker-mcp
proxy-server-mcp
```

These demonstrate:

* MCP tool development
* FastMCP server architecture
* AI tool integration
* Claude Desktop integration

They make a strong **Generative AI portfolio project**.
