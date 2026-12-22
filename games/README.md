# Arcade Lab — Abhay Gupta

A collection of small, original browser games built with vanilla HTML, CSS and JavaScript.

## Play
- Arcade hub: https://rasdndon.github.io/dont-fall/games/
- Stackline: https://rasdndon.github.io/dont-fall/games/stackline/
- Traffic Panic: https://rasdndon.github.io/dont-fall/games/traffic-panic/
- Memory Grid: https://rasdndon.github.io/dont-fall/games/memory-grid/

## Games
### Stackline
A timing-based block-stacking game. Drop each moving platform and keep the overlap from shrinking too far. Best score is stored in browser local storage.

### Traffic Panic
A traffic-signal management game. Switch the green axis to clear vehicles while avoiding perpendicular traffic moving through the intersection. Best score is stored locally.

### Memory Grid
A sequence-recall puzzle. Watch the grid light up, then repeat the pattern. Each level adds another tile. Best level is stored locally.

## Technology
- HTML5 Canvas and DOM
- CSS responsive layouts
- Vanilla JavaScript
- Browser localStorage for personal bests
- No external libraries, accounts, downloads or paid services

## Controls
Each game includes touch-friendly controls and desktop keyboard or pointer interactions. Open a game's start screen for its controls.

## Quality checks

The top-level Arcade Lab index is a static HTML page; the three individual game pages contain the JavaScript checked by CI.
A GitHub Actions workflow checks JavaScript syntax in each game's inline script when files under this folder change.

## Development note
These are portfolio-scale browser prototypes. They run entirely in the browser and do not currently use a server, global leaderboard, analytics or advertising.
