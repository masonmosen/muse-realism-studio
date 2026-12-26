# Muse Realism Studio

[English](README.md) · [简体中文](README.zh-CN.md)

Write prompts for Muse built-in video that look like a real person, shot on a phone — not a studio ad, not a render.

## Gallery

Generated example frames in the calibrated phone-shot standard — bright and translucent, deep depth of field, one light source, everyday clutter, no grain, no magazine polish.

| Campus avenue | Café, bare skin |
|---|---|
| ![Generated example frame: campus avenue phone shot](assets/gallery/phone-shot-campus-avenue.jpg) | ![Generated example frame: café bare-skin phone shot](assets/gallery/phone-shot-cafe-bare-skin.jpg) |

| Metro platform | Seaside walk |
|---|---|
| ![Generated example frame: metro platform phone shot](assets/gallery/phone-shot-metro-platform.jpg) | ![Generated example frame: seaside walk phone shot](assets/gallery/phone-shot-seaside-walk.jpg) |

*All four are generated example frames, not screenshots from generated video.*

## What it is

A prompt skill for photorealistic Muse video. You pick option cards — style keyword, route, gender, skin state, reference image, scene, operator, audio — and the skill assembles an English prompt on a fixed realism base. The base never changes; only the modules do.

- **Phone-shot standard （手机拍）**: the calibrated 2026 flagship-phone look — bright and translucent, clean HDR, fair healthy skin, deep depth of field, one light source, no grain, no magazine polish, everyday clutter in the background. Four style keywords switch the whole look: phone shot / drama still / cinematic / portrait session.
- **AI-look diagnosis table**: yellow skin, dark-and-old, grain, blurred background, over-beautified face, enlarged eyes, oversized head, haggard look — each symptom mapped to its cause and fix.
- **Three routes**: A. Extreme realism (physiological precision) · B. Choreographed skeleton (beat-synced gestures) · C. Modular gimbal (nine-module, default)
- **Skin is a state parameter**: bare / light makeup / flawed (max-realism proof tier) — each with its own detail list. Realism is coherence with the setting, not pores everywhere.
- **Muse Video 2 ready**: single clips up to 30 seconds (state the duration in the prompt), segmenting only beyond that.
- **Tested**: text-to-video first (no reference image needed); female and male; hotel, bathroom, street; selfie and filmed-by-someone-else. Includes a six-iteration phone-shot calibration case card with similarity scores.

## Quick start

1. Pick a style keyword (phone shot is the default realism target).
2. Pick a route (C is the default).
3. Pick the cards: gender, skin, reference (none / photo / first frame), scene, operator (selfie / someone else filming), audio (ambient only / light instrumental).
4. Get an English prompt: base skeleton + route template + your modules. Check the eyes first on review.

## Files

- `SKILL.md` — the skill (English)
- `SKILL.zh-CN.md` — Chinese mirror (prompt templates stay in English)
- `prompts-adapted/` — four adapted Route A/B prompts (female / male), ready to send
- `README.md` / `README.zh-CN.md` — this file

## Sister skill

[**muse-video-prompt-skill**](https://github.com/masonmosen/muse-video-prompt-skill) (1,000+ stars) is the general six-part prompt workflow for any Muse video. This skill is its photorealism specialization: use the sister skill to structure the piece, use this one when it has to look like a real person filmed on a phone.

## Credits

Route A method adapted from public cases by @bobolv235824; Route B skeleton adapted from @shimis_88. Thank you.

## License

MIT
