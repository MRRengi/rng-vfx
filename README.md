<div align="center">

# rng-vfx

**A game VFX skill for coding agents.**<br>
Six styles, three engines, tested blind against agents without it.

[![Stars](https://img.shields.io/github/stars/MRRengi/rng-vfx?style=flat&color=e0b04a)](https://github.com/MRRengi/rng-vfx/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Website](https://img.shields.io/badge/site-rengi.dev%2Fvfx-111)](https://rengi.dev/vfx)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)](#install)
[![Codex · Cursor](https://img.shields.io/badge/Codex%20%C2%B7%20Cursor-AGENTS.md-555)](AGENTS.md)

<img src="docs/showreel.gif" width="100%" alt="rng-vfx showreel: black hole, anime dash, fuel barrel, sci-fi shield, divine slash, meteor, skeleton summon, MOBA heal, toon fireball, frag grenade">

[Gallery](#gallery) · [With and without](#same-prompt-with-and-without-the-skill) · [Why](#why) · [What's inside](#whats-inside) · [Install](#install) · [How it was tested](#how-it-was-tested) · [Resources](docs/RESOURCES.md)

⭐ **If it made your effects better, a star helps other developers find it.**

</div>

## Same prompt, with and without the skill

> *"Give me a dynamic trail behind a sledgehammer, holy power and energy."*

The same prompt, word for word, given to two fresh agents. Nothing else: no hints on how to build or check it.

<table>
<tr>
<th width="50%">Without the skill</th>
<th width="50%">With rng-vfx</th>
</tr>
<tr>
<td><img src="docs/hammer-without-skill.gif" width="100%" alt="Hammer trail without the skill: a flat white arc"></td>
<td><img src="docs/hammer-with-skill.gif" width="100%" alt="Hammer trail with rng-vfx: a layered gold trail that swells with the swing speed"></td>
</tr>
<tr>
<td valign="top">A big white arc of even brightness, washed out by bloom, with a light pillar and a ground sigil.</td>
<td valign="top">The trail is the subject. Its width, brightness and life follow the hammer's speed, so the wind-up leaves almost nothing and the smash blazes. Hot edge, saturated gold body, wisps and two spiralling filaments; it burns away from the tail while holy motes rise and sparks fall.</td>
</tr>
</table>

> *"An anime dash-teleport about six metres forward, like in ZZZ."*

<table>
<tr>
<th width="50%">Without the skill</th>
<th width="50%">With rng-vfx</th>
</tr>
<tr>
<td><img src="docs/dash-without-skill.gif" width="100%" alt="Dash without the skill: white afterimages and sparkles on a light grey ground"></td>
<td><img src="docs/dash-with-skill.gif" width="100%" alt="Dash with rng-vfx: a crouch and a glint, then a saturated cyan streak across the whole six metres"></td>
</tr>
<tr>
<td valign="top">Fast and full of manga speed lines, but nearly everything is white on light grey: the hero, the streak, the afterimages and the sparkles.</td>
<td valign="top">A crouch and a glint, then a saturated cyan streak that covers all six metres in under five frames, so the whole line reads from the game camera. A skid on arrival, then the streak breaks up from the tail into sparkles and leaves a fading line on the ground.</td>
</tr>
</table>

## Gallery

Every effect here was made by a fresh agent in three.js using only this skill and procedural shaders: no textures, no image generation, no hand edits.

<table>
<tr>
<td width="33%" align="center"><img src="docs/black-hole.gif" width="100%" alt="Black hole with an accretion disk pulling units in"><br><sub><b>Black hole pulling units in</b></sub></td>
<td width="33%" align="center"><img src="docs/scifi-shield.gif" width="100%" alt="Seamless sci-fi shield with floating holes from hits"><br><sub><b>Sci-fi shield with floating breaches</b></sub></td>
<td width="33%" align="center"><img src="docs/stylized-fireball.gif" width="100%" alt="Stylized fireball thrown from the hand, particles burning out"><br><sub><b>Stylized fireball</b></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/divine-slash.gif" width="100%" alt="Divine gold slash hitting three enemies"><br><sub><b>Divine slash, isometric survivors-like</b></sub></td>
<td align="center"><img src="docs/dark-fantasy-nova.gif" width="100%" alt="Dark fantasy blood nova"><br><sub><b>Dark fantasy blood nova</b></sub></td>
<td align="center"><img src="docs/realism-barrel.gif" width="100%" alt="Fuel barrel explosion"><br><sub><b>Realistic fuel barrel explosion</b></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/pixel-heal.gif" width="100%" alt="Isometric pixel-art healing aura"><br><sub><b>Isometric pixel-art healing aura</b></sub></td>
<td align="center"><img src="docs/skeleton-summon.gif" width="100%" alt="Black and red skeleton spirit rising from a ground portal"><br><sub><b>Skeleton spirit from a portal</b></sub></td>
<td align="center"><img src="docs/realism-explosion.gif" width="100%" alt="Realistic grenade explosion"><br><sub><b>Realistic frag grenade</b></sub></td>
</tr>
<tr>
<td align="center"><img src="docs/meteor-strike.gif" width="100%" alt="Realistic meteor strike throwing up a dark ejecta column and leaving a crater"><br><sub><b>Realistic meteor strike</b></sub></td>
<td align="center"><img src="docs/moba-heal-over-time.gif" width="100%" alt="MOBA heal over time on an ally with four distinct ticks"><br><sub><b>MOBA heal over time, four ticks</b></sub></td>
<td align="center"><img src="docs/toon-firebolt.gif" width="100%" alt="Toon fire projectile popping into round cel puffs on impact"><br><sub><b>Toon fire projectile</b></sub></td>
</tr>
</table>

The prompts were one line each, the way a game developer would actually type them: *"make me a slash on enemies in a divine style for my isometric top-down survivors-like"*, *"a seamless sci-fi shield around the character, hits make beautiful floating holes in it"*, *"a black hole with a singularity that pulls units inside"*.

### A process, not a hit

> *"An object gradually turning frozen, as if ice comes rushing in with the wind from one side and freezes it."*

<img src="docs/wind-freeze.gif" width="100%" alt="A dummy freezing in gusts of icy wind: frost crawls from the windward side, rime grows into the wind, glazed ice with cracks forms behind the front">

No flash and no shake. The freeze front follows four gusts of wind, speeding up and stalling: grey frost, a white feathery edge, then glazed, lit ice. Rime grows upwind and snow sticks to the windward side.

### One prompt, three runs

> *"A portal in the forest for an RPG like Dragon Age 2"*

<table>
<tr>
<td width="25%" align="center"><img src="docs/portal-without-skill.gif" width="100%" alt="Portal without the skill"><br><sub>Without the skill</sub></td>
<td width="25%" align="center"><img src="docs/portal-with-skill.gif" width="100%" alt="Portal with the skill, run 1"><br><sub>With the skill, run 1</sub></td>
<td width="25%" align="center"><img src="docs/portal-with-skill-run2.gif" width="100%" alt="Portal with the skill, run 2"><br><sub>Run 2</sub></td>
<td width="25%" align="center"><img src="docs/portal-with-skill-run3.gif" width="100%" alt="Portal with the skill, run 3"><br><sub>Run 3</sub></td>
</tr>
</table>

All three skill runs build a dark swirling well with a torn hot rim, bend the air around it, light the trees and the dummy, and open from a crack with anticipation. The run without the skill is a washed-out disc cropped by its own camera.

## Why

Agents already know what League of Legends, Genshin or Battlefield effects look like. What they get wrong is the rest:

- a grenade drawn as a fuel fireball, smoke that floats off as one lump;
- effects too timid to have weight, nothing reacting on the target or the ground;
- a slow freeze staged as an explosion, ice that glows like magic;
- jittery or aliased motion, and brightness that behaves differently in every engine.

rng-vfx gives the agent the way a lead VFX artist works (brief, reference breakdown, plan, build in passes, review stills and motion against the reference) plus the knowledge that is easy to get wrong, and leaves the look to the genre's real references.

## What's inside

| File | What it holds |
|---|---|
| `SKILL.md` | the seven qualities of a shipped effect and the process from brief to review |
| `references/styles/` | realism, stylized (MOBA), anime, toon, dark fantasy, pixel: look, typical timing, signature shapes, how generated versions fall short |
| `references/craft.md` | classical effects-animation principles (after Joseph Gilland's *Elemental Magic* I and II): animating energy, designed shapes and boundaries, scale through timing and detail, choreography, magic |
| `references/elements.md` | slashes, flashes, projectiles, rings, sparks, debris, explosions by type, smoke, fire, liquids, translucent matter, lightning, impact frames, hit reactions, decals, light |
| `references/motion.md` | easing, flicker, stepped animation, popping, anti-aliasing, fast motion, hit stop, camera shake |
| `references/physics.md` | closed-form motion with drag, smoke, fire, explosions, sparks, debris, liquids |
| `references/brightness.md` | brightness relative to bloom in three.js, Unity URP and HDRP, Unreal |
| `references/engines/` | three.js, Unity (VFX Graph, Shuriken, Shader Graph), Unreal (Niagara, materials) |
| `scripts/capture_strip.py` | renders review stills and a frame-by-frame motion sheet of a web effect headlessly |

The knowledge comes from classical effects animation (Gilland), Riot's League of Legends VFX style guide and clarity articles, and the critiques senior artists give on [realtimevfx.com](https://realtimevfx.com): why a shockwave is invisible except where it kicks up dust, why debris must be lit like the ground, why a burst that lingers reads as weak, why a straight cut at the end of a trail looks cheap. Each rule says why, so the agent can apply it to effects the skill never mentions. The full reading list behind it, about 300 books, talks, breakdowns, threads and tools with what each one teaches, is in [`docs/RESOURCES.md`](docs/RESOURCES.md).

## Install

**Claude Code (plugin):**

```
/plugin marketplace add MRRengi/rng-vfx
/plugin install rng-vfx@rng-vfx
```

**Any agent that reads skills:** copy `skills/rng-vfx/` into the agent's skills folder (for Claude Code: `~/.claude/skills/rng-vfx/`).

**Codex, Cursor and others:** point them at [`AGENTS.md`](AGENTS.md), which routes to the same files.

**Guides on the website:** by engine ([Unity](https://rengi.dev/vfx/unity) · [Unreal](https://rengi.dev/vfx/unreal) · [three.js](https://rengi.dev/vfx/threejs)) and by style ([anime](https://rengi.dev/vfx/anime) · [stylized MOBA](https://rengi.dev/vfx/stylized) · [realism](https://rengi.dev/vfx/realism) · [dark fantasy](https://rengi.dev/vfx/dark-fantasy) · [pixel art](https://rengi.dev/vfx/pixel)). More free tools and skills for game developers at [rengi.dev](https://rengi.dev).

## How it was tested

Each round, fresh agents get the same effect request, one with the skill and one without, and a game developer who ships his own VFX compares the results as clips from the gameplay and close cameras. Since round 8 the requests are written by him in his own words and the agents get nothing else, so the test measures the skill and not the prompt.

31 rounds so far. The early rulebook version made agents timid and cartoonish and lost to the baseline; the reference-driven rewrite started winning; craft principles, artist critiques and designed boundaries turned it into a clear win. Every complaint became a general principle with its reason, never a patch for one effect. Round 31 tried eight new requests, from chain lightning to a pixel-art charge: the skill won two clearly, came out slightly ahead on four and lost two (a poison cloud that read as dust and a charge that was too quiet), and those losses are the next principles to work on. The harness, the protocol and the results of every round are in [`evals/`](evals/README.md).

## License

[MIT](LICENSE)
