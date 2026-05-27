# Novus Editor

`Novus Editor` is a Novus CLI video editor that reads a Markdown project file, resolves media from a media folder, and exports a composed video. It also supports a fast preview command with scene targeting.

Project-specific parser and render-plan code lives in `src/`. The reusable media process helpers are published separately as the `media_tools` package.

## Setup

Use Nox to install the dependencies declared in `libraries.conf`:

```sh
nox pull std
nox pull file_io
nox pull media_tools
```

## Commands

```sh
editor export <input.md> <output-video> <media-folder>
editor preview <input.md> <media-folder> [-s <scene-number> | -n <scene-name>]
```

### `export`

- reads the whole project
- renders each scene to a cached intermediate mp4
- concatenates the rendered scenes into the final output

### `preview`

- renders a lower-resolution preview
- can preview the whole project or a single scene
- scene numbers are **1-based**
- scene lookup by name is exact after trim/lowercase normalization

## Runtime requirements

The current implementation uses system FFmpeg tooling for render/probe/playback:

- `ffmpeg`
- `ffprobe`
- `ffplay`

On Linux and macOS the app checks standard install locations such as `/usr/bin`, `/usr/local/bin`, and `/opt/homebrew/bin`. On Windows the current implementation expects the FFmpeg tools to be directly invokable.

## Project format

The source file is Markdown with:

1. YAML-style front matter at the top
2. scene sections separated by `---`
3. Markdown headings for scene names
4. fenced directive blocks for scene/layer instructions

## Front matter

Supported front-matter settings:

| Key | Meaning | Example |
| --- | --- | --- |
| `width` | output width | `1280` |
| `height` | output height | `720` |
| `fps` | output frame rate | `30` |
| `background` | default scene background | `"#000000"` |
| `preview.scale` | preview scale percentage | `50` |
| `font_family` | default text font passed to FFmpeg drawtext | `Sans` |
| `font_size` | default text size | `48` |
| `text_color` | default text color | `"#FFFFFF"` |
| `default_scene_duration` | fallback duration for scenes without an explicit scene block duration | `3s` |

Notes:

- nested keys are supported in a simple YAML subset, for example:

  ```yaml
  preview:
    scale: 50
  ```

- unknown keys are preserved internally but only the keys above currently affect rendering

## Scene structure

Each scene is separated with `---`.

Example:

````md
---
width: 640
height: 360
fps: 24
background: "#101820"
preview:
  scale: 50
---

# Intro

```scene
duration: 2s
```

```video
src: clip.mp4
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
duration: 2s
```
````

## Supported directive blocks

### `scene`

Supported keys:

| Key | Meaning |
| --- | --- |
| `name` | optional explicit scene name override |
| `duration` | scene duration |
| `background` | scene background color override |

### `video`

Supported keys:

| Key | Meaning |
| --- | --- |
| `src` / `path` | media file relative to the media folder, or an absolute path |
| `start` | time within the scene when the layer becomes visible |
| `end` | time within the scene when the layer stops being visible |
| `duration` | visible duration inside the scene |
| `trim_start` | source trim start |
| `trim_end` | source trim end |
| `x` | overlay x position |
| `y` | overlay y position |
| `width` | output width for the layer |
| `height` | output height for the layer |
| `opacity` | integer percentage from `0` to `100` |

### `image`

Supported keys:

| Key | Meaning |
| --- | --- |
| `src` / `path` | media file relative to the media folder, or an absolute path |
| `start` | time within the scene when the layer becomes visible |
| `end` | time within the scene when the layer stops being visible |
| `duration` | visible duration inside the scene |
| `x` | overlay x position |
| `y` | overlay y position |
| `width` | output width for the layer |
| `height` | output height for the layer |
| `opacity` | integer percentage from `0` to `100` |

### `text`

Supported keys:

| Key | Meaning |
| --- | --- |
| `text` / `content` / `value` | rendered text |
| `start` | time within the scene when the text becomes visible |
| `end` | time within the scene when the text stops being visible |
| `duration` | visible duration inside the scene |
| `x` | text x position |
| `y` | text y position |
| `font` | FFmpeg drawtext font name |
| `font_size` | text size |
| `color` | text color |

## Timing format

Supported duration formats:

- `2500ms`
- `2s`
- `2.5s`
- `01:02`
- `00:01:02.500`
- plain integer milliseconds like `1500`

## Positioning rules

Supported special position keywords:

- `x: center`
- `y: center`
- `y: middle`

Otherwise `x` and `y` are passed through as FFmpeg expressions or numeric strings.

## Current behavior

- the compositor is scene-based
- each scene is rendered to an intermediate mp4 cache file
- final export concatenates the scene mp4 files
- preview renders a lower-resolution mp4 and opens it with `ffplay`
- the media folder is used as the base path for relative `src` values

## Current limitations

These are **not** implemented yet:

- audio mixing
- transitions/effect presets
- keyframed animation
- automatic FFmpeg bootstrapping/download
- custom font file loading
- CSS/theme files

## Example

See:

- `examples/demo.md`
- `examples/maths_tutorial_20s.md`
- `examples/launch_teaser_20s.md`
- `examples/media/`
