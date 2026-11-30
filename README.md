<div align="center">

# 🪔 Anahata (अनाहत) — Serene Bhajan Player & Devotional Sanctuary

An elegant, serene, and interactive single-file web application for devotional Indian classical music, mantras, and meditation. Built entirely with vanilla HTML5, CSS3, and modern **Web Audio API** synthesis — requiring **zero external MP3 links or backend servers** to function offline.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20App-ff7722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://srish-pathak.github.io/Bhajan-player/)
[![GitHub Pages](https://img.shields.io/badge/Deployed%20with-GitHub%20Pages-24292e?style=for-the-badge&logo=github&logoColor=white)](https://srish-pathak.github.io/Bhajan-player/)

<br/>

### 🌐 **Live Application**: [https://srish-pathak.github.io/Bhajan-player/](https://srish-pathak.github.io/Bhajan-player/)

<br/>

<a href="https://srish-pathak.github.io/Bhajan-player/">
  <img src="screenshot.jpg" alt="Anahata Bhajan Player Live Preview" width="850" style="border-radius:12px; box-shadow:0 8px 30px rgba(0,0,0,0.6);" />
</a>

<p><em>✦ Click the preview above to open the live sanctuary in your browser ✦</em></p>

</div>

---

## 🪔 Features

### 1. Built-in Web Audio API Devotional Synthesizer (100% Offline)
- **Continuous Tanpura Drone (तंबूरा)**:
  - 4-string acoustic cycle: *Pa (196 Hz) — Sa (277.2 Hz) — Sa (277.2 Hz) — Kharaj Sa (138.6 Hz)* in C#.
  - Simulates the authentic acoustic *jawari* thread buzz using dual detuned sawtooth/triangle oscillators and dynamic resonant filtering.
  - Dedicated ON/OFF toggle, string pluck visual indicators, and independent volume slider.
- **5 Built-in Raga-Based Tracks**:
  1. **"Om Namah Shivaya"** (*Raga Bhairav* — Morning Meditation)
  2. **"Hare Krishna Hare Rama"** (*Raga Yaman* — Evening Kirtan)
  3. **"Shri Ram Jai Ram"** (*Raga Bhupali* — Peaceful Chant)
  4. **"Om Jai Jagdish Hare"** (*Aarti Melody* — Khamaj/Bilawal)
  5. **"Gayatri Mantra"** (*Vedic Chant* — Serene Dawn Cadence)
- **Sacred Instrument Voices**:
  - Warm harmonium body blended with bansuri flute vibrato.
  - Gentle tabla percussion (*bayan* pitch-drop bass & *dayan* high tone) and shimmering *manjira* brass chimes.
  - Algorithmic temple hall convolution reverb.

### 2. Sacred Visualizer & Akhand Diya
- **Rotating Sacred Mandala**: Intricate multi-layer SVG sacred geometry (16-petal lotus, 8-fold star, Sri Yantra concentric motifs) rotating smoothly during playback and pulsing dynamically to the beat.
- **Harmonic Frequency Halo**: Circular canvas visualizer rendering golden-saffron resonance rays around the mandala via the Web Audio `AnalyserNode`.
- **Akhand Diya (Sacred Oil Lamp)**: Traditional antique brass lamp with a multi-layered flickering SVG flame emitting warm radial light.

### 3. Synchronized Lyrics & Meaning
- Real-time lyrics displaying:
  - **Sanskrit / Hindi Devanagari script**
  - **English phonetic transliteration**
  - **English spiritual meaning**
- Highlights active verses with gold borders and auto-scrolls with track progress.
- Interactive: click any verse card to immediately seek to that point in the track.

### 4. Interactive 108-Bead Japamala (Chanting Counter)
- Circular 108-bead rosary visualizer with an illuminated golden **Sumeru (Guru) bead** at the top.
- Click the center dial or press <kbd>Spacebar</kbd> anywhere to advance the count.
- Authentic synthesized bronze temple bell (**Ghanti**) chime on each chant.
- Automatically tracks completed malas (108 beads = 1 Mala) and total lifetime chants.
- Quick selector for traditional mantras (*Om Namah Shivaya*, *Maha Mantra*, *Maha Mrityunjaya*, *Gayatri Mantra*, *Ganesha Mantra*).

### 5. Sleep / Meditation Timer
- Quick presets (**10m**, **20m**, **30m**, **60m**) with live countdown in both header and panel.
- Automatically initiates a gentle 15-second audio fade-out when time elapses.

### 6. Full Player Controls & Custom Audio File Upload
- Play/Pause, Next, Previous, Shuffle, and 3-stage Loop (Off / All / Single).
- Interactive scrubbing timeline with live timestamps and master volume slider.
- **Upload Local Audio**: Easily upload and play your own local MP3/WAV/M4A devotional tracks within the session playlist.

---

## 🚀 Getting Started

No dependencies, Node.js, or compilation required!

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Srish-pathak/Bhajan-player.git
   ```
2. Double-click or open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari), or visit the live link at:
   **[https://srish-pathak.github.io/Bhajan-player/](https://srish-pathak.github.io/Bhajan-player/)**
3. Click anywhere or press the **Play** button to initialize the Web Audio context.

---

## 🎨 Design Aesthetic
- **Background**: Deep maroon & sandalwood gradient (`#140804` to `#2d120a`).
- **Accents**: Glowing saffron (`#ff7722`) and antique gold (`#d4af37`).
- **Typography**: Cinzel, Cormorant Garamond, and Noto Sans Devanagari.

---

## 📜 License
MIT License. Free to use, share, and enjoy for personal meditation and devotional practice.
May all beings be peaceful and free. ॐ शान्तिः शान्तिः शान्तिः
