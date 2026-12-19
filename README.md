# md2win web

Emulador de Sega en el navegador: **Mega Drive / Genesis, Master System, Game Gear, 32X, Mega-CD y Mega-CD 32X** (combinado).

**Jugar:** https://spardahunter.github.io/md2win-web/

## Sin BIOS propietaria, sin subir tus juegos

- **No contiene ninguna BIOS propietaria de Sega** ni firmware original de ninguna consola. El arranque de Mega-CD (rutinas CDBIOS/BURAM) y de 32X se hace con una **implementación HLE propia**, escrita para este proyecto, que reproduce el comportamiento que los juegos necesitan sin usar código ni datos de la BIOS de Sega. Tampoco necesitas aportar ninguna BIOS: no se pide ni se carga. Es parcial por diseño: un juego que llame rutinas bajas de la BIOS principal no cubiertas puede fallar, y eso se declara en el documento de la versión en vez de disimularse.
- **Tampoco incluye juegos.** Carga tus propias copias: cartuchos `.md`, `.bin`, `.gen`, `.smd`, `.sms`, `.gg`, `.32x` (también dentro de `.zip` y `.7z`; `.rar` no, con error claro) y discos Mega-CD `.cue`+`.bin`, `.iso` o `.chd` v5 (en web el CHD se lee por rangos, sin cargarlo entero en memoria). Lock-On de Sonic & Knuckles seleccionando a la vez el cartucho superior (y tu parche de 256 KB para Sonic 2).
- **Todo es local: nada se sube.** Se ejecuta en tu navegador (WebAssembly); tus ROMs y discos se leen en tu dispositivo y no se envían a ningún servidor. La biblioteca, carátulas, estados y partidas viven en el almacenamiento local del navegador (IndexedDB/localStorage).

## Sistemas

- **Mega Drive / Genesis**: 68000 + Z80, VDP con shadow/highlight y entrelazado, YM2612 + PSG, SVP (Virtua Racing), SSF, Lock-On, SRAM/EEPROM, multitap Team Player/EA 4-Way/J-Cart, región automática PAL/NTSC/Japón.
- **Master System**: FM YM2413, mappers Sega/Codemasters/Korean/MSX, paddle, light phaser, Sports Pad y gafas 3D (anaglifo o lado a lado).
- **Game Gear**: ventana 160×144, estéreo PSG, modo SMS para cartuchos SMS en carcasa Game Gear, EEPROM.
- **32X**: doble SH-2 con caché real, framebuffer packed/direct/RLE, PWM estéreo. X-Men (proto) es jugable desde la 1.71; en la 1.75 Soulstar X llega a gameplay con HUD completo y After Burner Complete al cockpit (título aún con logo/paleta mal, no cerrado).
- **Mega-CD / Mega-CD 32X**: BIOS HLE propia, CD-DA, PCM, ASIC de rotación/escala, backup RAM en formato Sega `.brm` importable/exportable, cartucho RAM y cambio de disco en caliente para juegos multidisco.

## Controles

- **Móvil**: pad táctil multitouch según sistema; en horizontal el juego llena todo el alto disponible sin pantalla completa, con controles semitransparentes flotando sobre la imagen, START/MODE en las esquinas y botón para ocultarlos. Pantalla completa y rotación 0/90/180/270° con los controles girados.
- **Escritorio**: teclado (flechas, Z/X/C = A/B/C, Q/W/E = X/Y/Z, Enter = Start; jugador 2 I/K/J/L) y mando Bluetooth/USB. Multitap, pistola, ratón y Sports Pad en Ajustes.
- El texto superior en vista ampliada se muestra 5 segundos y se auto-oculta; reaparece al tocar la zona superior o al girar.

## Biblioteca, guardado y opciones

- **Biblioteca local con carátulas**: búsqueda, filtro por sistema, colecciones y favoritos. Al jugar se guarda una miniatura del fotograma como carátula; también puedes seleccionar una imagen sidecar (`.png`/`.jpg`/`.webp` con el mismo nombre que la ROM o junto a ella) y esa manda. En horizontal apaisado la biblioteca se oculta para dar el alto al juego: gira a vertical para verla.
- **Guardado**: SRAM/EEPROM persistente, estados con slots 1–4, rebobinado, runahead opcional y backup RAM Mega-CD `.brm`.
- **Opciones**: filtros/shaders CRT y LCD con ajustes finos por juego/sistema/global, overclock 68K, trucos Game Genie/PAR, región, mapper/FM SMS, periféricos por puerto. Cada ajuste se aplica al instante y se guarda (auditado en la 1.74).

## Versión

La web se actualiza con cada versión de md2win. Versión actual: **1.75** (PC SH-2 en delay slot: Soulstar X a gameplay con HUD y After Burner al cockpit, espejo de framebuffer 32X, UBC SH7604, DIV0 68000, Game Gear sin bit2 de error sin cable y estados 32X con framebuffer compuesto). El documento completo de la versión, con límites honestos e historial, va en el repositorio principal de md2win.
