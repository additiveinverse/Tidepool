# Tidepool — vcOcO Handoff

## Project Direction

Tidepool has evolved beyond a particle visualizer into a habitat.

The guiding principle remains:

> The environment is the feature.

Creatures are residents.

The habitat should remain compelling even if every creature is removed.

---

## Visual Identity

Preserve:

- Microscope
- Specimen Tank
- Tide Sample
- Discovery
- Living Habitat

Avoid:

- Photorealism
- Ghost aesthetics
- Creature showcase demos
- Tech-demo rendering goals

Tidepool should feel like:

```text
looking through water
+
looking through a microscope
```

not:

```text
cinematic underwater photography
```

---

# Phase 1 — Multi-Canvas Refactor

## Goal

Move from a single-canvas renderer to layered compositing.

Motivation:

- Separation of concerns
- Easier experimentation
- OBS-style scene composition
- Future-proofing for lighting and jellyfish

This is primarily an architectural refactor with an eye towards future lighting and creature cration and  integration.

---

## Target Layers

Layers represent habitat responsibilities rather than strict rendering ownership.

The purpose is to separate systems conceptually and enable independent experimentation.

### Environment Layer

Owns:

- Time-aware water gradient
- Color clouds
- Deep water shading
- Water coloration
- Current-field visualization
- Future machine-state cloud tinting

Primary responsibility:

> What kind of water is this?

---

### Residents Layer

Owns:

- Drifters
- Cuttlefish
- Jellyfish
- Future organisms

Primary responsibility:

> What lives here?

---

### Medium Layer

Owns:

- Marine snow
- Suspended particulates
- Water debris
- Future haze systems
- Future distance fog

Primary responsibility:

> What exists between the viewer and the habitat?

The Medium Layer is responsible for making the water itself visible.

The viewer should feel like they are looking through a substance rather than directly at rendered objects.

---

### Light Layer

Owns:

- Surface light columns
- Volumetric lighting
- Surface scatter
- Atmospheric illumination
- Future caustic experiments

Primary responsibility:

> How is the habitat illuminated?

This layer should remain independent from ecological systems and should be driven primarily by time-of-day and environmental conditions.

---

### Initial Composition Order

Back → Front

Environment
↓
Residents
↓
Medium
↓
Light

This ordering is an initial implementation target rather than a permanent rule.

The final composition should create the feeling:

Viewer
↓
Light
↓
Water
↓
Life
↓
Environment


---

## Non-Goals

Do not:

- Rewrite simulation architecture
- Replace `flowAngle()`
- Redesign creature systems
- Add new ecology systems

Keep this refactor focused.

---

# Phase 2 — Lighting / Volume Pass

## Reference

https://github.com/JoeShields312/jellyfish
https://jellyfish-eight.vercel.app/
https://akirodic.com/p/chrysaora/
https://github.com/arodic/Chrysaora

We are stealing ideas.

We are NOT copying architecture.

---

## Steal

### Volumetric Light Columns

The feeling that light occupies water volume.

### Atmospheric Density

The feeling that the viewer is looking through water.

### Slow Light Motion

No fast shimmer.

No aggressive movement.

Light should evolve slowly.

### Useful Fluid Controls

Evaluate:

- Current Strength
- Current Scale
- Eddy Amount
- Density

Only if they integrate naturally with existing systems.

---

## Do Not Steal

- Rendering architecture
- Ghost jellyfish aesthetic
- Photorealism
- Raymarching
- Heavy physics
- Full WebGL simulation approach

---

## Existing Features To Preserve

### Current Bands

Keep them.

They now read as:

- Water strata
- Current shelves
- Thermoclines
- Density layers

They are no longer failed caustics.

They are environmental storytelling.

### Palette System

Preserve and extend.

The existing time-aware palette remains authoritative.

---

## Desired Result

Viewer should feel:

> There is water between me and everything else.

---

# Phase 3 — Single Jellyfish Prototype

Build exactly one.

Not a swarm.

Not a species.

One organism.

---

## Characteristics

- Semi-realistic
- Flat rendering style
- Microscope-compatible
- Transparent bell
- Long drifting tentacles
- Pulse locomotion
- Flow-field driven

---

## Tentacle Behavior

Favor:

```text
Current
+
Environmental Drift
+
Soft Wiggle
```

Avoid:

```text
Heavy Rope Physics
```

The medium should dominate the tentacles.

Not the physics.

---

## Desired Aesthetic

Target:

```text
60% Jellyfish
20% Plankton
20% Dream
```

Avoid:

```text
Ghost
Spirit
Volumetric Apparition
```

The jellyfish should feel like:

> A specimen discovered inside Tidepool.

Not:

> A showcase jellyfish renderer inserted into Tidepool.

---

## Success Criteria

The viewer should think:

> This belongs here.

Only after a successful first jellyfish should additional jellyfish be considered.

---

# Future Ideas (Not Current Work)

Potential environmental inputs:

- CPU Temperature
- GPU Temperature
- System Activity
- Webcam Presence
- Audio Activity

Current favorite future experiment:

```text
Machine State
↓
Cloud Color Bias
```

Rather than changing water color directly.

Not current work.

---

# Bonus Cleanup Ideas

## Cuttlefish

Investigate:

- Removing fin squiggle complexity
- Converting internal glowing spots into anatomical pigmentation
- Reducing decorative animation cost

Preserve:

- Eye
- Silhouette
- Tentacles
- Internal markings

---

# Priority Order

```text
Multi-Canvas Refactor
        ↓
Lighting / Volume Pass
        ↓
Single Jellyfish
        ↓
Observe
        ↓
Additional Jellyfish
```

---

# Final Reminder

Avoid:

```text
Simple Environment
+
Complex Creatures
```

Favor:

```text
Rich Environment
+
Simple Creatures
```

The habitat comes first.

Everything else lives inside it.
