# F4b — OEM Z-Wheel [IN PROGRESS]
## [CONF] zeemu `BrewZWheelOem.h` (09-15)
- OEM service with 4 objects + vtables: config, root_form, mcp, telemetry (+send_count, config_lines).
- `handle_hook(name, cpu)` — dispatches by hook name.
## [CONF] zeebx zwheel diff, already merged (09-15, commits 09-11)
- `d7a73d3` (Kaio): event dispatch + roller surface (`src/machine.rs`).
- `c109a54`: font used by the roller.
- `39de79a`: lower roller unlocked; root causes: (1) Widget vtable stopped at Slot 16 while the roller
  (`tectoy.mod` 0x23860/0x23d0c) calls `Slot17(0x8000, pFont)` → UnimplementedCall aborted assembly;
  fix = Slot17 returns SUCCESS; (2) `tt_dlqueue.db` empty → missing DBINFO table for SQLite.
## [CONF] Z-Wheel IDs + data (LLE `notes/ZWHEEL_SQLITE_SCHEMAS.md`, 09-15)
- App ID 274755, CLSID 0x01070798 ("TECTOY"); VFS `fs:/mif/274755.mif`, `fs:/mod/274755/`, `fs:/~0x01070798/`.
- SQLite 3 (1024B pages): GAMEINFO(game_id,class_id,playcount,dt_*,boxart,flags,size),
  TITLETEXT(game_id,lang_id,titletext), DBINFO(version,subversion) — DBINFO is the table
  missing from the empty `tt_dlqueue.db` in the zeebx fix.
- Language FourCC: pt 0x20207470 (538997872), en 0x20206e65 (538996325), es 0x20207365 (538997605) — lowercase "xx  ", low byte first (corrected 11-26 against tt_game_info).
## [CONF] Firmware 1.1.2 Embedded ConstFile ROMFS & XIP Extensions (12-01, `1.1.2_APPS.bin`)
- All BREW 4.0 / RMUI extensions required by Z-Wheel are XIP-compiled inside `1.1.2_APPS.bin`, indexed by a NULL-terminated 178-entry `ConstFile` directory at VA `0x11424b9c..0x11424e64` (24B descriptors `{path_va, 0, payload_sz, prefix_sz, total_sz, data_va}`):
  - `fs:/mod/forms/forms.mod` (`0x10425ed4`, 0x44f4 B) + `forms.mif` → exports `0x01028e51` (root form) and `0x01028e4x`.
  - `fs:/mod/widgets/widgets.mod` (`0x11339580`, 0x25f44 B) + `widgets.mif` → exports `0x01028e35`, `0x01028e2a`, `0x01028e14` (owner-draw/roller) + 50 widget CLSIDs.
  - `fs:/mod/isql/isql.mod` (`0x10fad3c8`, 0x2eb7c B) + `isql.mif` → native ARM SQLite3 (`0x0102c4e8`).
  - `fs:/mod/btfe/qcsans_ttf.mod` (`0x10bee0e8`, 0x3847c B) + `btfe.mif` → TrueType engine (`0x01035156`), alongside `fs:/shared/fonts/tectoy.ttf` at `0x113a6bc0` (158,908 B).
  - `IVectorModel` (`0x0100104f`) is built into the core `aee` module (`0x105eb6dc` → `0x105c6560` / ctor `0x10d486d8`).
