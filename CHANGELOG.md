# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-23

### Changed

- Retail: updated for patch 12.1.7 (interface 120107).

### Fixed

- Blizzard's damage meter dropdowns could fail in combat with a secret value error after the
  settings menu (gear button) had been opened. The settings menu is now an own menu.

## [1.1.0] - 2026-11-23

### Added

- Your threat in percent at Blizzard's target frame, as an option in the settings menu of the window
  (gear button) and with `/gryphonthreat targetframe on|off`. Off by default. It switches the game's
  own display (CVar `threatShowNumeric`), so it is stored by the game, not per character.

### Changed

- On WoW Forever the bars show first name and surname, like the damage meter, instead of only the
  first name. A name that does not fit the window is shortened.

## [1.0.0] - 2026-11-05

### Added

- Support for WoW Forever.
- Edit Mode setting "Color Own Bar" with a color picker: shows your own bar in the chosen color
  instead of the class or aggro color. Off by default.
- Edit Mode setting "Update Interval" (0.1 to 1 s, default 0.1 s): how often the window redraws at
  most during a fight. A new target and entering or leaving combat are shown right away.

## [0.1.1] - 2026-11-01

### Fixed

- The pull aggro bar and the addon list show the Taunt icon; it was missing before.

## [0.1.0] - 2026-10-31

### Added

- Threat window in the look of the built-in damage meter: the threat of your group and pets on your
  target, highest first, with class colors and icons. The title shows the name of the target.
- Your own bar stays visible when the list is longer than the window.
- With class colors turned off, the bars turn from green over yellow to red as a unit gets closer to
  pulling aggro.
- Optional "Pull Aggro" bar: while someone else has aggro, the first bar shows how much threat you
  still need to pull it (110 % in melee range, 130 % at range). It turns from green to red as you
  get closer.
- The window is part of Edit Mode, with the settings of the damage meter: style, numbers, frame
  size, bar height, padding, opacity, background, text size, visibility, class icons, class colors
  and the pull aggro bar. Saved per Edit Mode layout. As in the damage meter, the selection overlay
  hides while you preview the style, opacity or background. Like the damage meter, the window has a
  resize handle in Edit Mode.
- Moving, resizing, minimizing, locking and hiding the window; shown, locked and minimized are stored
  per character.
- Test mode with sample bars (`/gryphonthreat test` or the settings menu).
- Slash commands `/gryphonthreat` (`/gthreat`): `show`, `hide`, `lock`, `reset`, `test`, `version`,
  `notify`, `debug`.
- English, German and French texts.

[Unreleased]: https://github.com/Clausi/gryphonThreat/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/Clausi/gryphonThreat/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Clausi/gryphonThreat/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Clausi/gryphonThreat/compare/v0.1.1...v1.0.0
[0.1.1]: https://github.com/Clausi/gryphonThreat/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Clausi/gryphonThreat/releases/tag/v0.1.0
