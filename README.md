HARMONICS is an interactive, browser-based tool for exploring how sound decomposes 
into its underlying frequency components — built to make Fourier analysis tangible 
through real audio rather than abstract equations.

Load an audio file or record live from your microphone, and the signal moves through 
a complete analysis pipeline:

- **Time Domain** — inspect the raw waveform and zoom into individual oscillation cycles
- **Frequency Domain** — view the FFT spectrum at any point in the audio
- **Fourier Components** — reconstruct the signal as a weighted sum of sine and cosine 
  terms, a₀ + Σ[aₖcos(2πfₖt) + bₖsin(2πfₖt)], with an adjustable number of harmonics
- **Wave Equation** — visualize the dominant harmonics as a traveling wave u(x, t) in 3D
- **Noise Cleaner** — removes hum, rumble, and background noise through frequency-domain 
  filtering (FFT → filter → inverse FFT with overlap-add)
- **Amplifier / Reverse Amplification** — boosts quiet recordings with a soft limiter, 
  and can safely undo that gain afterward.
The entire pipeline runs client-side in the browser, with no server or external 
processing involved. The project grew out of a broader investigation into the Fourier 
analysis of musical instrument harmonics, aiming to connect the underlying mathematics 
to something audible and visual.
