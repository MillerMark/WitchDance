# WitchDance Tasks Archive

## Archived 2026-06-15T21:11:06Z

- [x] Fix progress bar scrubbing reliability (~5% success rate)
  Fixed one-line placement bug: e.stopPropagation() was after state guard, letting
  95% of touches fall through to control-toggle handler. Moved propagation-stop to
  top + added auto-pause on scrub start. Scrubbing now works first time, every time.
