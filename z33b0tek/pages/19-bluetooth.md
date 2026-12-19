# Bluetooth on the Zeebo

The MSM7201A carries a Bluetooth 2.0+EDR radio on the die, and the 1.1.2 applications image carries a complete Bluetooth stack for it.
This page records what is compiled in, what is wired to what, and how much of it the console ever turns on.

## The stack is complete inside the 1.1.2 image

The services tree names its own sources, one file per layer, and every one of them is present in the applications image.
The lower layers are `btdc.c` at `0x1019C2D8`, `bthcdrv.c` at `0x1019D53C`, `btsoc.c`, `btqsoc.c` at `0x1092B5BC`, `btl2.c`, `btsd.c`, `btsddb.c` and `btsdev.c`.
The profile framework sits beside them as `btpf*.c`: A2DP, AVDTP, AVRCP, GOEP, OPP, FTP, PBAP, BPP, BIP, SAP, SML and CTP.
A BT integration layer of its own (BTIL dispatcher, port manager, port serial, IPC, memory and packet managers) is present as well, with sources named in the image.
The OEM side adds static extensions: `OEMBTExtA2DP.c`, `OEMBTExtAVRCP.c`, `OEMBTExtSPP.c`, `OEMBTExtPBAP.c`, `AEEBTExt.c` and `AEEOBEX.c` under `apps\staticextensions\oem\src`.
The SDK Bluetooth sample (the `apps\bluetooth\BTApp*.c` sources) is linked in too, which is what a development build looks like rather than a stripped product build.
Evidence: source path strings and their neighbours in the 1.1.2 applications image.

## The radio path is defined, and it is not a plain UART

The SoC driver speaks the HCI transport and manages the power of the Bluetooth block itself.
Its log strings name the bring-up in order.
Power-up logs `BT QSOC Powerup: Calling PMIC - to turn on.` and init logs `BT QSOC init: Sending get Firmware version cmd.`.
The reset event is `BT QSOC: Rx HCI_RESET event` followed by `BTS init comlete`.
The driver also knows when to give up: `BT QSOC: unsupported BTS version, shutting down SoC.` and `BT QSOC: bt_qsoc_hc_drv_send_cmd failed: No free DSM memory.`.
Block versions are named in the image as `Release 3.03.0` through `Release 3.03.4`, and a separate sleep helper is logged by `btqsocsleep.c`.
The driver control layer opens the transport per port: `BT DC: Opening SOC SIO SPID %x` at `0x104F19F1`, `BT DC: SIO Open SPID %x failed.`, and `BT DC: Entering HCI Mode`.
Power and coexistence are handled at the same level: `BT DC: Control pm_vreg - to power off SoC` at `0x104F1744` and `BT DC: CB reg with WLAN done.` for channel avoidance.
The local address is read from NV, and the read can fail: `BT: Unable to read MY_BD_ADDR from NV` at `0x104F11B7`.
Evidence: driver log strings at the addresses given, in the 1.1.2 applications image.

## The class is registered, and only the BT layer creates it

The Bluetooth class is `AEECLSID_BT`, value `0x0103d8e8`, defined by the SDK in `AEEBT.bid`.
The same value appears in a class record at `0x1085FB38` labelled `BTIL Bluetooth Port`, next to the serial class and the interface list.
The same block holds `AEECLSID_SERIAL` at `0x1085FB24` and `AEEIID_BT_SPP_SERVER` (`0x01041694`) at `0x1085FB50`.
The ids `AEECLSID_BTILFUNCS` (`0x0101e14c`) and `AEECLSID_BTILPORT` (`0x010179db`) sit in neighbouring tables at `0x102D0F90` and `0x1085FFE0`.
A second table at `0x1085FFB0` holds the class again, followed by a routine that compares a class id against `0x0103D8E8`, `0x0101730E` and `0x010179DB`.
Code in the BT integration layer loads the same literal and calls through it at `0x1085FA16` and `0x1085FF1C`.
That call shape is shell, class id, out pointer, which is `IShell_CreateInstance`.
A scan of the whole image finds no other instruction that loads `0x0103d8e8`, so the only path into the stack is a BT port being opened.
Evidence: the class records, the two literal loads and the absence of any further reference to the class id.

