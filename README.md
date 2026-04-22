# Mindful Breathing App

This project includes a lightweight breathing exercise app built in plain HTML, CSS, and JavaScript at [scripts/index.html](/Users/tusharjadhav/Code/Algo%20Trading/Copilot%20Test/scripts/index.html).

## What It Does

The app guides users through calming breathwork cycles with a visual breathing circle and a circular progress indicator. It supports multiple breathing patterns:

- Box Breathing
- 4-7-8
- Deep Breathing
- Physiological Sigh

## Main Features

- Responsive single-page interface with no framework dependency
- Animated breathing circle that grows on inhale, holds size during hold, and contracts on exhale
- Phase-based countdown shown inside the circle using `Inhale`, `Hold`, and `Exhale`
- Colored circumference progress ring for each phase
- Single `Start / Stop` control
- Cycle counter for completed breathing rounds
- Pattern details shown on hover above the pattern buttons
- Background particle effects with paused idle ring animation for lighter runtime behavior

## Behavior Notes

- The timer reflects the current phase countdown rather than total session time.
- Switching patterns resets the current session state cleanly.
- Runtime state, timers, and animation cleanup are centralized to avoid stale intervals or timeouts.

## How To Use

1. Open `scripts/index.html` in a browser.
2. Choose a breathing pattern.
3. Hover over the pattern area to see that pattern's timing details.
4. Click `Start` to begin the guided exercise.
5. Click `Stop` to reset the session.
