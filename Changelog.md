Every release of clawd-git, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-git/releases).

## v0.9.3 · 2026-11-02

- The tabs read Files, Changes, Restore, Commits, Comments

## v0.9.2 · 2026-11-02

- Each thread in Comments has a read button that opens it in the dialog
- A comment's author and text are plain text again, so they can be selected
- Resolved lines still open the dialog on a press

## v0.9.1 · 2026-11-02

- Resolved threads come last in Comments, newest first, a dim line each under Resolved; a press opens one whole in the dialog
- They still don't count on the tab or in Fix all
- b now shows or hides only your own threads

## v0.9.0 · 2026-11-02

- A press on a comment in Comments (its author or its text) opens it in a dialog over the panel: every reply in full, code kept as written
- The dialog takes the keyboard: the arrows scroll it, Escape closes it and the panel comes back
- Fix, Reply, Resolve and Web work from the dialog; Reply and Resolve go on in the panel
- A thread that is gone (resolved elsewhere, the merge request changed) says so

## v0.8.0 · 2026-11-02

- Reply on a thread opens a three-line field under the title; Enter posts it on GitLab under your name, Cancel or an empty Enter posts nothing
- A reply GitLab refuses keeps the field open with your text and says why
- The reply goes to glab as JSON on stdin, so any text is sent as typed (older glab read a bracketed field value as an array)
- A press on Reply, or on a diff line's note, now puts the keyboard in the field, so typing no longer goes to the prompt

## v0.7.1 · 2026-11-02

- Comments hides threads only you wrote in (your username comes from glab); a thread a reviewer replied to stays
- b shows all: resolved threads and your own, dim; the summary says how many of each are hidden
- Your own threads don't count on the tab or in Fix all

## v0.7.0 · 2026-11-02

- Comments lists the review threads of the branch's open GitLab merge request (read with glab): author, age, file:line and the comment, unresolved first, the count on the tab
- Fix hands one thread to Claude with its file, line and replies; Fix all (x) sends every unresolved thread
- Resolve marks a thread resolved on GitLab after asking; Web opens it in the browser; b shows or hides resolved threads
- Clear messages when glab is missing or not logged in, the branch has no merge request, or the repository is on GitHub
- /git-pane comments opens the tab

## v0.6.2 · 2026-10-29

- Commits: each row fills the card exactly, so the age stays whole ("6 months", not "6") and the ages line up on the right, even when a long message is cut.

## v0.6.1 · 2026-10-29

- The Restore tab's note is two short lines, so neither is cut at the card's edge.

## v0.6.0 · 2026-10-29

- Restore points: each time Claude starts on your message, the project's files are kept as they stand (tracked and new files; git-ignored ones left out). The new Restore tab lists the last 20 with the message they came before and how many files differ now; a row previews what restoring would change.
- Restore puts every file back, whatever changed it: Claude's edits, files deleted or moved by a shell command, folders it made, even a new file never committed. It asks first and keeps the present as a restore point too, so a restore can be undone. Save a restore point now keeps one any time.
- Restore points and "This turn" snapshots live in .git/clawd-git/points.git: nothing is added to your repository, history, branches or git log --all, and a restore leaves commits, the branch and staged changes alone. Files only: not the database, not git-ignored files.

## v0.5.0 · 2026-10-28

- The panel is drawn like clawd-debug's pane: a header card with Git, the branch as a chip and how the tree stands (or the latest notice), the tabs as pills, and a content card titled with its name and folder, with clawd-debug's scrollbar and section rules.
- A key bar in the header, every key always drawn (dim when it does not apply): h back, f search, z collapse, d diff all, t turn, b Claude's, x review, v notes, m commit, o open, g debug, r refresh.
- Beside the tabs, where the window is (1–31 of 36).

## v0.4.8 · 2026-10-28

- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.4.7 · 2026-10-28

- **A calmer Files tree**: git marks (M, U, A, D, and a folder's •) line up in a column at the right edge; the selected file gets an accent bar; the debug ▷ buttons stay grey until hovered; tree lines and "… N more" rows are dimmer.

## v0.4.6 · 2026-10-28

- **The branch on its own header line**: the folder path no longer squeezes the branch chip. Files, Changes and Commits show the folder (cut from the start so the project name stays) with the toolbar, and under it the branch chip with the tab's counts.

## v0.4.5 · 2026-10-27

- **New look**, shared with clawd-debug: pill tabs (the open one filled, counts inside), the branch as a chip, the accent colour on the title and action icons. Layout and features are unchanged.

## v0.4.4 · 2026-10-26

- With the clawd-debug mod loaded, a PHP, Python or JavaScript file opens in its debugger pane from the panel: a ▷ at the end of the file's row in Files and Changes, or **Debug** beside **Open** on its diff. Without clawd-debug nothing changes.

## v0.4.3 · 2026-10-19

- The panel starts over after `/clear`: it re-reads git in full, reopens the side pane if it should be up, and "This turn" no longer diffs against the previous conversation. Before, the panel could stay empty or stale until git changed.

## v0.4.2 · 2026-10-18

- A denser panel: one frame instead of two, and no blank rows between change groups, notes, the commit draft and the files of a diff, so more rows fit.
- Row actions (stage, unstage, discard, remove note) are padded a space on each side, so each is an easy three-cell target.

## v0.4.1 · 2026-10-18

- **This turn** is on show from the first turn on, with a count once Claude changed something. Before, it stayed hidden until a turn changed a file, so the view was easy to miss.

## v0.4.0 · 2026-10-18

- **This turn**: the panel snapshots the working tree when a turn of Claude's begins (a git tree object written through a copy of the index, so your files, staged changes and history are untouched). This turn in Changes shows exactly what Claude changed since your last message, new files included.
- **Review notes**: a **+** beside every diff line opens a note on it; notes show under their lines and gather in Changes, and **Send review** gives them to Claude in one message with file, line and code.
- `/git-pane turn` opens the turn's diff.

## v0.3.0 · 2026-10-18

- Files Claude writes this session are marked ✦ in Files and Changes; **By Claude** narrows Changes to them.
- Stage, unstage and discard from each row (discard asks first), and Stage all / Unstage all per group.
- **Commit** drafts a message for what is staged, in the style of your recent commits; commit it, ask again, or hand it to Claude.
- **Review** on a diff and **Explain** on a commit send Claude the request.
- **Open** shows a file in your editor at its first changed line.
- A tick runs `git status` alone and reads the rest only when something moved.
- The Plan tab is gone: clawd-tasks shows the plan under the prompt, and clawd-git no longer installs it.

## v0.2.0 · 2026-10-18

- One panel with Files, Changes, Commits and Plan tabs; diffs open in place with a Back button. The Files pane of 0.1 is now the Files tab.
- Styled like clawd-statusbar: rounded dim frames, dot-separated tabs and title lines, plain terminal colors.
- The header stays pinned while the rows scroll, with a scrollbar; any tab slides sideways when a row is wider than the panel.
- File search, inline change marks, color-only hover.
- Icon sets that follow your fonts (line, nerd, outline, simple), picked automatically so nothing draws as boxes.
- Placement (side or above the prompt), Panel height and Pane background settings.

## v0.1.0 · 2026-10-18

- First release: a live git side pane for Claude Code.
- A Git pane with Changes, Diff, Commits and Plan tabs, and a Files pane with the folder tree on disk, file icons and change markers.
- Refreshes while shown and right after each edit Claude makes.
