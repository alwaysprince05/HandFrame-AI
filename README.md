# HandFrame AI

> Real-time hand gesture–controlled AI art frame — point your hands, form an L-frame, pinch to capture, and watch AI transform your face into stunning artistic styles.

Built with computer vision, gesture recognition, and asynchronous AI inference using FLUX image generation.

---

## 🖼️ Dashboard Preview

![HandFrame AI Dashboard](./dashboard.png)

---

## 👤 Author

**Prince Maurya**

- GitHub: [github.com/princemaurya](https://github.com/princemaurya)
- Project: [HandFrame-AI](https://github.com/princemaurya/HandFrame-AI)

---

## ✨ Features

- 🖐️ **Real-time hand tracking** via MediaPipe
- 🖼️ **Gesture-controlled floating frame** — form an L-shape with both hands
- 🤏 **Pinch-to-capture** — quick pinch cycles styles, hold pinch triggers AI generation
- 🎨 **16+ AI artistic styles** — anime, oil painting, cyberpunk, watercolor, and more
- 🔲 **Perspective-aware floating image panel** — warps to match your hand orientation
- 📷 **Real-time webcam rendering** at up to 30 FPS
- 🧹 **Smooth landmark filtering** — 1€ filter for stable, jitter-free tracking
- ⚡ **Asynchronous AI inference** — FLUX generation runs in the background, no UI freeze
- 🛡️ **OpenCV fallback stylizer** — works offline without an API key
- 🧩 **Modular project architecture** — clean, separated concerns

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| Python 3.10+ | Core language |
| OpenCV | Webcam capture & rendering |
| MediaPipe | Hand landmark detection |
| NumPy | Array & image math |
| FLUX.1 (via fal.ai) | AI image generation |
| fal-client | Async API client for FLUX |
| Pillow | Image format conversion |

---

## 📁 Project Structure

```
HandFrame-AI/
├── app.py           # Main application loop & state machine
├── hand_tracker.py  # Hand tracking & gesture recognition
├── inference.py     # Async FLUX inference engine + OpenCV fallback
├── perspective.py   # Perspective transforms & floating plane warping
├── smoothing.py     # 1€ filter landmark smoothing
├── styles.py        # AI style presets & definitions
├── ui_overlay.py    # HUD, loading spinner & instructions overlay
└── requirements.txt # Python dependencies
```

---

## 🚀 Installation

```bash
# 1. Clone the repository
git clone https://github.com/princemaurya/HandFrame-AI.git
cd HandFrame-AI

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the app
python app.py
```

> **Optional:** To use real FLUX AI generation (instead of the fast OpenCV fallback), get a free API key at [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) and pass it:

```bash
python app.py --fal_key YOUR_FAL_API_KEY
```

---

## 🎮 Controls

| Gesture / Key | Action |
|---|---|
| 🖐️ Both hands — L-frame shape | Open the floating frame panel |
| 🤏 Quick pinch (Right hand) | Cycle to next AI style |
| 🤏 Hold pinch ≥ 0.6s (Right hand) | Trigger full AI generation |
| `]` | Next style |
| `[` | Previous style |
| `R` | Reset to live filter view |
| `Q` | Quit |

---

## ⚙️ Advanced Options

```bash
python app.py \
  --camera 0          # Webcam index (default: 0) \
  --width 1280        # Frame width \
  --height 720        # Frame height \
  --strength 0.65     # AI style strength (0.0–1.0) \
  --steps 8           # AI inference steps \
  --hold_threshold 0.6  # Seconds to hold pinch for AI render \
  --mirror            # Mirror webcam (selfie mode, default: on)
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

Copyright © 2026 **Prince Maurya**

---

⭐ If you found this project useful or cool, consider starring the repository — it helps a lot!