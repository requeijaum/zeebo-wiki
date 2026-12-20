# Open Questions

Each item states what is unknown and what evidence would close it.
Nothing here should be presented as settled behaviour.

## Container formats

Closed 2026-09-15:

- The BAR header offset 8 is the registry start.
- The fields at 0..28 are now confirmed (magic 0x0011, version fields, registry, index, data and end offsets).
- The same header serves the MIF.
- The full MIF layout is settled: same container as the BAR, records of 8 bytes.
- String payloads carry 0x03 or UTF-16 BOM markers.
- Resource IDs 6/7/8 are company, copyright and version.
- A trailing footer may follow the last record.
- Basis: 62 shipped MIF files parsed, offsets cross-checked against payload signatures.
- Container survey of the 62-title library, by magic.
- PAKZ opens with PACK and holds LZMA_ALONE payloads.
- ZTEX is the .tex image, QX covers .qxt/.qxa/.qxm.
- FNZ marks a font, NAMCO 3D covers .n3d/.nsk.
- BIGF and BIG4 open .big and .viv.
- JDLZ opens .lzc, SHPM opens .msh, IANN opens .rwh.
- SWERVE and SWVARC open .m3g and .sar.
- The BIGF/BIG4/JDLZ/SHPM set appears only in the resource set of a single title.
- PAKZ is exclusive to the first-party engine family.

Still open:

| Question | Evidence that would close it |
|---|---|
| Where exactly the icon and launch parameters live for the store list | a title whose MIF resource directory is walked by the shell, with the walk traced |
| Are there further container types in unreleased or homebrew builds | any build outside the 62-title library with a new magic |
| Does any shipped title actually read the MIF directory instead of the runtime registry for its class ID | a title whose load path is traced back to a MIF payload |

## Runtime

| Question | Evidence that would close it |
|---|---|
| Which interface is the third pointer in the ambient application context? | a title that calls through it with a recognisable method sequence |
| May the runtime run a due timer while an applet callback is executing? | a title whose progress depends on the answer, plus a control run with the opposite policy |
| How does a module that mixes ARM and Thumb behave under a JIT? | a title whose entry path crosses instruction sets, traced at the transition |
| What is the exact applet teardown order on forced exit? | a title that allocates in start and frees in stop, with the calls logged |

The timer policy question is the one that most often decides whether a title reaches gameplay or stalls at its first frame.

## Video

| Question | Evidence that would close it |
|---|---|
| What promotes an object from the legacy to the ES 1.1 IGL ABI? | an observed class ID or interface ID plus a live vtable, on a title that uses ES 1.1 |
| Which extension entry points does GetProcAddress return? | the returned addresses read from guest memory on a real title, then validated |
| What does the surface manipulation interface do at slot 4? | a live object reached through QueryInterface, with the call traced |
| Which fragment states are load-bearing for real titles? | per-title runs that enumerate the states each title sets |

The extension question matters because assuming a fixed extension set produces subtle rendering differences rather than obvious failures.

## Audio

| Question | Evidence that would close it |
|---|---|
| Which decoder each title requires | a title run with media creation instrumented, showing the class ID it requests and the samplerate it sets |
| The exact completion notification order | a title traced from play to callback, with the callback parameters recorded |
| How simultaneous channels are expected to be mixed | a title that plays music and effects at once, with both captured and compared against a reference recording |
| Whether the sound bank ships with titles or with the firmware | a survey of installed applications listing which ones carry a bank and which rely on a shared one |
| What happens when a title requests a class the runtime refuses | a title run with creation forced to fail, checking whether it degrades or stalls |

The decoder question is the practical one.
A runtime can be correct in every observable way and still be judged broken because the music does not play.

## Storage

