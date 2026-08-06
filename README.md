# Lab: Build a Game of Life SPA with GitHub Copilot

> **Reading this in VS Code?** For the best experience, open this file in **Markdown Preview** so it's easier to read and the prompt boxes get a one-click copy button. Right-click the `README.md` tab and choose **Open Preview**, or press `Ctrl+Shift+V` (Windows) / `Cmd+Shift+V` (macOS).

> **Duration:** 45–60 minutes
> **Level:** Beginner to Intermediate
> **Goal:** Use GitHub Copilot to build a fully working *Conway's Game of Life* single-page app (SPA) that runs locally by simply double-clicking an HTML file — no installs, no Node.js, no containers, no Codespaces.

## Prerequisites (check these before you start)

- [ ] A GitHub account with an active **GitHub Copilot** license (Free, Pro, Business, or Enterprise).
- [ ] VS Code installed **or** portable, with the **GitHub Copilot** and **GitHub Copilot Chat** extensions signed in.
- [ ] A modern browser installed.
- [ ] This lab repo cloned and open in VS Code (or your IDE of choice) — you'll create your files inside it.

> **Having trouble getting set up?** If you can't install the extensions or something on this list is missing, don't worry — ask your facilitator for help, or jump to [Appendix A: No-VS-Code fallback](#appendix-a--no-vs-code-fallback) to run the lab entirely in your browser.

---

## Learning objectives

By the end of this lab, you'll have practiced these GitHub Copilot features:

| Copilot Feature | Where it's used in the lab |
|---|---|
| **Inline code completion** (ghost text) | Writing the grid and cell logic (Step 2) |
| **Copilot Chat** | Explaining code, asking questions |
| **Agent mode** | Building features across your file from Step 3 onward |
| **Slash commands** (`/explain`) | Understanding the code |
| **Comment-driven development** | Turning a `//` comment into working code (Step 2) |
| **Prompt refinement / iteration** | Adding features step by step |
| **Debugging with Copilot** | Fixing an intentionally broken step |

> **Two ways you'll use Copilot in this lab:** In **Step 2** you'll practice **inline completions** (typing a comment and accepting the ghost-text suggestion). From **Step 3 onward** you'll switch to **Agent mode**, where Copilot reads your files, makes multi-step edits for you, and you review and accept the changes. Step 3 shows you how to turn Agent mode on.

---

## What is Conway's Game of Life? (30-second primer)

The Game of Life is a grid of cells that are either **alive** or **dead**. Each step ("generation"), every cell follows four rules based on its 8 neighbors:

1. A live cell with **fewer than 2** live neighbors dies (underpopulation).
2. A live cell with **2 or 3** live neighbors survives.
3. A live cell with **more than 3** live neighbors dies (overpopulation).
4. A dead cell with **exactly 3** live neighbors becomes alive (reproduction).

That's the whole spec. Copilot will help implement it.

---

## Lab structure at a glance

1. **Step 0** — Set up the workspace folder and empty file.
2. **Step 1** — Scaffold the HTML page using Copilot Chat.
3. **Step 2** — Build the grid with inline completions.
4. **Step 3** — Switch to Agent mode and handle cell clicks.
5. **Step 4** — Implement the rules and run the simulation (with test patterns).
6. **Step 5** — Style it with Copilot's help.
7. **Step 6** — Debug an intentional bug.
8. **Step 7** — Extend it (stretch goals).
9. **Wrap-up & reflection.**

Each step includes an **exact prompt to try**, an **expected outcome**, and a **checkpoint**.

---

## Step 0 — Set up your workspace (5 min)

You already have this lab repo cloned and open in VS Code (or your IDE of choice). You'll do all your work inside it, so there's nothing to download or move.

1. In the file explorer, create a **new folder in the root of this repo** to hold your solution — for example **`my-game-of-life`**.
2. Inside that new folder, create a new file named **`index.html`**.
3. Confirm Copilot is active — check the **Copilot status** (see below). If it shows "Ready", you're set.

> **What is the Copilot status bar icon?** It's the small GitHub Copilot icon in VS Code's **Status Bar** (the bar along the bottom of the window; on recent builds it may also appear near the top in the Command Center). It shows Copilot's current state at a glance:
> - **Ready / active** — Copilot is signed in and inline completions are on.
> - **Disabled / slashed icon** — completions are turned off (globally or for this language).
> - **Warning / error** — not signed in, no license, or a network problem.
>
> **Click the icon** to open the Copilot menu, where you can enable or disable completions (globally or just for the current language), open settings, and check your status. This is the fastest way to fix "no suggestions" problems.
>
> **Good news:** this repo already ships a `.vscode/settings.json` that enables inline completions for the languages used in this lab, so completions should work as soon as you're signed in.

**Prefer the terminal?** Open the integrated terminal (**Terminal → New Terminal**) from the repo root and run:

- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory my-game-of-life
  New-Item -ItemType File my-game-of-life/index.html
  code my-game-of-life/index.html
  ```
- **macOS / Git Bash (Terminal):**
  ```bash
  mkdir my-game-of-life
  touch my-game-of-life/index.html
  code my-game-of-life/index.html
  ```

> **Checkpoint:** You have an empty `index.html` open, and the Copilot status bar icon is active.
>
> **Stuck?** If you don't see the Copilot icon or it says you're not signed in, ask your facilitator, or open the Command Palette and run "GitHub Copilot: Sign In". If you can't use VS Code at all, switch to the browser-based option in [Appendix A](#appendix-a--no-vs-code-fallback).

---

## Step 1 — Scaffold the page with Copilot Chat (5 min)

Open **Copilot Chat** (the chat icon in the sidebar, or `Ctrl+Alt+I` / `Cmd+Ctrl+I`).

**Try this prompt:**

```text
Create a minimal single-file HTML page for a Conway's Game of Life app. Use only vanilla HTML, CSS, and JavaScript in one index.html file — no external libraries, no CDN links, and no build tools, because it must run by opening the file directly in a browser. For now just give me the HTML skeleton with a <canvas> element (or a grid container), a title, and a place for control buttons.
```

Copy the suggested code into `index.html`.

**Learning moment:** Notice how specifying constraints ("no external libraries", "runs by opening the file directly") shapes Copilot's output. Vague prompts get vague code.

**Prefer the terminal?** Instead of double-clicking, open the file in your default browser from the repo root:

- **Windows (PowerShell):**
  ```powershell
  start my-game-of-life/index.html
  ```
- **macOS (Terminal):**
  ```bash
  open my-game-of-life/index.html
  ```
- **Git Bash on Windows:**
  ```bash
  start my-game-of-life/index.html
  ```

> **Checkpoint:** Save the file, then double-click `index.html` in your file explorer / Finder. A blank page with a title appears in your browser. **This confirms the no-install approach works.**
>
> **Stuck?** If double-clicking opens the file as text instead of a web page, right-click it and choose **Open With → your browser**. Still stuck? Ask your facilitator or check the [Common issues](#common-issues--fixes) table near the end of this guide.

---

![alt text](Data/image-1.png)

## Step 2 — Build the grid (10 min)

Decide on an approach. This lab uses a **`<canvas>`** element for performance, but a CSS-grid of `<div>`s also works. Ask Copilot which is simpler if you like:

**Try this in Chat:** type `/explain` in the chat box first (pick it from the dropdown), then paste the question after it:

```text
What are the trade-offs between using a <canvas> versus a grid of <div> elements for rendering a Game of Life board?
```

Now you'll write the grid logic in JavaScript. **All of your JavaScript goes inside a single `<script>` tag in `index.html`.**

1. Open `my-game-of-life/index.html` in the editor.
2. Find the closing `</body>` tag near the bottom.
3. **Just above** `</body>`, add an empty `<script>` block if you don't already have one:

```html
    <script>
      // Your JavaScript for the Game of Life goes here
    </script>
  </body>
```

4. Also make sure you have a `<canvas>` element in the `<body>` (from Step 1) that the code can draw on, for example:

```html
    <canvas id="board" width="500" height="500"></canvas>
```

Now, **inside the `<script>` tag**, on a new line under the `// Your JavaScript...` comment, type the following comment and let Copilot's **inline completion** fill in the code. After you type the comment and press Enter, ghost text appears — accept it with **Tab**:

```javascript
// Create a 2D grid of size rows x cols, initialized to all dead (0)
```

![alt text](Data/image-2.png)

> **Having trouble seeing suggestions?** If no ghost text appears when you type the comment and press Enter, Copilot inline completions may be disabled for this file, turned off in settings, or blocked by your network. See [Appendix D: No inline suggestions? Fixes](#appendix-d--no-inline-suggestions-fixes) for the checks to run, and ask your facilitator if you're still stuck.

Then, on the next line (still inside the same `<script>` tag), add:

```javascript
// Draw the grid on the canvas: each live cell is a filled square, dead cells are empty
```

![alt text](Data/image-3.png)

Accept each suggestion with **Tab**.

**Learning moment:** Comment-driven development. A clear comment is a prompt. Iterate the comment wording if the suggestion isn't what you want.

At this point you have two **functions** (`createGrid` and `drawGrid`), but nothing actually **calls** them yet — so the canvas will still be blank. Defining a function doesn't run it. Let Copilot wire it up: at the **bottom of the `<script>` tag**, after both functions, type this comment, press Enter, and accept the ghost-text suggestion with **Tab**:

```javascript
// Get the canvas and 2D context, create the grid based on canvas size and a fixed cell size, then draw the initial grid
```

Copilot should generate the setup code that grabs the canvas, creates the grid, and calls `drawGrid`. Review what it produces before accepting.

> **Note:** Copilot generates the `document.getElementById(...)` call based on your canvas `id`. If the grid still doesn't appear, double-check that the id in the generated code matches the `id` on your `<canvas>` element.

> **Checkpoint:** Reload the browser (Ctrl/Cmd+R). You see an empty grid drawn on the page.
>
> **Stuck?** Everything — HTML, CSS, and JavaScript — lives in the one `index.html` file. Your JS must be between `<script>` and `</script>`. The most common reason for a blank canvas is that the functions are defined but never called (see the setup lines above). If it's still blank, open the browser DevTools (F12) → Console to see errors, and check that the canvas `id` matches what the code references.

---

![alt text](Data/image-4.png)

## Step 3 — Switch to Agent mode & make cells clickable (5 min)

From here on you'll use **Copilot Agent mode**. Instead of editing one spot at a time, Agent mode reads your files, plans the change, edits the code for you, and can run multi-step tasks — you stay in control by reviewing and accepting its work.

**Set up Agent mode:**

1. Open the Copilot **Chat view** (the Copilot chat icon in the title bar, or `Ctrl+Alt+I` / `Cmd+Ctrl+I`).
2. In the chat input box, find the **mode dropdown** (it usually says *Ask*). Change it to **Agent**.
3. *(Optional)* Pick a model from the model dropdown next to it.
4. Make sure `my-game-of-life/index.html` is open so it's part of the context.

**Now try this prompt in Agent mode:**

```text
In my-game-of-life/index.html, add a click handler on the canvas that toggles the cell under the mouse between alive and dead, then redraws the grid.
```

Agent mode will propose edits to your file. **Review the changes and click Keep / Accept** to apply them.

Test it: click cells in the browser and confirm they turn on/off.

> **Checkpoint:** Clicking on the grid toggles individual cells.
>
> **Stuck?** If you don't see an **Agent** option, update VS Code and the GitHub Copilot extensions to the latest version, or ask your facilitator. You can still complete the lab using the Chat view in Ask/Edit mode.

---

## Step 4 — Implement the rules and run the simulation (15 min)

Now you'll add the core logic **and** the controls together — there's no point implementing the rules if you can't run them and watch the grid evolve.

**First, add the rules. Try this prompt in Agent mode:**

```text
In my-game-of-life/index.html, add a nextGeneration(grid) function that computes the next generation using Conway's Game of Life rules:
1. Any live cell with fewer than two live neighbors dies (underpopulation).
2. Any live cell with two or three live neighbors survives.
3. Any live cell with more than three live neighbors dies (overpopulation).
4. Any dead cell with exactly three live neighbors becomes alive (reproduction).
The grid edges do NOT wrap around. Return a new grid without mutating the original.
```

**Then add the controls so you can run it. Try this prompt in Agent mode:**

```text
In my-game-of-life/index.html, wire up five buttons: "Start" runs the simulation on a timer (about 10 frames per second), "Stop" pauses it, "Step" advances one generation, "Clear" empties the grid, and "Random" fills the grid with a random pattern. Add the buttons to the HTML if they aren't already there, and redraw after each change.
```

Review and accept the edits after each prompt.

**Verify with Copilot:** ask it to explain the logic (type `/explain` in the chat, or just ask in the same conversation):

```text
Walk me through the nextGeneration function you added and confirm it correctly counts the 8 neighbors and does not wrap around the edges.
```

### Test it with classic patterns

Reload the page, click cells to draw one of these shapes, then press **Step** (to advance one generation at a time) or **Start** (to animate). These well-known patterns are the classic way to confirm your rules are correct (`X` = live cell, `.` = dead):

- **Block** — a *still life* that should **never change**:

  ```
  X X
  X X
  ```

- **Blinker** — an *oscillator* that flips between a vertical and horizontal line every step:

  ```
  . X .
  . X .
  . X .
  ```

- **Toad** — an *oscillator* with period 2:

  ```
  . X X X
  X X X .
  ```

- **Glider** — a *spaceship* that crawls diagonally across the grid, repeating its shape every 4 steps:

  ```
  . X .
  . . X
  X X X
  ```

**Learning moment:** Testing with known patterns is how you verify AI-generated logic. If your **Block** suddenly changes, or your **Glider** falls apart instead of gliding, that's a sign of a bug in the neighbor counting — a perfect setup for the next step.

> **Checkpoint:** You can draw a Blinker and watch it oscillate, and a Glider that travels across the grid. **You now have a working Game of Life!**

---

![alt text](Data/image-6.png)

## Step 5 — Style it (5 min)

**Try this prompt in Agent mode:**

```text
In my-game-of-life/index.html, improve the CSS: center the grid, style the buttons with a clean modern look, add a dark background with high-contrast live cells, and make it responsive. Keep all styles inline in the single index.html file.
```

Review, accept, and reload.

> **Checkpoint:** The app looks polished and is centered on the page.

---

## Step 6 — Debug with Copilot (5 min)

Let's practice debugging. **Introduce a bug on purpose**, then fix it with Copilot.

1. In your neighbor-counting loop, change a `+ 1` to a `+ 2` (or change a boundary check). Reload — the simulation now behaves incorrectly.
2. In **Agent mode**, describe the symptom and the file and let Copilot find and fix it:

```text
In my-game-of-life/index.html, the Game of Life simulation is producing wrong results. Find and fix the bug in the neighbor counting.
```

3. Review the proposed fix, accept it, and confirm correct behavior is restored.

**Learning moment:** Giving Agent mode a clear description of the symptom and the file lets it locate and fix the bug across your code — but always review the change before accepting.

> **Checkpoint:** You broke it, then fixed it with Copilot's help.

---

## Step 7 — Stretch goals (optional, time permitting)

Pick any. Use **Agent mode** with your own prompts (reference `my-game-of-life/index.html` in each):

- **Speed slider** — "Add a range slider to control simulation speed (frames per second)."
- **Generation counter** — "Display the current generation number and update it each step."
- **Preset patterns** — "Add a dropdown to load classic patterns like a Glider, Blinker, and Gosper Glider Gun."
- **Grid size control** — "Let the user change the grid size with an input field."
- **Save/Load** — "Add buttons to save the current grid to localStorage and reload it later."
- **Wrap-around edges** — "Change the rules so the grid edges wrap around toroidally, and add a toggle for it."
- **Color trails** — "Fade recently-died cells to a dim color so the simulation leaves trails."

**Documentation practice:** ask Agent mode:

```text
Add clear comments and a short header comment to my-game-of-life/index.html explaining what this file does and how to run it.
```

**Test generation practice (concept):** ask Copilot:

```text
Suggest how I could test the nextGeneration function, and write a small set of assertions I can run in the browser console.
```

---

## Wrap-up & reflection (5 min)

Take a moment to reflect on what you just built — jot down notes or share with the group:

- Which Copilot feature felt most useful — inline completions (Step 2) or Agent mode (Steps 3+)?
- How did prompt wording change the quality of results?
- Where did you need to review/correct Copilot's output?
- What did comment-driven development feel like versus writing prompts in Chat?

**Deliverable:** A single `index.html` that runs Conway's Game of Life by double-clicking it — built almost entirely with GitHub Copilot.

---

### Common issues & fixes

| Symptom | Cause | Fix |
|---|---|---|
| Double-clicking opens the HTML as text | File association | Right-click → Open With → browser |
| Blank page, nothing draws | JS error | Open browser DevTools (F12) → Console; paste the error into Copilot Chat (Agent mode) and ask it to fix it |
| Copilot shows no suggestions | Not signed in / no license | Check the status bar icon; re-sign-in via Command Palette → "GitHub Copilot: Sign In" |
| Suggestions are irrelevant | Prompt too vague | Add constraints and context; iterate the comment/prompt |
| Grid too big / slow | Canvas too large | Ask Copilot to reduce grid size or cell size |

### Keeping everyone on the same page

- Share the **exact prompts** from each step on a slide so participants can copy them.
- Have a **finished reference `index.html`** ready to share if someone gets stuck (see Appendix B for how to prepare it).
- Encourage participants to **rephrase prompts** rather than copy the reference — the point is practicing Copilot, not finishing fast.

---

## Appendix A — No-VS-Code fallback

If VS Code cannot be installed at all:

1. **GitHub.com in the browser** — Create a new repo, open it in **github.dev** (press `.` on the repo page) or **Codespaces** *if allowed*. github.dev runs entirely in the browser with Copilot Chat, no install.
2. **Any text editor + browser** — Participants can technically use Notepad/TextEdit to paste Copilot Chat output from github.com/copilot, but this loses inline completion practice. Use only as a last resort.

> Recommended fallback is **github.dev** (`.` shortcut) since it needs no install and supports Copilot.

## Appendix B — Preparing a reference solution

Facilitators: build the app yourself once by following the steps, save the resulting `index.html`, and keep it handy to unblock participants. Do **not** hand it out at the start — reveal it only when someone is stuck, so the learning stays hands-on.

## Appendix C — Verifying the "no install" promise before the workshop

On a clean machine that mirrors participant restrictions:

1. Confirm a browser opens a local `.html` via double-click.
2. Confirm Copilot suggestions appear in the chosen editor.
3. Confirm no firewall blocks the Copilot service (Copilot needs outbound HTTPS to GitHub — this is the one network dependency).

> **Note:** GitHub Copilot itself requires internet access to reach the Copilot service. The *app* needs no network, but *using Copilot* does. Verify corporate proxies/firewalls allow Copilot traffic ahead of time.

---

## Appendix D — No inline suggestions? Fixes

If Copilot isn't showing ghost-text suggestions when you type a comment, work through these in order. (Chat can still work even when inline completions don't, so don't assume Copilot is fully broken.)

1. **Check Enabled** File > Preferences > Settings. type 'suggestions' into the search window. Check suggestions arent disabled.
![alt text](Data/image-7.png)

1. **Re-check your sign-in and plan.** Open the Command Palette and run **GitHub Copilot: Sign In**. The **Copilot Free** plan has a monthly completions limit — once it's hit, inline suggestions stop silently (even though chat may still respond).

5. **Watch for the IntelliSense popup swallowing the suggestion.** If the normal autocomplete widget is open, it can hide Copilot's ghost text and **Tab** accepts the IntelliSense item instead. Press **Esc** first, pause a moment, then let the Copilot suggestion appear. Also remember suggestions usually appear *after* you finish the comment and press **Enter** to a new line.

6. **Corporate proxy / firewall.** If chat works but completions don't, a proxy inspecting the streaming connection is a common cause on locked-down machines. This one usually needs IT/facilitator help.

> **Still stuck?** Ask your facilitator. You can keep going by using **Agent mode** (from Step 3) for the code Copilot would otherwise complete inline.

---

## Quick reference — prompts used in this lab

> **Tip:** Step 2 uses **inline completions** (type a `//` comment, accept the ghost text). From Step 3 on, switch the chat **mode dropdown to Agent** and reference `my-game-of-life/index.html` in your prompt. Slash commands like `/explain` must be **typed** into the chat and chosen from the dropdown — don't paste them.

```text
Step 1: Create a minimal single-file HTML page for a Conway's Game of Life app...
Step 2: // Create a 2D grid of size rows x cols, initialized to all dead (0)  (inline completion)
Step 2: // Draw the grid on the canvas...  (inline completion)
Step 3: [Agent] In index.html, add a click handler that toggles the cell under the mouse...
Step 4: [Agent] In index.html, add a nextGeneration(grid) function using Conway's rules...
Step 4: [Agent] In index.html, wire up Start, Stop, Step, Clear, Random buttons...
Step 4: /explain Walk me through the nextGeneration function...  (then test with Block/Blinker/Glider)
Step 5: [Agent] In index.html, improve the CSS: center grid, modern buttons, dark background...
Step 6: [Agent] In index.html, find and fix the bug in the neighbor counting.
Step 7: [Agent] stretch-goal prompts
```

Happy hacking with GitHub Copilot!
