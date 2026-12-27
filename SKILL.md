---
name: muse-realism-studio
description: Write photorealistic prompts for Muse Video 2 (Muse built-in video, up to 30s per clip) — phone-shot realism, not studio-ad polish. Pick option cards (route, gender, skin, reference, scene, operator, audio) and assemble an English prompt on a fixed realism base. Use when the user wants a video that looks like it was actually shot on a phone, not rendered.
---

# Muse Realism Studio （真人写实）

> Version: v1.0 (2026-12-26). Built for Muse Video 2: single clips up to 30 seconds when the duration is stated in the prompt (see §3.3). Sister skill to `muse-video-prompt-skill` (general six-part workflow, 1,000+ GitHub stars) — that skill structures any Muse video; this one specializes in photorealism.
> Sources: analysis of 7 public cases (X cases 1–4, male adaptation of case 3, cases 5–7), 9 tested videos with 8 case cards, and a December 2026 phone-shot calibration series (§8).
> Language: this file and all prompt templates are in English. Chinese mirror: `SKILL.zh-CN.md`.

## 1. Purpose

Write prompts for Muse built-in video that produce a real person, shot on a phone — not a studio ad. The signature is: it looks like someone actually filmed it.

Verified so far: text-to-video first (pure text works, no reference image needed); female and male; hotel and bathroom; selfie and filmed-by-someone-else. The same skeleton has survived two hand-verified module swaps (bathroom male, hotel male).

## 2. How to use — the option cards

Ask the user to pick one option per card. Defaults are marked ★. Then assemble the prompt: **base (§3) + route template (§4) + module swaps (§5–6)**. Never write a prompt from scratch per scene — the base never changes, only the modules do.

### Card 1 — Route （路线）

| Route | What it is | Best for |
|---|---|---|
| A. Extreme realism | Physiological precision: hard specs, coordinate-anchored composition, anatomy written as physics, second-by-second performance table | Maximum control of composition and skin texture |
| B. Choreographed skeleton | Beat-structured: filming definition, character block, scene lighting, segmented gesture timeline, global constraints | Gesture / dance / beat-synced pieces |
| C. Modular gimbal ★ | Nine modules, each one job; change scene = change ENVIRONMENT only. Timeline is driven by the camera, not the person | Default. Selfie and handheld phone-shot scenes |

### Card 2 — Gender （性别）

Female / Male. Swaps the SUBJECT block. Skin defaults follow Card 3, not gender.

### Card 3 — Skin state （皮肤状态参数）

Skin is a state parameter, not one rule. Each state has its own detail list. The test is coherence, not perfection: the surface must match the setting and behave consistently under light and movement.

- **Bare （素颜）**: pores, fine lines, uneven tone, vellus hair, natural sheen. Male version adds freshly-shaved jaw texture and fluffy, slightly messy morning hair.
- **Light makeup （淡妆）**: blush placement and translucency, lip-gloss highlight, lashes, lower lashes, foundation sheen. Writing pores onto a made-up face is wrong — the makeup is a physical layer sitting on the skin.
- **Flawed （瑕疵， max-realism proof tier）**: two or three flat, light reddish-brown acne marks under the cheekbone, edges blending into skin; broken rice-coloured fine powder lines in the nose-wing groove (thin foundation build-up); a few powder grains beside the nose wing and one mouth corner. Positions fixed — they must not drift as the head turns, and appear only in focus. Flaws are a dial, not a switch: default to light texture; the flawed tier is the "maximum realism" proof setting, not the default look.

### Card 4 — Reference image （参考图）

- **None ★** (pure text): works; the person generated is not the user.
- **Photo (image-to-video)**: locks the face. Use the photo the user attaches in this turn only — never substitute a look-alike from history.
- **First-frame reference**: frame 0 locks the same face; later frames must match it.

### Card 5 — Scene （场景）

Hotel bedroom / bathroom / outdoors / living room / street. Changing the scene only swaps the ENVIRONMENT module. Name concrete, verifiable anchors (wall, curtain, air conditioner, tiles, glass door, towels, skincare bottles) — in testing, named props actually rendered.

