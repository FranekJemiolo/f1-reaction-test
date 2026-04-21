# F1 Reaction Start Test

A browser-based F1 start reaction time test that simulates the real Formula 1 starting lights system.

## Features

- **Realistic F1 Start Lights**: 5 red lights that illuminate one by one with variable timing
- **Anti-Memorization**: Random light intervals and occasional "stutter" delays prevent rhythm learning
- **Audio Feedback**: Engine hum buildup and sharp GO beep using Web Audio API
- **Reaction Measurement**: Precise millisecond timing using `performance.now()`
- **Performance Rating**: Compare your reaction time against F1 driver benchmarks
- **Share Results**: Share your results via link or downloadable image card

## How It Works

1. Click "Start" to begin the test
2. Listen to the engine hum and watch the lights
3. When all 5 red lights go out (green), click "REACT" as fast as possible
4. Your reaction time is measured and rated

## Scoring

- **< 180ms**: 🟢 Unreal reflex (esports-level)
- **180-230ms**: 🟢 F1-level start
- **230-280ms**: 🟡 Fast human
- **280-350ms**: 🟠 Average driver
- **350ms+**: 🔴 Slow start
- **False start**: ❌ Penalty for clicking before GO

## Technical Details

- Pure client-side JavaScript (no backend)
- Web Audio API for procedural sound generation
- html2canvas for image export
- GitHub Pages deployment
- Responsive design

## Deployment

This project is deployed to GitHub Pages at:
https://franekjemiolo.github.io/f1-reaction-test/

## License

MIT
