# Project Log

## 2026-12-05 — Independent sun direction controls

- **Challenges:** The old shimmer angle offset also controlled the surface beams, so the two effects could not be aligned independently.
- **What We Learned:** Shimmer has two fields; the original second field and surface beams were both five degrees behind the primary sun direction. Position and phase controls were separate from direction.
- **Changed Assumptions:** One shared offset is not sufficient for tuning the beams and shimmer.
- **Decisions:** Keep automatic sun tracking and a manual sun angle, with separate surface-light and shimmer offsets. Preserve the existing five-degree field separation and default phase and position; remove their controls. Disable surface smoke by default while retaining its toggle.
- **Open Questions:** Do the default offsets still look aligned throughout the day without smoke?
- **Next Experiment:** Sweep the timelapse and tune the independent offsets in the integrated browser.

## 2026-12-05 — Cuttlefish depth and independent currents

- **Challenges:** Random starting positions alone did not prevent cuttlefish from appearing to flock after a short time.
- **What We Learned:** Five cuttlefish already had randomized depths, but the first had a fixed depth; all six steered toward the same position-based flow field, while food scents intentionally draw residents together.
- **Changed Assumptions:** Varying depth alone does not change the direction of their current.
- **Decisions:** Randomize every cuttlefish depth within the existing range and reuse the particle flow offsets and gentle wobble for individual steering. Keep food attraction and the six randomized starting positions. Slow the shimmer to a seven-second loop, half its original speed.
- **Open Questions:** Is the resulting variation enough to reduce apparent flocking during longer unattended runs, without diminishing the sense of a shared current?
- **Next Experiment:** Watch the integrated browser over several minutes and try a food interaction; tune the individual flow only if the behavior still feels too synchronized.

## 2026-12-05 — Soft beam tops at steep angles

- **Challenges:** Near sunset (angle approaching 180°) the beam's flat top edge, perpendicular to its direction, appeared inside the screen.
- **What We Learned:** Rotating around the surface anchor `(x, 0)` leaves a hard start edge that is only hidden when the beam is near vertical.
- **Decisions:** Beams now start 20% of their length "before" the anchor with a gradient that fades in from transparent, so no edge is ever visible. The anchor and beam position are unchanged.
- **Open Questions:** Beams at near-horizontal angles may still look too grazing; consider clamping the sun range.

## 2026-12-05 — Fewer surface lights

- **Decisions:** `habitatConfig.ambient.surfaceLights` 60 → 30. Only the beam lights are halved; the 30 accent lights that drive surface smoke are untouched.
- **Open Questions:** Beams are screen-blended, so fewer means less total brightness; raise beam intensity (0.4) if it feels dim.

## 2026-12-05 — Night cycle: lights pop and darker pre-dawn

- **Challenges:** Day/night looked abrupt at 15s/day, and the start and end of the cycle didn't match.
- **What We Learned:** The real cause was a hard gate, `paletteHour < 18`, on surface lights and smoke: they switched off at 18h and snapped back on at 0h, while the palette itself wraps cleanly (deepNight at 0h and 24h). Pre-dawn and dawn colors were also brighter than anything real at that hour, and dusk was lighter than sunset.
- **Changed Assumptions:** The color keyframes weren't the main problem; the smoke/light gate was.
- **Decisions:** Surface light and smoke strength fades in 5h-7h, full until 17h, fades out 17h-19h (applied to beam intensity and smoke alpha). Darkened preDawn, dawn and dusk; moved preDawn to 5h and dawn to 6.5h so it stays dark until the sun comes up.
- **Open Questions:** Are the day colors also too saturated for "closer to reality"? Still worth easing segments and interpolating in OKLab.
- **Next Experiment:** Run the 15s timelapse and judge midnight, dawn and dusk; then tune day palettes.

## 2026-12-05 — Darker shimmer, day/night smoothing thoughts

