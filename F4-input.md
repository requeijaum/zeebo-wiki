# F4 — Input [IN PROGRESS]
## [CONF] parked-fork `testkit/shadow_inc/` (09-15)
- IHID shadows for tests: AEEIHID.(IDL/H), AEEIHIDDevice.(IDL/H), RawDevice, Keyboard/Mouse/Joystick.
- SDK origin; fixtures only, not runtime.
## [CONF] `hid_hle.cpp` clone (09-15)
- Buttons: RegisterForButtonEvent, GetNextButtonEvent. Devices: CreateDevice, GetDeviceInfo.
- Connection: GetNextConnectEvent, GetConnectedDevices. Host injects via `UpdateState(ZPadState)`.
## [CONF] Boomerang receiver `15a2:0003` (19/12)
Fontes primárias: `~/projects/zeebo-better-boomerang/captures/axis-sign/capture.jsonl` (77,1 s, 9.640 relatórios, 40.309 eventos), `captures/output-probe-20261219-144339.jsonl`, `captures/monitor-*`, descritor HID em `/sys/bus/hid/devices/0003:15A2:0003.*/report_descriptor`, `usbmon` bus 3 dispositivo 064, e o relatório `RELATORIO-HID-BOOMERANG-2026-12-19.md`.
- USB/HID: `TecToy SA Zeebo Booomerang`, VID:PID `15a2:0003`, serial `V2.0`; 1 interface HID, EP1 IN interrupt; descritor de 91 bytes com X/Y/Z/Rx/Ry/Rz/Vx/Vy (8 bits), hat de 4 bits, 12 botões e output report de 7 bytes; `hidraw` `0600 root:root`.
- Sem ativação: bytes 0–6 constante `7f 7f 7f 7f 0b 7f 7f`; byte 7 é contador de 8 bits; o evdev do Linux só espelha hat/botões e não expõe acelerômetro.
- Ativação: `hid_devices.cfg` do console traz `RUMBLE:F3000000000000:RRRRLLLL000000`; os jogos chamam `IHIDDevice::Rumble(this, 0x300, 0x7800)`. O output report de 7 bytes que funciona é `00 78 00 03 00 00 00` (`RRRR = 0x7800` LE em b0–b1, `LLLL = 0x0300` LE em b2–b3, três zeros); uma escrita ativa e trava o streaming.
- Quirk do Linux hidraw: o report é sem número e o receiver não tem endpoint OUT, então o kernel usa `buf[0]` como Report ID. Escrever 7 bytes gera `SET_REPORT wValue=0x0278` (Report ID `0x78`) e dá timeout; escrever 8 bytes com Report ID zero, `00 00 78 00 03 00 00 00`, gera `wValue=0x0200` e ativa. Linha do usbmon observada: `S Co:3:064:0 s 21 09 0278 0000 0007 7 = 78000300 000000`.
- Relatório ativado (10 bytes): b0=X, b1=Y, b2=Z (centro `0x80`, ~60 contagens/g; eixo X = comprimento do Boomerang); b3=botões invertidos (`0xff` solto; `0xfe` botão 1; `0xfd` botão 2); b4=ciclo jogador/tipo (`0x01/0x02/0x04/0x06/0x08/0x0b`); b5–b6=dado dependente do tipo; b7=contador de 8 bits; b8=hat (nibble baixo) + botões 1–4 (nibble alto: `0x10` botão 1, `0x20` botão 2); b9=botões 5–12 (`0x20` = botão 10 = HOME).
- Sinais medidos (captura marcada, em 60/s): mesa de cara para cima `(127,131,174)`; volante neutro `(114,169,136)`; esquerda `(166,145,137)` = X aumenta; direita `(81,115,141)` = X diminui; frente `(128,121,173)` = Z aumenta; trás `(126,124,88)` = Z diminui. Pitch mistura Y/Z com X quase constante; roll mistura X/Y com Z quase constante.
- Após ativação o evdev emite milhares de eventos em ABS 0–5 e ABS_MISC 40; a sequência de calibração 1+2 não alterou bytes 0–6 nas capturas Linux.
- Confirmado no hardware: o mesmo controle funciona com movimento em Zeebo real (Zeebo Extreme Rolimã); relatório Linux parado não significa sensor morto, falta apenas o output report de ativação.
- Acesso ao hidraw exige root (ou regra udev `uaccess` para `15a2:0003`); as ferramentas de captura e o diagnóstico do Zeebx usam o mesmo pacote de ativação de 8 bytes.

## Pending
- Fork runtime HID; Z-Wheel (F4b); d-pad UIDs.
