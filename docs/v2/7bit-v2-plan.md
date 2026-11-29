# 7BIT v2 — The plan

**A living document.** Started 26 November 2026. Every session that works on
v2 reads this first and updates it. Nothing is built until section 6 says so.

How this file works:

- **1. Input log**: what the athlete said, dated. Entries are added, never
  rewritten.
- **2. Decisions**: one line each, with a status: AGREED (the athlete said
  so), PROPOSED (waiting for an OK), OPEN (a question decides it).
- **3. Design draft**: how v2 works, as far as it is decided. Changes as the
  decisions do.
- **4. What v1 already has** that the design reuses.
- **5. Open questions** (V01...). The printed review keeps its own IDs (B, C,
  F01-F76, Q01-Q40, S1-S4): `docs/v2/7bit-v2-review-R1.pdf`.
- **6. Plan of work**: planning steps first, building last.
- **7. Changes to R1**: where a later input overrules the printed review.
- **8. Design skills**: the research behind the visual redesign.
- **9. Long sessions and the power-volume balance**: the evidence and the
  rules behind the dial.
- **10. Climber-specific exercises**: core, slab and smearing, hooks, legs
  on the wall, power at length; what v1 has and what is new.
- **11. Likes and dislikes**: the preference feature.

---

## 1. Input log

### I1 — 23 November 2026: streamline it

> "It got a little bit overstacked and there is way too much and it's
> becoming complicated to use. [...] Suggest me a way to make it much more
> efficient, powerful, fast to use, and overall better experience."

Answered with a full read of v1 and the printed review **R1** (19 A4 pages:
what v1 is, why it feels heavy B1-B8, a proposal C1-C8, every feature
F01-F76, questions Q01-Q40, sketches S1-S4). R1 is with the athlete for
comments.

### I2 — 26 November 2026: build my own session, and how I feel today

What the athlete said, in short:

- **The main use is making my own session.** Example: today is a CAVE day
  and I know I want shoulders, core and legs.
- **Sliders for the mix**: how much the session leans each way, e.g. legs
  60%, core 20-30%, shoulders 10%.
- **A time**: 60, 75, 80, 90 minutes, whatever it is.
- **The app builds the whole exercise list**, and I can still swap, remove
  and replace exercises.
- **Suggestions from what I usually do**: "I really love to have some
  suggestions of what it makes sense to do based on what I'm usually doing."
- **How I feel today matters as much**: "Maybe today was a pull day or a push
  day, but I have a little pain in my elbow, so I would like to skip that and
  replace it with something else."
- **Do not build yet**: log this, and plan the redesign of the whole logic
  and system first.

### I3 — 26 November 2026: redesign the look too

> "I think we also ought to redesign the app. I kind of like the general
> design concept, but I really am not fully convinced of the execution."

Before anything else: an in-depth search for Claude skills (GitHub, blogs,
directories) that would make the design work better. The athlete offered to
download them if needed. Findings: section 8.

### I4 — 28 November 2026: long sessions, and the power-volume balance

> "I would also really love to have rather long sessions, like 2 hours, and
> of course I can't do 2 hours at full power, so maybe there must be also
> some sort of a way to control the balance between length, as in mostly
> workout, and [...] power building. [...] I really need scientific
> approach and proof instead of just randomly throw shit in."

Answered with a literature review. Findings and rules: section 9.

### I5 — 29 November 2026: climber-specific exercises, and liking them

What the athlete said, in short:

- **Prefer climbing-oriented exercises over generic gym ones**, everywhere
  in the library. Abs as an example: something that prepares for climbing
  better than sit-ups.
- **Weakest spots: slab** (smearing, moving from foot to foot) **and
  technique.** "I really need to learn to use my legs much more." Exercises
  at the gym that train the legs in climbing situations, even marginally.
- **Liked the heel-hook bridge.** Something for toe hooks and smearing too.
- **Power when already stretched**: "super important".
- **A new feature**: after an exercise, say whether I like it or not, so the
  app learns my preferred exercises and where I feel comfortable.
- Ask as many questions as possible.

Answered with a literature and coaching review and a check of the v1
library: section 10 (exercises) and section 11 (preferences).

---

## 2. Decisions

| ID | Decision | Status | From |
|---|---|---|---|
| D01 | The main way in is **building today's session**: areas, mix, time, then a list to edit, then START. | AGREED | I2 |
| D02 | The mix is set with **sliders**: each area's share of the session. | AGREED | I2 (meaning of a share: V03) |
| D03 | **Time is a target** the builder fills. | AGREED | I2 (options: V05, V06) |
| D04 | Every exercise in the built list can be **swapped, removed or replaced**. | AGREED | I2 |
| D05 | The app **suggests** a mix from what the athlete usually does. | AGREED | I2 (how: V07, V08) |
| D06 | **How I feel today** changes the list: a sore joint takes out what loads it and puts something else in. | AGREED | I2 (joints and levels: V11-V13) |
| D07 | **Plan first, build later.** No app code changes until section 6 says so. | AGREED | I2 |
| D08 | R1's advice to cut BUILD (F24) is **reversed**: the builder is the heart of v2. R1's fixed rotation (C3) becomes at most an input to the suggestion. | PROPOSED | I2 vs R1 |
| D09 | Rebuild on a v2 track and import the history, rather than refactor v1 (R1 C7). | OPEN | Q02 |
| D10 | One set of tags per exercise (areas, pattern, role, joint loads, kit, flags) replaces v1's six overlapping systems (R1 B4). | PROPOSED | R1 B4, needed by D01-D06 |
| D11 | The visual design is redesigned too. The concept stays (LED, dot matrix, Kode Mono, parchment, one orange); the execution changes. | AGREED (concept kept: PROPOSED) | I3 |
| D12 | A few vetted design skills, not a pile: Impeccable, Emil Kowalski's skills, an Apple HIG reviewer. The current design is captured in a DESIGN.md first, so no skill can overwrite the brand (section 8). | PROPOSED | I3 |
| D13 | Sessions up to **120 minutes**. Every session is built in blocks: WARM-UP, QUALITY, VOLUME, EASY, COOL-DOWN. | AGREED (length) / PROPOSED (blocks) | I4 |
| D14 | A **VOLUME / POWER dial** moves minutes between the QUALITY and VOLUME blocks, inside caps set by the evidence (section 9). Time left over goes to EASY work, never to more heavy sets. | PROPOSED | I4 |
| D15 | **Climber-specific first**: when two exercises can fill a slot, the builder picks the one with a climbing transfer (a move it serves); a generic one only as a fallback or by choice. | AGREED (preference) / PROPOSED (rule) | I5 |
| D16 | **Wall drills are exercises like any other**: slab, smears, hooks and body tension on the climbing wall, with their own place tag (WALL). They go in climbing sessions, or in gym sessions where the wall is free. | PROPOSED | I5 |
| D17 | **Likes and dislikes** are recorded per exercise, with an optional reason. The builder, the swap list and an insight read them. Safety, and a weakness the athlete asked to fix, can still put a disliked exercise forward, with the reason shown (section 11). | AGREED (feature) / PROPOSED (rules) | I5 |