### Card 6 — Operator （拍摄者）

- **Selfie**: camera in the subject's own hand, arm's-length, front camera used as a mirror; every camera move is an arm movement with a task motive.
- **Someone else filming**: friend holding a small gimbal (~24mm), body moving closer with natural deceleration and tiny framing corrections.

### Card 7 — Audio （声音）

- **Ambient sound only ★**: name the actual sources (room tone, vent hum, fingertip on skin, fabric friction, breathing). Strictly ban BGM / dialogue / sound effects. Music makes a direct-to-camera shot feel fake.
- **Light instrumental**: only for choreographed pieces (Route B), where the beat is the structure.

## 3. The base — never changes （底座）

### 3.1 The skeleton (six rules)

1. **The physical camera is the lead.** The timeline is ordered by camera distance, not by the person's actions. Moves are a human arm or body (move closer, lean in, pull back) with a life purpose behind each one. Never simulate movement by digitally enlarging the image — demand real perspective change from physical distance change.
2. **Shooting situation before performance.** Who is filming, on what device, and why — write that first. The person does very little; expressions stay restrained.
3. **Concrete, verifiable scene anchors.** Walls, curtains, air conditioner, towels, sink, skincare bottles. Light gets numbers (3200K warm / 4000K neutral-white). Ban studio light, coloured light, cinematic colour grading.
4. **A negative list where every line maps to one AI failure mode** (no uniform mechanical motion, no robotic smoothing, no beauty-ad feel, no artificial shallow depth of field, no heavy smoothing, no cinematic colour grading). The fuller the list, the steadier the result.
5. **A closing beat.** A smile plus eyes closing, or a small confirming nod — something that closes the emotion.
6. **An audio section.** Raw ambient sound only, with the sources named. Strictly no music, dialogue, or effects.

### 3.2 Judgment criteria

- Realism = texture consistent with the character's setting. Bare face → pores, stubble shadow, vellus hair, acne marks; Korean light makeup → refined and clean is equally real. Never use pores as a universal hard metric.
- Judge constraints by intent, not literally: "mouth closed" means no speaking / no lip-sync; lips slightly parted is acceptable.
- Frame checks only report "suspected" issues; watching the motion (with audio) is the final verdict.
- Sound: phone-shot feel uses ambient sound only (music makes it fake); choreographed shorts may use light instrumental rhythm.

### 3.3 Pipeline facts (Muse Video 2, updated 2026-12-26)

- **Length**: Muse Video 2 generates up to **30 seconds** in a single clip. You must state the duration in the prompt ("a 20-second video…") for it to expand; without a stated duration it defaults to 10 seconds. Only split into segments when the piece exceeds 30 seconds.
- **Availability varies by account and region.** Video generation may return a region/availability error on some accounts; that is an account-level gate, not a prompt problem. A `model_overloaded` error is different — upstream capacity; wait and retry once.
- Frame rate is fixed at 24fps: writing 24 hits; writing 30 is not followed (verified 3 times).
- Resolution 720×1280 hits steadily.
- Older behaviour (pre-Video 2): a prompt longer than the cap was not truncated — the whole timeline compressed into 10 seconds, beats preserved but earlier. If you are on an account still capped at 10 seconds, design beats for 10 seconds.
- Cross-model porting has systematic shifts, not random ones — do not assume a prompt that works on Muse works identically on Seedance, or vice versa.

### 3.4 Warm-light rule （暖光对冲）

Warm-light scenes (3200K) default to a neutral white-balance counter-phrasing: neutral white balance, skin not yellow and not orange, moderate exposure not over-bright, warmth kept only in the background; explicitly ban yellow/orange cast and warm-filter look. Apply the same neutral wording in SUBJECT and IMAGE QUALITY, not just ENVIRONMENT.

