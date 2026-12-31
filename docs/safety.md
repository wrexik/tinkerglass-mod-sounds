# Sounds on Goggles N3

On firmware 01.00.0900 the core-only session passed start, stop and menu
checks. A read-only check found the buzzer and playback entry points.
A [reviewer on PR #4](https://github.com/tinkerglass-org/tinkerglass-mod-sounds/pull/4)
reported Select playback in both menus and one Startup tune after restart
with the earlier 0e1d1be build on 01.00.0900. The reviewer did not check
warnings or the stock connected chime. The current build needs hardware
testing on both firmware versions.

The N3 alpha resolves the privately loaded player during initialization.
If the player is missing, customization remains disabled for this session.
The forwarding hook can still find the stock player later. A null manager
can silence the triggering click before subsequent calls revert to stock.

## Before declaring zv300 support

Use a maintainer-approved bench setup with the aircraft off and automatic
startup disabled. Treat installation as persistent.
Confirm a recovery procedure before installing any test build.

- Record stock navigation and connection sounds for comparison.
- Check Move, Select and Back in both menus at low volume. Verify the preview,
  quick mute and unmute, then Original at 100%.
- Confirm connection sounds and a safely simulated stock warning remain audible
  at stock volume with Off selected. Stop if Apply to all sounds appears on N3.
  This control belongs to the Goggles 3 build.
- Stop on any missing warning, UI stall or unexpected sound. Verify stock
  behavior after stopping and power cycling.
- Record firmware, core revision, mod revision and observations without device
  identifiers. Review the settings labels and release SDK before enabling N3.

## Custom tune checks

Custom tune defaults to Off. Startup refers to one Tinkerglass session.
Select replaces a navigation click, including the clicks the Tinkerglass
console maps to Select. The normal volume slider scales tune playback.
On N3, presets replace the connected chime. Off and Original at 100%
leave it stock. Warnings and repeat requests always go to the stock player.

The worker copies the score before playback. Another click, mute or a
forwarded stock sound cancels the queued tune and subsequent notes. The
current note or rest can take up to one second to finish. The simulated
player verifies forwarding and cancellation. The actual buzzer may handle
overlapping requests differently.

With the aircraft off and volume low, record the result of each check.

| Check | Expected result | Hardware result |
| --- | --- | --- |
| Start with Custom tune Off | Navigation uses the selected stock or preset clicks | Pending |
| Start with Startup selected | One tune after player initialization, none on a settings refresh | Pending |
| Pick Select and use both menus | Every console button plays Select. DJI menus can also map Move and Back to Select | Pending |
| Connect with a preset, then Off | Preset chime first, stock chime with Off | Pending |
| Enter invalid RTTTL | Regular navigation clicks remain available | Pending |
| Mute during a tune | Remaining notes stop after the current step | Pending |
| Simulate a warning during a tune on the bench | Warning stays audible at stock volume on N3 | Pending |
| Stop the session and power cycle with auto-start off | Stock UI and sounds return | Pending |

## Local N3 alpha

Run `node dev/n3-alpha.mjs` from the Sounds checkout to stage a separate
manifest and sources under `out/n3-alpha`. From the SDK checkout, run
`pnpm tg dev pack --dir=mods-external/sounds/out/n3-alpha --platform=zv300`
when the mod is checked out at that path. The public manifest stays unchanged.

Version 1.3.1-n3.alpha.1 passed strict N3 source and archive checks with
SDK checkout 63d0d18d. The archive reader at 52e7838f accepted the ZIP.
Firmware matching accepted N3 01.00.0900 and rejected N3 01.00.0901 and
Goggles 3 01.00.1600. Custom tune defaults to Off. The alpha omits Apply
to all sounds. Playback and warning audibility still need bench testing.

In 1.3.1-n3.alpha.2 the Linux N3 fixture holds a preset note, queues a
second click and forwards a stock warning. After the held note finishes,
neither the remaining preset nor the queued click plays. A later Move
still works. This checks ordering only. An in-progress note cannot be
interrupted and the fixture cannot measure physical warning audibility.

On N3, repeat requests go straight to the stock player. Custom melodies
leave 2 ms between successive pitched notes so a warning already looping
can take the buzzer lock. This does not guarantee scheduling priority.
On the bench, check a safely simulated repeating warning that starts
before the tune as well as one that starts during it. Neither case has
been verified on goggles.


Version 1.3.1-n3.alpha.3 targets 01.00.0900 and 01.00.1500 explicitly.
The staging script selects N3 audio handling independently of the SDK
installation layout. On core 225afd69 the Linux and AArch64 fixtures
verified preset chime playback, stock forwarding with Off, and suppression
of the startup tune when a warning arrives during initialization. Strict
source and archive checks passed for the current N3 target, 01.00.1500.
