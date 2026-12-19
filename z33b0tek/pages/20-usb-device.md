# The USB Device Side, the Port Map and the Bluetooth Ports

The console is a USB host for its controller and drives, and it is also a USB device when a composition is selected.
This page records the device-side stack, the composition machinery, and the port map that assigns services to devices.

## The device stack carries a serial function

The applications image contains the slave stack: `jslave/core/jusb_core.c`, `jslave/dcd/dcd_tdi_4x.c` and the function drivers under `jslave/fd`.
Those function drivers are `cdc/acm_fd.c` and `cdc/cdc_fd.c` for the serial classes, plus `cdc/ecm_fd.c`, `cdc/obex_fd.c`, `sicd/sicd_fd.c` and `fd_storage_scsi.c`.
The class drivers beside them are `jclass/jhid` and `jclass/jmass`, and the role switch code lives in `jotg/core/jotg_core.c`.
So the image can enumerate a serial function, a modem function, mass storage and HID, and it has the OTG support to change roles.
Evidence: source path strings in the 1.1.2 applications image.

## The composition selects which functions enumerate

A Qualcomm device exposes a composition: one set of functions and matching interface numbers, chosen before enumeration.
The selector lives in `hsu_config_selector.c` and `hsu_conf_sel_ui.c`.
It reads three NV items only: `NV_HS_USB_CURRENT_COMPOSITION_I`, `NV_HS_USB_DIAG_ON_LEGACY_USB_PORT` and `NV_HS_USB_REMOTE_WAKEUP_DELAY`.
No NV item naming a vendor or a product id appears in either image, so the ids come from the composition table that is compiled in.
One composition name is readable as a string: `DIAG,NMEA,MDM` at `0x108A3EB6`.
Switching composition assigns ports: `calling rdm_assign_port service=%d, device=%d` at `0x108A403B`, and a switch is refused unless the state allows it.
Evidence: selector strings, the three NV names in both images, and the assignment call site.

## The modem device map names both USB and Bluetooth ports

The modem keeps a device name table, read in the 1.1.2 modem image at offset `0x99FC0D`.
Its entries include `USB SER1` and `USB SER2`, `USB MDM`, `USB MMC` and `USB NET WWAN`, beside `APPS uP DATA`, `BREW EX DATA`, `BREW EX NOTI` and `SMEM DS`.
Two of the entries are Bluetooth ports: `BT NA`, device id 7, and `BT SPP`, device id 11.
The debug-port route in the security page assigns device 6, `USB SER1`, to service 0, which is what makes the console enumerate a USB serial function at all.
The table lives at `0x17567744` in the modem image and its getter rejects device ids above 23.
Evidence: the name strings in the modem image, and the ids in the security page.
The assignment for the Bluetooth entries is not known, and no measurement shows a Bluetooth port being opened.

## What the host stack can bind, and what it cannot

The host side registers clients by device type through `usbhost_register()`, whose client-id pool message is at `0x10425DAF`.
Only two class adapters are compiled: `hsu_host_al_hid.c` at `0x108E90C8` and `hsu_host_al_ms.c` at `0x108EA128`, with `jclass/jhid` and `jclass/jmass` behind them.
A search of both images for a USB HCI class driver finds nothing: `btusb`, `hci_usb`, `usbhci` and `usb_hci` all return zero hits.
The BREW SDK for this platform has no host API either, with only `AEEGROUPID_USBHMS.bid` present, so an applet cannot open a device on its own.
A Bluetooth dongle therefore enumerates without a driver, and a forged vendor id would not change that, because binding is by class.
Evidence: the registration strings, the two adapter sources, and the empty search results.

## The debug port is a keyed assignment, not a vendor id

A key file on removable media is compared byte by byte with an internal copy, and the result assigns a device to a service.
Both exit paths call the same port-assignment stub, and only an unreadable key or a mismatch takes the detach branch.
Two AT handlers touch the same files: `+LCTUSBLOCK` writes `61u.key` and `+LCTUSBDISABLE` reaches `usb.key`.
This is why the data channel depends on a file rather than on driver matching: the console has to be told to expose a function first.
Evidence: the security page in this reference, the check site and the AT handler strings.

## What is not established

Whether the connector can be a device at all is untested: host use is proven by the controller and drives, and the OTG code is only present.
Which compositions the built table holds is unread, beyond the one readable name, so a CDC-ACM composition is not confirmed.
Whether the Bluetooth device ids are assigned to any service is unknown, and so is the state of the radio path.
Whether the modem accepts the key pair depends on a per-service bitmask in shared memory rather than in the image.
Evidence: absence of measurements, recorded as absence rather than filled with inference.
