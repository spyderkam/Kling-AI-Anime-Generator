# Kling AI Anime Clip Generator

This repository provides a complete workflow for creating tightly‑controlled 2D anime fight‑scene videos with **Kling AI version 4.5 Preview**. It teaches you how to turn a detailed fight concept into a fully‑specified prompt that directs every visual beat, camera move, timing slice, dialogue line, and sound cue—ensuring maximum directorial control and storyboard‑level precision.

**What you’ll find here**

| Section | Purpose |
| --- | --- |
| **Creative Goals & Philosophy** | Explains the “no‑fluff” approach: every shot must be explicit so the model can’t improvise. |
| **Technical Constraints** | Lists Kling 4.5 limits (token/duration caps, one‑move‑per‑shot rule, visual‑anchor consistency, style lock, dialogue budget, audio timestamps, reference‑frame handling). |
| **Prompt Structure** | The exact template you must use for every prompt (UI Settings → Style & Premise → Timed Shots → Sound → Rules & Avoid). |
| **Reference Example** | A full‑length, correctly‑formatted prompt (the Ren vs. Vex rooftop duel) that demonstrates how to meet all constraints. |
| **Sample Prompt** | A separate, complex example (Grand Master Monster Hunter vs. Yellow Monster) showing multi‑beat timing, sound design, and continuity rules. |
| **Assets** | Character and move reference sheets to keep design tokens uniform across shots. |
| **Three Things to Know Before Running** | Practical tips on trimming beats, handling continuity, and understanding the open‑ended nature of the final moments. |

**Intended audience:** Anime creators, storyboard artists, and developers who want to harness Kling AI’s director‑mode capabilities without losing control over pacing, camera work, or visual consistency. By following the strict prompt format and the “rules & avoid” list, you can generate 45 second, high‑quality 2D anime clips that behave exactly as you envisioned.

## Starting Prompt for Other LLMs such as Claude, Gemini, or Venice

I am experimenting with **Kling AI v4.5 Preview** to direct custom 2D anime fight scenes, and I want your help turning my ideas into detailed, beat-by-beat video prompts.

### My Creative Goals & Philosophy

- I don't want to write lazy one-line prompts (like "epic anime fight") and let the AI improvise everything.
- I want **maximum directorial control**—as close as possible to storyboarding a manga myself. I want to dictate the exact pacing, camera moves, choreography beats, lighting, dialogue timing, and sound design (including strategic silence).
- Keep the tone grounded and direct. No fluff or hype.

### Technical Constraints of Kling AI v4.5 Preview (Respect These When Writing Prompts)

1. **Prompt & Duration:** Supports up to 16,000 tokens and up to **45 seconds** in a single pass. Leave Duration and Aspect Ratio out of the prompt text (those are set in the UI panel).
2. **Default Mode:** Consumer accounts run in Director Mode (the AI fills in blanks if a prompt is vague), so every shot needs explicit visual, camera, and timing instructions.
3. **One Camera Move Per Shot:** Never combine multiple conflicting camera moves (e.g., orbit + zoom + tilt) inside a single timed beat.
4. **Visual Anchors:** Repeat the exact same character, outfit, and weapon descriptors in every shot (e.g., always "black katana", never swapping between "sword" and "blade") to prevent design drift.
5. **Style Lock:** Explicitly specify **2D Japanese anime, cel-shaded, sharp ink lines** and put **3D CGI textures** in the Avoid section, otherwise the model drifts toward a shiny 3D video-game look.
6. **Dialogue Budget:** Keep spoken English around **2–3 words per second** inside close-ups so lip-sync lands cleanly.
7. **Audio & Silence:** Kling 4.5 generates stereo music/SFX only when explicitly directed. Specify exact timestamps for SFX, dialogue, music cues, and where to cut the music dead for impact.
8. **Reference Images:** Kling 4.5 Preview only natively supports a First Frame and/or Last Frame (no per-shot reference uploads in a single pass unless using a third-party wrapper like Higgsfield).

### Prompt Structure I Want You to Use

Please structure every prompt you write for me in this exact format:

1. **UI Settings** (Model, Duration, Aspect Ratio, Draft vs. Final quality)
2. **Style & Premise** (Exact 2D anime style, setting, lighting, locked character/prop labels)
3. **Timed Shots** (`Shot 1 (0–5s):`, `Shot 2 (5–10s):`, etc. — action + single camera move per beat)
4. **Sound** (Timestamped ambient audio, SFX, dialogue, music cues, and silence drops)
5. **Rules & Avoid** (Continuity locks and negative constraints)

