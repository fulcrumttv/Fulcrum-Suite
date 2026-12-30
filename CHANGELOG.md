# Changelog

All notable changes to Fulcrum Suite are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Each release lists the plugin and overlay versions it ships with. Download every
release from the [Releases page](https://github.com/fulcrumttv/Fulcrum-Suite/releases).

## [v1.0.0-beta.5] - 2026-12-30

### Added

- Strategy Engineer: on the grid, before the green flag, NEXT STOP ADD shows whether the fuel loaded reaches the finish. The plugin reads the scheduled race length (laps or time, whichever ends first), adds the distance to the start line and one formation lap for rolling starts, and recalculates until the green flag.
- Strategy Engineer: practice and qualifying show the fuel needed to reach the end of the session (information only, no pit window or stop plan).

### Changed

- Pit Assistant: the pit-approach warning now appears at any speed, so fast pit entries such as Daytona show it well before the pit lane.
- DigiFlags: the ENGAGE LIMITER animation uses the same filters as Pit Assistant.
- Fulcrum Plugin and Fulcrum Core now share the same version number.

### Fixed

- Strategy Engineer: NEXT STOP ADD and the pit-window laps no longer appear and disappear. Two fuel calculators were writing the same values with different rules.
- Strategy Engineer: a clock that ran out in the previous session no longer affects the next one.
- DigiFlags: ENGAGE LIMITER no longer flashes on track because of short or impossible pit-road or pit-approach signals.
- Systems: P2P treats Offline Testing sessions as practice.

### Updated

- Fulcrum Plugin: v4.1.58
- Fulcrum Core: v4.1.58
- Fulcrum Pit Assistant: v0.2.9
- Fulcrum DigiFlags: v0.3.2
- Fulcrum Systems: v0.4.1

### Unchanged

Conditions v0.4.18, Delta v0.9.2, Radar v0.9.2, Rejoin Spotter v0.2.1, Relatives v6.9.1, Sectors Pop-Up v0.4.0, Sectors Table v0.6.0, Strategy Engineer v4.3.1 and Wind v0.1.11. All 12 overlays are included in the package.


## [v1.0.0-beta.4] - 2026-12-27

### Added

- New shared "Style A" look (dark card, thin border, state colors) for Delta, Pit Assistant, Radar, Rejoin Spotter, Sectors Pop-Up, Sectors Table, Strategy Engineer and Systems.
- Relatives: automatic colors for classes the overlay does not recognize, so multiclass races with any car keep distinct class colors.
- Relatives: Mazda manufacturer logo.
- Relatives: column positions, widths and visible rows are calculated by the plugin (`Fulcrum.Relative.Layout.*`).
- Pit Assistant: pressing the pit limiter anywhere on track shows the assistant.
- Systems: hybrid/battery trend arrow, critical blink and P2P ready pulse.

### Changed

- Relatives: larger, rebalanced fonts, including the session label.
- Pit Assistant: louder limiter warning (flashing amber on approach, flashing red in the pit lane without limiter or over the limit) and larger labels.
- Strategy Engineer: grey empty values, fuel value and tank bar colored by fuel state, state stripe on the action banner, dimmed pit-window bar without data.
- DigiFlags: about 2.6x lighter with the same behavior.

### Fixed

- Pit Assistant no longer flashes on track because of short or impossible pit-road, approach or limiter signals.
- Relatives shows PIT for cars with a meatball or black flag that are in the pits.
- Strategy: races with both a time limit and a lap cap now use whichever ends first.
- DigiFlags: "one lap to green" only shows in races.

### Updated

- Fulcrum Plugin: 4.1.57 patched build (file versions still 4.1.57.0 / Core 4.1.42.0)
- Fulcrum Relatives: v6.9.1
- Fulcrum Pit Assistant: v0.2.8
- Fulcrum Strategy Engineer: v4.3.1
- Fulcrum Systems: v0.4.0
- Fulcrum Sectors Pop-Up: v0.4.0
- Fulcrum Sectors Table: v0.6.0
- Fulcrum DigiFlags: v0.3.1
- Fulcrum Delta: v0.9.2
- Fulcrum Radar: v0.9.2
- Fulcrum Rejoin Spotter: v0.2.1

### Unchanged

Conditions v0.4.18 and Wind v0.1.11.


## [v1.0.0-beta.3] - 2026-09-10

### Changed

- Relatives: revised GAP handling, class-position tracking through pits, tow, garage and cautions, and lapping highlights.
- Relatives: positions gained/lost supports offline AI sessions and can recover the original class starting reference after a SimHub restart when iRacing provides historical grid data.
- Radar: improved side detection, car silhouettes and parallel-car tracking.
- Pit Assistant: visibility limited to valid pit-entry and pit-lane contexts.
- DigiFlags: synchronized triple flash across both panels. A short press completes one cycle; holding repeats the pattern.
- Documentation: updated installation instructions, component versions and known limitations in English and Spanish.

### Updated

- Fulcrum Plugin: v4.1.57
- Fulcrum Core: v4.1.42
- Fulcrum Delta: v0.8.6.2
- Fulcrum DigiFlags: v0.2.5.8
- Fulcrum Pit Assistant: v0.1.33
- Fulcrum Radar: v0.8.2
- Fulcrum Rejoin Spotter: v0.1.12
- Fulcrum Relatives: v6.6.98
- Fulcrum Sectors Pop-Up: v0.3.2
- Fulcrum Sectors Table: v0.5.4
- Fulcrum Strategy Engineer: v4.1.1
- Fulcrum Systems: v0.3.0

### Unchanged

Conditions v0.4.18 and Wind v0.1.11.

### Known limitations

- Endurance STINT: joining an ongoing session late may display the session lap until a reliable new stint reference becomes available.
- Starting-position recovery depends on the historical data provided by iRacing. When that data is unavailable, positions gained/lost uses a provisional reference.


## [v1.0.0-beta.2] - 2026-08-30

### Fixed

- Relatives now detects and displays Slow Down penalties for other drivers using iRacing per-car session flags.
- Fixed LAST DELTA remaining at `0.000` after valid completed laps.
- Fixed the DigiFlags endurance-style triple flasher animation.
- Fixed DigiFlags so the flasher repeats while the control is held.
- Fixed Enable DigiFlags so disabling it hides the complete display instead of only the panel borders.
- Corrected DigiFlags version metadata.
- Increased the usable horizontal renderer width of Relatives for heavily customized column layouts.

### Updated

- Fulcrum Plugin: v4.1.33
- Fulcrum Relatives: v6.6.90
- Fulcrum Delta: v0.8.6.2
- Fulcrum DigiFlags: v0.2.4.12

### Unchanged

All other overlays remain unchanged from v1.0.0-beta.1.


## [v1.0.0-beta.1] - 2026-08-29

### Added

- First public beta release of Fulcrum Suite.
- Fulcrum Conditions
- Fulcrum Delta
- Fulcrum DigiFlags
- Fulcrum Pit Assistant
- Fulcrum Radar
- Fulcrum Rejoin Assistant
- Fulcrum Relatives
- Fulcrum Sectors Pop-Up
- Fulcrum Sectors Table
- Fulcrum Strategy Engineer
- Fulcrum Systems
- Fulcrum Wind
- Global timing reference selection:
  - MY BEST LAP
  - CLASS SESSION BEST
- Class-aware timing and multiclass support.
- Configurable DigiFlags, Relatives and Radar options.
- English and Spanish documentation.
- Public issue templates for bugs, feature requests and compatibility problems.

### Notes

This is the first public beta release.

Feedback, bug reports and compatibility reports are welcome through GitHub Issues.

[v1.0.0-beta.5]: https://github.com/fulcrumttv/Fulcrum-Suite/releases/tag/v1.0.0-beta.5
[v1.0.0-beta.4]: https://github.com/fulcrumttv/Fulcrum-Suite/releases/tag/v1.0.0-beta.4
[v1.0.0-beta.3]: https://github.com/fulcrumttv/Fulcrum-Suite/releases/tag/v1.0.0-beta.3
[v1.0.0-beta.2]: https://github.com/fulcrumttv/Fulcrum-Suite/releases/tag/v1.0.0-beta.2
[v1.0.0-beta.1]: https://github.com/fulcrumttv/Fulcrum-Suite/releases/tag/v1.0.0-beta.1