Evidence status: one A/B test (hotel male, 3200K). The de-yellowed version clearly reduced the yellow cast while keeping pores, acne marks and texture; the reviewer's verdict was "yellow came down a bit, feels alive, pass". Honest caveat: it is one newly drawn sample (the face changed too) — supporting evidence, not proof.

### 3.5 Phone-shot standard （手机拍） — core module, calibrated 2026-12-25

Four style keywords switch the whole look. Say one, get that parameter set:

| Keyword | Look | Key parameters |
|---|---|---|
| **Phone shot （手机拍）** | 2026 flagship-phone snapshot | See parameter list below |
| **Still / drama still （剧照）** | Film still | Shallow depth of field allowed, motivated lighting, composed framing |
| **Cinematic （电影）** | Movie frame | Colour grading, atmosphere, deliberate camera language |
| **Portrait session （写真）** | Studio portrait | Polished skin, styled set, posed |

**Phone-shot parameter list** (the default realism target):

- Bright and translucent, exposure slightly high, clean HDR; shadows lifted, not crushed
- Skin fair and healthy with blood colour — never yellow, never darkened; real texture kept, no beauty smoothing
- Deep depth of field: foreground and background both sharp; no portrait-mode blur
- One dominant light source, unified white balance (mixed warm/cool indoor light is an AI tell)
- No grain, no film look, no magazine polish; background carries everyday clutter, framing unposed
- Eyes exactly as the reference — never enlarged, never "optimized"; slight polish is acceptable, beautification is not
- Subject state: rested and full of energy, not haggard; slight refinement OK
- Head-to-shoulder proportion natural (shoulder width ≈ 2.5× head width); hair volume as the reference, never puffed up; shooting distance moderate — close wide-angle half-body shots exaggerate the head

**Outdoors, ordinariness beats good weather** (calibrated 2026-12-27, video test):
- Default to overcast / thin-cloud diffused light; avoid clear blue sky + midday sun — perfect light reads as a promo film
- Foliage in dull everyday green, muted color; explicitly ban high saturation and filter looks
- Ground with lived-in traces: wet pavement, fallen leaves, water stains; background with shared bikes and ordinary buildings/street clutter
- Ordinary-looking subject, bare skin or light makeup, everyday outfit
- One-line test: realism comes from "ordinary", not from "pretty"

**AI-look diagnosis table** — symptom → cause → fix:

| Symptom | Cause | Fix |
|---|---|---|
| Skin looks yellow | Model's default warm cinematic grade | Neutral white balance counter-phrasing (§3.4); "skin not yellow, not orange" in SUBJECT and IMAGE QUALITY |
| Looks dark / old | Underexposure + grain added for "realism" | Raise exposure, clean HDR, explicitly ban grain/film look; iPhone native texture is clean over-sharpening + lifted shadows, not degradation |
| Grainy / magazine feel | Indoor mixed light + shallow DOF + staged props | Single light source, deep focus, unposed everyday background |
| Background blurred | Portrait-mode / large-aperture look | "Deep depth of field, everything sharp, no background blur" |
| Face over-beautified | Beauty smoothing, refined features | Zero-beauty wording: keep real skin texture and pores; features strictly as reference |
| Eyes too big | Beautification enlarges eyes first | "Eyes exactly as reference: same size, shape, gaze; do not enlarge" — check eyes first on every review |
| Head looks big | Close wide-angle perspective + puffed hair + long neck | Pull camera back to chest-up framing, shoulder ≈ 2.5× head width, hair volume as reference |
| Looks haggard | Zero-beauty overshoot | Add state: rested, energetic, good complexion — realism is not exhaustion |
| Sky too perfect, trees too green | Sunny + saturated = promo-film look | Switch to overcast diffused light, dull-green foliage, wet ground with fallen leaves, everyday clutter; ban saturation and filters |

## 4. The three routes in detail

### Route A — Extreme realism （极度真人式）

