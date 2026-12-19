# md2win web

Emulador de Sega en el navegador: **Mega Drive / Genesis, Master System, Game Gear, 32X, Mega-CD y Mega-CD 32X**.

**Jugar:** https://spardahunter.github.io/md2win-web/

## Cómo funciona

- Todo se ejecuta **en tu navegador** (WebAssembly). Tus ROMs y discos **no se suben a ningún servidor**: se leen localmente en tu dispositivo.
- **No contiene ninguna BIOS propietaria de Sega.** El arranque de Mega-CD y 32X se hace con una implementación HLE propia, escrita para este proyecto, que reproduce el comportamiento necesario sin usar firmware original.
- Tampoco incluye juegos: carga tus propias copias en `.bin`, `.md`, `.sms`, `.gg`, `.32x`, `.iso`/`.cue`, `.chd`, también dentro de `.zip` y `.7z`.
- Biblioteca con carátulas, búsqueda y colecciones; guardado SRAM/EEPROM, estados, cheats Game Genie/PAR, rewind y avance rápido.
- Controles táctiles multitouch en móvil (cruceta y botones semitransparentes en horizontal, con opción de ocultarlos), teclado y mando en escritorio; pantalla completa y rotación.
- Filtros y shaders CRT, overclock, runahead y opciones de sonido/gráficos por sistema.

## Versión

La web se actualiza con cada versión de md2win. Versión actual: **1.70**.
