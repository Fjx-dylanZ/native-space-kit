# macOS 27.3: Spaces compatibility and alternatives

**On build 26C62, `nsk` 0.3.0 could read Spaces and window membership, but
WindowManager rejected the kit's WMBridge writes.** The alternatives below
worked in separate experiments. They are **not** implemented in the CLI or
library. See [the original findings](findings.md) for build 26A428.

Tested 2026-12-15 on Apple Silicon in a Tart VM, SIP enabled, unlocked console,
one display, ordinary Desktops. The Mission Control tests used a 1403 × 863 pt
display with Reduce Motion off. No Dock injection or scripting addition.
These observations do not establish a version cutoff or behavior on physical
Macs, multiple displays, fullscreen Spaces, or later builds.

## What broke

The read-only ABI contract passed and `nsk capabilities` reported **every**
entry point available. Four cases in `probes/smoke.py --mutate` passed
(capabilities, list consistency, window membership, invalid IDs). The other
eight stopped at `create`: `operation_failed`, no usable Space ID. A failure
there says nothing about whether the later steps would have worked.

With two extra Desktops created in Mission Control, independent tests found:

- `activate`, `move-window`, `add-window`, `assign` to one or all Desktops,
  `move`, `swap`, and `destroy` returned `not_confirmed` after about 2 s.
  The requested changes did not occur. WindowManager logged rejections for
  all ten [bridged operation classes](findings.md#2-operations) used by the kit.
- `assign PID none` on an already unassigned process returned success **despite
  rejection**. The initial state already satisfied the membership check. Open a
  new window after clearing an assignment to test future placement.
- Linking the kit into an app with full **System & App Protection Override**
  did not restore `nsk_activate_space` or `nsk_move_window`. Both still logged
  rejections. The logs establish rejection, not the precise authorization rule.

## Direct SkyLight calls without Accessibility

These tests used the caller's own `SLSMainConnectionID()` (`cid`). Look up
symbols at runtime and check the resulting state, not just the return code.

| Operation | Observed result on 26C62 |
| --- | --- |
| `SLSMoveManagedSpaceToDisplayIndex(cid, sid, display, index)` | Moved active and inactive Desktops using the zero-based final index. Order survived a switch and was restored. Active ID and window memberships stayed unchanged by the reorder. Tested with two Desktops, not a non-adjacent swap. |
| `SLSProcessAssignToSpace(cid, pid, sid)` | Moved another process's existing windows and routed its next window to the destination without activating it. An unrelated process stayed put. |
| `SLSProcessAssignToAllSpaces(cid, pid)` | Joined existing and newly opened windows to both Desktops, setting sticky bit `0x800`. Verified visibility after switching. |
| `SLSProcessAssignToSpace(cid, pid, 0)` | Clearing a single-Desktop assignment left existing windows there; new windows opened on the current Desktop. Clearing `all` pinned windows to the current Desktop and cleared the sticky bit. |
| `SLSSpaceCreate(cid, flags, values)` | Flags `0` returned ID `0` with nil, empty, or type-0/UUID values. Flags `1` created an unmanaged type-3 Space. Moving it to a display index returned `0` but did not attach it. Only these disposable unmanaged Spaces were destroyed directly. |

**Ownership matters.** `SLSMoveWindowsToManagedSpace`, `SLSAddWindowsToSpaces`,
`SLSRemoveWindowsFromSpaces`, and `SLSSpaceAddWindowsAndRemoveFromSpaces`
(options `0` to join, `7` to move) worked from the window owner. The same calls
from a separate process did not change membership. Transaction variants,
geometry reassociation and a foreign sticky-tag write did not solve this.
AppKit's `canJoinAllSpaces` and `moveToActiveSpace` worked for the owner.

The ChatGPT macOS build inspected (26.1212.21740) illustrates the distinction.
Its `sky.node` resolves the add/remove calls for temporary fullscreen status
menu placement (`SkyBeginStatusMenuPlacement`, `orderGlassWindow`,
`SkyEndStatusMenuPlacement`); Skydive sets `NSWindow` collection behavior.
Neither is evidence of arbitrary foreign-window control. **Never substitute
process assignment for a single-window move.** No equivalent to `add-window`
for an individual foreign window was verified.

## Switching: verify what is actually on screen

**Do not use `SLSManagedDisplaySetCurrentSpace` alone**, or assume adding
`SLSShowSpaces`/`SLSHideSpaces` or a SkyLight transaction makes it safe. The
active ID changed and notifications fired, yet windows belonging exclusively
to different Desktops appeared together. Screenshots confirmed the false
positive. A native switch through Mission Control restored normal visibility.

A permission-free **animated** alternative worked even on empty Desktops:
launch a temporary accessory `.app` in the background, make a transparent,
mouse-ignoring titled window key, and have the owner move it to the target.
After verifying membership, activate the helper from a separate process via
`NSRunningApplication`. Wait for the switch to settle, exit the helper, then
verify visibility again. The switch took about 0.6 s including launch and
briefly took focus. A non-key window and a self-activating CLI did not work.

### Mission Control via Accessibility

On 27.3 the test app was explicitly granted whole-guest **System & App
Protection Override**. Both WindowManager access and event posting were
verified. [Apple split the permission settings in 27.3](https://developer.apple.com/news/?id=oqng0zjk).
A limited per-app grant was not tested. No Screen Recording grant was needed
in the guest. The kit does not request these permissions.

1. Record the active ID and exact display-local order from a fresh census.
   Open Mission Control with `CoreDockSendNotification("com.apple.expose.awake", 0)`
   only if closed; the notification is a toggle.
2. Look under `com.apple.WindowManager` for `mc.display` → `mc.spaces` →
   `mc.spaces.list`. Match the desired ID to its button **by position in the
   current order**, not by treating the ID as a Desktop number. Refuse a
   changed layout, mismatched count, or ambiguous display.
3. For the fast path, poll every ~3 ms and perform `AXPress` as soon as the
   button offers it. No pointer movement or drag is needed to switch.
4. Confirm the active ID, actual window visibility, and that Mission Control
   has closed. Its AX tree can vanish before its windows do. Check the Spaces
   bar and shield (layers 14 and 19 owned by WindowManager or Dock) before
   another toggle. Do not blindly retry a timed-out request.

| Method | Confirmed switches | Median time to active ID | Range |
| --- | ---: | ---: | ---: |
| Control-arrow | 5/5 | 546 ms | 525–554 ms |
| AXPress after waiting for the overview (~370 ms delay) | 13/13 | 426 ms | 420–431 ms |
| AXPress as soon as available | 31/31 | 30 ms | 13–51 ms |
| Synthetic horizontal Dock swipes | 0/39 | — | — |

Timing starts at the open request or event post, **not** process launch. It
excludes the post-action observation period and one already-open AX trial.
An independent process sampled `SLSSpaceGetTransform(cid, sid, &options)`,
active ID, on-screen windows and frontmost app roughly every 4 ms, and listened
for `NSWorkspaceActiveSpaceDidChangeNotification`. The early path switched
in both directions, including empty and non-adjacent destinations. Each switch
emitted one notification; 26 trials included a pair of test windows.

**No measured horizontal slide is not the same as no flash.** Early AXPress
showed zero horizontal translation, but Mission Control layers remained in
the on-screen list beyond 200 ms in 11 of 31 trials (up to 345 ms). This is
not a measurement of visible pixels. Focus sometimes changed to Finder.
The synthetic swipes included the macOS 27 serialized event format, varied
velocity, direction, timing and posting location. None changed the active ID
in this VM. Do not generalize that result to hardware trackpads.

### Desktop lifecycle

- **Create:** `AXPress` on `mc.spaces.add`. Require exactly one new ordinary
  Desktop on the intended display, with the previous order and active ID intact.
- **Destroy:** `AXRemoveDesktop` on the corresponding list button. Verify the
  ID and UUID, refuse the last, active or populated Desktop, and check for
  removal without any other order or activation change. Two complete create
  and removal cycles passed. Migrating a populated Desktop was not tested.
- **Check emptiness before opening Mission Control.** It created temporary
  offscreen layer-0 windows even on empty Desktops. A guard run only inside
  the overview falsely refused removal twice. Recheck just before removal:
  the experiment allowed only newly appearing offscreen layer-0 windows owned
  by WindowManager. Fail closed on unknown metadata or other windows. Never
  infer emptiness from a thumbnail or hard-code the observed window size.

### Moving one window from another process

There was no move action on the window thumbnail. A timed synthetic mouse drag
inside Mission Control worked, but **only 8 of 11 attempted drags landed**.
Two additional duplicate-title cases were refused before posting any drag.

- Start on the window's own active Desktop. Expand the strip by hovering near
  the top of the display. Under `mc.display`, match the thumbnail by bundle ID,
  `.space.<source ID>` and unique title. Verify the pickup by AX hit testing.
  The target and sibling shared a process, so PID alone was insufficient.
- Drag from the thumbnail center to the Desktop button's `AXPosition`, not
  the center computed from its reported frame. Use one `kCGMouseEventNumber`
  across down, drag and up, a small initial movement, then timed steps with
  deltas. Both short and slow drags worked. Restore the pointer afterwards.
- **The strip can recenter during pickup.** With two Desktops, the first
  button's reported x was initially 701.5 pt, but the rendered center moved
  to about 612 pt. The original point landed in the gap. Three attempts left
  membership unchanged. With centered anchors, moves worked both ways on
  two- and three-Desktop layouts. Reacquire and validate the actual target
  during the drag; cancel rather than drop into an uncertain gap.
- Close Mission Control before judging the move. Some successful moves still
  reported the source membership while it was open. Require exactly the target
  membership, unchanged ID, owner and frame, unchanged sibling membership and
  active Desktop, and visibility consistent with **each** window's membership.
  Verify again on the destination. The sibling can already be off screen.

## Reproducing and continuing the work

Run the [stock probes](findings.md#12-reproducing) in a disposable session.
The alternate paths used temporary helpers, **not** options in `smoke.py`.
To isolate a failure, create ordinary Desktops in Mission Control first, use
[fixture windows](../probes/window_fixture.m) and a separate
[observer](../probes/sticky_probe.m), and check for rejections on the guest:

```sh
/usr/bin/log show --last 5m --style compact --predicate \
  'process == "WindowManager" AND eventMessage CONTAINS[c] "Rejecting bridged window management operation"'
```

Record the OS build, SIP, permission scope, starting order and active ID.
Check `nsk list`, `nsk window-spaces` and `sticky-probe observe` before and
after each action. Restore the original order and current Desktop, close test
windows, remove only Desktops created by the experiment and revoke temporary
grants. Do not commit raw probe reports with machine-specific IDs.

Next experiments, in order:

1. Repeat early AXPress on physical hardware with frame-level capture and
   back-to-back requests. Check for a flash, black frames, focus changes and
   menu-bar recovery. Test a WindowManager-only grant separately from posting.
2. Test drag target reacquisition across strip recentering, different scales,
   duplicate/truncated titles and cancellation. Synthetic gestures are a
   [non-goal](../README.md#non-goals); adopting this approach would require
   an explicit scope decision.
3. Test the direct reorder and assignment calls with more Desktops and
   multiple displays before considering integration. Keep API presence,
   permission and verified effect distinct.

Related work: [Paneru #511](https://github.com/karinushka/paneru/issues/511),
[yabai #2853](https://github.com/asmvik/yabai/issues/2853),
[MoveItHere](https://github.com/davidgeller/moveithere),
[PaperWM #174](https://github.com/mogenson/PaperWM.spoon/pull/174),
[TileSpace](https://github.com/trevin-lee/tilespace),
[Hammerspoon's Mission Control checks](https://github.com/Hammerspoon/Hammerspoon2/blob/main/Hammerspoon%202/Modules/hs.screen/HSMissionControl.swift),
[InstantSpaceSwitcher](https://github.com/jurplel/InstantSpaceSwitcher/tree/2b883a995d1c81fbc6d75704372a6a0b546bb1ff)
and [noswoosh](https://github.com/mmathys/noswoosh).