Hard specs (length / frame rate / frame count / aspect) → coordinate-anchored composition (iris, nose tip, lip line, chin as % positions) → physiological facial detail (eyelid fold flattening and re-folding, mole position continuity, skin texture varying by region) → window light and reflections (window-grid reflection in the iris, moving with the eyeball) → hair as an independent motion line → second-by-second performance table → continuity and sound → long negative list.

Strength: strongest control of composition and texture. Weakness: second-half beat timing can slip (a look-back arriving late).

Engines it carries: anatomical precision (case 1) and flawed skin (case 4).

### Route B — Choreographed skeleton （编排骨架式）

Filming definition → character block → scene lighting spec → segmented gesture timeline (one action + a brief hold per segment) → global constraints (same hand, same side throughout; shoulders relaxed; brief hold per pose) → closing negative list.

Strength: swapping gender only requires swapping the character block. Weakness: mid-section beat switches can occasionally compress or misalign.

Engines it carries: situational beat (case 3). Gestures must be written finger by finger (thumb to ear, little finger to chin, other three fingers folded) and the same hand and same side must be enforced throughout — hands are the highest-risk element; verify first in testing.

### Route C — Modular gimbal （九模块云台式） ★ default

Nine modules, each one job. Change scene = change ENVIRONMENT only:

`VIDEO FORMAT / SUBJECT & APPEARANCE / OUTFIT / ENVIRONMENT & LIGHTING / CAMERA & FILMING STYLE / TIMELINE & CAMERA MOVEMENT / IMAGE QUALITY / MOTION REQUIREMENTS / AUDIO`

- The timeline's subject is the camera, not the person: moves (lean in, micro-adjust, shift sideways, follow) drive the realism; the person only lowers the head, raises it, smiles.
- The anti-digital-zoom rule is written three times (CAMERA, the lean-in segment, MOTION): physical movement, real perspective change, no scaling as a substitute.
- Design hard parts invisible: very long hair covers the outfit, only a corner of clothing shows — removes consistency drift at the source.
- Name specific props as anchors (air conditioner top-left, blackout curtain on the right, tiles / glass door / towel / skincare bottles) — in testing they actually rendered.
- Camera moves need a life purpose: each lean-in serves a real task (borrowing light to see the jaw, checking a missed shave, fingertip feeling smoothness). Task-motivated moves resist fakeness better than pure choreography.
- AUDIO names concrete sources (vent hum, fingertip on skin, fabric, breathing) + a strict caps ban on BGM / dialogue / sound effects.
- Negatives are distributed: each module carries its own `no`, not all piled at the end.

Engines it carries: physical camera (case 5) and task-driven (case 6).

### Cross-route technique — emotional arc （情绪弧线）

Not a route of its own; it can ride on any route. Emotion is an arc, not an adjective: connection (eye contact held) → withdrawal (look down, close eyes, turn away, end on the back facing the crowd). Defocus is a reveal device: open heavily out of focus, then rack focus to the eyes on a frame-by-frame schedule. A defocused first frame is also a technical trick — frame 0 does not need to match a sharp face. Note the honest limit from testing: one reviewer found the final segment's face consistency drifted and the gaze differed from the first segment.

## 5. Module swaps

| Module | Example: hotel female (case 5) | Example: bathroom male (case 6) | Example: hotel male (case 7) |
|---|---|---|---|
| Scene | Hotel bedroom | Bathroom | Hotel bedroom |
| Person | Korean light makeup, long-haired woman | Bare-faced man (creator himself) | Bare-faced man |
| Skin state | Light makeup | Bare (freshly-shaved texture) | Bare |
| Operator | Friend with handheld gimbal | Selfie, front camera as mirror | Friend with handheld gimbal |
| Task | Posing | Checking stubble | Posing |
| Outfit | White / off-white top (hair covers chest) | White vest | Black or off-white loose crew-neck tee |
| Light | 3200K warm | 4000K neutral-white mirror light + ceiling light | 3200K warm |

Conclusion from testing: build the skill as one skeleton + replaceable modules, not one fixed template per scene or gender.

## 6. Assembly checklist (run before delivering a prompt)

