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

## Architecture Diagram

```mermaid
graph TD
    A[Browser] --> B[F1 Reaction Test App]
    
    B --> C[Start Button]
    B --> D[Lights Display]
    B --> E[React Button]
    B --> F[Results Display]
    
    C --> G[Game Controller]
    D --> G
    E --> G
    F --> H[Results Manager]
    
    G --> I[Timer System]
    G --> J[Audio Engine]
    G --> K[Light Controller]
    G --> L[Reaction Detector]
    
    I --> M[performance.now]
    I --> N[Interval Calculator]
    J --> O[Web Audio API]
    J --> P[Engine Hum Generator]
    J --> Q[GO Beep Generator]
    K --> R[5 Red Lights]
    K --> S[Random Intervals]
    K --> T[Stutter Delays]
    L --> U[False Start Detection]
    L --> V[Reaction Time Measurement]
    
    H --> W[Performance Rating]
    H --> X[Share System]
    W --> Y[F1 Driver Benchmarks]
    X --> Z[Image Export]
    X --> AA[Link Sharing]
    
    Z --> BB[html2canvas]
    
    subgraph "Timing Categories"
        W --> CC[&lt;180ms: Unreal]
        W --> DD[180-230ms: F1-level]
        W --> EE[230-280ms: Fast Human]
        W --> FF[280-350ms: Average]
        W --> GG[350ms+: Slow]
        W --> HH[False Start: Penalty]
    end
    
    subgraph "Audio Components"
        O --> II[Oscillator]
        O --> JJ[Gain Node]
        O --> KK[Audio Context]
        P --> LL[Engine Hum Buildup]
        Q --> MM[Sharp GO Beep]
    end
```

## Deployment

This project is deployed to GitHub Pages at:
https://franekjemiolo.github.io/f1-reaction-test/

## License

MIT
