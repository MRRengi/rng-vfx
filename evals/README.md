# Evals

How the skill is tested. Run each round with two fresh agents in the same conditions: one with the skill, one without. Compare the results as clips side by side, from the gameplay camera and the close camera, without knowing which is which.

`harness.md` is the shared brief: the page, the scene, the cameras and the `window.fx` API every effect must expose.

## How a round runs

The user writes the effect request in their own words, the way they would ask for it in a real project. Each agent gets only three things: that message verbatim, `harness.md` (the project setup: page, scene, cameras, the `window.fx` API and where to deliver), and, for the skill run, the path to the skill. Nothing else: no hints on how to build the effect or how to check it, because those would test the prompt instead of the skill.

```
<the user's message, verbatim>

Project setup and delivery: <path>/evals/harness.md. Output folder: <out>/<task>/.
VFX skill: <path>/skills/rng-vfx/   (skill run only)
```

Rounds 1 - 7 used briefs written by Claude; from round 8 on the user writes them. Since round 27 the agents also get a short note on rendering their review frames on the PC's real GPU instead of software WebGL, and the rounds' clips are rendered the same way.

## Results so far

| Round | Realism | MOBA | Anime |
|---|---|---|---|
| 1: rulebook skill | skill better | baseline better | baseline better |
| 2: energy allowed to glow | skill better | baseline better | baseline better |
| 3: bolder scale and impact frames | not run | tie | skill effect better, motion jittery |
| 4: reference-driven rewrite | skill better | skill better | tie |

Round 5 checked whether the skill holds on styles it was never tuned on, with three new briefs: a dark fantasy greataxe slam, a toon bomb and a pixel-art fireball. All three came out level with the baseline, different in style but equally good.

Round 6 covered all six styles with new event types: a fuel barrel explosion, a MOBA lightning strike, an anime electro slash, a dark fantasy blood nova, a toon ink splat and a pixel-art sword slash. The skill won the lightning strike, the blood nova and the ink splat, lost the barrel explosion, and tied the anime slash (some parts better each way) and the pixel slash.

