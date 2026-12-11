# GestureLens Studio: Hand-Tracking Air Canvas & Interactive AR Filter App

## 1. Project Overview
**GestureLens Studio** is a PC webcam-based interactive application and creative sandbox that uses real-time Computer Vision (CV) to track your hands and body. Users can draw in mid-air using natural finger gestures and summon dynamic, transparent 2D "filter lenses" between their hands that apply real-time visual effects (inspired by Python/MediaPipe filter apps like *Retrolens*) strictly inside the formed shape.

* **Platform:** PC (Windows / macOS / Linux) with a standard webcam
* **Core Pillars:** Touchless Creativity, Real-Time Augmented Reality (AR), Intuitive Micro-Gestures

---

## 2. Tracking & Visual Feedback
* **Full Hand & Body Landmark Tracking:** The application detects and optionally renders all 21 landmarks per hand (Thumb, Index, Middle, Ring, Pinky joints) and 33 body pose landmarks.
* **Mirror Mode:** The camera feed is horizontally flipped so movements feel natural, like looking into a mirror.
* **Jitter Smoothing:** Uses an Exponential Moving Average (EMA) or One Euro Filter on finger coordinates to ensure drawn lines and 2D shape borders are silky smooth rather than shaky.

---

## 3. Core Mechanics & Gesture Controls

### Mode A: Air-Drawing (Single Hand)
| Gesture | Action | Technical Trigger |
| :--- | :--- | :--- |
| **Index + Thumb Pinch** (Hold) | **Pen ON (Draw)** | Euclidean distance between Index Tip (`#8`) and Thumb Tip (`#4`) drops below a dynamic threshold (e.g., `< 0.04` normalized units). Releasing lifts the pen. |
| **Index + Thumb Double-Tap** | **Cycle Pen Color** | Two rapid pinches and releases occurring within a `400ms` window without significant hand movement. |

### Mode B: Interactive 2D Shape / Filter Lens (Two Hands)
| Gesture | Action | Technical Trigger |
| :--- | :--- | :--- |
| **Dual Pinch Touch** | **Toggle 2D Shape Mode ON/OFF** | Both hands perform an Index + Thumb pinch, and the two pinch points touch each other (distance between left pinch and right pinch `< threshold`). |
| **Hand Separation & Movement** | **Morph 2D Shape** | Once active, a transparent 4-sided polygon (quadrilateral) is anchored to four vertices: **Left Thumb, Left Index, Right Index, and Right Thumb**. Moving, rotating, or spreading your fingers dynamically resizes and reshapes the polygon. |
| **Right Pinky + Right Thumb Tap** | **Next Filter Effect** | Distance between Right Pinky Tip (`#20`) and Right Thumb Tip (`#4`) drops below threshold (with a `300ms` cooldown/debounce). |
| **Left Pinky + Left Thumb Tap** | **Previous Filter Effect** | Distance between Left Pinky Tip (`#20`) and Left Thumb Tip (`#4`) drops below threshold (with a `300ms` cooldown/debounce). |

> **Shape Rendering Rule:** The 2D shape is **never** a solid opaque block. It consists of a stylized, glowing outer border, while the interior remains transparent—displaying the live camera feed processed through the currently selected visual effect.

---

## 4. Inside-Shape Visual Effects (Lens Filters)
Effects are applied strictly inside the polygon mask using bitwise masking or fragment shaders:

1. **Black & White (Noir):** High-contrast grayscale inside the shape while the rest of the room remains in color.
2. **Water Ripple:** Sine-wave pixel displacement creating a dynamic, liquid-like distortion inside the frame.
3. **Gradient / Duotone:** Maps pixel luminance to a vibrant two-tone color gradient (e.g., Cyberpunk Pink-to-Cyan).
4. **Retro / CRT (Retrolens Style):** Adds horizontal scanlines, slight chromatic aberration (RGB split), and subtle VHS static.
5. **Neon Edge Detection:** Uses Canny edge detection to turn everything inside the shape into glowing neon outlines on a dark translucent background.
6. **Pixelation / Mosaic:** Downscales and upscales the interior region for a retro 8-bit censored/mosaic look.
7. **Thermal Vision:** Applies a false-color heatmap (`COLORMAP_JET` or `COLORMAP_INFERNO`) to the interior.
8. **Color Inversion (Negative):** Inverts RGB values inside the polygon.
9. **Blur / Privacy Glass:** Heavy Gaussian blur inside the shape, acting like a movable frosted-glass window.

---

## 5. HUD & User Interface (Bottom-Right Panel)
A sleek, semi-transparent dark overlay pinned to the **bottom-right corner** displays live telemetry:
* **Active Mode:** `DRAW MODE` or `SHAPE LENS MODE`
* **Pen Status:** `ON` (green indicator) / `OFF` (red indicator)
* **Pen Color:** Color swatch circle + Color Name (e.g., *Neon Cyan*, *Crimson*, *Gold*)
* **Active Lens Effect:** Name of the current inside-shape filter (e.g., *Effect 2/9: Water Ripple*)
* **Performance:** Live FPS counter

