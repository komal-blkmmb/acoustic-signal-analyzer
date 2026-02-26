# 🎵 Acoustic Signal Analyzer

> A browser-based signal processing tool for structural health monitoring of sandwiched composite plates — no installation, no Python, no server required.

**[▶ Launch App](https://komal-blkmmb.github.io/acoustic-signal-analyzer/)**

---

## What is this?

This tool analyzes percussion tap sounds recorded from healthy and damaged cells of a sandwiched composite plate (SCP). Upload two `.wav` files — one from a healthy cell and one from an unhealthy (debonded) cell — and the app automatically runs **6 signal processing analyses** side by side, directly in your browser.

All signal processing is implemented in pure JavaScript. No data ever leaves your machine.

---

## How to Use

### Step 1 — Upload your recordings
- **Left zone (blue)** — drop your healthy cell `.wav` recording
- **Right zone (red)** — drop your unhealthy cell `.wav` recording

Supports `.wav`, `.m4a`, `.mp3`, and `.ogg` formats. Any sample rate is accepted — the app resamples to 48 kHz automatically.

### Step 2 — Click ▶ ANALYZE

That's it. All 6 analyses run and render automatically.

---

## What It Produces

Six side-by-side comparisons between the healthy and unhealthy specimens:

| # | Analysis | What It Shows |
|---|----------|---------------|
| 1 | **Time Domain** | Full recording with all impacts + auto-trimmed single impact |
| 2 | **Fast Fourier Transform (FFT)** | Single-sided normalized magnitude spectrum |
| 3 | **Power Spectral Density (PSD)** | Welch PSD in dB scale and linear scale |
| 4 | **Short-Time Fourier Transform (STFT)** | Time-frequency spectrogram heatmap |
| 5 | **Continuous Wavelet Transform (CWT)** | Morlet scalogram with adaptive resolution |
| 6 | **Mel-Frequency Cepstral Coefficients (MFCC)** | 13-coefficient spectral shape heatmap |

All heatmap pairs share the same color scale for valid direct comparison.

---

## Key Features

- **No installation** — single HTML file, works in any modern browser
- **Auto-trimming** — automatically detects and extracts the first clean single impact from the full recording, no manual cutting needed
- **Any sample rate** — auto-resamples to 48 kHz via linear interpolation
- **Shared color scales** — all STFT, CWT, and MFCC heatmap pairs use the same vmin/vmax for valid comparison
- **Privacy-first** — all processing is client-side, files never leave your device

---

## Signal Processing Pipeline

```
.wav file (any format / sample rate)
   │
   ├─ Decode audio
   ├─ Stereo → Mono (channel average)
   ├─ Normalize to [-1, 1]
   ├─ Resample → 48,000 Hz
   ├─ Auto-detect and trim first impact (~150ms window)
   │
   ├─ Time Domain    →  normalized amplitude vs time
   ├─ FFT            →  single-sided magnitude spectrum (normalized by N)
   ├─ PSD            →  Welch method, 4096-sample Hann window, 50% overlap
   ├─ STFT           →  512-sample Hann window, 87.5% overlap, dB scale
   ├─ CWT            →  Morlet wavelet, 80 frequency scales, adaptive resolution
   └─ MFCC           →  13 coefficients, 25ms frames, 10ms hop, 26 Mel filters
```

---

## What the Results Mean

### Time Domain
The healthy cell typically shows slower energy decay after impact — its ring-down persists longer due to the intact bond. The unhealthy cell decays faster, indicating increased structural damping from the debonding defect.

### FFT
A healthy cell shows a single dominant resonance peak (~2 kHz). Damage redistributes energy across multiple comparable peaks spanning 2–8 kHz — this **spectral broadening** is a key damage indicator.

### PSD
The dB scale reveals the full spectral structure including low-energy regions. The linear scale highlights dominant peak magnitudes. A healthy plate has a smoother, well-defined spectral profile; a damaged plate shows irregular, multi-modal distribution.

### STFT
Shows how frequency content evolves over time. The healthy cell sustains energy in the low-frequency band (1–3 kHz) longer. An anti-resonance band around 12–15 kHz may be visible in the healthy specimen and weakened in the unhealthy one.

### CWT
Provides the most detailed time-frequency view with adaptive resolution — short windows at high frequencies for better localization, long windows at low frequencies for better frequency resolution. The fundamental resonance mode (~1.5–2 kHz) decays significantly faster in the unhealthy specimen.

### MFCC
Captures both energy envelope (coefficient 0) and spectral shape (coefficients 1–12). The healthy cell shows warmer colors sustained over more frames; the unhealthy cell returns to a flat, featureless response more quickly.

---

## Running Locally

No build step required. Open the file directly:

```bash
# Option 1 — serve locally (recommended)
npx serve .
# then visit http://localhost:3000

# Option 2 — VS Code Live Server extension
# Right-click index.html → Open with Live Server

# Option 3 — Python server
python -m http.server 8000
# then visit http://localhost:8000
```

> **Note:** Opening the file directly via `file://` may block audio decoding in some browsers due to security restrictions. Using a local server avoids this.

---

## Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome / Edge | ✅ Full support |
| Firefox | ✅ Full support |
| Safari | ✅ Full support |
| Mobile (Chrome/Safari) | ✅ Works |

---

## Data Collection Guidelines

For best results, record each cell as follows:

- Minimum **5 taps** per cell recorded in a single continuous audio file
- Keep the microphone at a **consistent distance and orientation** across both cells
- Use a **hard implement** for consistent strike intensity
- Ensure the signal **returns to baseline** between taps to avoid overlap
- The app auto-selects the first clean impact — recording multiple taps ensures at least one clean, unclipped event is available

---

## Project Context

Developed as part of **Machine Learning (Spring 2026) — HW1: Signal Processing with Hands-on Experiments**, using Lab-to-Go percussion experiments on sandwiched composite plates for structural health monitoring.

---

## Related

- 🔗 [Acoustic SHM Classifier (HW2)](https://komal-blkmmb.github.io/acoustic-shm-classifier/) — KNN and Decision Tree classifier using the full plate dataset

---

## License

MIT — free to use, modify, and share.