| Question | Evidence that would close it |
|---|---|
| Where exactly is the boundary between firmware boot needs and title execution needs? | a title run against a minimal VFS-only backend, with the failure modes recorded |
| How is the journal recovered after an unclean shutdown? | a dump with an open journal, plus the recovery path traced to completion |
| Which paths are writable, and by whom? | a title that writes outside its private directory, checking the error it receives |
| What does the shell do when free space is reported as zero? | a title run with the free-space query returning zero, watching whether it degrades or refuses to start |
| Are there paths that only the OEM application can read? | a direct read attempt against each documented prefix, from title context |

Keeping that boundary explicit prevents the most expensive kind of scope creep: building a full storage stack for titles that only need a directory tree.

## Security

The model is a key file pair, a port assignment and a factory copy tool, and each step carries an unknown that decides whether it can be chained.
These entries come from the three exploitation pages, with the artefact that would settle each one.

| Question | Evidence that would close it |
|---|---|
| Which service id is the debug service | a service name table, or a traced call with the port observable |
| Does a port assignment persist across a reboot | the same console observed before and after a power cycle |
| Is the AT parser reachable before the port is up | a port that answers a bare AT request during boot |
| Does the auto-copy chain run before the port is up | a card holding only the marker file, with an observed copy or menu |
| Is the boot applet value honoured on every firmware | one byte flipped on a console, with the resulting boot recorded |
| Does the animation corruption reach control flow on real hardware | a controlled fault under a debugger, with the faulting address known |
| Does the pair check reject any pair the firmware itself uses | a pair that fails the mask, traced to its rejection path |
| Does the release enable the SIM toolkit path | a card menu shown on screen, with the terminal profile recorded from the exchange |
| Which pending-command mechanism the terminal uses | the APDU sequence that follows a pending status byte |
| Does card initialisation need a network-derived step | the card-init sequence recorded up to the first proactive command |
| Is the USB port wired as a host | a keyboard enumerating, with its descriptor read by the console |
| Is the USB host stack enabled in this release | a descriptor request arriving from the console when a device is attached |
| Does the SoC identify as MSM7500 or MSM7201A | a chip-identification register read, or the same dump from a second unit and firmware |
| Does a mirrored-repeat render with `GL_LINEAR` on a rectangular texture complete | the same draw run with a log before each call, on a unit that did not trip the watchdog |
| Is the stencil plane available when requested in the EGL configuration | a configuration request with 4 stencil bits and the resulting plane size read back |
| Is the ES 1.1 interface ever non-NULL | the interface query repeated on another firmware release |

The pair check is the cheapest of these to settle, because the mask is read at a single site and its failure path is a documented assertion rather than a silent return.

## TV output

The standard and the frame size are chosen at boot by a one-digit file, and the TV output page records the value table and the code that reads it.
The entries here are the points that the static reading cannot settle.

| Question | Evidence that would close it |
|---|---|
| Does a console booted with digit 2 or 4 produce a 50 Hz raster on composite | a unit booted with each value, with the frame period measured on the output |
| What the four four-byte values after the digit hold | a recorded file plus the code that consumes the stack buffer |
| Does anything besides the utility write the file | a write trace across a boot with and without the utility |
| Is the S-video output routed on the board | a pin measurement on a unit, or a board photograph |
| Whether a hand-built 262-line table locks the sync generator and the MDP | the timing registers and the two unknowns on the TV output page | write the table into the encoder after boot and measure the frame on a capture device |

The digit is the cheapest of these to test, because the file is small and the console reads it before the splash is drawn.

## Project openings

The pages above describe what is known, and each of them also leaves a door that a project can push instead of a question.
The entries below are openings, not findings: each names the evidence it grows from and the first step that would show whether the door moves.
None of them should be read as a claim that the hardware supports the result.

