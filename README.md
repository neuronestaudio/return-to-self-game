# Return to Self — three interactive prototypes

Three different ways to make Harrison Saito's 12-week **Return to Self** programme playable,
across its three phases: **守 Separate** (weeks 1–4), **破 Return** (weeks 5–8),
**離 Integrate** (weeks 9–12).

Same content, same design system, three genuinely different mechanics — built so one can be
picked and the other two thrown away.

**Live:** https://neuronestaudio.github.io/return-to-self-game/

> **Draft.** The pages are public so they can be played and sent around, but the authored copy
> has not been approved. Every page carries `noindex, nofollow`, a site-wide `robots.txt`
> disallow, and a visible draft marker. See *Content provenance* below.

| | Variation | Mechanic | Feels like | Best for |
|---|---|---|---|---|
| 01 | [The Mask](01-the-mask.html) | Three rounds, a different mechanic per phase: tag reactions against a clock → hold a rising charge and name what's under it → 45 seconds of asks against finite capacity and a guilt meter | An arcade round with something at stake | Social, a talk, anything that has to grab |
| 02 | [One Stroke](02-one-stroke.html) | One brush form drawn three times: trace it exactly → depart from it without losing the hand → blank paper, one breath, one ensō, kept | A held object. Quiet, tactile, premium | The site itself — a hero that earns the price |
| 03 | [Twelve Gates](03-twelve-gates.html) | Twelve weeks as twelve gates, one honest question each. Answers build three axes (Seeing / Staying / Doing) and name the inherited shell, then produce a diagnostic card | A diagnostic he'd screenshot | Lead capture — the one that converts |

## Run it

```bash
python -m http.server 5273 --bind 127.0.0.1
# → http://127.0.0.1:5273/
```

A server is required (the scripts are ES modules, so `file://` won't work). Any static server
does — `npx serve`, `python -m http.server`, Live Server.

## Design system

Tokens in `assets/base.css` are lifted **verbatim** from `src/styles/global.css` on
harrisonsaito.com.au: the warm sumi-e palette (near-black ink, unbleached cream), one gold
accent, `--radius: 0px` throughout, Cormorant Garamond display / Nunito Sans body, the fluid
type scale and the two easing curves. The phase colour casts are `PHASES[].grade`.

Fonts (`assets/fonts/`) and phase photography (`assets/img/`) are copied from
`D:\Projects\HarrisonSaito\public\`.

Each prototype is one self-contained HTML file — no build step, no dependencies, no framework.
Any of them drops into the Astro site as a page or a client island.

## Content provenance

**Verbatim from `src/data/site.ts`** — phase names, week ranges, the 守破離 kanji and their
meanings, phase blurbs, `aim`, `selfTrust`, and `RETURN_LOOP` (Pause · Recognise · Separate ·
Choose · Practise).

**Authored for these prototypes** — the scenario lines in 01, the twelve gate questions in 03,
and the three shell archetypes (Performer / Peacekeeper / Fortress). Written in Harrison's own
vocabulary (people-pleasing, performing, suppressed anger, the father, the family system,
grief, boundaries without guilt, kept commitments, honest repair) but **not his words**.
He signs off on this layer before any of it is public.

Note the same open question as the site rebuild: the 守破離 mapping onto Separate → Return →
Integrate is an editorial addition Harrison has not approved yet. It comes out cleanly if he
doesn't want it — it lives in the `PHASES` array in each file.

## Controls

- **01 The Mask** — `←` inherited / `→` mine · hold `Space` to stay · `Space` to breathe in round 3
- **02 One Stroke** — press, draw, release. One stroke per attempt. The RI stroke is timed to one breath (5.2s)
- **03 Twelve Gates** — `1`/`2`/`3` or `A`/`B`/`C` to answer

## Not done yet

- `#apply` CTAs are placeholders — they need to point at the real `/apply` route
- No analytics events; 03 in particular should push its axis scores + shell to the funnel
- No sound. 02 especially wants a single brush-on-paper sample
- Mobile is laid out and playable but untested on a real handset
