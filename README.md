# pi-cat-whimsical

`pi-cat-whimsical` is a standalone pi package that replaces the default working message with short cat-life narration.

## Features

- Cat-style working messages instead of the default spinner text.
- Four languages: English, Chinese, Japanese, and Korean.
- A `/cat-whimsical-settings` control panel for switching the active language.
- Persistent global configuration stored in `~/.pi/agent/cat-whimsical.json`.

## Install

```bash
pi install https://github.com/lulucatdev/pi-cat-whimsical
```

## Usage

Open the settings panel:

```text
/cat-whimsical-settings
```

The panel currently exposes one setting:

- `Language`: `English`, `Chinese`, `Japanese`, or `Korean`

The default language is `English`.

## Configuration File

The extension stores its global settings at:

```text
~/.pi/agent/cat-whimsical.json
```

Example:

```json
{
  "language": "ja"
}
```