- **What We Learned:** Shimmer is drawn `source-over` (not multiply) on the `#environment` canvas (z-index 1), directly after the background. It sits below residents (2), medium (3), and the `#light` canvas (4, CSS `mix-blend-mode: screen`) that holds surface lights and smoke, so lights render above it. Palettes are only two colors per keyframe, interpolated linearly in sRGB each frame.
- **Decisions:** Darkened by raising the shimmer sprite alpha stops (0.14→0.30, 0.09→0.20) rather than changing the blend mode.
- **Changed Assumptions:** A big day-long gradient sprite isn't needed; per-frame lerp of two colors is already trivial. The abruptness comes from keyframe spacing (deepNight→preDawn→dawn jumps quickly) and linear interpolation, not from compute cost.
- **Open Questions:** Add keyframes at 0–6h, ease each segment (smoothstep), interpolate in linear light or OKLab, and/or precompute a ~1440-entry color LUT at load.
- **Next Experiment:** Add eased interpolation plus 2–3 extra pre-dawn keyframes and review at 15s/day.

## 2026-12-05 — Vignette off at night

- **Decisions:** Vignette strength fades 1→0 from 20h to 22h, stays off until 4.5h, then fades back in by 6h, matching the night/deepNight palette frames. A hard cutoff would pop, so it's a fade applied via `globalAlpha`.
- **What We Learned:** The vignette lives on the throttled medium layer, so its fade steps at that layer's refresh rate.
- **Open Questions:** Should the fade windows be tuned, or the vignette stay faintly on at night?

## 2026-12-05 — Pseudo sun tracking

- **Challenges:** Tie shimmer and beam direction to time of day without breaking manual tuning.
- **What We Learned:** Direction angle `a` means travel along `(cos a, sin a)`: 0° is horizontal rightward (sun at top-left), 90° straight down, 180° leftward (sun at top-right). Palette hour is computed once per frame, so a single `sunAngle` shared by shimmer and beams stays consistent.
- **Changed Assumptions:** The Angle slider is no longer the base angle by default.
- **Decisions:** Piecewise-linear keyframes `[7h→0°, 12h→90°, 19h→180°]`, clamped outside (night holds 0°/180°). The "Sun tracking" toggle (default on) overrides the Angle slider; Angle offset still adds. Turn it off to use the slider.
- **Open Questions:** Is 0° horizontal at dawn too grazing for beams? Should the arc be eased, or should night hold 180° vs wrap to 0°?
- **Next Experiment:** Run the timelapse at 30s/day and judge the sweep; consider limiting the range, e.g. 15°–165°.

## 2026-12-05 — Surface lights follow shimmer angle

- **Challenges:** Beams were drawn straight down while shimmer bands were rotated, so the two looked misaligned.
- **What We Learned:** Beam geometry was in absolute x coordinates; rotating about the surface anchor `(x, 0)` keeps position identical and only changes direction. A canvas rotation of `a - 90°` maps straight-down onto direction angle `a`.
- **Changed Assumptions:** Shimmer angle controls now affect more than the shimmer layer.
- **Decisions:** Beam direction = `angle + angleOffset` (default 75°, slightly tilted from vertical). Glow blobs remain radial and unrotated.
- **Open Questions:** Should beams use only `angle`, or the average of both shimmer fields? Should long tilted beams be clipped at the tank edges?
- **Next Experiment:** Sweep the angle slider and compare beam and shimmer alignment.

## 2026-12-05 — Shimmer loop speed and portrait coverage

- **Challenges:** Shimmer drifted over ~2–3 minutes, and band placement looked off in portrait vs landscape.
- **What We Learned:** The angle is a canvas rotation about the center (not a gradient angle). Bands were spaced by `h` and the sprite was only `w` wide, so rotated bands missed corners whenever the aspect ratio changed.
- **Changed Assumptions:** Viewport-sized shimmer geometry is insufficient once rotated; it must span the diagonal.
- **Decisions:** Sprite width and band spacing now use the canvas diagonal. Band offset and pulse share one ~3.5s loop (`2π/3500` per ms).
- **Open Questions:** Is a 3.5s loop too busy at 80 wobble px; should amplitude scale with viewport?
- **Next Experiment:** Compare portrait and landscape visually and tune the loop period (3–4s).
- **Follow-up (color):** Shimmer tint changed from black to dark navy `rgb(8,14,44)`, close to the tank's night-time bottom color. It is baked into the sprite, so it doesn't track the palette; if daytime looks off, re-tint per palette hour.

