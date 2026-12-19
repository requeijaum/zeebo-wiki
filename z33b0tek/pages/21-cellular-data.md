# The 3G Data Path and the SMD Channels

The console reaches the network through the 3G modem, and the packet path crosses both cores.
This page records where IP packets are built, which channels carry them, and how the applications core asks for an interface.

## The protocol stack runs on the modem core

The PS/DS stack names its own sources in both images: `ps_iface.c`, `ps_ppp_fsm.c`, `ps_hdlc_lib.c`, `ps_lan_llc.c` and the socket layer `dssocket.c`.
Both images also carry the client names `dss_iface_ioctl.c` and `dssdns.c`.
Radio names sit in the modem image: `WCDMA` appears 323 times, `UMTS` 106, `HSDPA` 88 and `HSUPA` 8.
The capability table at `0x11C084E` names `GSM`, `WCDMA`, `1X` and `HDR` among its twelve entries, each with a presence byte set to one.
Evidence: source path strings and counts in the two images, plus the capability table.

## The control plane is ONCRPC over the shared-memory bridge

The applications core asks the modem for interfaces, DNS and PDP activation over ONCRPC, not over the data channels.
`SMD_BRIDGE_ATOM` is program `0x30000038` and `SMD_BRIDGE_MTOA` is `0x30000039`, with callbacks `0x31000038` and `0x31000039`.
The literals sit within the `smd_bridge` strings.
`DSUCSDMPSHIMPROG` is `0x30000047`, next to its own registration message, and `DSMP_UMTS_APPS_APIS` is `0x30000046`, next to `dsmp_umts_apps_apis`.
A program named `DATA_ON_APPS` exists in the applications image, but no constant adjacent to its registration string confirms an id.
Evidence: the program id literals and the registration strings beside them, present in both images.

## The data plane is a set of SMD channels

Packet data does not travel as ONCRPC calls: it moves through dedicated SMD channels.
The channel name table is at modem image offset `0xFD8C94` and at applications image offset `0x1344BCA`.
The modem table lists `DATA5` to `DATA10`, `DATA12` to `DATA20`, `BRG_1` to `BRG_5`, the control pair `CS_A2Q6` and `CS_M2Q6`, the RPC pair `RPCCALL` and `RPCRPY`, and `GPSNMEA`.
The applications table carries the same names and adds `DATA1` to `DATA4` and `DATA11`.
Both images assert `type == SMD_APPS_MODEM failed` and `smd_channel_alloc_tbl[cid].ref_count != 0`, which names the channel edge and its allocation table.
Evidence: the two name tables and the assertion strings in the same binaries.

## RmNet lives on the applications side only

The layer that turns the data link into a LAN and serves DHCP over it is RmNet.
Its sources `ds_rmnet_sm.c` and `ds_rmnet_sio.c` are present in the applications image and absent from the modem image.
That is where the packet pipe meets an ethernet-like interface rather than a bare IP link.
Evidence: three hits for each source name in the applications image and none in the modem image.

## The port map holds the data ports

The modem device name table at `0x17567744` has entries for the data path among its 24 names.
They are `SMEM DS` (8), `USB NET WWAN` (12), `APPS uP DATA` (13) and `APPS uP DATA1` to `APPS uP DATA4` (14 to 17).
The rest are `APPS DATA11` (18), `APPS NMEA` (20), `BREW EX DATA` (21) and `BREW EX NOTI` (22).
The port-assignment routine from the security page uses those ids when a service requests a device.
Evidence: the pointer table and the name strings it points at, read from the modem image.

## The factory configuration names the carrier

The filesystem keeps `pdp_profiles`, `rmnet_profiles`, `atcop_profiles` and `profile1` to `profile16`.
A record starting at dump offset `0x3477001` opens with `profile1`, and its fields carry the access point `tectoy.claro.com.br` and two `claro` values.
A second copy of the same values sits in the text configuration at dump offset `0x6D2A000`, which ends with `//END`.
That is the file the security page reads for the boot applet.
It also carries `APN_NAME:tectoy.claro.com.br`, `APN_USERNAME:claro`, `APN_PASSWORD:claro`, an empty authorization type and an empty MDN field.
Three lines pair one network with a card pin: `PLMN_PIN_PAIRS_NUMBER:1`, `PLMN_PIN_PAIRS_PLMN1:72405` and `PLMN_PIN_PAIRS_DEFPIN1:3636`.
MCC 724 with MNC 05 is a Brazilian operator, so the record names both the network and a default pin for its card.
The lowercase string `claro` has 672 hits in the dump, all inside the filesystem region, and none in the applications image.
Evidence: the text configuration and the profile record, both read from the dump.