---

## 6. Suggested New Features & Enhancements
To take the project from a cool prototype to a polished application, consider adding:

* **Brush Size Control:** Pinching with the **Middle Finger + Thumb** on your non-drawing hand adjusts brush thickness based on how far apart your hands are, or cycles through *Small / Medium / Large*.
* **Air Eraser & Clear Canvas:**
  * *Quick Erase:* Make a closed fist and rub over drawn lines to erase them.
  * *Clear All:* Hold both palms open facing the camera for 2 seconds (with a circular progress bar) to wipe the canvas.
* **Pin / Freeze Shape:** Tap **Middle Finger + Thumb** while in 2D Shape Mode to "lock" the filter window in place on the screen—allowing you to let go and draw *over* or *around* the filtered area.
* **Undo / Redo:** A quick flick of the wrist or a dedicated keyboard shortcut (`Ctrl+Z`) to undo the last stroke.
* **Snapshot & Clip Recording:** Hold a "Peace Sign" (Index + Middle up) for 1.5 seconds to trigger a 3-2-1 countdown and save a screenshot (`.png`) or toggle video recording (`.mp4`).
* **Audio Feedback:** Subtle, satisfying UI sound effects (soft clicks for color changes, a whoosh when spawning the 2D shape, a subtle chime when cycling filters).
* **Skeleton Toggle:** Press `S` on the keyboard to toggle the hand/body joint wireframe on or off for clean screenshots and recordings.

---

## 7. Recommended Tech Stack & Architecture

### Option A: Python (Recommended for Rapid Prototyping & CV)
This is the exact stack used in the reference video (*Retrolens*).
* **Language:** Python 3.10+
* **Computer Vision:** `opencv-python` (webcam capture, drawing, polygon masking, basic filters)
* **Hand & Body Tracking:** `mediapipe` (`mp.solutions.hands` & `mp.solutions.pose` or `mp.solutions.holistic`)
* **Math & Image Processing:** `numpy` (fast array manipulation for ripple/gradient effects)
* **Audio (Optional):** `pygame.mixer` for UI sound effects

### Option B: Web-Based (Best for Smooth Shaders & Sharing)
* **Frontend:** HTML5 / JavaScript / TypeScript
* **Tracking:** `@mediapipe/tasks-vision` (runs locally in the browser via WebAssembly)
* **Rendering & Filters:** WebGL / GLSL Fragment Shaders (runs ripple, CRT, and glitch effects at a locked 60 FPS with minimal CPU usage).

---

## 8. Core Implementation Logic (Pseudocode)

### A. Pinch & Double-Tap Detection
```python
# Calculate Euclidean distance between two landmarks
dist = math.hypot(index_tip.x - thumb_tip.x, index_tip.y - thumb_tip.y)
is_pinching = dist < PINCH_THRESHOLD

# Double-tap state machine
if is_pinching and not was_pinching:
    now = time.time()
    if (now - last_tap_time) < 0.4:
        cycle_pen_color()
        last_tap_time = 0  # Reset
    else:
        last_tap_time = now
```

### B. Inside-Shape Filter Masking (OpenCV)
```python
# 1. Define the 4-sided polygon from the two hands' thumb & index tips
pts = np.array([left_thumb, left_index, right_index, right_thumb], dtype=np.int32)

# 2. Create a blank mask and fill the polygon with white (255)
mask = np.zeros(frame.shape[:2], dtype=np.uint8)
cv2.fillPoly(mask, [pts], 255)

# 3. Apply the selected filter to a copy of the full frame
filtered_frame = apply_effect(frame, current_effect_index)

# 4. Combine: Use filtered pixels inside the mask, original pixels outside
output = np.where(mask[:, :, None] == 255, filtered_frame, frame)

# 5. Draw the glowing outer border around the polygon
cv2.polylines(output, [pts], isClosed=True, color=(0, 255, 255), thickness=3)
```

---

## 9. Development Roadmap

* **Phase 1: Foundation**
  * Set up webcam capture, mirror the feed, and integrate MediaPipe Hands & Pose.
  * Build the Bottom-Right HUD panel.
* **Phase 2: Air-Drawing**
  * Implement Index + Thumb pinch detection and draw smooth polylines onto a persistent transparent canvas layer.
  * Add Double-Tap color cycling.
* **Phase 3: 2D Shape Lens**
  * Implement the Two-Hand Dual-Pinch Touch trigger to toggle Shape Mode.
  * Map the 4 vertices to the fingers and implement `cv2.fillPoly` masking.
* **Phase 4: Effects Engine**
  * Build the filter library (B&W, Ripple, Gradient, Retro/CRT, Edge Detection).
  * Wire up Right Pinky + Thumb (Next) and Left Pinky + Thumb (Previous) with debounce timers.
* **Phase 5: Polish & Extras**
  * Add smoothing filters, Eraser/Clear gestures, Snapshot capture, and sound effects.