## 2026-12-05 — Interactive palette timelapse

- **Challenges:** Preview and tune day/night transitions without editing the URL or changing the habitat simulation speed.
- **What We Learned:** Palette time can be anchored independently from the simulation; changing the day length must retain the current palette hour to avoid a visual jump.
- **Changed Assumptions:** The URL-only preview is not sufficient for interactive exploration.
- **Decisions:** Add session-only start/pause, live-clock, day-length, and time-of-day controls to the existing test panel. Scrubbing from live time pauses at the selected hour; returning to the live clock restores normal time. Preserve existing `timelapse` and `startHour` URLs.
- **Open Questions:** Which day lengths and palette transitions are most useful for guiding visual tuning on the target display?
- **Next Experiment:** Use the integrated browser controls to inspect and tune the palette across a full day.

## 2026-12-03 — Shimmer tuning and volume removal

- **Challenges:** The volume veil was not visually useful, while the two overlapping shimmer fields needed interactive tuning.
- **What We Learned:** Shimmer fields rotate independently and use a shared cached gradient sprite; their spacing is calculated before rotation, so a position shift moves each field along its own rotated band axis.
- **Changed Assumptions:** The five-band volume veil is not needed for the current lighting pass; surface lights and smoke remain separate effects.
- **Decisions:** Remove the volume renderer and toggle. Expose the first field's angle, the second field's relative angle, a shared position shift as a percentage of viewport height, and the second field's phase offset. Keep the existing field angles and phase as defaults; controls are session-only.
- **Open Questions:** Which settings look best in portrait and landscape on the target display?
- **Next Experiment:** Tune the shimmer in the integrated browser and review it alongside the remaining lighting on the kiosk.

## 2026-12-01 — Habitat rendering, lighting, and performance

- **Challenges:** Add depth, visual variation, and ambient motion while preserving the 2D habitat and keeping the kiosk workload tunable.
- **What We Learned:** Four stacked canvases separate environment, residents, medium effects, and light without a renderer rewrite. Cached sprites and retained canvas contents enable cheaper redraws, while `flowAngle(x, y, time)` provides a local current direction for motion.
- **Changed Assumptions:** The fixed-step simulation can remain at 60 Hz while slower visual layers redraw independently; subtle atmosphere can come from overlapping gradients rather than more complex 3D rendering.
- **Decisions:** Keep the base environment as a clean palette-driven vertical gradient with shadow clouds off. Keep environment, residents, medium, and light on separate canvases; target 20 FPS for environment and 30 FPS for medium, leaving residents and light on the display cadence. Add layer/system toggles grouped by layers, residents, ambient effects, and lighting, plus an FPS readout and a reflection-mesh toggle that defaults off. Use a five-band volume veil and slow angled shimmer; keep surface shafts subdued and day-limited. Reduce surface smoke from 1,080 sprites to about 22 blooms, scale blooms 2.2x, and add bounded flow-aligned sway. Give drifters randomized aqua/cyan/mint glow and reduce their halo and mid-aura intensity. Preserve the fixed-step simulation and current field. Jellyfish prototype reference: https://github.com/JoeShields312/jellyfish/tree/main.
- **Open Questions:** Measure whole-scene performance and motion quality on the target kiosk; check smoke softness, shimmer orientation in portrait and landscape, volume readability through day/night, and drifter color/glow balance.
- **Next Experiment:** Compare isolated layer toggles with the combined scene on the target display, then tune only effects that look uneven or remain costly before starting the jellyfish prototype.



## 2026-11-19 — Shared background palette adjustments

- **Challenges:** Background colors had diverged from the surface-light palette through a separate override track.
- **What We Learned:** The existing palette interpolation already supports all daypart transitions for both background and surface lights.
- **Changed Assumptions:** Background and surface lights should share the adjusted colors for each time of day.
- **Decisions:** Move the evening and night color pairs into the existing palettes, add 19:00 as a normal frame, and use the same interpolated palette for both render paths.
- **Open Questions:** Whether the shared evening and night colors retain the desired contrast on the target display.
- **Next Experiment:** Review the 18:00–24:00 timelapse transitions on the target display.

