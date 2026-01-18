# Learnings

## Project Setup
- This is a simple waveform analyzer project for comparing WAV files with oscilloscope readings
- Uses vanilla HTML/JS with Web Audio API for decoding WAV files
- No build system required - just open the HTML file in a browser

## Technical Notes
- Web Audio API's `decodeAudioData` handles WAV file parsing automatically
- Canvas rendering uses min/max sampling per pixel for accurate waveform display at any zoom level
- Sample-accurate cursor tracking allows precise time/amplitude measurements