---

## 3. Design draft: building today's session

### 3.1 The flow

1. **WHERE**: GYM or HOME. Remembered from last time.
2. **HOW I FEEL**: energy, and any sore joint (3.6). One screen, remembered
   until changed, skipped with one tap when nothing changed.
3. **MIX**: sliders, pre-filled by the suggestion (3.5), each showing its
   minutes as well as its share.
4. **TIME**: 60, 75, 90... (V05).
5. **THE LIST**: built at once. Swipe to swap or take out, + ADD, regenerate
   one area or all of it (3.7).
6. **START**, run, log.

Shortcuts on the same screen: **AGAIN** (the last session of this kind,
rebuilt for today) and **saved mixes** (V19), e.g. "CAVE LEGS DAY: LEGS 60 ·
CORE 30 · SHOULDERS 10, 75 min".

**Target**: from opening the app to START in under 30 seconds and five taps
when the suggestion is taken as it is.

### 3.2 What the builder must know about each exercise

One tag set, filled once per exercise. Most of it can be derived from v1's
data; the joint loads are new.

| Tag | Values (draft) | Example | In v1? |
|---|---|---|---|
| **Areas, weighted** | LEGS, CORE, BACK, PULL, PUSH, SHOULDERS, ARMS, FEET, FINGERS, MOBILITY (V01) | Copenhagen plank: CORE 0.6, LEGS 0.4 | Groups with the main one first, no weights |
| **Pattern** | SQUAT, HINGE, SINGLE-LEG, CALF / FOOT, PUSH (horizontal, vertical), PULL (vertical, horizontal), CARRY, ANTI-EXTENSION, ANTI-ROTATION, ROTATION, FLEXION, LATERAL, SHOULDER CARE, POWER / JUMP, BALANCE, MOBILITY | Dumbbell RDL: HINGE | Partly (protocols, `SAME_MOVEMENT`) |
| **Role** | WARM-UP, SKILL, POWER, MAIN, ACCESSORY, CORE, CARE | Goblet squat heavy: MAIN | Block plus phase, two systems |
| **Joint load** | ELBOW, SHOULDER, WRIST, FINGERS, LOWER BACK, KNEE, HIP, ANKLE, NECK, each NONE / LIGHT / HEAVY | Weighted hanging knee raise: ELBOW HEAVY, FINGERS HEAVY, SHOULDER LIGHT | Fingers only (capacities), plus `hangs` and grip flags |
| **Kit, place** | BAR, RINGS, DUMBBELL, KETTLEBELL, PLATE, BOX, BAND, EDGE...; GYM or HOME | Band face pull: BAND, HOME | Yes (`exercise-tags.ts`, reserve) |
| **Flags** | curls the spine, face down, jumps, on the floor, grips | Russian twist: curls | Partly |
| **Time per set** | from work and rest | 4 x 5 at 150 s: 11 min | Yes (`estimateDuration`) |
| **Your status** | favourite, hidden, pinned (V10) | Prone extension: hidden | Hidden only (`not-picked.ts`) |

### 3.3 How a mix becomes a list (draft rules)

1. **Fixed blocks sit outside the mix**: the warm-up (it depends on the place
   and on what is coming) and, if wanted, a short closing mobility (V04).
2. **Working minutes** = the time picked, minus the fixed blocks, minus
   transitions if they are counted (V06).
3. **Minutes per area** = its share of the working minutes.
4. **Each area fills by pattern, in order.** LEGS: a squat or single-leg main
   lift, a hinge, a single-leg, calf and feet. CORE: hanging or flexion,
   anti-rotation, rotation, lateral. SHOULDERS: care (external rotation, face
   pull), then a press. Within a pattern the pick is the pinned exercise, or
   else the one done least recently. It must also use kit the place has, be
   safe for today's joints, and not be hidden.
5. **Fit**: an exercise that would overrun its area's minutes is passed over
   for a shorter one in the same pattern. Minutes left over go to the next
   exercise that fits, or one more set on a main lift (at most two, as v1's
   BUILD does).