1. Pick Route A / B / C; structure stays fixed; only the modules change.
2. Reuse the character block verbatim for key descriptions; gender and makeup (bare vs light) decide the skin wording.
3. Light = colour temperature + white-balance strategy; 3200K warm light always gets the neutral counter-phrasing (§3.4).
4. Repeat key constraints — do not write them only once. Consider designing hard-consistency parts invisible.
5. Sound: name the ambient sources + ban BGM; choreographed pieces may use light instrumental.
6. Pronoun-consistency check before delivery (a leftover "turns her head" once slipped through a male version).
7. Verify the prompt against the judgment criteria (§3.2), not against literal wording.

## 7. Worked example — assembled from verified case 6

Cards picked: Route C ★, Male, Bare, Reference photo (the creator), Bathroom, Selfie, Ambient sound only. This is the bathroom stubble-check prompt, reassembled through the configurator — not a new invention. 16-second prompt; on Video 2 state "16-second video" explicitly, on a 10-second-capped account the beats compress (see §3.3).

Structure (English prompt): VIDEO FORMAT (16-second video, vertical 9:16, 30fps — note: pipeline delivers 24fps / 10s; beats compress, see §3.3) → SUBJECT & APPEARANCE (23-year-old East Asian man, morning right after washing up; fluffy, slightly messy morning short dark hair; clean, bare freshly-washed face, no makeup; freshly-shaved jaw texture; no glasses, no earrings) → OUTFIT (white vest) → ENVIRONMENT & LIGHTING (bathroom; light-grey matte large tiles; frameless glass shower door edge; dark-grey cotton towel; sink corner with skincare bottles; 4000K neutral-white LED mirror light + ceiling light, frontal and slightly above; no artificial shallow depth of field) → CAMERA & FILMING STYLE (natural handheld selfie, camera in his own hand, arm's-length, front camera used as a mirror; no digital zoom) → TIMELINE & CAMERA MOVEMENT (look → move closer → turn head left/right checking jaw → fingertip touches chin 8.5–11.5s → small confirming nod → pull back) → IMAGE QUALITY → MOTION REQUIREMENTS → AUDIO (room tone, vent hum, fingertip on skin, fabric friction, breathing; strictly no music / BGM / dialogue / sound effects).

## 8. Case index

### Analysed cases (2026-12-02)

- **Case 1** — @bobolv235824, 2026-11-25 (9.6k likes, 1.2M views). ~3500-word Chinese prompt in first comment. 9.00s single take, extreme close-up of a young East Asian woman's face, fixed camera, mouth closed throughout; 11 second-by-second beats; numeric composition anchors; anatomy written as physics; breathing as the life signal. Insight: the prompt reads like a transcription of a real video (mentions "the original footage" repeatedly) and assumes a first-frame reference image — image-to-video writing, needs adaptation for pure text.
- **Case 2** — same author, 2026-11-29 (1,415 likes, 157k views). ~5000 words. 15.37s 16:9, dusk outdoor terrace: face heavily out of focus at open, rack focus to the eyes 1.30–1.67s, slow push-in controlled by eye-distance as % of frame width, ends on the back facing the crowd. Insight: emotion as an arc; defocused first frame as a technical trick. Honest limits: reviewer noted face-consistency drift in the final segment; a tester only got 1280×720 / 24fps / 10.00s — the model does not follow the stated technical parameters, and 15.37s does not fit Muse's 10s cap.
- **Case 3** — @shimis_88, 2026-11-28 (61 likes, 7.5k views; weak public validation). ~400-word English prompt. 10.007s 9:16, hotel bedroom, woman doing a beat-synced gesture dance ("call me", point at lens, fist taps). Insight: realism comes from the shooting situation ("friend holding a small gimbal, ~24mm"), not anatomy; 400 words can work; template can be compact. First thing to verify in testing: same hand, same side, finger configuration.
- **Case 4** — @bobolv235824, 2026-12-01 (13 likes, 2,676 views; no independent test report). ~3000 words. 6.57s 4:3, waterside walkway, pale-yellow dress. Skin written as real flaws (fixed-position acne marks, cakey powder lines). Negative prompt sets the *degree*: bans both beautified/waxy skin and fake dotted pores, exaggerated holes, full-face rash, dense spots, heavy white cast, large-area makeup breakdown. Insight: flaws are a face-lock continuity stress test; beautiful scene + flawed face = real, perfect face + perfect scene = AI. Creator-tested: "overall very good, very stable".
- **Male adaptation of case 3** — creator's own test: same skeleton, only the female Korean-makeup block swapped for a bare-faced man. Result very good. Proves the skeleton transfers and skin state is a replaceable module.
- **Cases 5–7** — Case 5: hotel selfie, woman, verified on Muse, Seedance 2.5 and other models, and across scenes. Case 6: bathroom selfie checking stubble, creator on camera with own photo as reference. Case 7: hotel male selfie, same skeleton, only gender + skin state changed — "very, very good". Skeleton portability verified twice by hand.

### Case cards from testing (index)

Six-part park portrait · Route A female / male · Route B female / male · Route C hotel female · Route C bathroom male (4000K) · Route C hotel male + de-yellowing A/B (3200K). Nine test videos back these cards; adapted Route A/B prompts ship in `prompts-adapted/`.

### Case card — phone-shot calibration ladder (2026-12-25, stills; parameters and verdicts only)

Six iterations of the same Christmas street scene, one variable changed at a time. Similarity scored by the subject against their own reference photo:

- **v1 Beautified** — overall phone-shot feel right, but face over-beautified, gaze unlike the subject. Similarity ≈ 90.
- **v2 Zero-beauty** — most similar (≈ 95) but slightly haggard. Lesson: removing beautification can overshoot into exhaustion.
- **v3 Balanced state** — rested, good complexion, slight polish acceptable — but eyes slightly enlarged. Verdict: usable only after fixing the eyes; enlarged eyes = heavy beautification tell.
- **v4 Eyes fixed** — v3 state + eyes strictly as reference. Approved — then the subject spotted the head looked slightly large (close wide-angle perspective + puffed hair + long neck).
- **v5 Pulled back** — waist-up framing fixed proportion but felt slightly distant.
- **v6 Mid distance** — chest-up framing between v4 and v5; proportion natural.

Distilled rule: state full but not haggard, slight polish acceptable, **eyes are the top watch item**, and head-to-shoulder proportion is set by shooting distance, not by the face.

- **Overcast campus, 20s (2026-12-27, video)** — the sunny version of the same scene was judged "not like a phone snapshot" (sky too perfect, trees too green, light too flawless); the overcast three-shot version (wide approach / close profile / back walking away) was judged "very good, just like a phone shot". Conclusion: outdoors, the first realism variable is weather and saturation, not sharpness.

## 9. Open questions (next test batch)

- Does the skeleton hold under outdoor daylight?
- Does it hold with dialogue? All six verified cases have no dialogue or almost no lines.
- Does task-driven transfer to other tasks (putting on makeup, tying shoes, packing a suitcase)?
- Is body contact other than hand-on-face (hand touching hair, collar) equally effective?

## 10. Honest limits

- Video availability varies by account and region (see §3.3); a region error is not a prompt failure.
- Pieces over 30 seconds still need segmenting with snapshot continuity between clips.
- No reference image = no face lock: the person generated is not the user. Fine for verifying prompt quality, not for verifying the user's own appearance.
- The de-yellowing A/B rests on one new sample; the warm-light conclusion is "fairly confident", not proven.
- Seedance vs Muse colour/skin rendering differences have only been compared qualitatively, no systematic side-by-side yet.

## 11. Credits

Route A method adapted from public cases by @bobolv235824; Route B skeleton adapted from @shimis_88. Adapted prompts in `prompts-adapted/` change scene and gestures; the underlying methods are theirs — thank you. Sister skill: `muse-video-prompt-skill` (general six-part workflow).
