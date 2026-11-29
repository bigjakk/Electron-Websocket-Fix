# Chromium 156 patch set (Electron 45.4.1)

Patches for Chromium **156.0.8078.100** and Electron **v45.4.1**. The first four are the
patches from [`../electron-44/`](../electron-44/) re-anchored for 156. The other seven are new
in this set: an upstream back-port and six opt-in switches.

There is no macOS GPU-crash guard here either: it is obsolete from Chromium 151 onward.

| File | Apply from | Switch |
|---|---|---|
| `ws-priority-patch.diff` | Chromium `src` root | none (always on) |
| `frame-pacing-patch.diff` | Chromium `src` root | `CustomMaxPendingFrames:count/N` |
| `frame-cap-patch.diff` | Chromium `src` root | `CustomFrameCap:fps/N` |
| `frame-cap-electron-patch.diff` | `src/electron` | none (`win.setFrameCap(fps)`) |
| `keyup-patch.diff` | Chromium `src` root | none (upstream back-port, always on) |
| `pointer-lock-esc-cooldown-patch.diff` | Chromium `src` root | `KccNoPointerLockEscCooldown` |
| `skip-canvas-perf-sampling-patch.diff` | Chromium `src` root | `KccSkipCanvasPerfSampling` |
| `cache-vsync-interval-patch.diff` | Chromium `src` root | `KccCacheVsyncInterval` (Windows) |
| `mac-gpu-backpressure-patch.diff` | Chromium `src` root | `KccMacFineGpuBackpressure` (macOS) |
| `audioparam-coalesce-patch.diff` | Chromium `src` root | `KccAudioParamCoalesce` |
| `frame-cap-precise-release-patch.diff` | Chromium `src` root | `KccFrameCapPreciseRelease` (Windows) |

Apply them in this order: `frame-cap-precise-release-patch.diff` sits on `frame-cap-patch.diff`.
Each diff starts with a description of the stock behaviour, what the patch changes and its
risks.

The six `Kcc…` switches are off by default, so a build with the whole set applied behaves
like a build with the first five until the client passes them. What each one does is in the
[main README](../../README.md#5-new-in-the-electron-45-set). All six:

```
--enable-features=KccNoPointerLockEscCooldown,KccSkipCanvasPerfSampling,KccCacheVsyncInterval,KccMacFineGpuBackpressure,KccAudioParamCoalesce,KccFrameCapPreciseRelease
```

A switch for another OS is unknown there and is ignored. Chromium keeps only the **last**
`--enable-features` on a command line, so merge these with `CustomFrameCap` /
`CustomMaxPendingFrames` into one comma-separated value.

## Before turning a switch on

- **`KccFrameCapPreciseRelease`** sits on the frame cap's swap-ack ledger, where a missed
  release freezes the window. Its release is slightly less exact than stock (late by up to
  about 0.3 ms, never early); what it buys is the core the compositor thread otherwise spins.
  It is the largest patch and the first to re-cut on a Chromium bump.
- **`KccAudioParamCoalesce`** is not bit-identical to stock (float rounding, about 1e-6 on
  listener positions).
- **`KccMacFineGpuBackpressure`** wakes the GPU process about four times as often while it
  waits for a frame. Its CPU cost was not measured.
- **`KccNoPointerLockEscCooldown`** removes a browser protection against pages that trap the
  pointer. It is meant for a client that loads one known site.

## Known limitations

- **Do not combine `CustomFrameCap` with `CustomMaxPendingFrames:count/N` where N >= 2**: the
  cap stops holding.
- **Input under a cap is one to two cap periods old when it is drawn.** The finished frame
  waits for the next ack release. No patch here changes that.
- **Linux with NVIDIA's driver**: set `__GL_SYNC_TO_VBLANK=0` and
  `__GL_THREADED_OPTIMIZATIONS=1`. Without them, single WebSocket messages just over 50 ms were
  observed.

## Why the first four differ from the Chromium 152 set

Context re-anchors only. Recorded here because the next milestone bump will hit the same
places.

- `ws-priority-patch.diff`, `frame-pacing-patch.diff`: unchanged apart from offsets.
- `frame-cap-patch.diff`: `root_compositor_frame_sink_impl.h` was re-anchored (upstream widened
  the guard after `ForceImmediateDrawAndSwapIfPossible()` from `IS_ANDROID` to
  `IS_ANDROID || IS_MAC`).
- `frame-cap-electron-patch.diff`: Electron 45 rewrote the binding table to
  `.SetMethod<&BaseWindow::Fn>("name")`; the method body is unchanged.

## Watch this on the next bump

- `kDisplaySchedulerAsClient` is still a live kill switch at 156 and is **deleted at 159**.
  156 is the last milestone where `--disable-features=DisplaySchedulerAsClient` works.
- At 160, `IsDrawThrottled()` gains a view-transition exemption (`frame-pacing-patch.diff`
  needs re-cutting) and Skia Graphite is on by default on Windows.
- At 160, upstream `b642cf8610` is in the tree: drop `keyup-patch.diff`.
- `MaxPendingSwapsForDeadline` is still a path by which max-pending-swaps can exceed 1 and
  loosen the cap. It does not fire with `kAllowMultipleSwapsPerVsync` off; confirm with the
  FPS harness rather than assuming it carried over.

## Verification

The diffs apply in the order above to a tree synced to Electron `v45.4.1` (Chromium
`156.0.8078.100` with Electron's own patches). The shipped v45.4.1 builds compile and pass both
gates on Windows, macOS and Linux, with the switches off and with all six on -- see
[`BUILD-GUIDE.md`](../../BUILD-GUIDE.md) for the build and test procedure.
