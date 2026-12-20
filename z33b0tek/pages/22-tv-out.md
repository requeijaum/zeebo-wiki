# The TV Output Path

The console has no panel connector: its picture leaves the SoC through the TV encoder block and goes out as composite video.
This page records the block, the five standards its control field selects, and the file that chooses between them at boot.

## The block and its address

The television encoder sits at physical `0xaa400000`, and both images map it to virtual `0xc1f00000` in their device tables.
The table entry is the triple `0`, `0xc1f00000`, `0xaa400000` at APPS file offset `0x135C59C` and at AMSS file offset `0x11B6774`.
The register set matches the Qualcomm television encoder of the MSM7xxx family.
Control sits at `0x00`, level and gain at `0x04` and `0x08`, offset at `0x0C`, and copy protection at `0x10`.
Seven sync words run from `0x14` to `0x2C`, burst words from `0x30` to `0x40`, and line requests sit at `0x44` and `0x48`.
Converter control sits at `0x4C` and the test registers run from `0x50` to `0x64`.
Public Qualcomm driver sources for the same block name these registers and carry the same timing constants that appear in the firmware.
Evidence: the device tables in both images, the public register layout, and the timing words at APPS file offset `0xA34C20`.

## The mode field

Bits 0 and 1 of the control word select the standard: zero is NTSC-M, one is PAL-M, two is PAL-BDGHIN and three is PAL-N.
NTSC-J is not a value of that field: it is the zero value with bit 14 set.
Bit 13 adds PAL-60, bit 14 marks the NTSC-J colour, bit 2 enables the encoder, bit 11 enables the pattern generator and bit 19 enables S-video output.
The firmware holds timing tables for PAL-M, PAL-BDGHIN, PAL-N and NTSC, and NTSC-J reuses the NTSC timing with a different gain.
The switch sits at `0x10AF8BC2` and maps panel id 2 to the PAL-BDGHIN value, id 3 to PAL-M, id 4 to PAL-N, and every other value to zero, with id 1 also setting bit 14.
Evidence: the control bits of the public driver header and the switch instruction stream at APPS file offset `0xA34BC2`.

## The file that chooses the standard

A module in the applications image opens `fs:/mcp/tvenc_status.dat` while it prepares the boot splash.
The open is at `0x11063C80` and the one-byte read at `0x11063C90`, and the byte is accepted only when it lies between zero and four after the ASCII zero is subtracted.
When the file is missing or unreadable the value three is kept, which is PAL-M, and an out-of-range digit becomes zero, which is NTSC-M.
The digit is then handed to the routine at `0x10AF89AC`, which stores it at `0x11428700`.
The same routine sets the two sizes beside it: 720 by 480 for values 0, 1 and 3, and 720 by 576 for values 2 and 4.
Four further four-byte reads follow the digit read in the same function and land in a stack buffer that this function does not read again.
Evidence: the read sequence at APPS file offset `0xF9FC80` and the store sequence at APPS file offset `0xA349AC`.

## The five standards firmware knows

| Panel id | Standard | Frame | Notes |
|---|---|---|---|
| 0 | NTSC-M | 720x480 | result for an invalid digit |
| 1 | NTSC-J | 720x480 | sets the NTSC-J bit |
| 2 | PAL-BDGHIN | 720x576 | 50 Hz raster |
| 3 | PAL-M | 720x480 | result when the file is absent |
| 4 | PAL-N | 720x576 | 50 Hz raster |

A shipped utility switches between value 3 and value 0 by writing the file, and its strings name the two standards.
Values 1, 2 and 4 have full timing tables and a size rule in firmware, yet no shipped control exposes them.
Evidence: the timing tables from `0xA34C20` to `0xA34CA8`, the size rule at `0xA349BA` and the utility's own file privileges.

## Patterns and the remaining bits

The control word carries a pattern generator: colour bars, a red frame and a modulated ramp, chosen by bits 15 and 16 while bit 11 enables the generator.
The firmware contains the same three-step loop as the public driver: it writes one pattern, waits, then steps to the next.
The other bits cover a filter trim from bit 6 to bit 10, output inversion at bit 12, closed captioning and copy protection from bit 3 to bit 5, and the S-video output at bit 19.
No progressive or field-order bit exists in the control word, and the line-request registers are split into odd and even fields, so the block is an interlaced encoder.
Evidence: the control bit list and the three-step loop in the firmware at APPS file offset `0xA34BB8`.

## The 240-line question

No control bit in the encoder selects a progressive raster, and every shipped table describes a 525 or 625 line interlaced frame.
The timers are nevertheless programmable counters rather than a fixed state machine, which keeps a hand-built table a real experiment instead of a closed question.
The total line count appears in the low half of `TV_SYNC_4`: `0x020D` (525) in NTSC-M and PAL-M, `0x0271` (625) in PAL-BDGHIN and PAL-N.
The line-request registers are split by field parity: `SOL_REQ_ODD` holds `40` and `520`, and `SOL_REQ_EVEN` holds `41` and `521`, which is 240 requests per field.
Other halves read as counts of lines or pixel clocks, such as `0x06B4` (1716, twice the 858 clocks of a line) in `TV_SYNC_2`.
None of these readings is confirmed by a vendor document.
They are inferred from the numbers the four tables share.
A 240-line experiment would write a 262-line table straight into `0xC1F00000` after boot and measure whether the sync generator locks to it.
Two unknowns decide the outcome: whether the field alternation derives only from these registers, and whether the MDP television DMA follows a half-height frame unaided.
A fallback costs nothing: give both field parities the same 240 lines.
The picture is then stable and free of combing, yet the output is still 480 interlaced lines.
Evidence: the register table at APPS file offset `0xA34C20`, the driver header `tvenc.h`, and the absence of any progressive bit in the control word.

## What is not established

Whether a console booted with the digit 2 or 4 actually produces a 50 Hz raster on the composite output, since no unit has been recorded with either value.
What the four four-byte values that follow the digit hold, and whether anything besides the utility writes the file.
Whether the board routes S-video, since the encoder can enable it while the housing carries one composite socket.
Whether the sync generator can be bent into a 262-line frame, which the 240-line section above treats.
Evidence: the absences above, recorded as absences rather than filled with inference.
