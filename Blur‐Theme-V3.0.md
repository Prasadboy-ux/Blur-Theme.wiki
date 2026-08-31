# Blur-Theme V3.0 📸

**AI Gesture-Controlled Cinematic Photo Booth built with Python**

Turn your webcam into an interactive photo booth. Simply raise a **✌️ peace sign**, and Blur-Theme automatically detects the gesture, blurs the background, starts a cinematic countdown, and captures your photo.

## ✨ Features

* 📷 Real-time webcam capture
* 👤 AI person segmentation
* ✋ Hand detection
* ✌️ Automatic peace-sign detection
* 🌫️ Cinematic background blur
* ⏱️ Non-blocking 3-2-1 countdown
* 📸 High-resolution photo capture
* 🎨 8 live filters
* 📸 Single Photo mode
* 🎞️ 4-Photo Booth mode
* 🖼️ Automatic photo-strip generation
* 💾 Individual photo + collage export
* 🎵 Music support
* ⚡ Threaded camera processing
* 🔒 Gesture debounce and release protection
* 📴 Offline AI processing

## 🎨 Available Filters

* Original
* Vintage
* Black & White
* Cinematic
* Warm
* Cool
* Retro
* Soft

## 🖐️ How It Works

```text
📷 Webcam
    ↓
👤 Detect Person
    ↓
✋ Detect Hand
    ↓
✌️ Detect Peace Sign
    ↓
✅ Peace Sign Confirmed
    ↓
🌫️ Background Blur
    ↓
3 → 2 → 1
    ↓
📸 Capture
    ↓
🎨 Apply Filter
    ↓
💾 Save
```

## 🎞️ 4-Photo Booth

Choose **4 Photo Booth** mode and create a complete photo strip.

```text
✌️ → 📸 Photo 1
        ↓
✋ Release
        ↓
✌️ → 📸 Photo 2
        ↓
✋ Release
        ↓
✌️ → 📸 Photo 3
        ↓
✋ Release
        ↓
✌️ → 📸 Photo 4
        ↓
🖼️ Final Photo Strip
```

The peace sign must be released between photos, preventing accidental multiple captures.

## 🛠️ Technology

* **Python**
* **OpenCV**
* **MediaPipe**
* **NumPy**
* **Pillow**
* **Tkinter**
* **Pygame**

## 🚀 Run Locally

```bash
python -m venv .venv
```

Activate the environment:

### Windows PowerShell

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
python main.py
```

## 📁 Output

Captured photos are saved in:

```text
output/
```

The 4-photo booth generates:

```text
photo1.jpg
photo2.jpg
photo3.jpg
photo4.jpg
photo_strip.jpg
```

## 📌 Project Status

**Blur-Theme V3.0 — Ready for Release 🚀**

The core features have been implemented and passed final QA testing.

---

Built with Python ❤️
