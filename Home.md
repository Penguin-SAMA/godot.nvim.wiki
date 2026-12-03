# godot.nvim User Guide

godot.nvim lets you edit Godot projects in Neovim, browse and modify scene trees, open the Godot editor, and optionally run and debug games.

This guide focuses on how to use each feature.

## Installation

### LazyVim

Create `lua/plugins/godot.lua` in your Neovim configuration:

```lua
return {
  {
    "Penguin-SAMA/godot.nvim",
    lazy = false,
    main = "godot",
    opts = {},
  },
}
```

Restart Neovim after installing the plugin.

With another plugin manager, make sure the plugin is on Neovim's runtimepath and call:

```lua
require("godot").setup({})
```

## Configuration

### Set Godot installation directories

```lua
opts = {
  godot_path = "F:/Godot",
}
```

Multiple directories are supported:

```lua
opts = {
  godot_path = { "F:/Godot", "D:/Tools/Godot" },
}
```

The plugin selects a matching Godot version from these directories. If several candidates match, it opens a picker.

You can also specify the executable directly:

```lua
opts = {
  executable = "F:/Godot/Godot_v4.7.2-stable_win64.exe",
}
```

On Windows, `GODOT_NVIM_EXECUTABLE` can also be used:

```powershell
$env:GODOT_NVIM_EXECUTABLE = "F:\Godot\Godot_v4.7.2-stable_win64.exe"
```

### Feature switches

```lua
opts = {
  features = {
    scene_tree = true,
    bridge = true,
    dap = false,
    shader_lsp = true,
    formatting = true,
  },
}
```

| Option | Default | Purpose |
| --- | --- | --- |
| `scene_tree` | `true` | Scene tree browsing and scene parsing |
| `bridge` | `true` | Communication with the graphical Godot editor |
| `dap` | `false` | Running and debugging games |
| `shader_lsp` | `true` | Shader completion, hover information, and diagnostics |
| `formatting` | `true` | GDScript and shader formatting |

`dap` requires `nvim-dap`. Disabling a feature does not remove installed tools or project files.

### Tool paths

```lua
opts = {
  shader_lsp = "D:/Tools/gdshader-lsp.exe",
  gdscript_formatter = "D:/Tools/gdscript-formatter.exe",
  clang_format = "D:/Tools/clang-format.exe",
}
```

## First use

1. Open a `.gd`, `.tscn`, or `.gdshader` file inside a directory that contains `project.godot`.
2. Open a `.gd` file to start the Godot language service.
3. Run `:checkhealth godot` to inspect the current status.
4. Run `:GodotOpen` the first time you use scene editing or run controls.
5. If Godot cannot be found, select its executable or installation directory when prompted.

## Godot editor and project connection

### Open and reconnect

```vim
:GodotOpen
:GodotReconnect
```

`:GodotOpen` connects to an existing editor or starts one. Use `:GodotReconnect` after the language service or editor connection is lost.

### Install the Bridge

The Bridge is needed for live scene synchronization and scene editing. It is installed into `addons/nvim_bridge` the first time it is needed. To install or update it manually:

```vim
:GodotBridgeInstall
```

If Godot was already open, enable **Neovim Bridge** under `Project > Project Settings > Plugins`, then reopen the project.

## GDScript editing

Open a `.gd` file to use the Godot language service.

- Code completion appears while you type.
- Use `gd` to jump to a definition.
- Use Neovim's LSP rename command to update a symbol and its references.
- Errors appear as diagnostics.
- Node paths provide completion.
- Saving a script with a new `class_name` refreshes the global class list.

Show documentation for the symbol under the cursor:

```vim
:GodotDoc
:GodotDoc Node.get_tree
```

Format the current file:

```vim
:GodotFormat
```

The plugin repairs mixed tabs and spaces before formatting. Text inside multiline strings is preserved.

Automatic indentation handles `func`, `if`, `elif`, `else`, `for`, `while`, `class`, and `match`, and aligns closing brackets with their opening lines.

## Shader editing

Open a `.gdshader` or `.gdshaderinc` file to use shader support:

- Completion for shader keywords, variables, and functions.
- Function parameter hints.
- Hover documentation.
- Syntax diagnostics.
- Navigation to include files.
- Completion from custom include files.
- Shader formatting.

```vim
:GodotFormat
```

If the shader service is not ready, retry its preparation:

```vim
:GodotToolsRetry
```

## Scene tree

### Open a scene tree

Run this in a `.tscn` file or in a script attached to a scene:

```vim
:GodotTree
:GodotTree res://scenes/main.tscn
```

The scene tree opens in a Neovim sidebar. It supports scene parsing, node folding, script navigation, and node-path insertion.

### Scene tree keybindings

| Key | Action |
| --- | --- |
| `Enter` | Open the selected node's script |
| `r` | Refresh the scene tree |
| `q` | Close the scene tree |
| `za` | Toggle the current branch |
| `h` / `Left` | Collapse or go to the parent |
| `l` / `Right` | Expand or go to the child |
| `i` | Insert a node path |
| `I` | Insert an `@onready` declaration |
| `u` | Undo a scene edit |

