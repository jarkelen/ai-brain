# Onboarding a New Project into `ai-brain`

Set the project/folder name and repository path below, then run the commands in your terminal.

## 1. Set Your Project Variables

Replace the values below with your new project's details (for example, `my-new-rails-app` and its full folder path):

```bash
PROJECT_NAME="my-new-rails-app"
REPO_PATH="/Users/johnvanarkelen/Developer/$PROJECT_NAME"
BRAIN="$HOME/ai-brain"
```

*(If you are already inside the project directory in your terminal, you can simply run `PROJECT_NAME="$(basename "$PWD")"` and `REPO_PATH="$PWD"`.)*

---
## 2. Manual Option (Step-by-Step)

### A. Create the project memory file and plans folder
```bash
mkdir -p "$BRAIN/plans/$PROJECT_NAME"

cat << EOF > "$BRAIN/memories/projects/$PROJECT_NAME.md"
# $PROJECT_NAME
Local path: \`$REPO_PATH\`

## Stack & Versions
- Ruby / Rails:
- Database / Queue / Storage:
- Deployment:

## Notes & Gotchas
-
EOF
```

### B. Register the project in `INDEX.md`
Add this line under `Projects:` in `~/ai-brain/INDEX.md`:

```markdown
  - $PROJECT_NAME: `memories/projects/$PROJECT_NAME.md` (plans: `plans/$PROJECT_NAME/`)
```

*(Or append it from the terminal:)*
```bash
echo "  - $PROJECT_NAME: \`memories/projects/$PROJECT_NAME.md\` (plans: \`plans/$PROJECT_NAME/\`)" >> "$BRAIN/INDEX.md"
```

### C. Link the repo's `AGENTS.md`
If the repository already has an `AGENTS.md`, this appends the pointer to the bottom without overwriting existing instructions:

```bash
cat << EOF >> "$REPO_PATH/AGENTS.md"

## External Context
- Check \`~/ai-brain/memories/projects/$PROJECT_NAME.md\`, \`~/ai-brain/skills/projects/\`, and \`~/ai-brain/skills/global/\` for personal conventions and reusable workflows.

EOF
```

---

## 3. Optional: Add Project-Specific Skills

If this project needs custom workflows or overrides that shouldn't apply to other apps, place them in:

```text
~/ai-brain/skills/projects/$PROJECT_NAME-<skill-name>.md
```

---

## 4. Verify It Works

Open **Claude Code**, **Codex CLI**, or **Antigravity** inside `$REPO_PATH` and ask:

> *"Which instruction files did you load, which project memory file applies, and where should feature plans be stored?"*

It should confirm loading your global `ai-brain` rule, the repo's `AGENTS.md`, `~/ai-brain/INDEX.md`, and `~/ai-brain/memories/projects/$PROJECT_NAME.md`.