## 2026-11-19 — Palette timelapse URL

- **Challenges:** Preview a full day's color transitions without waiting on the local clock.
- **What We Learned:** The palette time can be accelerated independently of the habitat simulation.
- **Changed Assumptions:** A debug URL parameter is sufficient; no visible controls or simulation-speed changes are needed.
- **Decisions:** Support `?timelapse=60&startHour=17` for a 60-second palette day starting at 17:00; default the start hour to midnight.
- **Open Questions:** None for the palette preview.
- **Next Experiment:** Use the accelerated cycle to tune the evening and night transitions.

## 2026-11-19 — Blue evening surface lights

- **Challenges:** Keep surface-light shafts from reading white against the darker evening background.
- **What We Learned:** Bright saturated blue palette stops remain blue after the existing white lift, without changing shaft geometry or intensity.
- **Changed Assumptions:** The lights need a separate evening color track from the background.
- **Decisions:** Use saturated blue surface-light colors from 20:00 to 22:00; leave the background palette and shaft behavior unchanged.
- **Open Questions:** Whether this blue remains natural on the target display.
- **Next Experiment:** Review the 20:00–22:00 lights on the target display.

## 2026-11-19 — Blue-violet sunset background

- **Challenges:** Keep the 19:00 lower field dark while carrying its blue hue into a brighter upper field.
- **What We Learned:** The renderer orders palette colors by luminance, so the top swatch must be brighter than the lower one.
- **Changed Assumptions:** The 19:00 background should be blue-violet over navy, while surface lights retain their original purple palette.
- **Decisions:** Keep 18:00 violet over navy; set 19:00 to a brighter blue-violet over a slightly darker navy and leave surface lights unchanged.
- **Open Questions:** Whether this contrast holds on the target display.
- **Next Experiment:** Review the 18:00 and 19:00 transition at target resolution.

## 2026-11-19 — Darker evening background

- **Challenges:** Deepen the background after the evening purple without changing the surface lights that share its earlier palette.
- **What We Learned:** Separate palette-frame overrides let the background and surface lights keep independent evening colors while using the same interpolation.
- **Changed Assumptions:** The background can darken independently after sunset.
- **Decisions:** Keep the original palette frames for surface lights; transition the background through violet at 20:00, navy at 22:00, and near-black at midnight.
- **Open Questions:** Whether the near-black night palette retains enough habitat detail on the target display.
- **Next Experiment:** Review late-night contrast on the target display.

## 2026-11-19 — Uniform cuttlefish spots

- **Challenges:** Remove the fin-line marking while preserving the preferred mantle spots on every cuttlefish.
- **What We Learned:** The line and spot decorations were independently rendered, so removing the line path leaves the rest of the anatomy unaffected.
- **Changed Assumptions:** Mixed markings were less effective than a consistent spotted appearance.
- **Decisions:** Remove the marking trait and fin-ripple strokes; draw spots for all cuttlefish.
- **Open Questions:** Whether the spots remain legible at the target display size.
- **Next Experiment:** Review the spotted appearance on the target display.

## 2026-11-19 — Cuttlefish marking variants

- **Challenges:** Separate wavy fin markings from mantle spots without removing the cuttlefish's shared anatomy.
- **What We Learned:** Fin ripples and spots are independent draw paths, so they can be selected as exclusive patterns.
- **Changed Assumptions:** Pattern variety can be represented as a stable per-creature trait without adding reproduction or simulation systems.
- **Decisions:** Assign alternating lines-or-dots markings when cuttlefish are created; retain their limbs and body outlines in both variants.
- **Open Questions:** Whether the variants are distinct enough at the target display size.
- **Next Experiment:** Observe the pattern mix on the target display.

## 2026-11-19 — Smaller residents

- **Challenges:** Reduce resident silhouettes without altering their movement or proportions.
- **What We Learned:** Drifters and cuttlefish already draw inside save/restore scopes, allowing their complete visuals to be scaled locally.
- **Changed Assumptions:** No simulation or per-creature size tuning is needed for a uniform reduction.
- **Decisions:** Apply a shared 0.7 canvas scale in both resident draw paths.
- **Open Questions:** Whether the smaller silhouettes remain clear at the target display size.
- **Next Experiment:** Observe the habitat on the target display and confirm resident visibility.