Round 7 reran those six with the skill after adding classical effects craft (Gilland's *Elemental Magic*), two runs each: realism and dark fantasy were clearly better than before, MOBA level with round 4 and better than the baseline, anime split between a top run and a weak one, toon good but with a ground decal covering the attack too long, and pixel slashes that did not understand which way the blow went in the world. Those last two became general principles (residue sits after and under the event; a slash is the trail of a weapon swung by someone), not effect-specific rules.

Round 8 was the first request written by the user: a cinematic, physically grounded barrel explosion.

Rounds 9 and 10 used his request for a divine slash in an isometric survivors-like. Between them the skill gained knowledge from senior artists' critiques on realtimevfx.com and Riot's style guide (round 9), then the principle that every boundary of an effect, in space and in time, is designed rather than cut off (round 10). Round 9: the skill's version preferred as an effect, both with a hard cut at the start of the slash. Round 10: the skill's version judged better by an order of magnitude.

Rounds 11 - 15 moved from single hits to effects that live over time:

- **Round 11, a seamless sci-fi shield with floating holes from hits:** the skill's version clearly better. The user noticed projectiles that seemed to stall; the bolt was parked at the contact point for two frames after crossing the screen in two. The review only rendered motion around one contact, so neither the agent nor the reviewer saw the other three hits frame by frame. That became two general changes: momentum never stops without a cause, and motion is reviewed around every event (`--events`).
- **Rounds 12 - 14, a stylized fireball with physically burning particles that can be moved or held as a fire hand:** the baseline won by a wide margin in round 12, and two more skill runs confirmed it was the skill, not luck. The skill's fire was built from a still flame image repeated on every particle, then from velocity-stretched blobs, because the classical (hand-drawn) fire descriptions and a blanket stretch-on-motion rule were read per particle. The fixes were general: the whole emerges from motion (simple soft elements, animated sequences or a shader field, never a still image of the final shape), stretching is motion blur for small hard things only while soft volumes stay round and fill their trail by density, and distortion (heat, pressure fronts, gravity) is part of the event rather than polish. Round 14's fireball was approved.
- **Round 15, a forest portal for a Dragon Age 2-like RPG:** the skill's version far better, and two more runs held the same level.

Rounds 16 - 19:

- **Round 16, a Genshin-style AoE skill with evil energy:** the baseline won. Its core burst grew over the whole damage area, while the skill's version put a small column in the middle and left the area to a faint ring of spikes. The skill had been shaped by single-target hits, so it taught one primary shape at the contact point but never that the primary shape shows where the effect acts. The fix was general: the brief records the gameplay footprint (target, radius, cone, line, zone), and at its peak the primary shape fills that footprint.
- **Round 17, an AoE with evil and healing energy:** two skill runs, both filling the whole AoE circle at the peak.
- **Round 18, a black hole that pulls units in:** the skill's version preferred and made the README's hero, with a readable zone and a unit outside it that leans in but is not taken. A tool bug surfaced too: after the review capture size had been lowered for speed, pages with a fixed 1280x720 canvas were cropped in the review; the default went back to the canvas size.
- **Round 19, an isometric pixel-art healing aura:** the user liked both; the skill's three runs were consistently punchy (anticipation, a one-drawing flash, stepped drawings, a small palette, dithered fades) where the baseline was smooth and saturated.

Rounds 20 - 21, a black-and-red skeleton spirit summoned from a portal below: in round 20 the skill's version won on everything except the skeleton itself, which came out in the dark fantasy style's ash colour instead of the black and red the user asked for, and whose rise snapped every joint into the roar pose at once. Two general rules followed: when the person's request and the style's defaults disagree, ask them (or, with no one to ask, follow the request and note the conflict), and anything animated by bones moves with overlap, the root leading and the joints down the chain settling later. Round 21's skeleton came out black and red with a smooth rise; the user judged it level with the baseline.

Rounds 22 - 23, an object gradually freezing in icy wind from one side: in round 22 the skill's version was weaker than the baseline. It treated a gradual process as a hit, with an invented lock-in pulse, a flash and camera shake, and it rendered the ice as glowing energy. Two general rules followed: the brief first decides whether the effect is an event with a moment of contact or a process (its timing follows its cause, its drama lives in a moving front and the material changing, and flashes, shake and hit stop belong only to moments where something strikes), and matter (ice, frost, water, stone, metal) is lit by the scene and reads through translucency, scattering, inner structure and glints, while only energy glows, whatever the style. Round 23's freeze, driven by gusts of wind with no flash and lit ice, was approved and added to the showcase.

Round 24, a holy sledgehammer trail: close to a tie, with the skill slightly ahead. Its trail scaled with the hammer's speed and the hit had a full world reaction, but the trail itself, the thing that was asked for, came out thinner than the baseline's while most of the work went into the impact around it. Its clips also rendered black on a real GPU: a few pixels tens of thousands of times over the bloom threshold overflowed the reduced-precision bloom, which software WebGL hid. Two changes followed: the element the person named is the subject and gets most of the work, and engines/threejs.md asks for emitted values in a sane range, a clamp before bloom and a look on a real GPU.

Round 25 ran the same hammer request with another public game VFX skill, a short production checklist (pooling, particle caps, cleanup, quality tiers, reduced motion). The agent followed it faithfully and the page was cheap and clean, but the look stayed at the baseline's level, since the checklist says almost nothing about how an effect should look.

Rounds 27 - 30 added a batch of knowledge from about 300 sources (GDC talks, studio breakdowns, artist critiques) one block at a time, each block checked on fixed requests against the version before it: a holy hammer trail, a gradual freeze in icy wind, and a dark fantasy boss slam with an area of effect. The review renders moved to a real GPU, which also exposed that earlier review shots had been taken in a smaller window than the page and cut off its right and bottom edges.
- Readability (hard boundaries for zones, telegraph minimums set by reaction time, distance compensation, threat carried by motion, judging in context): the boss slam gained a warning ring on the exact radius before the hit and kept the whole circle readable, where the baseline had no warning and buried the zone in dust. Kept.
- Timing (variation in speeds and rhythms, sustains with their own release, no dead stops between phases, scaled hit stop, trauma-based shake): the freeze showed clearer stages and gusting surges instead of the dummy turning white at once. Kept.
- Construction and performance (multiplied noise octaves, erosion rules, primitive per phase, particles in the scene's light and fog, shared wind, contained magic; overdraw, priorities, pooling, bloom fireflies): the freeze read the wind direction more strongly and the slam gained heaving crust and a boundary dust wall, with no regressions. Kept.

Round 31 tested the skill as it is after rounds 27 - 30 on eight new requests from the user, each run once with the skill and once without, across new event types and footprints. The verdicts were written by the agent that ran the round, from side-by-side frame sheets of both cameras, and still wait for the user's own look. The skill won clearly on two, came out slightly ahead on four and lost two. Its losses and near-misses were turned into proposals for discussion; the skill was not changed in this round.

- **A MOBA heal over time on an ally, "so you can see it ticking for a couple of seconds":** the skill's version clearly better. Four distinct ticks (a ring pulse, a band of light sweeping up the body, rising crosses, a stepped health bar) with quiet between them, where the baseline was a constant fountain of sparkles that read as an aura.
- **A ZZZ-style anime dash-teleport about 6 m forward:** the skill's version better. A wind-up with a glint, a saturated cyan streak that fills the whole line from the gameplay camera, and a designed break-up, against a baseline that was faster but almost all white on a light grey ground.
- **A LoL-style chain lightning over three or four enemies:** close, the skill slightly ahead on world reaction, timing and residue, but its bolts were soft tubes carried by a halo where the baseline's had a crisp, high-contrast core.
- **A realistic meteor hitting an area:** close, the skill slightly ahead for a game (it kept the view clear and the matter lit), but it drew a meteor like a frag grenade, all dirt and a cold crater, while the baseline remembered that a meteor is hot.
- **Realistic Sekiro-style parry sparks:** close to a tie, the skill ahead on staging, hit stop and residue. Both bursts were far smaller than Sekiro's from the gameplay camera.
- **A toon fire projectile that explodes on an enemy:** close, the skill ahead on style and designed shapes (round puffs that pop and shrink), the baseline ahead on the contact moment.
- **A dark fantasy poison cloud that holds for a few seconds:** the baseline won. The skill's gas was lit olive matter with the only green on a floor line, so it read as dust, and the damage on the target was too subtle to see. The baseline's crude green pool read at once as poison.
- **A pixel-art charge and a wave forward:** the baseline won. The skill's pixel craft was the best of the round, but it treated the charge as a slow process, so the charge barely read, where the baseline built a growing hadouken orb.

The proposals that came out of it: gameplay meaning (a hazard's or a status's colour code) goes on the primary shape before material and style taste; a charge is an anticipation that grows in stages, not a process; energy keeps a hard designed body that reads with bloom off; explosions are typed by their energy source and size (a meteor melts what it hits); and the review measures the peak against the reference at the gameplay camera, since style defaults like "a real flash is small" are not ceilings.