### Reference Example (Match This Level of Detail & Formatting)

**Style & Premise:** High-budget modern 2D Japanese anime action sequence, cel-shaded with sharp ink lines, dynamic impact frames, and heavy atmospheric dust. On a cracked stone rooftop at dusk beneath storm clouds, **Ren** (a lean swordsman in a torn charcoal cloak carrying a black katana with a chipped blade) clashes with **Vex** (a towering armored bruiser with glowing crimson gauntlets).

**Shot 1 (0–5s):** Wide establishing shot, static camera with subtle heat distortion. Ren stands on the left edge of the rooftop, knees bent, gripping the black katana low. Vex stands twenty feet opposite, slamming his crimson gauntlets together. Wind whips Ren's torn charcoal cloak horizontally.

**Shot 2 (5–10s):** Low-angle tracking shot racing forward alongside Vex. Vex lunges across the stone tiles, shattering the flagstones under his boots, winding up a massive overhead punch with his right crimson gauntlet. Hard cut before impact.

**Shot 3 (10–14s):** Tight close-up on Ren's face, slight handheld shake. Ren narrows his eyes, exhaling a plume of breath, and says sharply in English: *"Too slow."* He shifts his weight backward as crimson light floods the left side of his face.

**Shot 4 (14–20s):** Medium two-shot, fast whip-pan from left to right. Vex's crimson gauntlet slams into the stone where Ren stood, exploding concrete debris into the air. Ren vaults cleanly over the shockwave, twisting mid-air, and drives the black katana downward toward Vex's shoulder.

**Shot 5 (20–25s):** Extreme close-up, locked camera. The black katana collides with Vex's raised left crimson gauntlet. A brief stark black-and-white impact flash hits on contact, then sparks shower across both faces as they lock eyes, gritting their teeth against the strain.

**Shot 6 (25–30s):** Wide crane shot pulling rapidly upward and back. The pressure wave blows both fighters apart across the rooftop. Ren skids backward to a crouch, black katana drawn across his chest, while Vex drops to one knee, crimson gauntlet smoking heavily. Storm clouds swirl overhead as the dust settles.

**Sound:** Start with whistling rooftop wind and heavy distant thunder. At 5s, crunching stone footsteps and a deep metallic clang of gauntlets. At 10s, crisp voice dialogue for Ren's line. At 14s, a bass-heavy concrete explosion followed by a rushing air whoosh. At 20s, a sharp, piercing sword-on-metal ring. A tense, fast-paced shamisen and taiko drum score builds from 5s, cuts dead during the impact flash at 20s, and drops to a single low string note as the dust settles at 25s.

**Rules & Avoid:** Keep Ren's torn charcoal cloak and black katana identical in every shot. Keep Vex's crimson gauntlets on both hands throughout. Maintain normal real-time combat speed except for the brief impact flash at 20s. Avoid: 3D CGI textures, subtitles, floating text, extra limbs, glowing neon outlines on the characters, blurred smears that hide the faces, morphing weapons.

Confirm you understand these rules, and wait for me to give you my fight concept.

## Sample Prompt From Claude

