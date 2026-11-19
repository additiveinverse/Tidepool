Project: Tidepool

Current state:

- The habitat is working.
- Current bands are staying.
- Drifters and cuttlefish are staying.
- Do not redesign architecture.
- Do not introduce new systems.
- Do not touch flow field logic.
- Do not touch creatures.

Task:

Improve only the surface light layer.

Goal:

The surface light should inherit color from the time-of-day palette.

Examples:

Night:
- electric blue
- deep cyan
- violet

Dawn:
- lavender
- cool pink
- pale gold

Day:
- silver
- white
- aqua

Sunset:
- amber
- copper
- honey

Requirements:

- Reuse the existing palette interpolation system if possible.
- Lights should transition smoothly between times of day.
- Preserve current shaft behavior.
- Preserve performance.
- Existing surface light architecture should remain intact.

Request:

Provide only the minimal code changes needed to make surface-light colors time-aware.
Do not redesign the renderer.
Do not propose additional features.