## 2026-11-19 — Time-aware surface-light color

- **Challenges:** Keep surface-light color tied to the existing time palette without changing its shafts, drift, or opacity behavior.
- **What We Learned:** The palette already interpolates continuously, while the surface-light gradients used fixed cyan stops.
- **Changed Assumptions:** No new palette or renderer is needed for surface lights to transition with local time.
- **Decisions:** Share the frame's interpolated palette with the existing surface-light draw path and use lightly lifted palette colors for its gradient stops.
- **Open Questions:** Whether the time-aware tints remain smooth and performant over an extended run on the target display.
- **Next Experiment:** Observe the transitions at night, dawn, day, and sunset on the target display and check performance.

## 2026-11-18 — Pointer-driven particle clouds

- **Challenges:** Mouse/touch interactions should add visible activity without allowing transient particles or rendering work to grow without a bound, while also giving residents a reason to respond.
- **What We Learned:** Cached sprites and fixed pools can create short-lived particle bursts and scent markers without allocating a new population for every pointer event. Target-display performance has not yet been measured.
- **Changed Assumptions:** Interaction can begin with direct local input while the environment remains autonomous; camera and microphone signals can be added separately later.
- **Decisions:** Pointer-down emits a small radial particle cloud that settles into the existing flow and leaves a brief scent marker. Cuttlefish steer toward nearby scents; drifters keep their normal wandering. Reuse a capped pool of 360 visual particles and 12 scent markers.
- **Open Questions:** How should burst size, brightness, scent duration, and attraction strength be tuned for the portrait display? How should pointer events map across a future multi-screen world?
- **Next Experiment:** Observe whether residents notice and approach a burst naturally; tune its density and attraction before connecting room sensors.

## 2026-11-18 — Multi-screen habitat and environmental sensing

- **Challenges:** The display may become an immersive installation rather than a single-screen tank. A close triptych, a two-screen corner, or a multi-sided enclosure imply different views into the habitat.
- **What We Learned:** The intended direction is one autonomous shared world spanning multiple portrait displays, with residents that can respond subtly to their surroundings. The current prototype already uses local time to drive its palette.
- **Changed Assumptions:** The displays do not need to be a simple left-to-right panorama. Their final arrangement may wrap around a viewer, so display viewpoints should eventually be configurable independently of the simulated world.
- **Decisions:** Keep the habitat complete without interaction. Treat time, webcam-derived room brightness or shadow distribution, and microphone-level ambient sound as low-bandwidth environmental signals; process coarse features locally rather than retaining raw video or audio. A 3D resident layer can later provide different views of the same world on each screen.
- **Open Questions:** Which physical display arrangement will be tested first? How should shadows and ambient sound influence resident behavior without feeling abrupt or distracting? Where can the webcam be placed to measure the room without sampling the displays?
- **Next Experiment:** Prototype a coarse shadow field and ambient sound level with simulated inputs, then tune subtle resident responses before connecting sensors or fixing the display layout.

## 2026-11-18 — Surface look and simulation direction

- **Challenges:** Two effects were both being called ripples: the disabled short horizontal strokes and the broad shimmer bands. A separate bright-glint layer felt too intense and was removed.
- **What We Learned:** The user preferred the broad shimmer quieter, with opacity reduced from 0.05 to 0.025 and band spacing eased so it gathers near the surface and opens up with depth. The eased spacing was visually approved. No performance benchmark has been run for the fixed-step simulation yet.
- **Changed Assumptions:** 3D is planned for residents such as an octopus, not as a replacement for the atmospheric tank environment.
- **Decisions:** Keep the environment in 2D and capable of standing on its own. Separate simulation updates from drawing, using a capped 60 Hz fixed step. When introducing 3D, begin with a transparent resident layer between the background and an optional 2D foreground, sharing timing and resize behavior.
- **Open Questions:** Which particle interactions should be part of the octopus's first behavior prototype, and which visual effects need to appear in front of it?
- **Next Experiment:** Verify the fixed-step motion on the target display, then prototype a small octopus with idle drift and one simple particle response.

