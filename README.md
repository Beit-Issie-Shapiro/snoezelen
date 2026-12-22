# Snoezelen sensory app

A modern sensory web application for the Beit Issie Shapiro Snoezelen (multisensory) room. It supports sensory and motor coordination, cause and effect, calm and engagement.

**Status:** prototype stage. Live at https://beit-issie-shapiro.github.io/snoezelen/ (GitHub Pages). Installable from Chrome or Edge ("Add to Home screen" / "Install app") and works offline after the first visit.

Therapist pause during a session: hold the top-left corner for 3 seconds, or press Ctrl+Alt+P. Switches: Space or 1 is switch 1, Enter or 2 is switch 2.

## Who uses it

- **Therapist:** sets up, starts, pauses and ends the session, and reads the session summary.
- **Child:** explores the scenes alone. No menus, no text, large targets, and nothing to exit by accident.

## Scenes in the prototype

| Scene | Main goal |
| --- | --- |
| Bubble Tubes | Cause and effect, colour |
| Light Strands | Motor sweep, tracking |
| Deep Sea | Calm, visual attention |
| Fireflies | Calm, anticipation |
| Star Dome | Repetition, building |
| Light Painting | Fine motor, coordination |
| Catch the Light | Hand-eye coordination, visual tracking |
| Breathe | Regulation, calm close |

## Access methods

Touch, one switch (cause and effect or scanning), two switches, and eye gaze with dwell.

## Safety rules

- Nothing flashes more than 3 times per second. Calm intensity uses slow fades only.
- Every session ends with a wind-down: light and sound fade over 20 seconds.
- A tap or swipe cannot leave child mode. The therapist holds the top-left corner for 3 seconds.
- Session data and presets stay on the device.

## Privacy

Never commit children's names, initials, photos, voice recordings, presets or session summaries to this repository. Use invented data for testing.

## Technical approach

The prototype is a single web page using HTML, canvas graphics and Web Audio, with no external assets. It is intended for Chrome or Edge on Android tablets, Windows touch screens and a PC connected to a projector.

## Open decisions

1. Devices in the room
2. Interface language: Hebrew, English or both
3. Connection to room hardware (lights, bubble tubes, fibre optics)
4. Publishing and sharing