Please refer to [Grand Master Monster Hunter versus Pikachu prompt for Claude AI](gmmh_vs_pikachu/claude_prompt_for_kling.md). There were no shared images, despite what may be implied in the [UI Settings](#ui-settings) section. This prompt produced [*the original ***Grand Master Monster Hunder*** clip*](https://www.youtube.com/watch?v=pebKnrVvGlM).

### UI Settings

- **Model:** Kling 4.5 Preview
- **Duration:** 45s
- **Aspect ratio:** 16:9
- **Quality:** Draft (480p) to check timing, then Final (1080p).
- **First Frame:** The Grand Master Monster Hunter and lizard monster image.
- **Last Frame:** The yellow monster image, cropped to 16:9 with the watermarks removed.

### Style & Premise

High-budget modern 2D Japanese anime action sequence, cel-shaded with sharp ink lines, clean flat colors, and dynamic impact frames.

**Setting:** Open desert with pale sand and scattered small stones, low ridges and rolling dunes in the distance. The sky is bright and blue with white clouds until 23s. From 23s on, a lingering haze of sand turns it dusty sepia.

#### Characters

- **Grand Master Monster Hunter:** A tall, calm man with waist-length silver-white hair, pale blue eyes and three thin diagonal slash marks under his right eye. He wears a long white wide-sleeved robe with a white sash and black slip-on shoes, and carries a large woven wicker basket on his back.
- **Lizard monster:** A yellow-and-black lizard with orange neck spikes and a striped orange tail.
- **Yellow monster:** A small yellow electric creature with black-tipped pointed ears, red circular cheek markings, brown stripes on its back and a lightning-bolt-shaped tail.

#### Attacks

- **Protect:** A translucent glowing green sphere around yellow monster.
- **Thunderbolt:** A jagged blast of yellow lightning released from yellow monster's body.
- **Violet Tiger Aura Blast:** A roaring sphere of swirling violet spirit energy with the faint shape of a snarling tiger's head, fired from both of the Grand Master Monster Hunter's open palms.
- **Volt Tackle:** Yellow monster sprints on all fours, its whole body wrapped in crackling yellow-white electricity, with lightning streaking behind it.

### Timed Shots

**Shot 1 (0–7s):** Wide shot with a slow push-in toward the Grand Master Monster Hunter. He stops behind the unconscious lizard monster as wind lifts his waist-length silver-white hair and wide white sleeves. He brings both hands together at chest height in a ninja-style hand seal: fingers interlocked, index and middle fingers pressed together pointing up. Lizard monster turns into soft white-gold light from its striped orange tail to its head. The light rises in one stream of particles and arcs over his shoulder into the open top of the large woven wicker basket, then goes out completely. Only a shallow imprint in the sand remains. He lowers his hands.

**Shot 2 (7–16s):** Wide shot with a slow lateral tracking move following yellow monster as it trots across the sand. A swirl of sand bursts up ahead, and the Grand Master Monster Hunter is standing there. Yellow monster skids to a stop and drops into a wary crouch, ears flat and sparks crackling on its red cheeks. He snaps his palms flat together with fingers pointing forward. A translucent pale-blue hemisphere drops over yellow monster and seals against the sand. Yellow monster releases a Thunderbolt in every direction. The hemisphere cracks and shatters into glass-like shards that fade into light before they reach the ground.

**Shot 3 (16–19s):** Low tracking shot racing alongside yellow monster. Yellow monster charges straight at the Grand Master Monster Hunter using Volt Tackle, kicking up sand behind it.

**Shot 4 (19–22s):** Medium shot, static camera. At the moment of impact, the Grand Master Monster Hunter's whole body turns to solid grey stone, and yellow monster bounces off. The grey stone crumbles away and he is flesh again, unharmed. For the first time his face shows worry: brows drawn together, eyes narrowed.

**Shot 5 (22–25s):** Wide side-on shot, static camera, with yellow monster on the left and the Grand Master Monster Hunter on the right. Yellow monster fires a Thunderbolt as he thrusts both palms forward and fires the Violet Tiger Aura Blast. The two attacks meet in the exact center and cancel each other out in a blinding flash. A huge wall of dust swallows the frame.

**Shot 6 (25–28s):** Point-of-view shot from yellow monster's eye level, static camera. The dust slowly thins. Through it, the Grand Master Monster Hunter's silhouette forms a ninja-style hand seal with both index fingers crossed. He vanishes, and tall oval mirrors in plain silver frames rise out of the sand.

**Shot 7 (28–31s):** Slow orbit around yellow monster at the center of a circle of ten tall oval mirrors in plain silver frames. The Grand Master Monster Hunter is nowhere in sight. Yellow monster turns on guard with sparks on its red cheeks. His reflection suddenly appears in one mirror. Yellow monster fires a Thunderbolt, and that one mirror shatters.

**Shot 8 (31–34s):** Fast whip-pan to a mirror behind yellow monster. The Grand Master Monster Hunter appears inside it and fires the Violet Tiger Aura Blast straight out of the glass. It hits yellow monster squarely and throws it tumbling across the sand. All the remaining mirrors dissolve into light. From here on yellow monster is streaked with dirt and small red scratches.

**Shot 9 (34–37s):** Medium shot, static camera. The Grand Master Monster Hunter crosses the distance in a white streak at light speed and fires the Violet Tiger Aura Blast point-blank. Yellow monster raises Protect. The Violet Tiger Aura Blast breaks harmlessly against the translucent glowing green sphere, and the sphere fades.

**Shot 10 (37–41s):** Low tracking shot pushing forward behind yellow monster. Yellow monster hits the Grand Master Monster Hunter with Volt Tackle. He turns to grey stone again, but this time a crack splits across the stone's chest. The grey stone crumbles away. He stands flesh again, his white robe dusty, with a thin trickle of blood at the corner of his mouth.

**Shot 11 (41–45s):** Close-up with a slow push-in on yellow monster. Yellow monster is crouched low on all fours, battered, with dirt and red scratches across its body. It breathes heavily, glaring forward with its brows drawn down and its mouth open. Sparks crackle on its red cheeks and its lightning-bolt-shaped tail stays raised. The sky behind is hazy sepia over the dunes.

### Sound

- **0s:** Steady desert wind.
- **2s:** Sharp snap of palms meeting, then a low hum.
- **3s:** Rising shimmer of chimes.
- **5s:** Soft, muffled thump into the basket, then only the wind.
- **7s:** Light patter of yellow monster's paws on sand.
- **9s:** Whoosh of sand and a skid. Yellow monster gives a short, wary animal cry.
- **11s:** Snap of palms, then a deep hollow thrum as the hemisphere seals.
- **13s:** Yellow monster releases a rising, high-pitched battle cry with a loud lightning crack.
- **14s:** The barrier shatters with a high glass crash, followed by half a second of silence.
- **15s:** A taiko drum hit starts a fast shamisen and taiko score.
- **16s:** Yellow monster releases a rapid series of sharp battle cries over a building electric roar.
- **19s:** A heavy stone thud on impact, then grinding crumble.
- **22s:** Yellow monster releases a sustained battle cry as the lightning crack meets the deep tiger-like roar of the Violet Tiger Aura Blast.
- **23s:** Bass-heavy explosion. **The music cuts dead.**
- **23–28s:** Only the hiss of wind and settling sand, then a low, eerie string drone. A crystalline ring at 26s as the mirrors rise.
- **29s:** Yellow monster releases a sharp cry with a lightning crack, then one mirror shatters.
- **31s:** A tiger-like roar from behind, a hard impact, yellow monster's pained cry and tumbling sand. **The music crashes back in.**
- **34s:** A sharp tearing whoosh of air, then the aura roar.
- **35s:** A deep resonant hum and a bright ring as Protect absorbs the hit.
- **37s:** Yellow monster releases a rapid series of battle cries over the electric roar.
- **39s:** Stone impact and a sharp splitting crack. **The music cuts dead.**
- **40s:** Stone crumbling, then quiet.
- **41–45s:** Yellow monster panting raggedly with faint, strained animal vocalizations and electric crackle. A single taiko drum beats slowly like a heartbeat and doesn't resolve.

### Rules & Avoid

#### Rules

- Keep every character, weapon and attack exactly as described in every shot.
- The Grand Master Monster Hunter never speaks or makes any vocal sound.
- Lizard monster never appears after 5s.
- The large woven wicker basket stays the same size and shape throughout.
- Exactly ten mirrors. No mirrors remain after 34s.
- Yellow monster's dirt and scratches appear only from 31s on.
- Normal real-time combat speed, except for the light-speed streak at 34s.
- All creature vocalizations are nonverbal animal sounds, never spoken words or recognizable character names.

#### Avoid

3D CGI textures, subtitles, floating text, watermarks, logos, extra limbs, morphing characters or attacks, extra monsters, the Grand Master Monster Hunter speaking, blurred smears that hide faces.

### Three Things to Know Before Running

1. **The second half is crowded** Shots 3–10 are 3–4 seconds each. If the draft drops beats, the easiest one to cut is the first mirror Thunderbolt in Shot 7, which frees up time for the rest.
2. **Two continuity decisions.** The leftover dust is what turns the blue sky into the ending's sepia haze, and the remaining mirrors dissolve when the aura blast hits yellow monster.
3. **The ending stays open.** Yellow monster's sparking cheeks, its raised tail and the unresolved heartbeat drum all say the fight isn't over.

## Assets

### Charachters

#### Original Charachters

Please see the [`original_charachter_designs`](/original_charachter_designs/) folder for the design of each original charachter.

- **Grand Master Monster Hunter:** A tall, calm man with waist-length silver-white hair, pale blue eyes and three thin diagonal slash marks under his right eye. He wears a long white wide-sleeved robe with a white sash and black slip-on shoes, and carries a large woven wicker basket on his back.

#### Non-Original Charachters

- **Electric Yellow Monster:** A small, plump yellow electric creature with a rounded body, dark expressive eyes, a tiny black nose, and black-tipped pointed ears. It has red circular cheek markings, short limbs with small paws, two horizontal brown stripes on its back, and a flat lightning-bolt-shaped tail that is brown at the base. &nbsp; ***(Pikachu)***
- **Red Monk Monster:** A slim, child-height humanoid creature with a smooth pale-grey upper body, thin arms ending in three-fingered hands, and a narrow waist. A red helmet-like headpiece has one tall rounded bulb on top and one on each side, partly shading its large, focused eyes. It has full, puckered red lips. Its legs look like puffy red harem pants, with a large yellow spot on each knee, yellow bands at the hips, and tapered cuffs above small pale-grey feet. &nbsp; ***(Medicham)***
- **Blue Jackal Monster:** A lean, child-height jackal creature standing upright on its toes, with a long snout tipped by a small black nose, pointed blue ears, red eyes and a black mask-like band across its face. Four black teardrop-shaped appendages hang from the back of its head. It has cream fur on its torso, blue fur on its thighs like shorts, black rings around its neck and waist, black forearms and lower legs with three-fingered paws and three-toed feet, and a blue tail. One short pale spike sits on the back of each paw and one in the center of its chest. &nbsp; ***(Lucario)***
- **Crimson Pawed Jackal Monster:** The Blue Jackal Monster transformed, slightly taller, with fierce orange-red eyes and jagged black markings streaking its blue fur, snout, and legs. Its cream fur is long and shaggy around its torso and hips, sweeping back into a flowing cream tail. Its paws and feet are deep crimson with extra pale spikes across the knuckles and tops of the feet, and each shoulder has one pale spike extending upward. Its four black head appendages are longer and lifted, two of them tipped in crimson, framing a heavier black neckband and flared ears. &nbsp; ***(Mega Lucario)***
- **Crimson Tectonic Monster:** A massive, hulking dinosaur-like creature covered in heavy crimson armor plating with dark seams underneath, a pale-grey underbelly and inner limbs, and bright yellow eyes. Its broad, wedge-shaped head has a flared crest, downward-pointing cheek guards framing a toothy maw, and four white spikes lined up along each side of its jaw and neck. Thick, muscular arms and legs carry spherical shoulder and hip joints, four-clawed hands with broad white claws, three-toed feet with thick white claws, and a short, segmented tail ending in four red fin-like prongs. &nbsp; ***(Groudon)***
- **Molten Tectonic Monster:** A larger, heavier transformation of the Crimson Tectonic Monster with dark charcoal-black body plates, glowing golden-yellow fissures and magma-like cracks across its torso and limbs, and fierce glowing gold eyes. Its armored head is even more angular and horned with sharper cheek flanges, its thick limbs are plated in deep crimson with heavy dark-grey claws, and its long, sweeping tail features dark spikes along the segments and a fan of crimson tail blades. &nbsp; ***(Primal Groudon)***

### Moves

Moves are not tied to any one character. In a prompt, replace "the user" with the name of the character performing the move.

- **Barrier Dome:** The user snaps both palms flat together with fingers pointing forward. A translucent pale-blue hemisphere drops over the opponent and seals against the ground, trapping the opponent inside.
- **Electric Bolt:** A jagged blast of yellow lightning released from the user's body.
- **Jade Ward:** A translucent glowing green sphere around the user. If the user is on the ground, the lower part sinks into the ground, leaving a partial sphere.
- **Mirror Circle:** The user forms a ninja-style hand seal with both index fingers crossed and vanishes. Ten tall oval mirrors in plain silver frames rise out of the ground in a circle around the opponent. The user's reflection can appear in any mirror, and the user can attack straight out of the glass.
- **Spirit Capture:** The user brings both hands together at chest height in a ninja-style hand seal: fingers interlocked, index and middle fingers pressed together pointing up. The defeated opponent turns into soft white-gold light from one end of its body to the other. The light rises in one stream of particles and arcs into a container the user carries, then goes out completely. Only a shallow imprint remains where the opponent lay.
- **Stone Skin:** At the moment of impact, the user's whole body turns to solid grey stone, then the grey stone crumbles away and the user is flesh again.
- **Violet Tiger Aura Blast:** A roaring sphere of swirling violet spirit energy with the faint shape of a snarling tiger's head, fired from both of the user's open palms.
- **Volt Tackle:** The user sprints forward, their whole body wrapped in crackling yellow-white electricity, with lightning streaking behind it.

<!--
***

Please note that the `.markdownlint.json` in `~` looks like:

```json
{
  "MD013": false,
  
  "MD033": {
    "allowed_elements": ["br", "null", "u"]
  },

  "MD036": false,

  "MD059": false
}
```
-->
