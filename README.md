# r6m2-fw-port — research snapshot

WIP reverse-engineering notes and platform-layer skeleton for porting **Magic Lantern (ML)**
to the **Canon EOS R6 Mark II, firmware 1.6.0**.

> ## ⚠️ This is NOT a working port.
> Nothing here has been booted on a camera. `autoexec.bin` built from this tree is **not**
> a valid firmware for the R6 II: most addresses are still the original EOS R6 1.9.0 ones.
> **Do not put it on a camera.**
> Using ML on an unsupported firmware can brick/hang the camera; any experimentation is
> at your own risk.

## What this snapshot is

We started from the EOS R6 (1.9.0) port by **simoneluconi/magiclantern-eosr**.
That repository turned out to be a partial dump (146 `src/` files; `property.h`, `log.c` etc.
missing), so the **cenat/magiclantern-eosr** fork — a more complete, older snapshot (263 src
files, builds) — was used as the base instead:

* base source: https://github.com/cenat/magiclantern-eosr (mirror of the same project)
* original: https://github.com/simoneluconi/magiclantern-eosr
* upstream base: https://github.com/reticulatedpines/magiclantern_simplified

This repository contains the *delta*: docs, mapping data, analysis tools and the
`platform/R62.160/` layer built from cenat's `platform/R6.190/`.

## What was done (2026-12-18)

* `platform/R62.160/` created from `platform/R6.190`:
  * Makefile: `FW_VERSION = 160`, `FIRMWARE_ID = 0x80000481`, `RESTARTSTART = 0x191F70`
  * `stubs.S`: 127 entries → **101 point at R62.160 addresses** (some of them are
    candidates with weaker evidence), **26 still hold R6 1.9.0 addresses**
    (2 of those 26 are trivially correct: `firmware_entry = MAIN_FIRMWARE_ADDR`,
    `LCD_Palette = 0`).
  * `consts.h`: only ~5 lines differ from R6.190 — the vast majority of addresses
    are still the R6 1.9.0 values. **Not ported.**
  * `mmu_patches.h` (boot patch tables): still R6.190 addresses. **Not ported.**
  * `internals.h` CONFIG flags: not verified.
* `docs/` — porting map, progress summary, mapping CSVs, older research docs.
* `PORTING-NOTES-R62.md` — the full working log (evidence, confidence, corrections).
* `tools/` — Python analysis scripts used on the decoded firmware.

### Edits outside `platform/R62.160`

To make the cenat tree compile for `CONFIG_R6_160`, two edits in the shared source are needed:

* `src/property.h`: the three `#ifdef CONFIG_R6_190` / `#elif defined(CONFIG_R6_190)` guards
  extended with `|| defined(CONFIG_R6_160)` (so `PROP_TEMP_*`, `HEAT_REMAIN_NO_LIMIT`,
  `PROP_MOVIE_REMAIN_TIME` are defined).
* `src/fw-signature.h`: added
  `#define SIG_R6_160 0x829A29EC` (firmware signature, computed from the decoded v160).

### Build environment that worked

* MSYS2 (`bash`, `make` 4.4.1) + `arm-none-eabi-gcc` (xPack 15.2.1).
* The build needs host `python3` (for `git_summary.py`) and a replacement for
  `build_tools/xor_chk` (host gcc was unavailable in our environment): a Python
  implementation was dropped into `build/xor_chk`.
* The core build (`autoexec.bin`, 279808 B) succeeds; only the `modules/raw_video/mlv_lite`
  module step fails (its `readme2modulestrings.py` python call), which is non-fatal for core.
* Because the `#if CONFIG_FW_VERSION == 190` guard in `include/platform/mmu_patches.h`
  excludes 160, `mmu_patches.h` may need an explicit `|| CONFIG_FW_VERSION == 160`
  (the patch addresses inside are still R6.190 values → broken).

## Key findings worth keeping

* Task table: `[0x4448] = 0x2A4AE8`, `[0x4488] = 199`, stride `0x5C` (struct task V2_SMP),
  entry +0x0C, name ptr +0x24. Walking it gave `GuiMainTask` (idx 120, entry 0xE04695DB)
  → **gui_main_task = 0xE04695DA**.
* Eventproc registration table at 0xE0110F34: name → function pointers
  (`SleepTask` → 0xE07BEE6F → **msleep = 0xE07BEE6E**, `CreateTask` → _task_create,
  `TakeSemaphore`, `GiveSemaphore` → **give_semaphore = 0xE07C44CE**).
  This also revealed that our earlier "used" semaphore values were wrong
  (create_named_semaphore is 0xE07C4320, give 0xE07C44CE, take 0xE07C4444);
  they were corrected in `stubs.S` and docs.
* `winsys_sem = 0x19950`, `winsys_state = 0x1997C` (literal 0xE07951A8 in WINSYS_LockRefresh),
  `task_dispatch_hook = 0x44C4`, `gui_main_struct = 0x4ED8` (message queue at +0x38,
  note R6 ML uses +0x1C for msg_queue_eosr — needs a config/struct change).
* `tools/string_xref.py` — resolves `adr`/`add-pc`/literal references to strings
  (capstone prints the ADR immediate, not the target address).

## Where to continue

Remaining unmapped stub entries (26 listed in `docs/r6m2-remaining-stubs.md` and notes):
`current_interrupt`, `_FIO_CreateDirectory`, `FIO_Flush`, `call`, `SetHPTimerAfterNow`,
`SetHPTimerNextTick`, `_request_RPC`, `clear_RPC_request`, `gui_task_list`, `GetNextMemoryChunk`,
`AddMemoryChunk`, `sd_device`, `_prop_cleanup`, `CC_SW2_CBR`, `_rgb_vram_info`,
`SE_BeepStart/Stop/PlayPWMWait`, `DISP_LayerOnPanel/OffPanel/OnLine/OffLine`, `_pXCM`,
`LiveViewApp_dialog`.

The real blocker is `consts.h` plus `mmu_patches.h` and `internals.h` — see
`PORTING-NOTES-R62.md` for the full evidence trail.

## Files

* `PORTING-NOTES-R62.md` — detailed log + evidence + confidence
* `docs/r6m2-stub-mapping.csv`, `docs/r6m2-stub-mapping-shape.csv`,
  `docs/r6m2-stub-mapping-block.csv`, `docs/r6m2-dataptr-mapping.csv` — mapping tables
* `docs/r6m2-progress-2026-12-18.md` — progress snapshot
* `docs/r6m2-remaining-stubs.md` — remaining list
* `platform/R62.160/` — the platform layer (WIP)
* `tools/` — analysis scripts (decode/extract/matching)