- Every XIP module in `1.1.2_APPS.bin` carries an 8B prefix `[code_va-8]=0x10000`, `[code_va-4]=0x10a7440c` (the firmware's 200-slot `AEEHelperFuncs` table: `memmove=0x107c5c4d`, `memset=0x107c5c55`, `MALLOC=0x10d6f945`, `FREE=0x11155879`, `DBGPRINTF=0x11155861`, `GETUPTIMEMS=0x1130a3ed`).
- `tectoy.mod` has a 0x200-byte `BREW` v1 relocation stub (`+0x00..+0x1ff`) that copies `[mod_base-8,-4]` to `[mod_base+0x1f8,+0x1fc]` before jumping to `code_base = mod_base + 0x200`.
- LLE guard-page parser proofs (`zeebo-lle/tools/cpp/test_zwheel_parsers_lle.cpp`): `QXModelSerialize` (`+0x48658`), `QXAnimation` (`+0x44368`), and `QXTexture` (`+0x4e768`) pass cleanly on factory assets (`stage_top_model.qxm`, `stage_top_anim.qxa`, `stage_roof_light_m.qxt`) and deterministically fault on guard pages (`UC_MEM_WRITE_PROT` at `+0x48918` / adjacent vptr clobber for QXM; `UC_MEM_READ_PROT` heap over-read in `memmove` for truncated QXT).
## [CONF] LLE boot of `tectoy.mod` on ROM-resident classes (12-01, `tools/cpp/test_zwheel_boot_lle.cpp`)
- Full chain runs on real ARM code, no HLE of forms/widgets/isql/ttf: `AEEMod_Load` of the 7 XIP `.mod` -> `PrefsDB_Init` (`mod_code + 0x430B4`) -> `IModule::CreateInstance(0x01070798)` -> `HandleEvent(EVT_APP_START = 0)`, all returning `0`.
- Title loaded at `0x16000000` with the BREW prefix `[mod-8] = 0x10000`, `[mod-4] = 0x10A7440C`; applet `HandleEvent` resolves to `mod_code + 0x0E1C` (`ldr ip,[r0,#0x18]; bx ip`).
- During `AEEApplet_Init` the applet posts **10 x AEEEvent `0x7B0A`** to itself through `IShell::SendEvent` (vtable 21, `wParam = 4`, `dwParam` = pointer to a stack record), so a shell must dispatch them synchronously or the applet never reaches its initial state.
- `PrefsDB_Init` opens `tt_prefs.db` through the real `IFileMgr`/`IFile` and runs SQLite's `cbIntegrityCheck`; it only succeeds when `IFile::Seek` (vtable 7) returns `AEE_SUCCESS`, and when `0x01001002 = HEAP` / `0x01001003 = FILEMGR` are not swapped.
- `IHeap` (`vtbl 0x113E0438`) is `Malloc(this, sz, ppOut)` / `Realloc(this, ptr, sz, ppOut)` returning `AEE_SUCCESS`; the ISQL manager dereferences the written pointer, not the return value.
- Runtime boundary of the harness (still not LLE): `AEEHelperFuncs` malloc/free/realloc/dbgprintf/uptime/GetAppInstance/GetActiveIShell, high-res timer MMIO `0xC5400000`, and OKL4 kernel mutex helpers `0x11166E50/0x11166E98/0x1112FC08` (no-op under cooperative single-thread).
- `IShell::CreateInstance` ordering that boots the title: core (`DISPLAY`/`HEAP`/`FILEMGR`) -> ROM `.mod` modules -> stub only for what no module implements. `ZEEBOMCP` (`0x01006C05` -> ctor `0x11085CB9`), `ICM` (`0x01011810` -> `0x10CA68D1`) and `IConfig` (`0x01001011` -> `0x112F2AA9`) come from the APPS constructor, not from a module; `IConfig` is what makes the applet read `tectoy.cfg` and `uiconfig.xml`.
- Painting is **not** event-driven in this title: after start the applet only calls `IDisplay` clip methods, and sweeping `HandleEvent` over `0x00..0x30` and `0x100..0x130` (with timer pumping) produces zero draw calls. The RMUI paint cycle belongs to the shell (active form -> draw), which the harness does not model yet.
- `0x0102FA3E` (signal factory, used by `isql.mod` mutex plumbing) is **not** exported by any of the 7 ROM modules; it is a shell interface and remains undocumented.
- `forms.mod` paints through `0x104296CC` (Thumb): it creates a draw object with `CreateInstance(0x01028E13)`, applies `SetClipRect`/`GetClipRect` and draws the form's two optional sub-objects. Field map measured: `form+0x1C` = `IShell`, `form+0x68` = `IDisplay`, `form+0x6C` = paint rect, `form+0x80+0x30` and `+0x3C` = optional background objects. The painter only accepts `forms.mod` objects (a `widgets.mod` object fails on `+0x1C`).
- The applet exposes the root form at `pApplet + 0x24`, and that is the exact object `0x01028E51` the painter accepts, so the applet-to-form link is correct.
- Nothing is drawn because the form is empty: the widgets (`0x01028E2A`, `0x0103BD08`, `0x01028E19`, `0x0102FE2C`) are chained to each other through `+0x14`/`+0x18` under the container `0x0102EC17`, but no object points to the root form and the root form points to nothing.
- The missing piece is therefore the RMUI attach (`AddWidget`) that binds that container to the form held at `pApplet + 0x24`.
- The container `0x01028E35` does chain everything (`0x0102EC17`, `0x0102EC57`, `0x01028E19`, `0x01028E3C`, `0x0102FE2C`) through fields from `+0x80` up to `+0x3A4`, so the widget tree itself is built by real ROM code.
- The attach is real and comes from `widgets.mod`: watching writes inside the form object shows flags at `+0x250`, the paint rect at `+0x074..+0x07A` and object pointers written at `+0x28C`, `+0x178`, `+0x1D0` and `+0x284`.
- The widget event dispatcher lives at `widgets.mod 0x1133EB14` and recognises `0x700`, `0x701`, `0x702` plus `0x100`, `0x104`, `0x110`, `0x112`; every other event falls through to `0x1133F3AC`.
- `.bar` containers (Resource Manager) are `magic 0x0011` + registry of 8-byte entries `{type u16, id u16, unk u16, entry_idx u16}` at `+0x20` + an 8-byte index table `{offset u32, size u32}` absolute in the file; bitmap payloads start with a `u16` length then `"image/bmp"`. Validated against the 30 `.bar` files embedded in the 1.1.2 APPS image.
- `LoadResData` is `IShell` vtable 18 and `LoadResString` vtable 17.
- The title asks for `theme.bar` and `fontsize.map`, and neither exists in the 128 MB NAND image nor in the `274755` package: they belong to the moviNAND/eNAND boundary.
- The OEM path is only partly wired: the applet asks for `ZEEBOMCP` (`0x01006C05`) and `ICM` (`0x01011810`) exactly once each, the MCP constructor (`0x11085CB9`) returns a real object, and the ICM constructor (`0x10CA68D0`) also works when called directly (`rc=0`, object returned), yet the applet never writes `pApplet + 0x2C` (ICM) anywhere in the boot.
- The field `pApplet + 0x3580` is filled by a path this harness does not attribute to a single write, and it ends the boot non-NULL.
- OEM events `0x7B0C`, `0x7B0D` and `0x7B10` are forwarded by the applet to the object at `pApplet + 0x2C` through vtable slot 3; with that field null the forward returns 1 and nothing happens.
- The ICM request is made with `ppObj = pApplet + 0x28` (an applet temp slot), and a module that does not implement a class writes NULL into the `ppObj` it was given: `isql.mod 0x10FD4E36`, `icontrols.mod 0x109D5338`, `imenu.mod 0x109DCADE` and `tectoy.mod 0x16001018` all do it. A shell that hands the caller's `ppObj` to every module therefore erases the caller's slot — a harness artifact, not firmware behaviour.
- A faithful shell must give every module probe its own `ppObj` scratch, and that scratch must be per call depth: a module's `CreateInstance` can itself call `CreateInstance`, and a single shared scratch lets the inner call overwrite the outer result. With a per-depth scratch the whole boot becomes identical (41 objects, 1908 `CreateInstance` calls, ICM requested once), so the earlier divergence was a harness defect, not firmware behaviour.
- The root form's vtable (`0x30040D7C` in that boot) holds 20 code slots into `forms.mod` (`0x1042xxxx`) and `widgets.mod` (`0x1134/0x1135`): `0:0x104263A5 1:0x1042927D 2:0x10429261 3:0x104269DF 4:0x10426B21 5:0x10428FF1 6:0x10429295 7:0x10428C79 8:0x104295D5 9:0x10428C3F 21:0x10428C39 23:0x1134E0DD 24:0x1135B1C5 25:0x1135B1A5`.
- The `274755` `.mod` is not compressed: the image in memory differs from the file in 138 bytes, all in the `AEEMod_Load` header, so its code can be read straight from the file.
- `ZEEBOMCP` is a 12-slot object in the APPS image (`0:0x11085C5F 1:0x11085C71 2:0x11085C91 3:0x110860F1 4:0x1108622B 5:0x11086343 6:0x110863FD 7:0x11086467`), and a hook that correctly masks the Thumb bit still sees the applet call none of those methods.
- Driving the MCP by hand shows slot 3 takes `(this, AEEApplet*)`, allocates two `0x80` blocks and reaches `IShell::CreateInstance` through a veneer, but first needs APPS-internal state fetched along `0x11130294` (veneer) → `0x10D469AB` → `0x10D43564` (veneer table) → `0x105D1C48`, which requests a service by CLSID through `[vtable+0x14]` and returns `[object+0x10]`; the object itself comes from `0x107DC0B8` → `0x107A06D0`.
- Emulating `0x107DC0B8` to return a stand-in app context breaks the whole boot (5 events, no root form), so that routine is generic: what is missing is the internal APPS state a real shell sets up, not a single getter.
- The applet asks for the ICM (`0x01011810`) once, into `pApplet + 0x28`, during boot; the APPS constructor `0x10CA68D0` returns `rc=0` with a NULL object at that moment, yet creates the object normally at any later `ppObj` (verified with three different addresses), so the first attempt fails on boot state rather than on arguments.
- Repeating that `CreateInstance` produces a real ICM (`0x30049CE8`), five more boot objects (41 -> 46) and lets `EVT_APP_START` return 0.
- With a real ICM the start event reaches the surface routine at `tectoy.mod+0x65380`: it takes `IDisplay` slot 16 (device bitmap), then bitmap slot 13 with `0x280` x `0x1E0`, and stores **640 / 480 / 1280** at `form+0xB8 / +0xBC / +0xC0` (width, height, RGB565 pitch). No `DrawText`/`DrawRect` is issued yet.
- That path also opens `tt_dlqueue.db`, which ships in no package because the device creates it on first run.
- The surface descriptor copies its pixel pointer from `[bitmap + 0x08]` (`tectoy.mod + 0x65408`), so a real RGB565 buffer handed out there is addressable by the applet — yet a full boot plus event battery leaves **zero** pixels written.
- `IDisplay` call histogram for the whole run is slots `0:4 1:3 16:1 18:3 19:3`: `DrawText`, `DrawRect`, `Blt` and `Update` are never called, so the applet never enters its paint path.
- The drawing surface is embedded in the applet at `pApplet + 0x2060`: the constructor `tectoy.mod + 0x652FC` is called once from `+0x6C7B8` with `(pApplet + 0x2060, [pApplet + 0x20] = IShell, [pApplet + 0x24] = RootForm, [pApplet + 0x14] = IDisplay)`, so the pixel pointer at `+0xA8` and the geometry at `+0xB8/+0xBC/+0xC0` belong to that surface, not to the form.
- A read watch on `pApplet + 0x2100`..`pApplet + 0x2130` sees **no** access during `EVT_APP_START` and the whole event battery: the surface is built and then abandoned.
- The title's whole shell contract is `CreateInstance` plus two other methods (`IShell` slot histogram `0:74 1:15 2:6453 21:14 42:28`): no timer, no event registration and no paint notification.
- The start event is a chain of initialisation steps that each abort it on the first error and log through an `IEnv`-style debug printf at `[obj + 0x9C]`; the first failure was `DLQUEUE_Init: Could not open database` in `DLQueueDB.c`.
- The download-queue database ships in no package, and the title's SQLite layer opens it with file mode 2 and its journal with mode 4, so the file manager must create a missing file for those modes or the whole start event stops there.
- Once the database opens, the start event runs far deeper: 58 objects instead of 41, three more shell slots in use (19, 41, 44) and three new class requests (`0x01006C02`, `0x01035156`, `0x0106C411`).
- The firmware keeps a class registry in the APPS image starting at `0x10C3A018`, made of 16-byte records `{clsid, flags, 0, constructor}`; it holds the constructors for classes that no module implements, such as the ICM, the OEM control class and the title's "system control" class `0x01006C02` (constructor `0x10E9F93F`).
- Three classes the title requests have no module: the system control above, a TrueType typeface class `0x01035156` and a USB HID interface class `0x0106C411`; failing to create the system control aborts the start event.
- Creating the system control makes the title schedule timers for the first time (about 400 `SetTimer` calls), while the start event still ends at `Couldn't create animation video form`.
- The start event aborts at the first failing step, so for a long time it returned 0; its last blockers were the opening animation form's two assets: `IShell` slot 19 must return an image object for `opening_low.gif` (the file is in the package), and the media class `0x0100550D` used for `sounds_loading.wav` must be constructible.
- Media classes live in a second registry region at `0x113CD9F8` with the same record layout as the system one (`{clsid, flags, X, constructor}`), e.g. `0x0100550D` constructed by `0x11072EB9`.
- With those satisfied `HandleEvent(EVT_APP_START)` returns TRUE (1) for the first time, the shell log then repeats `LCT_GetSystemMode` and the title sets about 300 timers, yet still no `IDisplay` drawing call is made.
- Correction: an earlier measurement said the applet never calls the root form; the hook compared vtable pointers (Thumb bit set) with program counters (bit clear) and could never match.
- With the hook fixed, the applet calls the root form 58 times (vtable slots 1, 3, 6, 7, 21, 23, 24, 27, 28, 29), mostly slot 3 as an event handler with form events such as `0x800`, `0x801`, `0x5000` and `0x507B`.
- The opening animation form waits for the image object to report decode completion through its notify method (slot 10); without that the one-second poll gives up after 30 tries.
- When the animation reaches its last frame the form calls `IShell` slot 36, which schedules an `AEECallback` (notify function at `+0x10`, data at `+0x14`) for the next event-loop turn; that callback calls root-form slot 6.
- The start-up sound class `0x0100550D` depends on the audio path and fails inside its own media-data call; the audio path is hardware that this work does not emulate.
- After the animation, root-form slot 6 asks the shell for two firmware classes (`0x01006C01` and `0x01011811`); both constructors return success with a NULL object, and repeating the call does not change that.
- Correction: the loop inside the `0x01011811` constructor was not a wait for another task; it came from treating the middle of the kernel lock routine (`0x1112FBD8`) as a function entry, and from the lock tables at `0x1145B520` and `0x1145B524` and a diagnostic event ring being NULL because the operating-system boot that allocates them is not run.
- With those provided, the same constructors end in the firmware's own fatal-error path (a semihosting exit call with reason `0x20026`); its message is `Arithmetic exception: Divide By Zero`.
- The divisor is the tick rate used by the tick-to-millisecond conversion, a word that the operating-system time initialisation sets to 32768 (the sleep clock) before anything else runs.
- After that the constructors still return no object and spin in a firmware routine that walks a linked list of nested call contexts; the list keeps growing, so the cause is a firmware recursion that is not explained yet.
- The two firmware classes above need the whole operating system running, so the test answers them as unsupported; the title must cope with their absence.
- The widget and form code pushes pointers on a stack kept in the task context (`[tls + 4] + 0x6C`), initialised by the operating-system boot; with it NULL the callback scheduled after the animation wrote to address 4.
- Resource paths of the form `~0x<classid>/file` mean the module directory of that class.
- With those fixed the applet drives the root form about 300 times, but nothing is drawn yet.
- A previous run reported a non-empty framebuffer; that was the emulated stack overwriting the framebuffer region, not drawing, and no pixel has been painted so far.
- `IShell` slot 21 is used only by a helper that sends the applet's own class the private event `0x7B0A` with `wParam = 4` and a result pointer in `dwParam`; the handler returns 1 and stores an interface pointer there, while `wParam = 1` returns the module name text.
- `IShell` slot 42 is called only from the SQLite wrapper module during database setup, so neither slot is a paint notification.
- Driving the real ICM object by hand returns `0x0E`/`0x14` on most slots and elects nothing; forcing it into `pApplet + 0x2C` makes OEM events `0x7B00..0x7B16` return 0 instead of 1 but still draws nothing and leaves `pApplet + 0x3580` at zero.
- The applet creates the root form, stores it at `pApplet + 0x24` and then calls **zero** of its vtable methods — during boot and across a 0x00..0x130 event battery. `RootForm` slot 3 is only a thunk that tail-calls the callback stored at `form + 0xC` with `form + 0x10`, without passing the event along.
- Calling those slots with `(form, 0x700)` or `(form, IDisplay)` draws nothing: slots 6 (`0x10429295`) and 8 (`0x104295D5`) reject the parameters with `0x0E`, while slots 4 and 9 return pointers. The paint path stays `0x104296CC`, outside the vtable.
- `IShell::CreateInstance` must write NULL into `*ppObj` before dispatching: leaving a stale pointer there makes the applet call a vtable slot with the wrong signature.
- `0x0102FA3E` is the class the applet asks the shell for most (1839 requests across 22 distinct CLSIDs) and it is still served by a stub.
- The applet forwards events to the object stored at `pApplet + 0x3580` (its vtable slot 6).
- Earlier notes said that field stays NULL after boot; that was wrong, because it holds a heap object of class `0x01006C02` once the boot finishes.
- `IDisplay` in the firmware uses `vtable index = SDK slot + 2`: `DrawText`=5, `DrawRect`=6, `BitBlt`=7, `Update`=8, `GetDeviceBitmap`=17, `SetClipRect`=19, `GetClipRect`=20, `Clone`=21; the shell owns the clip rect and the frame counter.
- Mutational controls prove the two ABI facts: `SWAP_HEAP_FILEMGR` and `SEEK_RETURNS_OFFSET` both break `prefsdb`, and `NO_XIP_DELEGATION` breaks `applet-create` (mocked ROM classes cannot boot the title).

## [CONF] First rendered screen: the Z-Pad instructions page (12-01, LLE boot harness)
- With a framebuffer sink wired, the Z-Wheel boot paints its Z-Pad instructions page from real ARM code.
- The page is a 640x480 screen with a light grey background and the title `Z-Pad` at the top.
- A 576x313 dark panel sits at (32,100), and a 282x269 photo of the Dragon controller sits inside it at (42,110).
- The long instruction text is a widget at x=330 that starts right after the photo (42+282=324).
- The images are PNG resources of type 6 in the `.brf` files, selected by resource id through a `LoadResImage(file, id)` call.
- Inside a `.brf` type 6 resource, a 16-bit size that counts its own two bytes precedes the MIME string `image/png`, then the PNG data.
- A text widget draws the whole paragraph once per visual line, shifted left by the line start, and relies on the rectangle argument of `DrawText` to hide the rest.
- That rectangle is the fourth stack argument of `IDisplay::DrawText` and carries the exact width of each wrapped line.
- Fitting a greedy word wrap of `tectoy.ttf` to those widths gives a body size of about 21 px with a column of about 233 px.
- That size is an estimate, because `fontsize.map` does not exist in the dumps.
- The image widgets keep a size cache filled by `IImage` slot 12 with a 12-byte buffer, and an unfilled cache leaves the text clip empty.
- When `IImage::GetInfo` returns zero sizes, the title lays its text out with a negative x, because it centres the text on half the width of the sibling image.

## [CONF] The Z-Pad page is the idle screen, and navigation comes from events (12-01, LLE boot harness)
- After the opening animation only two timers remain pending: a 6000 ms one that ends the welcome screen and a 120000 ms one owned by the applet.
- Without input the welcome screen stays up until that 120 s timer fires, and then the Z-Pad instructions page appears.
- A harness that re-fires every timer on every round reaches the Z-Pad page at once, which hides this timing.
- A virtual clock that fires the nearest timer at its due time, once, reproduces the real ordering.
- Arrow keys, SELECT and the key `0xE064` are not handled by the applet and change nothing on screen.
- Controller button 1 is `AVK_GP_1` (`0xE063` by the firmware key table), and the form toolkit consumes it without any change in the applet.
- The Z-Pad form key handler is two instructions that return "handled" for every key, so it cannot scroll the text.
- The CLR key is consumed by the applet, but it only stops the applet from re-arming its timers.
- OEM events `0x7B03` and `0x7B04` make the applet show a message screen built from a string resource id (`0x5EE` and `0x5ED`).
- String `0x5ED` reads "Please reconnect Z-Pad." and string `0x5EE` reads "Z-Pad connected, press '1' button to continue."
- So `0x7B04` means the controller was disconnected and `0x7B03` means it was connected, and these are system events tied to the controller and not key presses.
- `0x7B02` only changes applet state flags and draws nothing.

## [CONF] How the Z-Wheel opens the controller (12-02, read from the app code and exercised in the LLE boot harness)
- The app creates an HID object (class `0x0106C411`) and a callback registry object (class `0x01041207`).
- It hands the registry a callback named `DeviceConnectCB` and passes the resulting signal id to slot 6 of the HID object.
- It also registers two event types, `0x0106C3FD` and `0x0106C3FC`, through slot 7 of the HID object.
- When the signal fires, the callback loops on slot 5 ("next event") and reads each event with slot 4.
- To open a device it calls slot 3 of the HID object, which returns a device object.
- It then creates a second signal for that device and binds it with slot 14 of the device object.
- It reads a 12-byte info block with slot 4, where a 16-bit product id sits at offset 4 and a 16-bit vendor id at offset 6.
- The app accepts three pairs: vendor `0x0583` with product `0xA009`, vendor `0x0E8F` with product `3`, and vendor `0x1A5C` with product `0x3033`.
- The device signal reads a report with slot 10 of the device object and turns two analog axes into arrow keys.
- The arrow key codes are `0x10` and `0x11` for vertical and `0x12` and `0x13` for horizontal.
- The `0x7B03` and `0x7B04` events are not sent by the app; a device monitor in the OEM firmware module sends them when its device list gains or loses an entry.

## [CONF] How the device monitor and the analog stick reach the app (12-02, LLE boot harness)
- The OEM firmware module registers its device monitor the same way the app registers its own callback.
- It creates a callback registry object, makes a signal whose callback is the monitor, and hands the signal id to slot 6 of the HID object.
- The monitor lists devices through slot 7 of the HID object in two calls.
- The first call has no buffer and returns the device count, and the second call fills a buffer with one 32-bit id per device.
- The monitor keeps the previous count and list and compares them each time the signal fires.
- A new id makes it send `0x7B03` to the active application through slot 21 of the shell object, and a missing id makes it send `0x7B04`.
- With an unchanged list it sends nothing.
- The OEM module reads its helper-function table from the word just before its entry function, and about sixty call sites use an entry address with the Thumb bit set, which needs an aligned read to give the real table.
- The analog stick reaches the app through the device signal and not through the key path.
- The device descriptors in slots 11 and 12 give the minimum and maximum of each axis, and the report carries X in word 1 and Y in word 2.
- X at the minimum gives `0xE033`, X at the maximum gives `0xE034`, Y at the minimum gives `0xE031`, and Y at the maximum gives `0xE032`.
- The digital buttons are not read from the report, so they must reach the app as ordinary key events.
- The "controller connected" dialog opened by `0x7B03` has not closed on any key tried or on a virtual timer.
- A later device-list change replaces it, because the app destroys the old dialog and opens a new message.
- A list that gains an entry gives `0x7B03` and the message `0x5EE`, and a list that loses an entry gives `0x7B04` and the message `0x5ED`.

## [CONF] The 3D stage: how the Z-Wheel draws its carousel (12-04, LLE boot harness)
- The Z-Wheel app builds its carousel stage with an owner-draw widget, and the widget holds a small block of callbacks.
- The block has the draw function, the destroy function, the stage state, and the width and height of the widget.
- The stage reads its size through slot 4 of the shell object as two 16-bit values, width then height, at the start of the output buffer.
- If that size is zero, the frustum comes out empty and the stage never invalidates itself, so nothing is drawn.
- With 640 by 330 the frustum is symmetric, with left and right at 0.5627, bottom and top at 0.29, near at 1.1 and far at 1000.
- The stage then redraws on every timer tick, with eight array draws and sixty-four indexed draws per frame.
- The app gets its GL object through the legacy ABI: a table of 80 slots with no `this` argument, where the first argument of each call sits in the first register.
- The order is the alphabetical list of the fixed-point OpenGL ES 1.0 functions, and the slot is three plus the index in that list.
- Slot 37 is `glGetError`, slot 39 is `glGetString`, slot 74 is `glTexImage2D` and slot 75 is `glTexParameterx`.
- The EGL object has slot 4 for `eglGetDisplay`, slot 7 for `eglQueryString` and slot 8 for `eglGetProcAddress`.
- The app calls `glGetString` with the extensions name and searches the answer, so the string must exist in guest memory.
- The textures come as ATC blocks (`0x8C92` for RGB and `0x8C93` for explicit alpha) or as plain RGB and RGBA mipmaps.
- The slide banners are 64 by 64 ATC textures of 2048 bytes each.
- The roller loads its images as bitmaps: it asks the loaded image for its size, creates a compatible bitmap, copies the image into it, and reads the DIB fields for width, height, pitch and data.
- The roller needs three layers, and the third is skipped when the image-size query of the first image answers zero.

## [CONF] The carousel ring and its auto-rotation (12-04, LLE boot harness)
- The stage draws five slides per frame, one after another.
- Each slide gets a translation of about 0, 9.2 and -2.14 units, then a rotation around the vertical axis.
- At rest the five slides sit on a ring at 360, 330, 300, 30 and 60 degrees, so neighbours are 30 degrees apart.
- The module configuration file has a `stage_autorotate_secs` key, and the shipped value is 24 seconds.
- After that time the ring turns by 3 degrees per frame, and the animation settles after about 42 frames.
- The ring then rests again until the next period, so a single timer drives each step.
- A simulation that stops after a few seconds of device time never shows this motion.

## Pending
- Who calls Z-Wheel at boot (AppMgr gate?); parked-fork confrontation.
- Which system component sends `0x7B02`..`0x7B04` on a real device, and what `0x7B02` does besides setting state flags.
- Which event closes the "controller connected" dialog (the message asks for button 1), and whether it comes from the key path or from a command event.
