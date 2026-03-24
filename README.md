# Reface DX Control Panel

Browser-based MIDI editor for the Yamaha Reface DX FM synthesizer. Single HTML file, no dependencies, no build step.

## What it does

Full voice editing over MIDI — bidirectional communication via CC messages and Yamaha SysEx. Tweak a knob in the browser and the hardware updates; change a parameter on the DX and the UI reflects it.

### Controls

- **Algorithm** — 12 FM algorithm configurations
- **4 Operators** — output level, feedback (level/type/waveform), frequency (ratio/fixed mode, coarse, fine, detune), velocity sensitivity, and full 4-stage EG with draggable envelope nodes
- **Pitch EG** — 4-stage pitch envelope with interactive canvas
- **LFO** — waveform select (7 types), speed, delay, pitch mod depth
- **Global** — transpose, portamento, pitch bend range, part mode (poly/mono/legato)

### MIDI Features

- Web MIDI API with SysEx enabled
- Auto-detects Reface DX input/output ports
- Sends CC for real-time parameters, SysEx for extended parameters
- Receives and parses incoming CC, SysEx parameter changes, and bulk voice dumps
- Sync button requests a full patch dump from the hardware
- Detects program changes and bank-change bursts, auto-requests fresh dumps

## Usage

Open `index.html` in Chrome or Edge (Web MIDI requires a Chromium-based browser). Connect your Reface DX via USB. The panel auto-selects ports with "reface" in the name.

If running from `file://` triggers SysEx permission issues, serve it locally:

```
npx serve .
```

## License

MIT
