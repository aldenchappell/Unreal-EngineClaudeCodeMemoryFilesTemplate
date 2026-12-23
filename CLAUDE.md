# [YourProjectName]

Unreal Engine 5.9 game project. C++ for core systems, Blueprints for fast tweaking.
Claude Code talks to the editor through Epic's Unreal MCP server (http://127.0.0.1:8000/mcp, set up in .mcp.json).

## How we work
- Git is the undo. I commit before every prompt that changes the project. If you're about to make a big change and there are uncommitted changes, stop and tell me first.
- Work in small steps. One editor tool call at a time, and keep each one short (long calls can time out).
- Read back after every change: quote the name, location or value you set, so I can check it.
- Find tools with list_toolsets, then describe_toolsets / describe_tools, then call_tool. Don't guess tool names.
- Stop and report on any error. Don't retry the same thing more than twice.
- Keep outputs small: errors only, or the last 30 log lines.

## Do not
- Don't delete, move or rename assets or actors unless I asked for exactly that.
- Don't edit .uasset or .umap files as text. Change them through the editor tools.
- Don't touch Binaries, Intermediate, Saved, DerivedDataCache or Build.
- Don't change project settings, plugins or .mcp.json unless I ask.
- Don't push to GitHub unless I ask.

## Naming
- Follow Epic's conventions: BP_ Blueprints, SM_ static meshes, M_ materials, MI_ material instances, T_ textures.
- C++ classes use Unreal prefixes (A for actors, U for objects and components, F for structs).

## Building
- Close the editor, then build the [YourProjectName]Editor target (Development Editor, Win64) from Visual Studio, then reopen.
- If the editor asks to rebuild missing modules, build from Visual Studio instead.

## Right now
- What we're building is in SPEC.md. Read it before starting a task and stay inside it.
