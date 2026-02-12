# RITM Generator

A web-based tool for creating abstract waveform graphics using Simplex noise and generative color palettes. Inspired by Antlii's RITM Generator.

## Features

### Waveform Generation
- **Multiple Wave Modes**: Simplex Noise, Sine, Square, Sawtooth, Triangle
- **Fractal Brownian Motion**: Multi-octave noise for complex patterns
- **Configurable Parameters**:
  - Line count (1-100)
  - Amplitude and frequency
  - Animation speed
  - Phase offset between lines
  - Symmetry modes (horizontal, vertical, both)

### Color System
- **HSLuv Color Space**: Perceptually uniform colors
- **Generative Palettes**: Automatic color generation based on hue ranges
- **Gradient Modes**: Linear, radial, and wave-based color distribution
- **Animated Colors**: Cycle through palette over time

### Effects
- **Ripple Effect**: Radial distortion waves
- **Glitch Effect**: Random displacement artifacts

### Animation
- Smooth looping animations
- Configurable loop duration
- Seamless loop support
- Play/pause controls

### Export
- **PNG**: Up to 4x resolution export
- **SVG**: Vector output for print
- **PNG Sequence**: Frame-by-frame export for video
- **WebM Video**: Record animation directly to video (30fps, VP9 codec)

### Presets
12 built-in presets:
1. Classic Noise Waves
2. Sine Flow
3. Glitch Grid
4. Organic Ripple
5. Neon Pulse
6. Triangle Mirror
7. Minimal Lines
8. Chaos Theory
9. Ocean Depths
10. Sunset Waves
11. Cyber Grid
12. Dream State

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play/Pause animation |
| `Shift + R` | Randomize all parameters |
| `Ctrl + S` | Export |

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open http://localhost:5174 in your browser.

### Build for Production

```bash
npm run build
```

## Usage Tips

1. **Start with Presets**: Explore the 12 built-in presets to understand the tool's capabilities
2. **Wave Modes**:
   - **Noise**: Organic, natural-looking waveforms
   - **Sine**: Smooth, flowing curves
   - **Square**: Digital, blocky patterns
   - **Sawtooth**: Sharp, rhythmic patterns
   - **Triangle**: Geometric, angular waves
3. **Color Cycling**: Enable "Animate Colors" for shifting color patterns
4. **Symmetry**: Use horizontal or vertical symmetry to create mirror patterns
5. **High Line Count**: Try 50+ lines with low opacity for texture effects
6. **Video Export**: Use WebM export to record animations directly. Click Export to start, click again to stop.

## Technical Details

- Built with **p5.js** for rendering
- **Tweakpane** for the UI
- **Simplex Noise** algorithm for organic patterns
- **HSLuv** for perceptually uniform color palettes

## License

MIT License

## Credits

Inspired by [Antlii's RITM Generator](https://antlii.work/RITM-Generator).

Created as a learning project for creative coding with p5.js and generative art.
