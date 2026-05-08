# Pi Agent Themes

A small collection of colorful custom themes for [`pi-coding-agent`](https://github.com/earendil-works/pi-coding-agent).

This pack includes cute, warm, and retro terminal-inspired themes designed for people who want their coding agent to feel more personal and fun.

## Themes

### 🐈 Orange Tabby Cute

**File:** `themes/orange-tabby-cute.json`

A soft, warm, and adorable theme inspired by orange tabby cats.

Highlights:
- Cream and peach text tones
- Warm orange accents
- Cozy dark brown background
- Cute pink and honey highlights
- Great for a friendly, playful terminal vibe

### 🟢 Green Screen 80s

**File:** `themes/green-screen-80s.json`

A retro hacker-style theme inspired by old CRT terminals from the 1980s.

Highlights:
- Black and dark green CRT-style background
- Bright phosphor green text
- Lime highlights
- Amber warnings
- Classic terminal hacker atmosphere

## Installation

Copy the theme files into your pi agent themes directory:

```bash
mkdir -p ~/.pi/agent/themes
cp themes/*.json ~/.pi/agent/themes/
```

Then open pi and select a theme from:

```text
/settings
```

Or set it manually in your pi settings file:

```json
{
  "theme": "orange-tabby-cute"
}
```

or:

```json
{
  "theme": "green-screen-80s"
}
```

## Repository Structure

```text
pi-agent-themes/
├── README.md
└── themes/
    ├── orange-tabby-cute.json
    └── green-screen-80s.json
```

## Theme Preview Ideas

If you publish this on GitHub, consider adding screenshots or terminal recordings:

```text
assets/
├── orange-tabby-cute.png
└── green-screen-80s.png
```

Then include them in this README.

## Compatibility

These themes are designed for `pi-coding-agent` custom theme support.

Pi loads themes from:

```text
~/.pi/agent/themes/*.json
```

Each theme defines all required pi color tokens.

## License

MIT License is recommended if you want others to freely use, modify, and share these themes.