## What a private cell would have to answer

A private network that wants this console back has to answer three things that the dump names.
It has to advertise MCC 724 and MNC 05, or the stored network and pin pairing is of no use.
It has to accept the access point `tectoy.claro.com.br` with user `claro`, because the same record carries the credential and the authorization type is empty.
It has to carry GPRS, and the modem image names GPRS states and `EDGE Multislot Class` support.
Whether the card asks for its pin at start-up, and whether the modem accepts a network built outside the operator, is untested.
Evidence: the three values above and the GPRS and EDGE strings in the modem image.

## Which radio technologies a replacement network could serve

A replacement network has to speak something the modem accepts.
The capability table at `0x11C084E` marks `GSM`, `WCDMA`, `1X` and `HDR`, and the modem image carries `HSDPA`, `HSUPA`, `UMTS` and `WCDMA` strings.
No LTE protocol name appears in the modem image: the fourteen `LTE` matches sit inside `HALTED`, `ALTERNATE` and `CELTEL`.
The fourth generation is therefore out of reach for this baseband.
Of the marked technologies, only GSM has an open network side that runs on general purpose SDR hardware.

| Technology | In the capability table | Open network side | Transmit hardware |
|---|---|---|---|
| GSM and GPRS | yes | Osmocom stack: `osmo-trx`, BTS, BSC, SGSN and GGSN | full duplex SDR such as USRP B210 or LimeSDR Mini, or a half duplex SDR with timing caveats |
| UMTS, HSDPA and HSUPA | yes | none open | not applicable |
| CDMA2000, 1X and EVDO | yes | none open | not applicable |
| LTE | no | srsRAN with a packet core | not applicable: the baseband has no LTE |

A GSM cell at the operator's MCC and MNC is the only variant with tooling behind it, and it would carry data at GPRS rates.
Those rates are low, but the traffic the console speaks is HTTP on a handful of endpoints listed in the online page.
Evidence: the capability table and the radio strings in the modem image.
The stacks in the table are third-party work rather than dump evidence.

## What a receive-only SDR can and cannot do

A receive-only tuner such as an RTL-SDR can listen but cannot present a cell, so it cannot revive the network.
Listening is still worth something: it shows whether the modem transmits during an attach attempt, before any software bridge exists.
A tuner that reaches 2.4 GHz sees the energy of the Bluetooth band but does not decode it.
A Wi-Fi radio used as a software defined radio is a terminal design, not a base station, and the published terminal project targets LTE, which this baseband lacks.
Evidence: the hardware classes are stated by their own documentation, not by the dump.

## Two routes that avoid the air interface

An emulator can replace the network end without radio: intercept the SMD data channels named above and answer the ONCRPC control plane with a success and a peer that speaks IP.
The same interface is what a hardware bridge would have to mimic, and the half channels live in shared memory between the two cores.
The port map suggests a second route: if a USB composition exposes `USB MDM` (4) or `USB NET WWAN` (12), a host could act as the peer, as the USB device page describes.
Both routes wait on the same unanswered question about device mode.
Evidence: the channel names, the port map and the composition strings, cross-referenced with the USB device page.

## What is not established

Whether the modem attaches to any network today, now that the service behind it is gone, and whether it would attach to a private GSM cell at all.
What the two unlabelled `claro` fields in the profile record are: they match the user and the password of the text configuration, but the record has no field names to confirm it.
The `DATA_ON_APPS` program id, which no adjacent literal confirms.
Whether any AT command transport is reachable from the applications side, as the security page notes for the command pool.
Evidence: absence of measurements, recorded as absence rather than filled with inference.
