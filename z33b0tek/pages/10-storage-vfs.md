# Storage and the VFS Namespace

Titles never see host paths.
Every file access goes through the VFS, which presents a flat namespace built from the firmware partitions plus per-application directories.

## Path space

| Prefix | Meaning |
|---|---|
| fs:/mod/<appid>/ | the application's own module directory |
| fs:/~0x<clsid>/ | the application's private directory |
| fs:/mif/ | module information files, named by app ID |
| fs:/shared/ | files shared between applications |
| fs:/fs/ | the raw filesystem view used by system components |

Observed naming rules:

- Module directories use the decimal app ID, for example fs:/mod/274755/. 
- Private directories use a tilde followed by the class ID in hex. 
- Metadata files are named by app ID, for example fs:/mif/274755.mif. 

## Homebrew installation layout

The engineering applet's Memory Copy command reads the card root as `fs:/card0/` and copies `mif/`, `mod/` and `lctsys/` to internal storage.
A tested homebrew package puts `mif/<name>.mif`, `mod/<name>/<name>.mod` and an empty `<name>.sig` beside the module.
Its marker directory `ZB/` and asset directories such as `games/` remain on the card and are not copied.
After Memory Copy and a reboot, the applet appears in the Appmgr list.
The Z-Wheel shell lists only titles registered in `tt_game_info`, so a third-party applet is not expected there.
For an applet to open `fs:/card0/`, its MIF must include the dependency class `0x0101414E` in the `(0x5000,3)` record.
The tested package declares that dependency and reads its assets from `fs:/card0/` after installation.
Evidence: Memory Copy installation and Appmgr listing on a retail console with the v0.12 package, plus the MIF record layout on the Loader page.

## Interfaces

<!-- BEGIN GENERATED: IFileMgr -->
_Generated from the public SDK header `AEEIFileMgr.h`. Inheritance chain: IBase, IFileMgr._

Base slots: **IBase → IFileMgr**, so slot 0 is the first method of IBase and the first method of IFileMgr starts at the first free index.

| Slot | Method | Returns | Arguments |
|---|---|---|---|
| 0 | AddRef | uint32 | this |
| 1 | Release | uint32 | this |
| 2 | OpenFile | IFile * | this, const char *pszFile, OpenFileMode mode |
| 3 | GetInfo | int | this, const char *pszName, FileInfo * pInfo |
| 4 | Remove | int | this, const char *pszName |
| 5 | MkDir | int | this, const char *pszDir |
| 6 | RmDir | int | this, const char *pszDir |
| 7 | Test | int | this, const char *pszName |
| 8 | GetFreeSpace | uint32 | this, uint32 * pdwTotal |
| 9 | GetLastError | int | this |
| 10 | EnumInit | int | this, const char *pszDir, boolean bDirs |
| 11 | EnumNext | boolean | this, FileInfo * pInfo |
| 12 | Rename | int | this, const char * pszSrc, const char * pszDest |
| 13 | EnumNextEx | boolean | this, AEEFileInfoEx * pInfo |
| 14 | SetDescription | int | this, const char * pszName,AECHAR * pszDesc |
| 15 | GetInfoEx | int | this, const char * pszName,AEEFileInfoEx * pi |
| 16 | Use | int | this, const char * pszName,boolean bUse |
| 17 | GetFileUseInfo | int | this, AEEFileUseInfo *pfu |
| 18 | ResolvePath | int | this, const char *cpszIn, char *pszOut, int *pnOutLen |
| 19 | CheckPathAccess | int | this, const char *cpszIn, uint32 dwDesiredRights, uint32 *pdwActualRights |
| 20 | GetFreeSpaceEx | int | this, const char *cpszPath, uint32 * pdwTotal, uint32 *pdwFree |
<!-- END GENERATED: IFileMgr -->

<!-- BEGIN GENERATED: IFile -->
_Generated from the public SDK header `AEEIFile.h`. Inheritance chain: IBase, IAStream, IFile._

Base slots: **IBase → IFile**, so slot 0 is the first method of IBase and the first method of IFile starts at the first free index.

