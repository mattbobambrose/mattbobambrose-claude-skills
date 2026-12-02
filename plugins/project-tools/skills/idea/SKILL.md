---
name: idea
description: Capture a future idea mid-conversation into FUTURE_IDEAS.md at the project root without derailing the current task
argument-hint: "<idea text>"
allowed-tools:
  - Bash
---

Park an idea in the project's `FUTURE_IDEAS.md` so the current work can continue.

## Steps

1. **Get the idea text**: Use `$ARGUMENTS` as the idea. If it is empty, use the idea the user just described in the
   conversation (e.g., "save that as an idea"). If there is still no clear idea, ask for it in one short question.
   Keep the user's wording; only fix obvious typos. Do not expand it or add implementation details.

2. **Append it in a single Bash call**, substituting the idea text between the `IDEA` markers:

   ```bash
   f="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/FUTURE_IDEAS.md"
   [ -f "$f" ] || printf '# Future Ideas\n\n' > "$f"
   [ -n "$(tail -c1 "$f")" ] && echo >> "$f"
   idea=$(cat <<'IDEA'
   <idea text>
   IDEA
   )
   printf -- '- %s: %s\n' "$(date +%F)" "$idea" >> "$f"
   ```

   This creates the file with a `# Future Ideas` heading if missing and appends a dated bullet without reading the
   file.

3. **Confirm and resume**: Reply with a single line, e.g. `Saved to FUTURE_IDEAS.md: <idea text>`. If a task was
   in progress before the idea came up, continue it immediately from where it left off.

## Important

- Do NOT investigate, plan, discuss, or start implementing the idea. The point is to park it and stay focused.
- Do NOT commit `FUTURE_IDEAS.md`. Leave it for the user to commit when they choose.
