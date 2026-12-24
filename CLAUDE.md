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
Pattern: Prefix_BaseName_Descriptor_Variant, in English. Two-digit numbers for variants. Examples: SM_Pipe_Short, SM_Pipe_01, T_Pipe_Long_N.

**Blueprints**
- BP_ Blueprint class (BP_Door)
- BPI_ Blueprint Interface
- AC_ Actor Component
- Widget_ UMG widget
- E enum, no underscore (EWeaponType)
- F_ struct
- DT_ Data Table
- Name_AnimBP for Animation Blueprints (Player_AnimBP)

**C++ (Epic's coding standard)**
- A actors (AActor), U other UObjects and components, S Slate widgets
- F structs and plain classes, E enums, I interfaces, T templates
- b for booleans (bIsOpen)
- PascalCase with no underscores. Functions that return a bool ask a question: IsOpen(), CanInteract().
- File names drop the prefix: ADoor lives in Door.h and Door.cpp.

**Meshes, materials and effects**
- SM_ static mesh, SK_ skeletal mesh
- M_ material, MI_ material instance, MF_ material function, MPC_ material parameter collection
- NS_ Niagara system, Curve_ curves, CamShake_ camera shake

**Textures: T_ plus an ending**
- _D color, _N normal, _E emissive, _M mask, _R roughness, _MT metallic, _AO ambient occlusion

**Animation and physics**
- BS_ blend space, PHYS_ physics asset
- As endings: _Montage, _SKEL skeleton, _PhysMat physics material

**Audio**
- S_ sound wave with a category (S_UI_Click), MSS_ MetaSound source, Att_ attenuation

## Building
- Close the editor, then build the [YourProjectName]Editor target (Development Editor, Win64) from Visual Studio, then reopen.
- If the editor asks to rebuild missing modules, build from Visual Studio instead.

## Right now
- What we're building is in SPEC.md. Read it before starting a task and stay inside it.
