# Decisions

## PWA State Corruption Detection & Recovery Pattern
**Date:** 2025-06-08
**Author:** Ione Vale
**Status:** Implemented

A reproducible state corruption issue only affects the iOS PWA (home screen app). Symptoms: frozen playhead, unresponsive buttons, training mode changes have no effect, "Stopping performance in 0 seconds" stuck flashing "Next Song". The bug persists across app restarts.

**Root Cause:** iOS PWA AudioContext suspension on restore. When a user re-launches the app, `wd_filler_mode_active = '1'` is restored from localStorage. `PlaybackScreen` calls `engine.enterFillerMode()`, but the AudioContext created during the previous session is suspended by iOS (autoplay policy). `enterFillerMode` did not call `ctx.resume()`, so all audio nodes were scheduled on a suspended context.

**Preventive Fix:** `enterFillerMode` now calls `await this.ctx.resume()` when suspended. `loadFillerResumeIndex()` uses `isFinite(n) && n >= 0` guard. `enterFillerMode` restore is wrapped in `.catch()` to fall back to `engine.start()` on failure.

**Runtime Detection:** A 1-second watchdog in `PlaybackScreen` detects stuck states (`ctxState === 'suspended'` while `hasCurrentNode || inFillerMode`, or `isFadeOut === true` with no playback state for 3+ seconds).

**Recovery Flow:** Log all diagnostics, show "Detected corrupted state — Recovering…" overlay with "Recover Now" button. Clears session playback state + reloads, preserving library, playlist, filler track, and preferences.

**Files Changed:** `src/audio/AudioEngine.ts`, `src/storage/sessionState.ts`, `src/screens/PlaybackScreen.tsx`. **Commit:** `eb473519`

---

## Bookmark Fade Coordination with Audio Crossfades
**Date:** 2026-05-28
**Author:** Ione Vale

Bookmarks (training mode scrub markers) were visible during crossfades, showing stale positions. Coordinated bookmark visibility with audio crossfade timing using three mechanisms in PlaybackScreen.tsx:

1. `onCrossfadeStart` → fade out (duration: `min(durationMs/2, 2000)ms`)
2. `onTrackChange` → fade in (1500ms)
3. `fillerScheduled` useEffect → fade out / cancel restore (800ms / 600ms)

Render condition guard adds `!isFillerMode && !fillerScheduled` to prevent pointer events during fill. CSS-only animation was rejected; inline-style approach keeps logic co-located with triggers and matches existing codebase style.

---

## Stable Drag Event Listeners via Refs (iOS `setPointerCapture` Safety)
**Date:** 2025-05-27
**Author:** Ione Vale
**Status:** Adopted Pattern

After fixing infinite-drag-loop bug, drag-and-drop only moved items one position. The `useEffect` attaching pointer listeners depended on `[drag, handleDragMove, handleDragEnd]`. Every time `drag.toIndex` changed, the effect re-ran, removing all listeners.

**Root Cause:** On iOS Safari, removing a `pointermove` listener from an element that holds `setPointerCapture()` releases the pointer capture, stopping subsequent `pointermove` events.

**The Correct Pattern:** Use stable refs updated each render so listener closures never need re-creation during active drag:
- Store mutable drag state in a ref
- Store handler function references in refs, updated each render
- Keep `drag` and per-drag handlers OUT of effect dependency array
- Only re-run when element set changes

**Example:** `src/screens/Playlist.tsx` uses `dragRef`, `handleDragMoveRef`, `handleDragEndRef` with useEffect deps of `[tracks, handleDragStart]`.

---

## Track Incoming Filler Nodes with `_incomingFillerNode`
**Date:** 2025-06-01
**Author:** Ione Vale

Fill mode creates `AudioBufferSourceNode`s with a two-phase lifecycle: started (playing) then promoted to `currentNode`. Previously, both `enterFillerMode()` and `_beginFillerLoop()` used local variables, causing orphaned nodes if timers were cancelled.

**Decision:** Add `private _incomingFillerNode: AudioNode2 | null` to `AudioEngine`:
- Set immediately when new filler node is started
- Clear when promoted to `currentNode`
- In `exitFillerMode`: capture as `orphanedFillerNode`, clear synchronously, fade out and tear down
- In `_reset()`: teardown alongside `currentNode` and `incomingNode`

**Secondary Fix:** `exitFillerMode` now calls `_clearTimer('xfadeCompletion')` at the top to prevent entry crossfade completion from firing after exit.

---

## useEffect Event Listener Cleanup Pattern
**Date:** 2025-05-26
**Author:** Ione Vale
**Status:** Recommended Pattern

Discovered dangerous anti-pattern: using `return` inside `forEach`/`map` loops expecting it to work as cleanup. `forEach` discards return values, causing listeners to accumulate and fire exponentially.

**The Correct Pattern:** Collect cleanup functions in an array during the loop, return a single cleanup function that executes all collected cleanups.

```typescript
useEffect(() => {
  const cleanups: (() => void)[] = []
  elements.forEach((element) => {
    const handler = () => { /* ... */ }
    element.addEventListener('event', handler)
    cleanups.push(() => {
      element.removeEventListener('event', handler)
    })
  })
  return () => {
    cleanups.forEach((cleanup) => cleanup())
  }
}, [deps])
```

**Examples in Codebase:** `src/screens/Playlist.tsx` lines 116-149 (pointer event listeners for drag handles).
