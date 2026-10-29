In `/config`:

| Setting | |
|---|---|
| **Placement** | `side` (default): docked beside the conversation. `prompt`: inside the main screen, above the prompt |
| **Panel height** | rows above the prompt, with Placement `prompt` (16) |
| **Show on start** | show the panel when a session starts |
| **Refresh every** | seconds between status checks (2) |
| **File icons** | `auto` (default) picks by your fonts: with a [Nerd Font](https://www.nerdfonts.com/), `line` (VS Code's Codicons); else `outline` (🗀 🗁 🗋, from Noto Sans Symbols 2) when the fonts have it; else `simple` (colored dots). Or `nerd` for colored file-type icons, or `off`. Nothing draws as boxes |
| **Pane background** | `none` (default) keeps your terminal's background; or a color |
| **Editor** | `auto` tries code, cursor, zed, subl and phpstorm, then the system's opener; or a command with `{file}` and `{line}`, e.g. `code -g {file}:{line}` |

## Every option

As `clawd-git` declares them; set them in `/plugin` (or `/config`), or from a shell with `claude plugin configure clawd-git@itsomidho`.

| Setting | Key | Default | What it does |
|---|---|---|---|
| Show on start | `autoOpen` | `true` | Show the git panel when a session starts. /git-pane shows or hides it. |
| Refresh every (seconds) | `refreshSeconds` | `2` | How often the pane re-reads git while it is shown. It also refreshes right after each file edit or shell command. |
| File icons | `icons` | `auto` | auto: with a Nerd Font installed, line icons (VS Code's Codicons); else outline symbols when the fonts have them; else colored dots. line, nerd (colored file-type icons), outline, simple or off to force one. One of: `auto`, `line`, `nerd`, `outline`, `simple`, `off`. |
| Pane background | `background` | `none` | none (the default) keeps your terminal's own background. Or a hex color for a sidebar shade; pick one a step lighter than your terminal's, e.g. #1d1e20 on a #161718 terminal. |
| Panel height (rows) | `rows` | `16` | With Placement set to prompt: how many rows the panel takes above the prompt, at most half the screen. |
| Placement | `placement` | `side` | side: a pane docked beside the conversation (fullscreen terminal). prompt: a panel inside the main screen, above the prompt. One of: `side`, `prompt`. |
| Editor | `editor` | `auto` | How Open shows a file: auto tries code, cursor, zed, subl and phpstorm, then the system's opener. Or a command, with {file} and {line}, e.g. code -g {file}:{line}. |
