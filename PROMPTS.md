# Prompts from the video

Every prompt I send to Claude Code in the Unreal MCP setup video, in order. Use the copy button on each one, or change the words to fit your project.

## 1. Connection check

```text
Call list_toolsets on the Unreal MCP server. List every toolset it returns, one per line, with a few words on what each does. Don't call any other tool and don't change anything in the project.
```

## 2. Memory check

```text
Read CLAUDE.md and SPEC.md in this folder. In three bullets, tell me what this project is, what we're building right now, and the rules you have to follow. Don't edit either file.
```

## 3. Read-only first win

```text
What actors do I have selected in the Unreal editor right now? For each one, give its name, class and location in centimeters. Read only: don't select, move or change anything.
```

## 4. Git setup

```text
Set up Git for this Unreal project, in this folder. In order: 1) Run git init. 2) Create a .gitignore that ignores Binaries, Intermediate, Saved, DerivedDataCache and Build, plus Binaries and Intermediate inside any plugin folder. 3) Run git lfs install, then set Git LFS to track *.uasset and *.umap. 4) Show me the .gitignore and .gitattributes files. Don't commit yet, and don't change anything in Content, Source or Config.
```

## 5. First commit

```text
Stage everything Git isn't ignoring and make the first commit with the message "Initial commit: empty Third Person C++ project". Then run git status and git lfs ls-files and show me both results. Don't push yet.
```

**If the commit fails because of the .vs folder** (Visual Studio keeps files in it open), send this:

```text
Add /.vs/ to .gitignore, then stage everything else and commit. Don't push yet.
```

## 6. Private GitHub repo and push

```text
I'm signed in to GitHub CLI. From this folder, create a private GitHub repo named the same as this project, using gh repo create with --private, --source=. and --push. Then give me the repo's URL and confirm it's private. Don't make anything public and don't touch any other repo.
```

## 7. Smoke test

```text
In the open level, find the PlayerStart actor. Spawn one PointLight named Smoke_Light 200 units directly above it (same X and Y, Z plus 200). Then start Play In Editor, wait 5 seconds and stop it. Finally, read back Smoke_Light's location and quote the numbers. Change nothing else in the level.
```
