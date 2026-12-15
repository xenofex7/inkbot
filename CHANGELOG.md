# Changelog

All notable changes to inkbot are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-15

### Changed
- Updated underlying components to current versions for better security and stability

## [1.1.0] - 2026-11-30

### Added
- A simulator lets you try the app without a plotter connected
- Eight new single-line fonts: cursive scripts, a serif italic and two blackletter styles
- A font sample template writes every font on a single A4 sheet so you can compare them
- A depth test draws one labelled line per pen depth across the sheet to help you find the right setting
- AI drawing now creates several images per run, keeps a history of earlier results and starts with better default settings

### Changed
- Traced outlines are drawn as closed shapes, and single-line drawings connect all strokes into one continuous line
- The app now asks before resetting the travel area to the maximum
- The paper and margin fields in the card panel now match the template field

## [1.0.1] - 2026-11-24

### Added
- Control the VG-X4 straight from Chrome or Edge over USB: connect, move the pen, set the origin and start position, save positions and define the travel area
- Preview every drawing before plotting, play the pen path stroke by stroke, resume from any stroke, change the drawing speed live and follow the progress in the bottom bar
- Write text with single-line fonts on paper, folded cards, place cards and Swiss C6/5 and C5 envelopes, and fill in addresses from a CSV list
- Card designer with up to four pens per element, rotation, a freehand pen, an eraser, and undo and redo
- Turn photos and images into line drawings with outlines, hatching, smooth curves or one continuous line, and import SVGs with each colour as its own pen
- Create AI drawings with your own API key, including multicoloured drawings and photos redrawn as simple line art
- Design your own handwriting font with a printable template you can plot, fill in and scan
- Save drawings in a gallery, download them as SVG or image, and back up all settings automatically to a folder such as iCloud Drive
- English and German interface with a dark mode that follows your system setting

