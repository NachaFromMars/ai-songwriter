# ai-songwriter — Generate full songs with Suno AI

> Produces complete songs through Suno AI via the kie.ai API — no browser automation required. Supports custom tracks, extensions, covers, and upload-based continuations.

[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-blueviolet)](https://github.com/NachaFromMars)

## Overview
ai-songwriter is an API-driven music generation skill that calls Suno AI through the kie.ai endpoint. Because it talks directly to the API, there's no browser automation to manage — just set your key and run the script. It supports several creation modes, from fully custom songs to extending and covering existing audio. Use it whenever you want to turn an idea, lyrics, or a style description into a finished track.

## Features
- **custom** — generate from title + lyrics + style tags
- **extend** — continue an existing song from a timestamp
- **cover** — create a cover of an audio URL
- **upload-extend** — extend from uploaded audio
- Pure API integration — no browser, no captcha

## Usage / Quick Start
```bash
export KIE_API_KEY="your-key"   # or SUNO_API_KEY
node scripts/generate_suno.js "Song Title" "lyrics" "style tags"
```
Requires `KIE_API_KEY` or `SUNO_API_KEY` environment variable.

## Trigger Keywords (OpenClaw)
generate song, make music, suno, write a song

## Related Skills
- [suno-automation](https://github.com/NachaFromMars/suno-automation) — browser-based Suno automation alternative

---
Part of the [NachaFromMars](https://github.com/NachaFromMars) OpenClaw skill ecosystem.
