# Lions Front Office Simulator

A Detroit Lions front office simulator built with vanilla HTML, CSS, and JavaScript. Manage an active roster under a $301.2M salary cap: sign, cut, trade, edit, and sort players, and watch average overall, average age, and remaining cap space update as you build the team.

## Features

- **Add players** with name, position, age, overall rating, salary, and unit (Offense / Defense / Special Teams), with duplicate protection and salary-cap validation — a signing that would put the roster over the $301.2M cap is rejected
- **Remove players** to a removed list, with a recorded reason for the removal; re-adding a removed player automatically clears them from the removed list
- **Trade players** to the Chicago Bears, Green Bay Packers, or Minnesota Vikings, recording the destination team, what was received in return, and the reason for the trade; re-adding a traded player clears them from the traded list
- **Clear the roster** and start over
- **Edit** a player's position, age, overall, or salary in place — salary edits are checked against the cap before they apply
- **Sort the roster** by age (youngest first), overall (highest first), or salary (highest first)
- **Live summary stats**: average overall rating, average age, and remaining salary cap, recalculated on every change (averages show "N/A" on an empty roster)

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript (no frameworks, no build step)

## How to Run

No installation or server required. Either:

- Open `index.html` directly in a web browser, or
- Serve the folder with any static file server, e.g. `python3 -m http.server`, and open the local address it prints

## What I Learned

- Arrays and objects as the data model for a small app
- Functions and DOM manipulation
- Event listeners for buttons and form controls
- Array methods in real use: `map()` and `join()` for rendering, `find()` and `findIndex()` for lookups, `splice()` for removals, `sort()` for ordering, and `reduce()` for totals
- Keeping derived state (cap space, averages) consistent by re-rendering from a single source of truth after every change
- Input validation: why an unvalidated `parseInt` produces `NaN`, and how a `NaN` silently defeats a comparison like a salary-cap check

## Future Improvements

- Draft board
- Free agent pool
- Player value score
- Team rating simulation
- Roster persistence with `localStorage`
