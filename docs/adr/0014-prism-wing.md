# ADR 0014: Prism Wing native redesign

Accepted 2026-12-01. The user supplied an HTML/CSS design reference, wing SVG and
Overworld PNG. Translate the reference into existing Freya components; do not embed
the demo JavaScript, mock profiles, versions or preview dialogs. Retain native services.

Use a static cached hero image, horizontal navigation, actual account/installation state
and existing launch/install commands. Five theme names use existing settings persistence;
legacy names stay valid. Lite omits the large image. No render timer is introduced.

The supplied assets are design inputs from the project owner; their independent provenance
was not established. Confirm redistribution rights before a public binary release.
Full visual and live owning-account validation remain required.
