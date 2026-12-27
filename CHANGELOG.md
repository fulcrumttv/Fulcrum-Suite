# Changelog

All notable changes to Fulcrum Suite will be documented in this file.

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

- Fulcrum Plugin: 4.1.57 patched build (file version unchanged)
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