| Slot | Method | Returns | Arguments |
|---|---|---|---|
| 0 | AddRef | uint32 | this |
| 1 | Release | uint32 | this |
| 2 | Readable | void | this, void (*pfnNotify)(void*), void * pUser |
| 3 | Read | int32 | this, void * pDest, uint32 nWant |
| 4 | Cancel | void | this, void (*pfnNotify)(void*), void * pUser |
| 5 | Write | uint32 | this, PACKED const void * pBuffer, uint32 dwCount |
| 6 | GetInfo | int | this, FileInfo * pInfo |
| 7 | Seek | int32 | this, FileSeekType seek, int32 position |
| 8 | Truncate | int | this, uint32 truncate_pos |
| 9 | GetInfoEx | int | this, AEEFileInfoEx * pi |
| 10 | SetCacheSize | int32 | this, int nSize |
| 11 | Map | void * | this, void * pStart, uint32 dwSize, int protections,int flags, uint32 dwOffset |
<!-- END GENERATED: IFile -->

## Path rules that trip implementations

| Rule | Detail |
|---|---|
| Case | the namespace is case sensitive in practice; titles use the exact case they shipped with |
| Leading slash | paths are given with the fs:/ prefix, without a leading slash |
| Directories | enumeration returns entries, not full paths; the caller joins them |
| Writable areas | only the application's private directory is writable |
| Free space | GetFreeSpace is called by titles before saving; returning zero blocks progress |

## Firmware-level storage

Below the VFS, the device uses EFS2, a Qualcomm filesystem layered on NAND.
Firmware boot requires a NAND controller model and the EFS2 structures.
Running a title does not: a title only needs the VFS view of the files its archives and its private directory contain.

| Layer | Needed to boot firmware | Needed to run a title |
|---|---|---|
| NAND controller | yes | no |
| EFS2 structures | yes | no |
| VFS namespace | no | yes |
| Archive mounting (GGZ, BAR) | no | yes |
| Module information (MIF) | no | yes for the shell UI |

Keeping that boundary explicit prevents the most expensive kind of scope creep: building a full storage stack for titles that only need a directory tree.

## Firmware-resident static files and XIP modules

Not every path under `fs:/mod/`, `fs:/mif/` and `fs:/shared/` lives on NAND EFS2.
The 1.1.2 application processor image embeds a 178-entry NULL-terminated static file directory at `0x11424B9C..0x11424E64`.
Each 24-byte descriptor records the `fs:/` path pointer, payload size, an optional 8-byte prefix size, total size and an in-image data address.
The system extension modules (`forms.mod`, `widgets.mod`, `isql.mod`, `qcsans_ttf.mod`, `icontrols.mod`, `imenu.mod` and `framewidget.mod`) all reside there.
Their companion `.mif` metadata files and `fs:/shared/fonts/tectoy.ttf` reside in the same table.
Every embedded `.mod` carries `prefix_size = 8` with `[data_va] = 0x00010000` and `[data_va + 4] = 0x10A7440C`, and executes in place from `data_va + 8`.
Evidence: direct read of the 178 descriptors and XIP module headers in the 1.1.2 APPS image.

## Runtime contract observed on the device

The `.mif` and header tables above describe the ABI, but two behaviours only show up when the real title asks for them.
The embedded SQLite module (`isql.mod`) validates a database by seeking and reading fixed pages, so the return value of `IFile::Seek` decides whether the file is accepted.
On the device `IFile::Seek` returns `AEE_SUCCESS` (`0`), and the new position is only observable through the following `Read`.
Returning the new offset instead of success makes the integrity check fail.
The heap interface (`IHeap`, class `0x01001002`) likewise returns `AEE_SUCCESS`.
Its vtable is `0x113E0438` in the 1.1.2 APPS image, and `Malloc` and `Realloc` write the new pointer through the trailing `void **ppOut` argument.
Evidence: LLE execution of the real `isql.mod` and `tectoy.mod` under Unicorn, driven by `tools/cpp/test_zwheel_boot_lle.cpp`.
Swapping either behaviour reproduces the failure deterministically.

## Journal and recovery

The firmware keeps a journal for crash recovery.
A loader that mounts a filesystem image should tolerate a journal that was not cleanly closed, because dumps taken from a live device rarely are.

Evidence: path rules and interface layouts from the SDK headers and from the firmware filesystem image.
Layer boundary from the observed behaviour of titles that never touch the raw filesystem.
