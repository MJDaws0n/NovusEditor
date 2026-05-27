---
width: 1920
height: 1080
fps: 30
background: "#0B1020"
preview:
  scale: 50
font_family: DejaVu Sans
font_size: 56
text_color: "#EAF2FF"
default_scene_duration: 4s
---

# Hook

```scene
duration: 4s
background: "#091120"
```

```image
src: grid_overlay.png
start: 0s
duration: 4s
x: 0
y: 0
width: 1920
height: 1080
```

```text
text: Quadratics in 20 Seconds
start: 0s
duration: 4s
x: center
y: 220+12*sin(t*2.0)
font_size: 96
color: "#5DE2FF"
```

```text
text: See how the curve moves, shifts, and reveals its vertex
start: 0.4s
duration: 3.6s
x: center
y: 390+10*sin(t*1.6)
font_size: 58
color: "#F8FAFF"
```

```text
text: Built as a polished explainer-style example
start: 1.0s
duration: 3s
x: center
y: 520
font_size: 42
color: "#B388FF"
```

```text
text: Smooth motion comes from expression-based x and y values
start: 1.5s
duration: 2.5s
x: center
y: 640
font_size: 36
color: "#FF8A3D"
```

---

# Base Curve

```scene
duration: 4s
background: "#0E162A"
```

```image
src: grid_overlay.png
start: 0s
duration: 4s
x: 0
y: 0
width: 1920
height: 1080
```

```image
src: panel_blue.png
start: 0s
duration: 4s
x: (main_w-overlay_w)/2
y: 260+8*sin(t*1.4)
width: 1500
height: 420
```

```text
text: Start with the parent function
start: 0s
duration: 4s
x: center
y: 185
font_size: 52
color: "#EAF2FF"
```

```text
text: y = x^2
start: 0.3s
duration: 3.7s
x: center
y: 380
font_size: 116
color: "#5DE2FF"
```

```text
text: It opens upward
start: 1.1s
duration: 2.9s
x: 340+24*sin(t*1.1)
y: 700
font_size: 46
color: "#F8FAFF"
```

```text
text: It is symmetric about x = 0
start: 1.8s
duration: 2.2s
x: 340+24*sin(t*1.1)
y: 770
font_size: 46
color: "#B388FF"
```

```text
text: Its lowest point begins at the origin
start: 2.5s
duration: 1.5s
x: 340+24*sin(t*1.1)
y: 840
font_size: 46
color: "#FF8A3D"
```

---

# Shift

```scene
duration: 4s
background: "#151728"
```

```image
src: grid_overlay.png
start: 0s
duration: 4s
x: 0
y: 0
width: 1920
height: 1080
```

```image
src: panel_orange.png
start: 0s
duration: 4s
x: (main_w-overlay_w)/2
y: 250+10*sin(t*1.2)
width: 1500
height: 420
```

```text
text: Now shift the graph
start: 0s
duration: 4s
x: center
y: 180
font_size: 52
color: "#F8FAFF"
```

```text
text: y = (x - 2)^2 + 1
start: 0.3s
duration: 3.7s
x: center
y: 380
font_size: 104
color: "#FFB266"
```

```text
text: x - 2 pushes everything 2 units to the right
start: 1.1s
duration: 2.9s
x: 300+30*sin(t*1.4)
y: 705
font_size: 46
color: "#F8FAFF"
```

```text
text: + 1 lifts the whole curve upward
start: 1.9s
duration: 2.1s
x: 300+30*sin(t*1.4)
y: 780
font_size: 46
color: "#5DE2FF"
```

---

# Vertex

```scene
duration: 4s
background: "#130F22"
```

```image
src: grid_overlay.png
start: 0s
duration: 4s
x: 0
y: 0
width: 1920
height: 1080
```

```image
src: panel_purple.png
start: 0s
duration: 4s
x: (main_w-overlay_w)/2
y: 250+10*sin(t*1.0)
width: 1500
height: 420
```

```text
text: The vertex is the anchor point
start: 0s
duration: 4s
x: center
y: 182
font_size: 52
color: "#F8FAFF"
```

```text
text: Vertex = (2, 1)
start: 0.35s
duration: 3.65s
x: center
y: 385
font_size: 112
color: "#B388FF"
```

```text
text: Read it straight from y = (x - h)^2 + k
start: 1.25s
duration: 2.75s
x: center
y: 700
font_size: 46
color: "#F8FAFF"
```

```text
text: h = 2 and k = 1
start: 2.0s
duration: 2s
x: center
y: 775
font_size: 52
color: "#5DE2FF"
```

---

# Recap

```scene
duration: 4s
background: "#091120"
```

```image
src: grid_overlay.png
start: 0s
duration: 4s
x: 0
y: 0
width: 1920
height: 1080
```

```text
text: Three quick takeaways
start: 0s
duration: 4s
x: center
y: 170
font_size: 86
color: "#5DE2FF"
```

```text
text: 1. y = x^2 is the parent curve
start: 0.4s
duration: 3.6s
x: 330+20*sin(t*1.6)
y: 360
font_size: 58
color: "#F8FAFF"
```

```text
text: 2. x - 2 shifts right and + 1 shifts up
start: 1.3s
duration: 2.7s
x: 330+20*sin(t*1.6)
y: 480
font_size: 58
color: "#FFB266"
```

```text
text: 3. The vertex lands at (2, 1)
start: 2.2s
duration: 1.8s
x: 330+20*sin(t*1.6)
y: 600
font_size: 58
color: "#B388FF"
```

```text
text: Good explainer videos are clear, paced, and visually consistent
start: 2.8s
duration: 1.2s
x: center
y: 780
font_size: 40
color: "#EAF2FF"
```
