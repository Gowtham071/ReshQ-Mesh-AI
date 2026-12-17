# ResQ-Mesh AI v2.0 — Autonomous Edge-AI Disaster, Mesh SOS & Microgrid Resilience Engine

Built for **AI VIBEATHON 1.0 (Open Innovation — Rebuilding Civilization & Resilience)**.

## Why ResQ-Mesh AI?
When severe cyclones, floods, or earthquakes strike, **cloud internet, cellular towers, and utility power grids fail simultaneously**. Cloud-only AI tools go dark precisely when communities need survival intelligence and rescue coordination the most.

**ResQ-Mesh AI** operates 100% offline at the edge, combining four real-time resilience engines:
1. **Dynamic Knapsack Microgrid Load Optimizer:** Computes real-time battery autonomy from live SoC and solar MPPT inputs, shedding non-essential loads to keep ICU/oxygen concentrators and LoRa nodes alive for 72+ hours.
2. **Self-Healing Multi-Hop LoRa Mesh & Binary Packet Encoder:** Encodes custom SOS messages into compact hexadecimal frames with CRC-16 checksums and dynamically reroutes around failed relay nodes.
3. **Offline Vector-Similarity Survival & Triage RAG:** Runs client-side cosine-similarity retrieval across indexed NDMA/WHO emergency protocols (English & Tamil) with confidence scores and zero internet dependency.
4. **Client-Side Edge Vision Pixel & Hazard Triage:** Performs real-time pixel luminance, fracture edge-density, and fire/hazard spectral analysis on uploaded site images and exports downloadable JSON incident logs.

## Edge Hardware Blueprint (Grand Finale Architecture)
- **Compute:** Raspberry Pi 5 (8GB) / Jetson Orin Nano running quantized `Gemma-3B-Q4` locally.
- **Mesh Radio:** ESP32-S3 + SX1262 LoRa (868 MHz) with AES-128 encrypted 64-byte SOS payloads.
- **Microgrid Control:** Solid-state MOSFET relay array driven by priority load scheduling.

## Live Demo
Deploy instantly via **GitHub Pages** (`Settings -> Pages -> Deploy from main branch`).