| Opening | Grounding | First step |
|---|---|---|
| Host-side data over USB: expose `USB MDM` (4) or `USB NET WWAN` (12) in a composition and let a host act as the network peer | device ids in the port map, composition strings, the `QCDM` gateway string | enumerate the composition ids in NV and capture descriptors |
| Bluetooth front end: launch the Bluetooth modules the image names | `/mod/btfe/btfe.mod`, `btilmain.mif`, `btilsec.mif`, `btapp.mif` strings, and `BT Params` and `BT_RM_DEV_DB` in the filesystem | locate the module files and launch them |
| Bluetooth audio and input: A2DP speaker and HID pad host | A2DP and audio gateway strings, radio power messages | reach the pairing screen, then try a headset |
| Z-Net reborn: serve the online endpoints locally | endpoints listed in the online page and the SMD bridge in the emulator | mock one title and compare the exchange |
| QCDM toolbox: read and write modem NV, band, RAT, APN and network list | the diagnosis path and the `QCDMG: fail to open DS port` string | send a QCDM request and parse the reply |
| Card reader: expose the card as USB mass storage | `USB MMC` device id 5 in the port map | build a composition and check the descriptors |
| Boot dash: replace the boot applet with a homebrew launcher | boot applet field in the factory text configuration and the copy tool for modules | flip the boot value, record the result and restore it |
| Debug applets already shipped: `aeedebugapp.mif`, `aeedebugset.mif`, `isql.mif`, `glesunittest.mif` | module name lists in the applications image | find the files and launch them |
| Retro console: an emulator as a module using the 3D and audio interfaces | the graphics and audio pages | one GLES triangle with measured frame time and input latency |
| Jukebox: play MP3 and AAC from the card | decoder name counts in the applications image | list the media classes the shell accepts, then play a file |
| Filesystem archaeology: recover deleted files and look for an older firmware | the filesystem dump and its duplicated records | walk the free clusters and carve directory entries |
| GPS: a standalone position fix | `GPS` entry in the capability table, `CGPS` strings in both images and the `GPSNMEA` channel | reach the location interface from an applet and read a fix |
| GPS time: restore the clock from a fix instead of the network | the same channels and the clock registers on the hardware page | compare the clock before and after a fix |
| MIDI sequencer: play or synthesise MIDI on the wheel interface | `MIDI` strings in the applications image | identify the MIDI class and whether a bank ships |
| Camera audit: find what backs the camera classes | camera and camcorder strings in the applications image, none in the modem image | follow the strings to the class and check for a backend |
| Class crawler: enumerate every class the shell accepts | the extension class id range in the SDK | a loop over class ids with the instance outcome recorded |
| Container fuzzer: fuzz the module parser | the container layout and the copy tool path | run malformed records under the emulator with crash triage |
| Board probes: locate UART and JTAG pads | the diagnosis port discussion on the security page | find the pads and capture the boot log |
| Static recompilation: translate the applications image to host code | the calling convention and syscall pages, and the emulator | translate one small module and compare behaviour |
| Linux port: boot a kernel on the same baseband family | the platform identity on the hardware page | read whether the boot chain verifies the image |
| Tile injection: add a homebrew tile to the stock carousel | the carousel page and the factory boot configuration | reuse a stock tile record with a new target |
| Graphics benchmark: a published GLES 1.1 measurement suite | the graphics pages and the shipped GLES test module | record frame and fill numbers per scenario |
| Input expansion: accept other HID pads | the HID host test application in the applications image | attach a generic pad and read the descriptor |
| TV standard switch: write `tvenc_status.dat` with values 1, 2 or 4 | the mode table and the size rule on the TV output page | record the composite output with each digit |
| 240-line experiment: write a 262-line timing table into the TV encoder | the programmable counters on the TV output page | write the table after boot and measure with a capture device |

A reader who wants the cheapest useful result should start with the class crawler, which needs no new firmware and answers several of the rows above at once.
The rows that need a soldering iron are the board probes, and the rows that need a licence are the radio cells described on the cellular page.

## Method

Two habits keep this list useful rather than decorative:

- Every unknown gets a named artefact that would close it.
  An entry without one is a wish, not a question.
- Every claim elsewhere in this reference is either a public SDK fact, a measurement from a real binary or dump, or is labelled as unconfirmed.
  When a claim is refuted, it moves here as a resolved item with the refutation recorded, so the same wrong answer is not rediscovered.
