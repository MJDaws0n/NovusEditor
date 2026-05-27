---
width: 640
height: 360
fps: 24
background: "#101820"
preview:
  scale: 50
font_family: Sans
font_size: 36
text_color: "#FFFFFF"
default_scene_duration: 3s
---

# Intro

```scene
duration: 2s
```

```video
src: clip.mp4
trim_start: 0s
duration: 2s
x: 0
y: 0
width: 640
height: 360
```

```text
text: Hello Novus
x: center
y: middle
font_size: 42
color: "#ffffff"
start: 0s
duration: 2s
```

---

# Overlay Example

```scene
duration: 2s
background: "#202020"
```

```image
src: still.png
start: 0s
duration: 2s
x: 20
y: 20
width: 200
height: 200
opacity: 85
```

```text
text: Overlay Demo
x: center
y: 300
font_size: 32
color: "#00ffcc"
start: 0s
duration: 2s
```