## 2026-11-18 — Drifter mutation and evolution

- **Challenges:** Drifters now vary by depth, size, brightness, color, tentacle detail, and movement, but their traits remain fixed after creation.
- **What We Learned:** The 18 depth-varied drifters render without browser runtime errors; initial diversity alone does not make them evolve over time.
- **Changed Assumptions:** A more lifelike habitat should let drifter traits change gradually, not only vary at initialization.
- **Decisions:** Explore slow, bounded mutation of selected traits while keeping each organism recognizable.
- **Open Questions:** Should traits mutate within an individual's lifetime, pass to offspring, or both? Which traits and mutation rates remain visually legible?
- **Next Experiment:** Prototype gradual changes to glow color, pulse rate, and appendage shape, then observe whether the population feels like it is evolving rather than flickering randomly.

## 2026-11-17 — Surface light rendering

- **Challenges:** The original radial-only renderer did not make light entering from the surface visually clear.
- **What We Learned:** The intended surface-light effect is already represented by drifting light objects with radius, speed, and offset values. Browser smoke testing confirmed the page loads with all 12 lights initialized.
- **Changed Assumptions:** The effect needed visible shafts in addition to the radial glow.
- **Decisions:** Add tapered, swaying light shafts with a soft radial glow; drift each light horizontally and wrap it across the viewport.
- **Open Questions:** None for this change.
- **Next Experiment:** Review the effect in-browser and tune its intensity or drift if needed.

## 2026-11-17 — Time-aware background palettes

- **Challenges:** The palette already followed local time, but only had four broad anchors; fixed ambient overlays do not change with the clock.
- **What We Learned:** The gradient transitions continuously between color pairs, and the original stops were midnight, 6am, noon, 6pm, and midnight.
- **Changed Assumptions:** Keep the browser's local clock and existing gradient structure; improve the daypart detail rather than introducing location-based sunrise data.
- **Decisions:** Add pre-dawn, sunrise, afternoon, and sunset palettes, with keyframes from 4:30am to 10pm. Include seconds and milliseconds so transitions advance smoothly.
- **Open Questions:** Whether the decorative ambient overlays should also shift with the palette.
- **Next Experiment:** Review the new daypart colors at different times and adjust the stops or colors based on the desired mood.

## 2026-11-17 — Kiosk rendering performance

- **Challenges:** Particle glows required five canvas fills per particle per frame, and the ten shimmer bands each applied a live blur.
- **What We Learned:** At 1040 by 658 in the test browser, drawing ten particle frames fell from roughly 1,200 ms to 100 ms and ten shimmer frames from at least 160 ms to about 20–32 ms. These isolated timings are not measurements on the target laptop or a whole-frame FPS estimate.
- **Changed Assumptions:** Repeated effects can be rendered into reusable offscreen canvases without reducing the number of particles or shimmer bands.
- **Decisions:** Cache particle sprites and the blurred shimmer, rebuild the shimmer on resize, and avoid square roots for particles outside mouse range. Keep the existing animation cadence and scene density.
- **Open Questions:** How well the complete scene runs at the kiosk's actual display resolution and browser settings.
- **Next Experiment:** Run the page on the target laptop for an extended session, observe smoothness and thermals, and profile the remaining full-screen gradients and surface lights if needed.

## 2026-11-17 — Surface-light density and drift

- **Challenges:** Increase the sense of moving water without a large increase in rendering work on the older kiosk laptop.
- **What We Learned:** Surface lights move by a fixed amount per animation frame and wrap beyond the viewport edges; their apparent speed therefore depends on frame rate.
- **Changed Assumptions:** A modest increase in light count and speed is preferable to a new rendering system for this adjustment.
- **Decisions:** Increase lights from 12 to 16 and their per-frame speed range from 0.1–0.4 to 0.15–0.6 pixels. Keep their size, shape, opacity, and wrap behavior.
- **Open Questions:** Whether the added lights remain smooth at the actual kiosk resolution and on the target laptop.
- **Next Experiment:** Observe the effect and performance on the kiosk; tune density or optimize light rendering if necessary.
