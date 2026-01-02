# multicap

Screenshot capture tools for macOS with region selection and change detection.

## Tools

### multicap

Simple timed screenshot capture. Takes screenshots at regular intervals for a specified duration.

```bash
./multicap [-q] <total_seconds> <interval_seconds>
```

**Options:**
- `-q` - Quiet mode (no screenshot sound)

**Example:**
```bash
./multicap 60 5      # Capture every 5 seconds for 60 seconds
./multicap -q 30 2   # Same but silent
```

### regioncap

Advanced screenshot capture with region selection and change detection. Only saves screenshots when the content has actually changed.

```bash
./regioncap [-q] [-t threshold] [-R x,y,w,h] [-m] [-c] [-v] <total_seconds> [interval_seconds] [output_dir]
```

**Options:**
- `-q, --quiet` - Quiet mode (no screenshot sound)
- `-t, --threshold` - Hash difference threshold (0-64, default: 0 = any change)
- `-R, --region x,y,w,h` - Capture a specific region (pixels from top-left corner)
- `-m, --mouse` - Use mouse-based region selection instead of screencapture
- `-c, --continuous` - Capture as fast as possible (ignore interval)
- `-v, --verbose` - Show hash difference for each capture

**Arguments:**
- `total_seconds` - Total duration to capture (seconds), 0 = unlimited (until Ctrl+C)
- `interval_seconds` - Interval between captures (seconds), 0 or omit = continuous
- `output_dir` - Output directory (default: ~/Desktop)

## Installation

### Prerequisites

- macOS (uses native screen capture APIs)
- [uv](https://docs.astral.sh/uv/) - Fast Python package manager

Install uv if you haven't already:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Setup

Clone or download this repository:
```bash
git clone https://github.com/yourusername/multicap.git
cd multicap
```

That's it! The `regioncap` script uses uv's inline script dependencies (PEP 723), so dependencies are installed automatically on first run.

## Usage

### Basic Usage

```bash
# Continuous capture until Ctrl+C (most common use case)
./regioncap 0

# Capture for 60 seconds, continuous mode
./regioncap 60

# Capture for 60 seconds, every 5 seconds
./regioncap 60 5

# Capture a specific region (x=100, y=200, width=800, height=600)
./regioncap -R 100,200,800,600 60

# Verbose mode to see hash differences
./regioncap -v 30

# Quiet mode with custom threshold, save to custom directory
./regioncap -q -t 5 0 ./screenshots
```

### Region Selection Methods

#### 1. Interactive Selection (default)

When you run without `-R`, a fullscreen overlay appears. Simply drag to select your region - coordinates are captured automatically.

```bash
./regioncap 60 5
```

- Drag to select the region
- Release mouse to confirm
- Press Escape to cancel

The selected region shows dimensions while dragging and outputs exact coordinates when done.

#### 2. Mouse-Based Selection (`-m`)

Uses your mouse position to define the region corners:
1. Move mouse to top-left corner, press Enter
2. Move mouse to bottom-right corner, press Enter

```bash
./regioncap -m 60 5
```

#### 3. Explicit Coordinates (`-R`)

Specify exact pixel coordinates:
```bash
./regioncap -R 100,200,800,600 60 5
#             ^   ^   ^    ^
#             x   y   w    h
```

Use interactive selection once to get coordinates, then reuse them with `-R` for repeated captures.

### Change Detection Threshold

The `-t` option controls how sensitive the change detection is:

- `0` - Default, saves on any detectable change
- `5` - Ignores very minor changes (anti-aliasing, subtle rendering)
- `10-20` - Less sensitive, ignores small UI changes
- `64` - Maximum difference (saves everything)

```bash
# Less sensitive - ignore minor rendering differences
./regioncap -t 5 60 5

# Even less sensitive - only major changes
./regioncap -t 15 60 5
```

### Examples

**Continuous capture until you stop it:**
```bash
./regioncap 0
```

**Monitor a specific window area for changes:**
```bash
./regioncap -R 0,25,1920,1055 0 ./monitor
```

**Capture a video call region continuously:**
```bash
./regioncap -m -q 0 ./call-captures
```

**Quick 30-second capture with verbose output:**
```bash
./regioncap -v 30
```

**Fixed interval capture (every 5 seconds for 5 minutes):**
```bash
./regioncap 300 5
```

## How It Works

1. **Region Capture**: Uses macOS Quartz/CoreGraphics APIs for fast, native screen capture. Falls back to `screencapture` command if needed.

2. **Change Detection**: Uses perceptual hashing (pHash) via the `imagehash` library. This creates a fingerprint of each image that's tolerant to minor rendering differences but sensitive to actual content changes.

3. **Selective Saving**: Only saves a screenshot if the hash difference from the previous capture exceeds the threshold.

## Output

Screenshots are saved as PNG files with timestamps:
```
regioncap_20250102_143022.png
regioncap_20250102_143027.png
...
```

At the end of a capture session, you'll see a summary:
```
Done! Captured 60 screenshots in 60.0s
Saved 12 (skipped 48 unchanged)
```

## Troubleshooting

### "Operation not permitted" error

Grant Screen Recording permission to your terminal:
1. Open System Preferences → Security & Privacy → Privacy
2. Select "Screen Recording" in the left sidebar
3. Add your terminal app (Terminal, iTerm2, etc.)

### Dependencies not installing

Make sure uv is installed and in your PATH:
```bash
which uv
# Should output something like: /Users/you/.cargo/bin/uv
```

If not found, install uv:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### First run is slow

The first run downloads and caches dependencies. Subsequent runs will be fast.

## License

MIT
