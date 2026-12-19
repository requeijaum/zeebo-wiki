# Status (verdade sobre frescor)
| Página | Verificado em | Fonte |
|---|---|---|
| F0-matriz | 15/09 | ls clone/zeemu + dossiers |
| F1-loader | 15/09 | mod/ggz/bar/mif.h clone |
| F1-loader — MIF/MOD (Zeebo Backup v0.12 + MIFs comerciais) | 19/12 | leitura direta de `zeeback.mif`, `sa1g.mif` e MIFs de `debug_nand/mif/`; `empacotar.py`/`gen_mif.py`; Memory Copy no console |
| F2-runtime | 15/09 | mod_runtime/hle/ishell.h + ROADMAP fork |
| F3-brew | 15/09 | ishell/idisplay/file/heap/font clone |
| F4-input | 15/09 | shadow_inc fork + hid_hle clone |
| F4-input — Boomerang 15a2:0003 | 19/12 | descritor sysfs, capturas `zeebo-better-boomerang` (axis-sign/output-probe), usbmon bus 3 dev 064, Zeebo real |
| F4b-oem-zwheel | 15/09 | BrewZWheelOem.h + commits zeebx |
| F5-video | 15/09 | gl_hle.cpp clone |
| F6-audio | 15/09 | media_hle clone |
| F7-jogos | 15/09 | compat-list + upstream fetch |
| F8-frontends | 15/09 | backend.h + frontends/ + README |
| MATRIZ-ALVO | 15/09 | infuse.md dossier |
| LACUNAS | 15/09 | headers código |
| CONFRONTO-fork | PARKED 15/09 | curupira/dev (in-dev, não mexer) |
| VTABLE-IShell/IDisplay | 15/09 | headers SDK |
| HW-syscalls/HW-regmap | 15/09 | docs LLE |
| TEC-* (5) | 15/09 | cópias c/ origem declarada |
| MATRIZ-ALVO/LACUNAS/INDEX | 15/09 | dossiers + código |

| z33b0tek (site) | 15/09 | MIF/BAR header, PAKZ, survey de contentores, extension gating |
| z33b0tek (site) — seção Security | 23/11 | firmware 1.1.2 (APPS + AMSS): key gate, RDevMap, parser QX, superfície AT, cadeia de autocópia, stack USB host (EHCI/usbhost/hub/HID) e interface do cartão (GSTK, dois mecanismos de comando pendente) |
| z33b0tek (site) — seção Input/Boomerang | 19/12 | descritor HID 15a2:0003, output report de ativação, relatório de 10 bytes, eixos medidos e teste em Zeebo real |
| z33b0tek (site) — Loader/Storage (MIF/Memory Copy) | 19/12 | MIF de 32 B, registros `(0x5000,*)`, CARD0_ACCESS 0x0101414E, layout de instalação e Memory Copy em console real |
| F5-video (dump EGL/GLES real) / LACUNAS | 26/11 | 4 dumps de hardware do usuário |
