# Claude Code memory file templates for Unreal Engine

Two starter files that give Claude Code a memory for your Unreal project.

Claude Code forgets everything between sessions. These files fix that:

- **CLAUDE.md**: the house rules. Claude Code loads it at the start of every session, so keep it short.
- **SPEC.md**: what you're building right now. Update it whenever you start something new, so Claude stays on task.

Following the setup video? **[PROMPTS.md](PROMPTS.md)** has every prompt from it, ready to copy.

## How to use them

1. Download CLAUDE.md and SPEC.md (or copy their text).
2. Put both in your Unreal project's root folder: the folder with your .uproject file and the .mcp.json file that Unreal MCP creates.
3. In CLAUDE.md, replace every [YourProjectName] with your project's name.
4. Fill in SPEC.md with the one thing you're building next. Replace everything in [square brackets].
5. Commit both files to Git.
6. Start a new Claude Code session in that folder and ask: "Read CLAUDE.md and SPEC.md and tell me what we're building and what rules you follow."

## Tips

- Keep CLAUDE.md short. Long lists of assets belong in SPEC.md, not here.
- Rewrite SPEC.md for each new feature instead of piling everything into one file.
- These are templates, not rules. Change them to fit how you work.

## What you need

- Unreal Engine 5.9 with the Unreal MCP plugin (on by default in 5.9)
- Claude Code (needs a paid Claude plan)
- Git, so every change can be undone

Free to use and change.