6. **Order**: warm-up, skill and balance, power, main lifts (heaviest
   first), accessories, core, care and mobility. Spine curls come last before
   noon (v1's DAILY rule).
7. **Shown with the list**: total minutes, minutes and share per area, and
   what it adds to the week.

### 3.4 Worked example: GYM, 60 min, LEGS 60 · CORE 30 · SHOULDERS 10

Minutes are v1's own engine estimate (work plus rest, level 1, NORMAL).
Walking between kit is not counted (V06).

| Part | Exercise | Sets | Min |
|---|---|---|---|
| Warm-up (fixed) | Pulse Raiser + Shoulder Prep | 1 x 5 min | 5.5 |
| Warm-up (fixed) | Deep Lunge Drive + Stick | 1 x 5 / side | 0.8 |
| LEGS (budget 32.2) | Goblet Squat — Heavy | 4 x 5 | 11.0 |
| | Dumbbell Romanian Deadlift | 3 x 8 | 7.2 |
| | Split Squat, Forward Shift | 3 x 8 / side | 5.4 |
| | Single-Leg Calf Raise | 3 x 12 / side | 6.6 |
| CORE (budget 16.1) | Weighted Hanging Knee Raise | 3 x 8 | 5.7 |
| | Band Pallof Press | 3 x 10 / side | 5.3 |
| | Russian Twist | 2 x 16 | 3.6 |
| SHOULDERS (budget 5.4) | Band Face Pull | 2 x 15 | 3.2 |
| Left-over fill | Side Plank Hip Dip | 2 x 12 / side | 3.4 |
| | | **Total** | **57.7** |

What the example shows:

- Working time split: LEGS 30.2 (59%), CORE 18.0 (35%), SHOULDERS 3.2 (6%).
  **A small share rounds hard**: at 60 minutes, 10% is about 5 minutes, which
  is one short exercise or nothing. Sliders should show minutes, and probably
  snap in steps of 10%.
- The step-up (6.9 min) did not fit LEGS and the external rotation (4.7) did
  not fit SHOULDERS. Both stay available as swaps.

**The same session with a sore elbow:**

- **GO LIGHT** (heavy elbow loads out): the weighted hanging knee raise hangs
  from the bar and comes out. The lying leg raise (2 x 10, 2.5 min) takes its
  place. The left-over then refills, at most with one more exercise or set.
  Nothing else changes.
- **AVOID** (light loads out too): the RDL and the goblet squat hold weights,
  and the face pull pulls on a band, so all three are swapped as well. The RDL
  could become the good morning with the hands behind the head.

So the level matters (V12). The joint tags in this example are my first
reading and need checking (V14).

### 3.5 Suggestions from what you usually do

Three inputs, each given as a reason in words:

- **Your usual mix**: the average share per area over the last 6-8 weeks of
  sessions of this kind (gym or home).
- **What is due**: areas behind their usual share this week, or not trained
  for longer than usual.
- **Recovery**: climbed yesterday, so FINGERS and PULL go down. Heavy legs two
  days ago, so LEGS goes down. A sore joint lowers the areas that load it.

The result is pre-filled sliders and one line. Example: "Suggested: LEGS 50 ·
CORE 30 · PUSH 20. Pull is at twice its usual share this week and you
climbed yesterday." The athlete moves the sliders from there (V07, V08).

### 3.6 How I feel today

- **Energy**: FRESH / NORMAL / TIRED, or less (R1 Q30, V21).
- **Sore or painful**: tap a joint (V11). Each one is AVOID or GO LIGHT (V12),
  remembered until cleared or for a set number of days (V13).
- **Fingers**: the 0-10 pain rule stays as the safety floor: 6+ removes
  finger work, 3-5 caps it. A healing finger still labels grips, pulls and
  hangs (R1 C4).
- Effect: what is out never appears, in the build, in a swap or in + ADD. The
  list says what changed, e.g. "Elbow: 1 swapped".

### 3.7 Editing the list

- **Swipe**: SWAP (same pattern and area first, then the same area; only
  joint-safe exercises with available kit) and OUT.
- **Reorder** by drag. **Sets** by tap.
- **+ ADD** by area or by search.
- **REGENERATE** one area, or everything. **PIN** an exercise so a
  regenerate keeps it (V10).
- **Keep it**: save the list as a template, or save the mix as a preset (V19).

### 3.8 Where the rest of v1 goes (provisional, pending R1 answers)

- WAKE UP mornings and STRAIGHT BACK after climbing become saved templates
  or presets, one tap each (V20).
- The 24 programme sessions become templates: examples to start from, or
  archived (R1 Q17).
- TODAY becomes the front door of the builder: "Build today", with the
  suggestion pre-filled, AGAIN, and the saved ones.

---

## 4. What v1 already has

| v1 piece | What it does | In v2 |
|---|---|---|
| `custom.ts` BUILD | Place, time (15-90), areas in / out / off taking equal turns, AVOID flags, least recently done, fills the time, up to 2 extra sets | The builder's skeleton. Equal turns become weighted minutes; patterns and joints are added |
| `exercise-tags.ts` | Groups (main first) and kit on every pickable exercise | First draft of areas and kit |
| `reserve.ts` | Exercises by area and place, with caution labels | The pools the builder picks from |
| `alternatives.ts` | SIMILAR and OTHER KIT for swaps | The swap rules, plus joint safety |
| `engine.ts` | Pain check, gates, `estimateDuration` | The safety floor and the minutes |
| `not-picked.ts` | 11 exercises never chosen automatically | The "hidden" status |
| `progression.ts` | Next load from the last one and how it felt | Unchanged in spirit |

**Missing in v1**: weighted mixes, patterns, joint loads, pinned exercises, a
mix suggested from history, sore joints remembered across days.

---

## 5. Open questions

Answer by ID. Short is fine.

**Sliders and time**

- **V01** Which areas go on the sliders? Draft: LEGS, CORE, BACK, PULL, PUSH,
  SHOULDERS, ARMS, FEET, FINGERS, MOBILITY. Is SHOULDERS separate from PUSH?
- **V02** How many areas in one session at most? Draft: all available, about
  four in use.
- **V03** Is a share a share of working time or of sets? Draft: time.
- **V04** Should the warm-up and a closing mobility sit outside the mix,
  added automatically? Draft: yes.
- **V05** Time options: fixed steps (30 / 45 / 60 / 75 / 90 / 105 / 120), or
  a stepper in 5-minute steps?
- **V06** Does "60 minutes" mean 60 on the clock, walking between kit
  included? v1 counts only work and rest.

**Suggestions**

- **V07** Should the sliders start pre-filled with the suggestion, or blank
  with a SUGGEST button?
- **V08** What should the suggestion read: your usual mix, what is due this
  week, recovery after climbing? All three?
- **V09** Variety or progress? One choice is the same main lift per area
  every time for a block (say four weeks) with the rest rotating; the other
  is rotating everything. Loads only progress on lifts you repeat. Draft: a
  fixed main lift, everything else rotates.
- **V10** Can you pin an exercise ("always in when LEGS is in")?

**How I feel**

- **V11** Which joints: elbow, shoulder, wrist, fingers, lower back, knee,
  hip, ankle, neck? Left and right apart?
- **V12** Two levels (AVOID, GO LIGHT) or one?
- **V13** How long is a sore joint remembered: today only, until cleared, or
  a number of days?
- **V14** Joint loads per exercise: I tag a first reading from the form
  guides, you correct it. OK?
- **V21** Energy: does TIRED mean fewer sets, lower intensity, or both? Or
  should energy go away and the time do that job?

**The list**

- **V15** Gym kit: assume everything is there, or tick what is missing or
  busy before building?
- **V16** The climbing-specific doses (balance and power at full stretch in
  every session, the lunge drive): automatic, optional, or gone?
- **V17** Can FINGERS be a slider area at the gym (hangs), given the healing
  rule?
- **V18** After building: the list first (to read and edit), or straight to
  START with an EDIT button?
- **V19** Do you want saved mixes, like "CAVE LEGS DAY: LEGS 60 · CORE 30 ·
  SHOULDERS 10, 75 min"?
- **V20** WAKE UP mornings and STRAIGHT BACK: saved templates, builder
  presets, or the builder with HOME and 15 minutes?
- **V22** Should an area also say how: HEAVY (few reps, long rest) or VOLUME
  (more reps, shorter rest)?

**The look (I3)**

- **V23** "Not convinced of the execution": which parts? For example: the LED
  numerals, the dot paper, the outlined cards, the density, the type sizes,
  the tab bar, the colours, the animations. Name two or three screens that
  bother you most.
- **V24** Which skills to install (section 8)? Draft: Impeccable, Emil
  Kowalski's skills, an Apple HIG reviewer.
- **V25** How to install them: committed to the repo's `.claude/skills/`
  (every cloud session has them, where the licence allows), installed on
  your Mac only, or enabled as claude.ai plugins?
- **V26** Is there an app (any app) whose look or feel you want 7Bit closer
  to? Screenshots welcome.

**Long sessions and the dial (I4)**

- **V27** One dial for the whole session, or one per area (legs POWER, core
  VOLUME)? Draft: one dial, with a per-area override later if it is missed.
  This replaces V22.
- **V28** The longest session: 120 minutes, or more?
- **V29** Should the app suggest the dial from the week? For example, POWER
  after two VOLUME days. Varying intensity across the week has a small
  strength edge for trained people (section 9, R10).
- **V30** In a long session, what should fill the EASY block: technique and
  footwork drills, mobility, easy aerobic (ARC on the wall, bike), or prehab?
- **V31** May the app remind you to eat around minute 60 in a long session
  (section 9, R8)?
- **V32** How many 2-hour sessions a week do you expect? It decides how the
  weekly load check treats them.

**Climber-specific exercises (I5)**

- **V33** Kit at the gym: is there a slab wall, a steep board (Kilter,
  Tension, Moon) or a spray wall, parallettes, an ab wheel, a Swiss ball,
  sliders, a slackline? Which gym (Fluela, Oerlikon, Minimum)?
- **V34** The core block: should it lean on hanging and compression work
  (front lever, toes-to-bar, windshield wipers, pike lifts), with a floor
  version whenever grip is off? Can you hang from the bar today, or only
  from ab straps?
- **V35** Russian twists stay (you love them). Which other core exercises
  do you already like?
- **V36** In the v46 review, Silent Feet and Foothold Balance were always
  skipped, yet slab is now your weakest spot. Why were they skipped: wall
  drills in the middle of a gym session, a crowded wall, boring, or no
  visible point? This decides where technique drills belong.
- **V37** Where should technique drills live: the first 15 minutes of a
  climbing session (fresh, on the wall), the gym sessions, or both?
- **V38** On slab, what goes wrong? Not trusting the smear, weight on the
  hands, hips away from the wall, not seeing where to put the feet, fear of
  slipping, rushing? Pick the top two.
- **V39** Can you film yourself on slab now and then? A "film this one"
  prompt helps you see hips and heels.
- **V40** The heel-hook bridge: what did you like about it? The position,
  the burn, that it felt like climbing? It helps find more like it.
- **V41** Toe hooks: do they slip off (strength), or do you not think of
  using them (technique)?
- **V42** Any history with knees, hamstrings or ankles? Heel hooks are a
  known cause of hamstring and outer-knee ligament (LCL) injuries.
- **V43** Power when stretched: where do you feel it most? Standing up from
  a high step, a wide stem or bridge, a long reach from straight arms, drop
  knees, or deep lock-offs?
- **V44** Explosive work at long muscle lengths is demanding on joints. OK
  for knees and ankles today? (The finger rule still holds for anything
  that grips.)

**Likes and dislikes (I5)**

- **V45** The scale: two taps (LIKE / DISLIKE, nothing means neutral) or 1-5?
  Draft: two taps.
- **V46** When to ask: any time on the card, after the last set, or on the
  complete screen for every exercise? Draft: a small LIKE / DISLIKE on the
  card any time, and the complete screen lists the ones not rated yet, the
  first few times only.
- **V47** A disliked exercise: never again, less often, or still suggested
  when it is the main fix for a weakness (with the reason shown)? Draft:
  never picked by itself after a dislike with HURTS; less often otherwise;
  a weakness fix can still be offered, labelled.
- **V48** Dislike reasons as chips: HURTS, AWKWARD (form unclear), BORING,
  KIT BUSY OR MISSING, TOO EASY, TOO HARD. Any to add or remove?
- **V49** Should the 11 exercises the v46 review took out carry over as
  dislikes, with the reasons you gave then?
- **V50** Show "what you like" in LOG: the areas, kit and kinds of
  exercise you rate best and worst?

---

## 6. Plan of work

Planning first. Building starts only once P1-P4 are agreed.

| Step | Output | Status |
|---|---|---|
| **P0** | R1 comments back; answers to V01-V22; section 2 filled in | WAITING ON THE ATHLETE |
| **P1** | **The exercise sheet**: every exercise with areas, pattern, role, joint loads, kit, flags, the climbing move it serves and its place (GYM, HOME, WALL), as a table to correct (`docs/v2/`). It includes section 10's NEW and VARIANT exercises | NEXT, once V01, V11, V12, V14 and V33 are answered |
| **P2** | **Builder rules** written out, with four worked examples: the gym legs day, the same with a sore elbow, home 30 minutes, after climbing | After P1 |
| **P2b** | **Design tools and brand anchor**: install the agreed skills (V24, V25); capture today's visual system in `DESIGN.md`; a scored critique of every v1 screen at phone size | After V23-V25; can run beside P1-P2 |
| **P3** | **Screen flows** and the R2 sketches: TODAY, how I feel, mix, time, list, run, log | After P2 and P2b |
| **P4** | **Data and migration**: what v1's history (sessions, loads, climbs, tests) becomes in v2 | With P3 |
| **P5** | Build order, then building | After P1-P4 are agreed |

---

## 7. Changes to R1

- **F24 BUILD + presets**: R1 said CUT. I2 makes the builder the core (D08).
- **F25 Packs**: still CUT; + ADD by area and saved mixes cover them.
- **C3 The week is a rotation**: no longer the way in. At most an input to
  the suggestion (D08).
- **S1 TODAY sketch**: becomes "Build today" with the suggestion, AGAIN and
  saved mixes (R2).
- **Q05 Who decides**: partly answered by I2. The app suggests, the athlete
  sets the mix.
- **Q33 The look**: I3 says keep the concept, change the execution (D11).

---

## 8. Design skills (research, 26 November 2026)

Searched: GitHub (stars, licence and last push read from GitHub search on
26 November), eight blog roundups, the skill directories, and claude.ai's
plugin catalog. Each shortlisted README was read. No skill code was run or
installed.

### What 7Bit needs from a skill

It must improve an **existing app with its own identity**, on a **phone**
(Capacitor webview on iOS), through **review of rendered screens**. A skill
that generates a new aesthetic works against that.

### The candidates

| Skill | Stars | Licence | Last push | What it is | Verdict |
|---|---|---|---|---|---|
| **Impeccable** (`pbakaus/impeccable`) | 117k | Apache-2.0 | 26 Nov | 24 commands: critique (scored UX review), audit (P0-P3), polish, harden, clarify, adapt, quieter, bolder, distill... `document` writes a DESIGN.md of the existing system. `PRODUCT.md` takes Platform: ios, so the commands follow Apple HIG. A 62-rule detector, no LLM. | **Take.** The best fit: built for refining existing screens, with a brand anchor. Turn telemetry off. Skip `live`: it can run the agent with sandboxing off. It downloads an engine binary, and its hooks run even when commands are denied. |
| **Emil Kowalski's skills** (`emilkowalski/skills`) | 60k | MIT | 15 Nov | Motion and interaction: `emil-design-eng`, `review-animations`, `improve-animations`, `gestures`, `mobile-native` (safe areas, the 100vh bug, tap highlight, input zoom), `break-ui`, `learn-taste`. | **Take.** It fixes feel, not look, so it cannot fight the brand. `mobile-native` is exactly the webview-on-iPhone problem. |
| **Apple HIG reviewer** (`dickwu/apple-design-skill`) | 3.9k | none stated (the HIG text is Apple's) | 26 Nov | A reviewer grounded in 123 HIG pages: tab bars, sheets, safe areas, control sizes with numbers, accessibility as blocking. Modes for navigation, forms, onboarding. | **Take, as a reviewer only.** It pushes Apple's conventions; the brand wins where they clash. No licence, so install it locally rather than committing it. |
| Interface Design (`Dammyjay93/interface-design`) | 6k | MIT | 20 Jun | App and dashboard UI. Remembers decisions in `.interface-design/system.md`; `design-review` and `design-deslop`. | Optional. It overlaps Impeccable's DESIGN.md. Pick one. |
| UI UX Pro Max (`nextlevelbuilder/ui-ux-pro-max-skill`) | 155k | MIT | 26 Nov | A searchable library of styles, palettes and font pairings, plus a generator that writes a new design system. Python, standard library only, no network (per its README). Upsells a paid tier. | **Skip for now.** A generator for new products. It would propose a new look, not refine this one. |
| Taste (`Leonxlnx/taste-skill`) | 122k | MIT | 26 Nov | v2 builds company websites: deals a palette and fonts by trade, eleven hero layouts. Node scripts, a Stop hook, network fetches. v1 (used for the v28 and v31 reviews, with its app-screens reference) survives as `design-taste-frontend-v1`. | **Skip v2.** Websites only, with its own aesthetic. |
| Anthropic frontend-design (`anthropics/skills`) | 201k (whole repo) | per skill | 16 Nov | One file: plan, critique, build, distinctive web UI. | **Skip.** Web-first, and it lists "monospace for small data labels" and "warm cream background" as signs of generated UI. That describes 7Bit's identity. |
| Designer Skills (`Owl-Listener/designer-skills`) | 3.5k | MIT | 19 Nov | 273 skills and 76 commands in 33 plugins. Has a platform audit and a screen critique. | **Skip.** The size is the problem v1 has. |
| Vercel agent skills (`vercel-labs/agent-skills`) | 35k | none stated | 20 Nov | Vercel's web interface guidelines, React practices. | Not read in detail. Web standards; may help the Next.js side later. |

### Already available, nothing to install

- **This cloud session** has Anthropic's design plugin: `design-critique`,
  `design-system`, `ux-copy`, `accessibility-review`, `user-research`.
- **claude.ai's plugin catalog** offers, among others: Anthropic
  `frontend-design` (same caveat as above); **UI Design Review** (UXKIN,
  community: reviews rendered phone screens, fixes "in your app's own style",
  compares with real iOS app screens through its own MCP server); **UI/UX
  Behaves** (community: rules for every screen state, such as empty,
  invalid, undo, grounded in Norman and Nielsen).

### How to use them safely

- A skill runs with the agent's permissions. Read its SKILL.md and scripts
  before installing, pin a version, turn telemetry off, and use no hooks
  you do not need.
- **The brand goes first.** Run `/impeccable document` (or write DESIGN.md by
  hand) before any steering command, and keep CLAUDE.md's styling rules as
  the authority, as the taste-skill reviews did in v28 and v31.
- **Few, not many.** Three skills with distinct jobs: review and polish
  (Impeccable), feel and motion (Emil), platform conventions (HIG).

---

## 9. Long sessions and the power-volume balance (research, 28 November 2026)

### The question (I4)

Sessions of up to two hours, which cannot be all-out, and a control for the
balance between volume ("length") and power and strength ("power building").
Built on evidence.

### The short answer

Power and volume are not two ends of one effort scale. They are different
kinds of work with different rules:

- **QUALITY work** (power, maximal strength, maximal finger loads) needs
  fresh muscles, long rests and few reps, and stops well short of failure.
  Its benefit per session flattens after a few sets. More of it does not
  make a session better, only longer, and the extra time is mostly rest.
- **VOLUME work** (hypertrophy, strength endurance) keeps paying with more
  hard sets taken close to failure, on moderate rest. That holds up to about
  10-12 sets per muscle per session, where the data run out.
- **EASY work** (technique, mobility, prehab, easy aerobic) costs little
  recovery, so it can fill a long session without spoiling the rest.

So a two-hour session is: QUALITY first and short, VOLUME spread across the
areas, EASY last. The dial moves minutes between QUALITY and VOLUME, inside
caps that the evidence sets.

### The evidence, rule by rule

Grades: **STRONG** consistent meta-analyses; **MODERATE** meta-analyses with
caveats; **WEAK** a preprint or single studies; **PRACTICE** coaching
consensus, no direct study; **DERIVED** my inference from the rows above,
to be tested on the athlete's logs.

| # | Rule | Evidence | Grade |
|---|---|---|---|
| R1 | QUALITY work comes first, straight after the warm-up. | Strength gains are largest in the exercises done first in a session (Nunes 2021, 11 studies: the overall effect was null, but the multi-joint comparison favoured doing them first). Fatigue blunts power gains: stopping sets at 20% velocity loss gave the same squat strength as 40% with about 40% fewer reps, and more jump gain (Pareja-Blanco 2017). Aerobic work in the same session blunts explosive strength more than sessions 3 h or more apart (Schumann 2022, 43 studies). | MODERATE |
| R2 | QUALITY work stays short and stops well before failure. | Strength gains are similar across a wide range of reps in reserve; hypertrophy improves closer to failure (Robinson 2024, 55 studies). The per-session strength benefit flattens at about 2 direct sets per muscle (Pelland preprint; few high-volume studies). | MODERATE (failure) / WEAK (sets) |
| R3 | Rest follows the work: 2-5 min on QUALITY, at least 60-90 s on VOLUME. Rest is never cut to fit the time (as in v1). | More than 2 min maximises strength in trained people (Grgic 2018). For hypertrophy, more than 60 s has a small edge, with no further gain past 90 s (Singer 2024, Bayesian meta-analysis, 9 studies). | MODERATE |
| R4 | VOLUME per muscle per session has a ceiling of about 10-12 hard sets. Past it, the time goes to another area or to EASY work. | Hypertrophy keeps rising with per-session volume up to about 11 fractional sets; above that there is not enough data (Pelland preprint). Weekly volume matters more than how it is split (Iversen 2021). | WEAK-MODERATE |
| R5 | VOLUME work goes close to failure: 0-3 reps in reserve. | Robinson 2024. | MODERATE |
| R6 | Endurance or conditioning comes after strength, or in another session 3 h or more later. | Resistance before endurance gave more lower-body dynamic strength than the reverse (+6.9%; Eddens 2018, 10 studies). Schumann 2022 as in R1. | MODERATE |
| R7 | Supersets (agonist-antagonist pairs) in the VOLUME block, never in the QUALITY block. | Supersets roughly halve session time with similar strength and hypertrophy when the pair is agonist-antagonist. Same-muscle pairs lose volume load, and both kinds raise fatigue and perceived effort (Zhang 2025, 19 studies). Multi-joint supersets somewhat hampered maximal strength in a 10-week trial (Iversen 2024). | MODERATE |
| R8 | Long sessions need fuel: carbohydrate before and during a session over 45 min with 8-10 or more sets. | More volume completed (King 2022, meta-analysis). Fed, with 10 sets per muscle or fewer, no effect (Henselmans 2022). | MODERATE |
| R9 | Length itself is not the problem. | No evidence was found for a 60-minute limit. The acute rise in hormones does not predict hypertrophy (West & Phillips 2012, 56 men). The real limits are fatigue on QUALITY work (R1) and the weekly load (R10). | MODERATE (hormones) / no direct study of length |
| R10 | Judge the week, not only the session: effort x minutes, as v1 does. Vary the dial across the week. | Session-RPE is valid across many sports (Haddad 2017, 36 studies), less established for resistance training. Varying intensity across the week (undulating) gave trained people a small strength edge and the same hypertrophy (Sports Medicine 2022, volume-equated meta-analysis). | MODERATE |
| R11 | Maximal finger work comes first and fresh: before climbing and before any other gripping. | No study compares the order. Coaching consensus says fresh first. Hangboard training adds finger strength on top of climbing (randomised trial in advanced climbers, 2021). | PRACTICE |
| R12 | The QUALITY block rarely needs more than about 35-40 min, even at full POWER. TIRED shortens it first. | From R1-R3: 2-4 sets per exercise, a few exercises, long rests. Past that the time is rest that buys little more strength, and power under fatigue trains slowness. | DERIVED |

### What it means for the builder (draft)

| Block | What | Rules |
|---|---|---|
| WARM-UP | general, then specific ramp-up sets | about 10 min (practice) |
| QUALITY | power, maximal strength, maximal fingers | R1, R2, R3, R11, R12. 2-4 sets per exercise; stop at the first slow rep; 2-5 min rest; no supersets |
| VOLUME | hypertrophy and strength endurance across the chosen areas | R3, R4, R5, R7. At most 10-12 hard sets per area; 0-3 reps in reserve; 60-120 s rest; agonist-antagonist supersets allowed |
| EASY | technique, footwork, mobility, prehab, easy aerobic | R6. Last; low recovery cost (V30) |
| COOL-DOWN | | a few minutes |

**The dial, VOLUME to POWER**, sets the share of QUALITY and VOLUME. The
QUALITY block is capped (R12) and each area's VOLUME is capped (R4).
Whatever time is left after both caps goes to EASY. So a POWER-leaning two
hours is not two hours of heavy work. It is a long QUALITY block (mostly
rest), a shorter VOLUME block, and more EASY work.

Illustrative minute splits at 120 min. These are draft numbers, to be tuned
on the logs:

| Dial | Warm-up | Quality | Volume | Easy | Cool-down |
|---|---|---|---|---|---|
| POWER | 12 | 40 | 40 | 23 | 5 |
| BALANCED | 12 | 25 | 60 | 18 | 5 |
| VOLUME | 10 | 10 | 75 | 20 | 5 |

At full VOLUME, 75 minutes is about 30 hard sets. With the R4 ceiling that
needs at least three areas. With only one area picked, the builder says so:
"LEGS can take about 12 hard sets today; the rest goes to another area or to
EASY." This is where the area sliders (D02) and the length meet.

How the rest of the plan connects:

- **TIRED** (3.6) shortens QUALITY first (R1, R12), then VOLUME.
- **A sore joint** (3.6) filters every block the same way.
- **Fuel** (R8): in a session over 75 minutes with 8-10 or more sets, a
  one-line reminder around minute 60 (V31).
- **v1 already holds** "rest is physiology" (R3), heavy blocks first (R1)
  and the TIRED intensity cap. It lacks the dial, the per-area ceiling,
  supersets, the EASY block, fuel, and any time over 90 minutes.

### Honest limits

- Most studies are on young, often untrained or recreationally trained men,
  on general lifts. They are not studies of climbers.
- The per-session volume thresholds (R2, R4) come from one preprint with few
  high-volume studies.
- The order of finger training (R11) has no direct study.
- R12 and the minute splits are rules derived from the above, to be checked
  against the athlete's logs (effort, sets done, loads). They are not
  measured thresholds.

### Sources

- Nunes et al. 2021, exercise order, *Eur J Sport Sci* 21(2):149-157: https://pubmed.ncbi.nlm.nih.gov/32077380/
- Pareja-Blanco et al. 2017, velocity loss 20% vs 40%: https://accedacris.ulpgc.es/handle/10553/35727
- Schumann et al. 2022, concurrent training, *Sports Med* 52(3):601-612: https://pubmed.ncbi.nlm.nih.gov/34757594/
- Robinson et al. 2024, proximity to failure, *Sports Med* 54(9): https://rke.abertay.ac.uk/en/publications/exploring-the-dose-response-relationship-between-estimated-resist/
- Pelland et al., per-session volume (preprint): https://sportrxiv.org/index.php/server/preprint/view/537
- Pelland et al., weekly volume and frequency (preprint): https://www.researchgate.net/publication/384628335
- Grgic et al. 2018, rest and strength, *Sports Med* 48(1):137-151: https://vuir.vu.edu.au/38537/
- Singer et al. 2024, rest and hypertrophy, *Front Sports Act Living*: https://pubmed.ncbi.nlm.nih.gov/39205815/
- Iversen et al. 2021, time-efficient training, *Sports Med* 51(10):2079-2095: https://pubmed.ncbi.nlm.nih.gov/34125411/
- Eddens et al. 2018, intra-session sequence, *Sports Med* 48(1):177-188: https://pubmed.ncbi.nlm.nih.gov/28917030/
- Zhang, Weakley et al. 2025, supersets meta-analysis, *Sports Med*: https://eprints.leedsbeckett.ac.uk/id/eprint/11908
- Iversen et al. 2024, superset trial: https://pubmed.ncbi.nlm.nih.gov/39072654/
- King et al. 2022, carbohydrate and resistance exercise, *Sports Med*: https://link.springer.com/article/10.1007/s40279-022-01716-w
- Henselmans et al. 2022, carbohydrate and strength, *Nutrients*: https://pubmed.ncbi.nlm.nih.gov/35215506/
- West & Phillips 2012, hormones and hypertrophy, *Eur J Appl Physiol*: https://pmc.ncbi.nlm.nih.gov/articles/PMC3371329
- Haddad et al. 2017, session-RPE, *Front Neurosci*: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5673663/
- Periodization meta-analysis 2022, *Sports Med*: https://pubmed.ncbi.nlm.nih.gov/35044672/
- Hangboard training in advanced climbers, randomised trial, 2021: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8241953/
- Stien et al. 2023, climbing and resistance training meta-analysis: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9806751/

---

## 10. Climber-specific exercises (research, 29 November 2026)

### What the evidence can and cannot say

- **Climbing-specific core training works.** In 19 advanced and elite
  climbers, ten weeks of isometric or of dynamic core training (on top of
  normal climbing) improved the climbing-specific core tests (body lock-off,
  body lift), and neither was better (Saeterbakken 2018). The sample is
  small. MODERATE-WEAK.
- **No study compares climbing-style core work with crunches.** Preferring
  it rests on specificity: train the positions and directions the wall
  asks for. PRACTICE.
- **Legs.** Trainable factors including leg power explained about 59% of
  climbing ability (Mermier 1997, as cited in a 2023 review). In
  competition climbers, leg power predicted men's bouldering and lead,
  and hip flexibility women's bouldering. The foot-loading test tracks
  grade (Draper 2009, v42). No randomised trial has tested leg training on
  climbing performance. Association MODERATE; cause untested.
- **Power when stretched.** Strength trained at a joint angle stays near
  that angle. Training at long muscle lengths transfers more to dynamic
  performance, and builds more muscle than the same volume at short
  lengths. Explosive intent builds rapid force (Oranchuk 2019, systematic
  review). Training at long lengths builds at least as much muscle as full
  range (Wolf meta-analysis, few studies). MODERATE.
- **Range of motion.** Full-range strength training improves range of
  motion about as well as stretching (Afonso 2021 meta-analysis, through
  secondary sources; a 2024 trial on the hips agrees). Elite climbers have
  more hip mobility than intermediates (cross-sectional, 59 climbers).
  MODERATE-WEAK.
- **Technique.** Practice on varied routes and holds helps climbers find
  more adaptive movement and transfer it (Seifert, Orth, Davids; small
  studies). The slab drills themselves (no hands, smear only, silent feet,
  downclimbing) are coaching consensus. PRACTICE.
- **Hooks.** Heel hooks are driven by the hamstrings with the hip flexed and
  the knee bent; toe hooks by the shin (tibialis) and the trunk (coaching
  sources). Programmes with the Nordic curl roughly halved hamstring
  injuries in other sports (van Dyk 2019, 15 studies, risk ratio 0.49).
  PRACTICE (hooks); MODERATE-STRONG (Nordic, other sports).
- **Ankles on slab.** More dorsiflexion lets the heel drop and puts more
  rubber on the wall (coaching). Calf (soleus) stretching improved ankle
  mobility in footballers. No climbing trial. PRACTICE.

### The catalogue, by need

Status: **HAVE** (in the v1 library, same id), **VARIANT** (a new rung or
version of a v1 exercise), **NEW**. Place: GYM, HOME, WALL (the climbing
wall). Grip: whether it loads the fingers, which matters while the finger
heals.

#### Core that climbs (instead of sit-ups)

| Exercise | What it trains on the wall | Status | Place | Grip |
|---|---|---|---|---|
| Front Lever Progression | body tension on steep ground, feet staying on | HAVE `cave-front-lever` | GYM | yes |
| Hanging Leg Raise, then toes-to-bar | lifting the feet to high holds, compression | HAVE `home-leg-raise`; toes-to-bar as a training rung is VARIANT (a test only today) | GYM | yes |
| Weighted Hanging Knee Raise | the same, loaded | HAVE | GYM | yes (ab straps) |
| Hanging Oblique Knee Raise | feet to the side, flagging | HAVE | GYM | yes |
| Windshield Wipers (lying, then hanging) | controlling the hips sideways, barn doors | NEW | GYM, HOME | lying no, hanging yes |
| Seated Pike Lift-Offs | compression: the legs up to the hands, knees straight | NEW | HOME, GYM | no |
| L-Sit (floor or parallettes), from tuck to full | compression and hip flexors at length | NEW | GYM | light (hands flat) |
| Ab Wheel or Ring Rollout | anti-extension: hips in on steep walls | NEW | GYM | light |
| Copenhagen Plank | adductors: squeezing, stemming, compression | HAVE | GYM | no |
| Hollow Body Hold, Dead Bug, Band Pallof Press | the base: anti-extension, anti-rotation | HAVE | both | no |
| Russian Twist | rotation (kept: the athlete likes it) | HAVE | both | no |
| On the wall: Cut-Loose and Reset (feet off, back on without a swing) | body tension, putting the feet back | NEW | WALL | yes |
| On the wall: Foot-On Hold (straight arms, one foot on a far or poor hold, 5-10 s) | keeping a foot on at full stretch | NEW | WALL | yes |

#### Slab, smearing and moving foot to foot

| Exercise | Why | Status | Place | Grip |
|---|---|---|---|---|
| No-Hands Slab | weight on the feet, balance | HAVE `heal-no-hands-slab` | WALL | no |
| Silent Feet | precise, committed placement | HAVE | WALL | light |
| Inside, Outside, Tip, Smear | foot positions | HAVE | WALL | light |
| Smear-Only Traverse (no footholds, only the wall) | trusting a smear, heel down, full weight | NEW | WALL | light |
| Smear Up the Blank Wall (big handholds, feet only on the wall) | the same, going up | NEW | WALL | light |
| Smear-to-Edge Transfers (an edge to a smear and back) | moving foot to foot without hesitating | NEW | WALL | light |
| Downclimb Every Problem | weight on the feet, no kicking for holds | NEW (a rule for climbing sessions) | WALL | yes |
| One-Hand Slab (the other hand behind the back) | balance over the feet | VARIANT of No-Hands Slab | WALL | light |
| Hover Before Placing (2 s over the hold), watch it land | precision | HAVE as an ON THE WALL cue; NEW as a drill | WALL | yes |
| Step-Down to a Mark, Shift Lift Place, Precision Toe Taps | precision off the wall | HAVE | HOME | no |
| Single-Leg Balance (eyes closed, soft surface), Star Reach | balance over one foot | HAVE | both | no |
| Knee-to-Wall Ankle Rock | dorsiflexion: the heel drops on a smear | HAVE | HOME | no |
| Bent-Knee Calf Raise, slow | the soleus, the calf that holds a smear | NEW | both | no |
| Slow Eccentric Heel Drops off a step | dorsiflexion range under load | NEW | both | no |

#### Hooks

| Exercise | Why | Status | Place | Grip |
|---|---|---|---|---|
| Heel-Hook Bridge Hold | hamstrings, knee bent, hip flexed (the athlete liked it) | HAVE `feet-heel-hook-bridge` | HOME | no |
| Single-Leg Heel-Hook Bridge on a box, pulses | the same, harder | VARIANT | GYM | no |
| Slider Hamstring Curl; Swiss Ball Curl | hamstrings pulling the heel in | HAVE (slider); VARIANT (ball) | both | no |
| Nordic Hamstring Curl | eccentric hamstring strength: the injury guard | HAVE `heal-nordic-curl` | GYM | no |
| Standing Band Hamstring Curl (upright, never face down) | hamstrings at heel-hook knee angles | NEW | both | no |
| Tibialis Wall Raise | the shin that pulls a toe hook | HAVE | HOME | no |
| Seated Band Dorsiflexion Pull | the same, loaded | NEW | both | no |
| Toe-Hook Sit-Back | a toe hook plus the trunk | HAVE | GYM (radiator) | no |
| On the wall: Heel-Hook Hang (heel on, release one hand, pull with the heel) | heel hooks under body weight | NEW | WALL | yes |
| On the wall: Toe-Hook Hold (toe hook a jug or volume, feet off, hold) | toe hooks under body weight | NEW | WALL | yes |

#### Legs that climb, and power at length

| Exercise | Why | Status | Place | Grip |
|---|---|---|---|---|
| Deep Lunge Drive + Stick | power out of a deep stretch, then balance | HAVE | both | no |
| Wall High-Step + Load; High-Foot Drive + Stick; High-Step Rock-Over Drive | standing up from a high foot | HAVE | both | no |
| Box Pistol, then a full pistol | the high step on one leg | HAVE | GYM | no |
| Box Step-Up; Controlled Step-Up + Slow Lower | stepping onto a hold | HAVE | GYM | no |
| Goblet Cossack Squat; Cossack Shift | wide stems, drop knees, side to side | HAVE | both | no |
| Deficit Reverse Lunge (front foot on a plate) | hip and knee at long length | NEW | GYM | no |
| High-Step Overcoming Isometric (foot on a high box, hips deep, push into it as hard as possible for 3-5 s) | maximal force at the stretched high-step angle | NEW | GYM | no |
| Single-Leg RDL with a 2 s pause at the bottom | hamstrings at length | VARIANT of `legs-sl-rdl` | GYM | dumbbell |
| Hip Airplane; Hip CARs; 90/90 Lift-Off; Seated Lift-Over | hip rotation at end range: drop knees, flagging | HAVE | HOME | no |
| Floor Pullover — Power from the Stretch | the shoulder driving out of full stretch | HAVE | GYM | dumbbell |
| Explosive Pull-Ups from a dead hang | pulling power from straight arms | HAVE | GYM | yes |
| On the wall: Long Deadpoint from Feet-On (from full extension, hit a far hold) | power at full reach | NEW | WALL | yes |

Counts: 20 NEW (one of them, Hover Before Placing, is already a cue on ON
THE WALL), 5 VARIANT. The rest is already in v1, much of it unused by the
current sessions.

### Rules for the builder (draft)

- **Prefer transfer (D15).** Each slot looks first at exercises with a
  climbing move (v1's `transfer.ts` already maps moves to exercises), then
  at generic ones.
- **A named weakness counts double.** Slab and technique (I5): one short
  FEET or TECHNIQUE drill goes in every session where the place allows it,
  even when the sliders do not ask for it. One item, never more.
- **WALL drills (D16)** go first, while fresh, in a climbing session (skill
  while fresh; R1 in section 9), or in a gym session only when the wall is
  free (asked when the list is built).
- **Grip decides while the finger heals.** Each core exercise has a floor
  stand-in: lying windshield wipers, pike lift-offs, hollow body.
- **Power at length follows section 9.** It sits in the QUALITY block:
  fresh, few sets, explosive intent, stopped at the first slow rep.

---

## 11. Likes and dislikes (I5)

### Why

People enjoy the same resistance exercise more when they chose it than when
it was prescribed (a 2025 study of identical sessions), and feel more
autonomous when they pick the reps. Whether that keeps them training longer
is plausible but not yet shown. The v46 review made the point by hand:
eleven exercises were skipped for weeks, each for a different reason (form
never learned, face-down positions after the D12 fracture, walking round
the gym, awkward).

### How it works (draft)

- **On the card**, at any time: LIKE or DISLIKE. Nothing means neutral. A
  second tap undoes it.
- **A reason on DISLIKE**, optional, one tap: HURTS, AWKWARD (form unclear),
  BORING, KIT BUSY OR MISSING, TOO EASY, TOO HARD (V48).

| Reason | What the app does |
|---|---|
| HURTS | Never picked by itself again; the joints it loads are noted. Found only through SEARCH. |
| AWKWARD | The form guide opens and an easier rung comes next time. After a second AWKWARD, picked less often. |
| BORING | Picked less often; its slot rotates to the other options sooner. |
| KIT BUSY OR MISSING | Not a dislike of the exercise: OTHER KIT is offered first next time. |
| TOO EASY / TOO HARD | Not a dislike: the rung moves one step. |
| (no reason) | Picked less often. |

- **The builder** weights liked exercises up and disliked ones down within
  each slot. **The swap list** shows liked ones first.
- **Overrides, always with the reason shown.** Safety wins (pain, sore
  joints, the healing finger). A weakness the athlete asked to fix (slab,
  I5) can still put a disliked drill forward, labelled: "You marked this
  BORING. It is the main slab drill; swap it if you have another."
- **WHAT YOU LIKE** in LOG (V50): the areas, kit, places and kinds of
  exercise rated best and worst. For example: "You like hanging core and
  floor feet drills. You skip wall drills in gym sessions."
- **Data**: `exercisePrefs` by exercise id, `{ vote, reasons, date }`,
  persisted and in backups. The v46 not-picked list can migrate as dislikes
  with their reasons (V49).

### Sources (sections 10 and 11)

- Saeterbakken et al. 2018, core training in climbers, *PLOS ONE*: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6179192/
- Effects of climbing on core strength and mobility in adults (2012): https://pubmed.ncbi.nlm.nih.gov/22422306
- Determinants of climbing performance, review with the lower-body data: https://pmc.ncbi.nlm.nih.gov/articles/PMC10203485/
- Lower-limb strength and flexibility in recreational climbers (2025): https://www.mdpi.com/2076-3417/15/16/8797
- Oranchuk et al. 2019, isometric training and muscle length: https://pubmed.ncbi.nlm.nih.gov/30580468/
- Muscle length and range of motion, meta-analysis (Stronger by Science): https://www.strongerbyscience.com/rom
- Lengthened partials vs full range in trained people (2025): https://peerj.com/articles/18904
- Resistance training vs static stretching, randomised trial (2024): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11212372/
- Flexibility and mobility in climbers and non-climbers: https://www.researchgate.net/publication/375004927_Flexibility_and_mobility_parameters_in_climbers_and_non-climbers
- Seifert, Orth, Davids, variability and learning in climbing: https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2015.01819/xml/nlm
- Constant vs variable practice in climbing (2023): https://link.springer.com/article/10.1007/s00426-023-01817-9
- van Dyk et al. 2019, the Nordic hamstring exercise and injuries, *BJSM*: https://bjsm.bmj.com/content/53/21/1362.info
- Hörst, heel-hook and toe-hook technique: https://trainingforclimbing.com/develop-fantastic-footwork-with-heel-hook-and-toe-hook-technique/
- Better toe and heel hooks: https://bouldermovement.substack.com/p/better-toe-and-heel-hooks-the-small
- Gresham, toe-hooking and clamping (UKC): https://www.ukclimbing.com/articles/skills/series/neil_gresham_technique_and_training/toe-hooking_and_clamping-11552
- Slab drills: https://climbinghouse.com/slab-technique-drills-guide/ and https://sendedition.com/17-footwork-drills-for-climbing/
- Ankle flexibility for footwork (Lattice): https://latticetraining.com/workout/fade8872-f99f-4f08-9f61-e814692affad/ankle-flexibility
- Cut-loose and body tension drills: https://powercompanyclimbing.squarespace.com/blog/2018/9/13/progressing-core-workouts-part-5-climbing-exercises?format=amp
- Climbing-specific body tension: https://theclimbingdoctor.com/climbing-specific-body-tension-2/
- Pike strength and compression (Lattice): https://latticetraining.com/?p=160912
- The pistol squat and the high step: https://blog.movementgyms.com/climb-stronger-with-this-pistol-squat-progression
- Self-selected vs prescribed resistance exercise, enjoyment (2025): https://pubmed.ncbi.nlm.nih.gov/40505704/
- Self-selected repetitions and autonomy: https://pmc.ncbi.nlm.nih.gov/articles/PMC7417112/
