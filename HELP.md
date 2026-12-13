# SportsCraft Help

SportsCraft is a local sports studio: a spectator side for European soccer (demo tables,
fixtures, a match predictor) and a personal side with a trainer for gym or home workouts, a
fitness and fatigue lab, race pacing and gait analysis. No account, no cloud, no network port.

## Get Started

### First steps

1. **Start the studio** with `start.bat` (or `cargo run -p sportscraft-app`).
2. **Open Spectator** and look at a league table, the fixtures and the predictor.
3. **Open Personal, then Trainer**: pick gym or home, goal, level and days per week for a plan.
4. **Start a single coached workout**: warm-up, main part, cooldown, with cues.
5. **Open the Lab** for fitness, fatigue and form, race pacing and gait.

## Functions

- **Soccer (demo)**: five leagues, standings, fixtures, an Elo-style match predictor.
- **Trainer (demo)**: 23 exercises, weekly plans for 2-5 days, single coached workouts with a
  TRIMP estimate.
- **Banister lab**: fitness (CTL), fatigue (ATL) and form (TSB) from daily TRIMP.
- **Race pacing**: finish time and pace for 800 m to 100 km, with the race-ready form window.
- **Gait (demo)**: cadence, vertical oscillation, ground contact, leg stiffness, asymmetry.
- **Seven languages** and a light and dark theme.

## Usage (GUI, CLI & MCP)

### In the window

Spectator (tables, fixtures, predictor) and Personal (Trainer, Lab). File exports JSON or copies
it to the clipboard.

### CLI

```powershell
sportscraft-cli status
sportscraft-cli soccer-leagues
sportscraft-cli trainer-plan strength home 3 beginner
sportscraft-cli soccer-standings GER1
```

`sportscraft-cli --help` lists every command and its options.

### MCP

`sportscraft-mcp` serves eleven tools over stdio: `status`, `athlete.profile`,
`athlete.predict`, `gait.analyze`, `soccer.leagues`, `soccer.standings`, `soccer.fixtures`,
`soccer.predict`, `trainer.catalog`, `trainer.plan`, `trainer.session`.

## Tips & Tricks

- Read form (TSB) before a race: the race-ready window is +5 to +18.
- Choose the plan's location first; the exercise list follows it.
- Begin at the beginner level and move up when the sessions feel easy.
- Use the cues of each exercise; technique comes before weight.
- Export a plan as JSON to keep it, since nothing is saved.

## Common Pitfalls & Safety

- **Everything is demo data.** Soccer results, the training history and the gait figures say
  `source: "demo"`; there is no live feed and no sensor import.
- **Not medical advice.** Check with a doctor before starting training, especially after illness
  or injury; stop on pain.
- **Nothing is saved**: sessions and plans are gone when the app closes.
- **No FIT, GPX or TCX import** and no PDF export yet.

## Planned Extensions

From `docs/PRD.md` and `docs/TIERED_PLAN.md` (as of 2026-12-13):

- FIT, GPX and TCX import of your own activities.
- Critical power modelling and pose estimation from video.
- Club brackets and leaderboards with DatabaseCraft's `club` blueprint.
- The full eight-menu bar, the five-dialog Help suite, a glyph check, `--smoke` parity and an
  installer.

## Other Crafts

- **DatabaseCraft** is the planned partner for clubs and leaderboards.
- No data is exchanged with other crafts yet (as of 2026-12-13).