### Insert a node path

1. Open the scene tree.
2. Select a node.
3. Open the GDScript attached to that scene.
4. Place the cursor where the reference should be inserted.
5. Press `i` in the scene tree window.

The result looks like:

```gdscript
$Player/Camera2D
```

Press `I` to insert an `@onready` declaration:

```gdscript
@onready var camera_2d: Camera2D = $Player/Camera2D
```

You can also drag a node from the scene tree to the script window. A normal drag inserts a node path. Hold Ctrl while dragging to insert an `@onready` declaration.

## Editing scenes

Scene editing requires the Bridge, a running graphical Godot editor, and the target scene open in Godot.

### Rename a node

Select a node in the scene tree, press `R`, enter the new name, and confirm.

### Delete a node

Select a node, press `d`, and confirm. The node and its subtree are deleted.

### Reparent a node

Select a node, press `m`, and choose a new parent. The node is appended to the new parent's children.

### Other Bridge operations

The Bridge also supports operations through the Godot editor for:

- Adding nodes.
- Attaching scripts.
- Connecting signals and generating callbacks.
- Opening resources.
- Requesting a filesystem rescan.
- Undoing scene edits.

If an edit fails because of a scene conflict, save or reload the scene in Godot and retry. The plugin rejects edits to scene roots, inherited scenes, instance boundaries, and structures that could break animation or resource references. It does not rewrite node paths in GDScript automatically.

## Running and debugging

Enable DAP first:

```lua
opts = {
  features = { dap = true },
}
```

Make sure `nvim-dap` is installed and loadable by Neovim.

### Run a game

```vim
:GodotRun main
:GodotRun current
:GodotRun res://scenes/test.tscn
:GodotStop
:GodotOutput
```

`main` runs the project main scene. `current` runs the current scene. A scene path can be supplied directly.

### Debug a game

```vim
:GodotDebug main
:GodotDebug current
:GodotDebug res://scenes/test.tscn
```

Toggle a breakpoint on the current GDScript line:

```vim
:GodotDebugAction toggle_breakpoint
```

Run debugger controls with:

```vim
:GodotDebugAction continue
:GodotDebugAction frames
:GodotDebugAction step_into
:GodotDebugAction step_over
:GodotDebugAction step_out
```

Godot script errors are shown in Neovim and can be opened at the corresponding file and line.

## Menus and keybindings

Open the built-in menu with:

```vim
:GodotMenu
```

With which-key.nvim installed, press `<leader>G` in normal mode. In LazyVim this is usually `Space`, then `Shift+G`.

Common shortcuts:

| Shortcut | Action |
| --- | --- |
| `Gpo` | Open the Godot editor |
| `Gph` | Run the health check |
| `Gef` | Format the current file |
| `Geg` | Open the resource under the cursor |
| `Geh` | Show documentation at the cursor |
| `Gso` | Open the scene tree |
| `Grm` | Run the main scene |
| `Grc` | Run the current scene |
| `Grs` | Stop the game |
| `Gro` | Open Godot output |
| `Gdb` | Toggle a breakpoint |
| `Gdm` | Debug the main scene |
| `Gdg` | Continue execution |

Here `G` represents the `<leader>G` prefix.

## Health checks and tools

Run:

```vim
:checkhealth godot
```

The report includes the project path, Godot executable, language service, shader LSP, scene parser, Bridge, DAP, formatter tools, and service ports.

Retry failed tool preparation with:

```vim
:GodotToolsRetry
```

Windows x64 can prepare missing tools automatically. On other platforms, install `godot_resource`, `nvim-dap`, `gdshader-lsp`, `gdscript-formatter`, and `clang-format` separately when needed.

## Troubleshooting

### Completion does not appear

Make sure the file is inside a project containing `project.godot`, then run `:checkhealth godot`. If the language service is disconnected, run `:GodotReconnect`.

### Godot cannot be found

Configure `godot_path`, `executable`, or `GODOT_NVIM_EXECUTABLE`, then run `:GodotOpen` again.

### The scene tree does not open

Make sure `scene_tree` is enabled, the scene parser is installed, and the current file is a `.tscn` or a script attached to a scene. Run `:GodotToolsRetry` if necessary.

### A scene edit fails

Make sure the Bridge is installed, the graphical Godot editor is running, Neovim Bridge is enabled, and the target scene is open. Also check that the scene has not been changed by another program.

### Run and debug commands are unavailable

Set `features.dap = true`, install `nvim-dap`, and restart Neovim after changing the configuration.

### A new `class_name` cannot be found

Save the script and run `:GodotReconnect`. If the Godot editor is running, `:GodotOpen` also requests a project filesystem rescan.

## Recommended configuration

```lua
return {
  {
    "Penguin-SAMA/godot.nvim",
    lazy = false,
    main = "godot",
    opts = {
      godot_path = { "F:/Godot", "D:/Tools/Godot" },
      features = {
        scene_tree = true,
        bridge = true,
        dap = true,
        shader_lsp = true,
        formatting = true,
      },
      scene_icons = "nerd",
      toolbar = true,
    },
  },
}
```
