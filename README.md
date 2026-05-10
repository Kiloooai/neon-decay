# Neon Decay

Interactive radioactive decay simulator — watch a population of unstable atoms disappear exponentially.

Each atom has a constant probability of decaying per unit time, characterized by the half-life. This simulation visualizes individual atoms (neon dots) moving with Brownian motion; when an atom decays, it vanishes. A real-time graph plots N/N₀ vs time, showing the exponential curve.

Controls:
- **Half-life (s)** — time for population to reduce to half (5–60 s)
- **Initial atoms** — starting count (100–2000)
- **Glow** — neon bloom
- **Color mode** — three neon palettes
- **Reset** — reinitialize atoms and timer
- **Pause/Resume** — freeze simulation (graph still updates)

Stats: FPS, live atom count, elapsed time.

---

Built with vanilla HTML/CSS/JS — Canvas 2D particle system with live graph.

Live demo: https://kiloooai.github.io/neon-decay/
