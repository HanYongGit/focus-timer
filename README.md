# Focus Timer + Distraction Log

A single-file Pomodoro-style focus timer with a quick distraction log. Everything stays in your browser — no server, no account, no tracking.

## Run it

Open `index.html` in any modern browser. That's the whole app.

## What it does

- Configurable focus and break lengths
- Log distractions during focus blocks ("what just pulled you away?")
- Daily stats: focus blocks, focus minutes, distractions, and average distractions per block
- Recent session history (last 50)
- Export the full log as CSV

## Keyboard shortcuts

| Key   | Action                              |
|-------|-------------------------------------|
| Space | Start / pause the current timer     |
| R     | Reset to a fresh focus block        |
| D     | Jump to the distraction input field |

Shortcuts are disabled while you're typing in an input field.

## Data

All state lives in `localStorage` under the key `focus-timer-v1`. Use **Export CSV** to back up, or **Reset all** to wipe everything.

## Notifications

The app requests notification permission the first time you start a timer. If granted, you'll get a desktop notification when a focus block or break ends. A short chime plays either way.