## The filesystem carries the stack's own state

The applications filesystem keeps two directories for this stack at its root: `BT Params` and `BT_RM_DEV_DB`.
Both names occur in the image as literals at `0x1074B344` and `0x10753F3C`, in `bt.c` and in `btrm.c`.
In the 1.1.2 dump the two entries sit in the root directory beside `mif`, `mod`, `usb1` to `usb4`, `usb6` to `usb8` and `pdp_profiles`.
They carry inode 113 and inode 116.
The same image carries handset leftovers elsewhere in the tree.
Examples are `pdp_profiles`, `mmgsdi`, `UimEfsAPDULog.Txt`, `rmnet_profiles`, `atcop_profiles` and `profile1` to `profile16`.
These directories may therefore have come with the reference filesystem rather than from use.
Evidence: the two literals in the image and the directory entries in the 1.1.2 dump.

## The Bluetooth applets exist in the build

The applications image carries a table of more than five hundred `fs:/` paths, which is the set of files the build expects to find at runtime.
Four of those entries are Bluetooth applets: `fs:/mif/btapp.mif` at `0x10301476`, `fs:/mif/btilmain.mif` at `0x103014B3` and `fs:/mif/btfe.mif` at `0x103014C8`.
A fifth sits in the code region next to the applet list: `fs:/mif/btilsec.mif` at `0x108A492A`, followed by `fs:/mod/btfe/btfe.mod` at `0x108A493E`.
A settings menu string named `Bluetooth` sits at `0x104A83B5`, in the same string block as `WLAN Settings`, `TTY Headset` and `BlueTooth A2DP Headset`.
So the image expects a Bluetooth front end, a main BTIL applet, a security applet and the SDK sample applet, and it carries the menu text that switching the radio on would use.
The dump does not settle which of those files the shipped filesystem holds.
A raw name scan of the filesystem region also misses `coreapp`, `brewappmgr` and `netsettings`, so that scan is not a complete listing of the tree.
Evidence: the path table, the applet strings and the settings strings, cross-checked against known-present applets in the same scan.

## The modem side carries hooks, not a stack

The modem image has no Bluetooth protocol stack.
A search for LMP, L2CAP, RFCOMM, piconet, inquiry, A2DP and AVRCP finds nothing.
The `hci` hits are fragments of ROHC and IPHC names or stray code bytes, never a Bluetooth string.
What it does have is a factory-test service, `ftm_bt_svc.c` at `0x0a9a370`, and the SIM access hook `mmgsdibt_bt_cb` at `0x0c20e69`.
Both forward commands to a stack that lives elsewhere.
A capability table at `0x11c084e` lists `BLUETOOTH` as entry two of twelve, beside `GPS`, `MEDIA FLO`, `WCDMA`, `1X`, `HDR`, `TV OUT` and `FREQ EST`.
Each record carries a presence byte set to one.
The Bluetooth protocol code therefore lives on the applications processor, and the modem is only a command path.
Evidence: absence of stack strings in the modem image, the two hook strings and the capability table.

## What is not established

Nothing here shows the radio powered up: no run-time HCI exchange was observed and no PMIC or SIO state was measured.
The modem device map names two Bluetooth ports, `BT NA` and `BT SPP`, so the port names exist in firmware (see the USB device page).
Which service is assigned to them, and whether the board has the matching RF path and antenna, is untested.
Why the firmware ships a full stack and four applets without a menu entry on the front end is unexplained.
The Boomerang controller is not part of this route: it enumerates as a USB HID device, vendor and product `15a2:0003`, with no Bluetooth in the path.
Evidence: absence of measurements, recorded as absence rather than filled with inference.
