================================================================================
  CHECKERED FLAG (EVO) — STOCK (1993) EDITION  [BPS1 PATCH RELEASE]
  RELEASE v1.1 — 2026-12-05 (Real Hardware / RetroHQ GameDrive Compatibility):
  - Restores standard Atari 10-cycle ROM bus timing (MEMCON1 = $1865, 376 ns)
    by disabling the experimental 5-cycle ($187D, 188 ns) ROMSPEED boot probe.
  - Adds "EVO V1.1" version badge on the Title Screen above the copyright line.
  - Eliminates random-access ROM read corruption on FPGA/SDRAM flash carts
    (such as RetroHQ Jaguar GameDrive) right after the Title Screen.

  Release Date : 2026-12-05 (v1.1 — 10-cycle GameDrive fix)
  Target System: Atari Jaguar (1993 Stock Hardware / MiSTer Stock 1993 / Emulators)
================================================================================

  [ENGLISH]  (Version en Espanol mas abajo / Spanish section below)

--------------------------------------------------------------------------------
1. OVERVIEW
--------------------------------------------------------------------------------
Checkered Flag (EVO) — Stock (1993) Edition is a comprehensive gameplay,
visual, and performance overhaul of Atari / Rebellion's 1994 Atari Jaguar
racing game Checkered Flag, built strictly within the original 1993 Stock
Jaguar hardware envelope:

  - 26.59 MHz TOM GPU / JERRY DSP, 13.30 MHz 68000, 2 MB DRAM, 4 KB/8 KB SRAM
  - Zero hardware accelerators, zero extra RAM, zero caches required
  - Zero HWBugs.pdf silicon errata (100% Stock 1993 scoreboard & timing safe)
  - 4 MiB flat cartridge image signed with jagcrypt -u (Universal Header)

No copyrighted game ROM is included in this package. You must supply your own
legal dump of the original 1994 retail cartridge (Checkered Flag (World).j64).

--------------------------------------------------------------------------------
2. HOW TO APPLY THE PATCH
--------------------------------------------------------------------------------
Option A — 1-Click Offline Browser Patcher (Easiest, no software to install):
  1. Double-click "index.html" to open it in any modern browser.
     (Runs 100% locally and offline; no file is ever uploaded anywhere.)
  2. Click or drag your original 2 MB "Checkered Flag (World).j64" ROM onto
     the drop zone. Byte-swapped (.jag) and headered dumps are normalized
     automatically.
  3. Click "Patch & Download ROM" to generate and cryptographically verify
     "Checkered Flag (EVO v1.1).j64" (4 MB).

Option B — Standalone BPS Patcher (Flips / RomPatcher.js / Soft-Patching):
  1. Use "checkered_flag_evo_stock.bps" (1,069,902 bytes / 1044.8 KiB) with:
     - Floating IPS (Flips) on Windows / macOS / Linux
     - RomPatcher.js (online or offline)
     - MiSTer / emulator BPS soft-patching (if supported)
  2. Input ROM : Checkered Flag (World).j64 (2,097,152 bytes, CRC32 FA7775AE)
  3. Output ROM: Checkered Flag (EVO v1.1).j64 (4,194,304 bytes, CRC32 4F4E8E34)

--------------------------------------------------------------------------------
3. WHAT IS NEW IN CHECKERED FLAG (EVO) — STOCK (1993)
--------------------------------------------------------------------------------
Handling & Playability:
  - 60 Hz Per-VBL Smooth Steering & Physics: steering and vehicle integration
    run every VBL (60 Hz) with per-VBL joypad sampling, proportional fractional
    yaw steering, capped rear-shunt speed, and softened wall bounce — giving
    consistent, responsive control regardless of frame rate.
  - Wrong-Way Turn-Around: when stopped facing the wrong way, the HUD prompts
    "WRONG WAY - PRESS A|B|C" (matching your configured cruise button, C by
    default). Press it once to turn smoothly toward the track direction.
  - Rocket Start: timing A right on the green light gives a launch boost.
  - Progressive Top-Gear Curve (~200 MPH natural ceiling) with softened
    high-RPM engine audio drone.
  - Zero-Flicker In-Race OPTION / PAUSE Menu: RESUME, RESTART, inline AUDIO
    toggle (SFX+MUS / SFX ONLY / MUTE), and safe EXIT / QUIT STAGE / CANCEL CUP.

Modes & Progression (SELECT MODE on Boot):
  - ARCADE MODE (EVO Experience):
      * Quick SINGLE RACE (selectable 3 / 5 / 10 laps, curated 7 SUN / 2 RAIN /
        1 FOG track weather).
      * Escalating 10-Stage, 55-Lap WORLD CUP (3 to 10 laps per stage) with
        automatic 93C46 EEPROM save/resume and a permanent Career Trophy &
        Pilot Rank (S/A/B/C) shelf.
      * 4-Act Campaign Ending (3D Podium + 60 Hz confetti, Season Telemetry,
        Staff Credits, and commemorative epilogue).
      * Final-Lap Live 3D Auto-Replay with TV CAM broadcast director, manual
        camera switching (A / D-Pad), and 0.75x Slow-Motion (hold B).
      * 5-Track Attract Mode Broadcast Showcase.
  - NORMAL MODE (Classic 1994):
      * Preserves the classic 1994 OPTIONS / CONFIGURE menus, classic 124-lap
        championship, classic weather, and classic flat-shaded 1994 cars —
        while keeping 60 Hz VBL handling, Stock performance optimizations, and
        the in-race PAUSE menu. Press PAUSE on OPTIONS/CONFIGURE to return to
        SELECT MODE.

Visuals, Audio & Stock (1993) Performance:
  - 32x32 CRY16 textured F1 cars in Arcade races, waving-flag Intro, Showrooms,
    and Finish Orbit (3D driver helmet, alloy rims, studio lighting).
  - Full 16-bit CRY16 pipelined Blitter cloudy skies across all 10 tracks and
    weather types (zero 2nd OP sky layer contention, rock-steady 0 px horizon),
    3x-smoother 28.6 FPS aerial crash flips, and 60 Hz hardware fade transitions.
  - 32x-expanded 512-sample (24.65 ms) JERRY DSP audio ring buffer in free
    local SRAM ($F1C000..$F1CFFF) + inline per-voice 8-byte sliding 32-bit
    DRAM sample cache in FULSYN type 28 (10x-12x less DSP DRAM bus wait) for
    completely clean, chirp-free music & SFX across all camera views and Rain,
    plus refined tire-skid debounce & softer skid volume (-5 dB).
  - Stock-clean 32-bit G_CTRL GPU synchronization (Gstop / RunGPU / Fade_find),
    10-track conservative PVS culling, 32-bucket TOM SRAM SORT, 32-bit DRAM
    68000 hot-path relocation (0.0% ROM16 bottleneck), and Stock-safe GPU
    latency-hiding.
  - Measured on physical DE10-Nano MiSTer FPGA (Stock 1993 core, passive HWD1):
      * Sunny (The Hole, Chase) : 18.40 FPS (OPmax 684/1,689, dsp_ext 0.08%)
      * Cockpit View 1 (Hole)   : 17.60 FPS (OPmax 679/1,689, dsp_ext 0.09%)
      * Close View 2 (Hole)     : 14.77 FPS (OPmax 668/1,689, dsp_ext 0.09%)
      * Rain  (Island Hop)      : 16.47 FPS (OPmax 1,073/1,689, 616 headroom)

--------------------------------------------------------------------------------
4. QUICK CONTROLS (ATARI JAGUAR C - B - A LAYOUT)
--------------------------------------------------------------------------------
  Menus (Arcade / Results) : B = Confirm / Start, C = Back / Menu, A = Replay
  Normal Mode Menus        : OPTION = OPTIONS <-> CONFIGURE, PAUSE = Back to Mode
  In-Race (Default)        : A = Accelerate, B = Brake, C = Cruise / Wrong-Way
                             OPTION or PAUSE = Pause Menu, 0 = Cycle Audio
  3D Replay                : A / D-Pad = Switch Camera, Hold B = 0.75x Slow-Mo
                             C / PAUSE / OPTION = Exit Replay

--------------------------------------------------------------------------------
5. COMPATIBILITY & VERIFICATION STATUS
--------------------------------------------------------------------------------
  - Hardware-verified on DE10-Nano Ultimate MiSTer FPGA running the Stock 1993
    Jaguar core (0 faults, 0 OP overruns, owner on-screen & audio verified
    across Sunny, Rain, Cockpit/Close views 1/2/3, tunnels, Intro, Showrooms,
    Pause, Replay, and EEPROM).
  - Verified in JagLab (--stock --hardware-timing --strict: 0 HWBugs.pdf errata,
    0 multi-cycle Erratum #2 WAW hits, 0 audio underruns, 0 px sky jitter) and
    owner-verified on BigPEmu (clean cold boot past Intro fade-out).
  - Signed with jagcrypt -u as a 4 MiB flat cartridge for real 1993 Jaguar
    flashcarts (Jaguar GameDrive / Skunkboard).
    NOTE: This exact build (ff396158...) has not yet been tested
    on an original physical 1993 Atari Jaguar console by the author — community
    test reports on original consoles and flashcarts are very welcome!

--------------------------------------------------------------------------------
6. CHECKSUMS & INTEGRITY
--------------------------------------------------------------------------------
  Required Input ROM (user-supplied, NOT included):
    Checkered Flag (World).j64
    Size   : 2,097,152 bytes (2 MiB)
    CRC32  : FA7775AE
    SHA-256: eaf8b877f6799012004cd42cd7efa00ca0c70991c7bcc0fbd8377103c65a035f

  Expected Output ROM (generated by patch):
    Checkered Flag (EVO v1.1).j64
    Size   : 4,194,304 bytes (4 MiB)
    CRC32  : 4F4E8E34
    SHA-256: ff396158b5224ad6eac138c08dcc5823fa5ee8af0adad5fabae54a3cedbb7ab6

  Files in this package:
    checkered_flag_evo_stock.bps
      Size   : 1,069,902 bytes (1044.8 KiB)
      CRC32  : 2144DF1C
      SHA-256: 97b98dd1f4b9691ce288e0e10e109ed33622d233ef20a3558851bdf42e103b8c
    index.html
      Size   : 1,467,049 bytes (1432.7 KiB)
      SHA-256: 892115e6110b823c24a9202d3253b0ae039fd00bbbba9dbc390bcd3a968e5b62

================================================================================
  [ESPANOL]  CHECKERED FLAG (EVO) — EDICION STOCK (1993)  [PARCHE BPS1]
================================================================================

1. DESCRIPCION GENERAL
--------------------------------------------------------------------------------
Checkered Flag (EVO) — Edicion Stock (1993) es una renovacion completa de
jugabilidad, graficos y rendimiento para Checkered Flag (Atari / Rebellion,
1994), disenada estrictamente dentro de los limites del hardware original de
Atari Jaguar de 1993:

  - TOM GPU / JERRY DSP a 26,59 MHz, 68000 a 13,30 MHz, 2 MB DRAM, 4/8 KB SRAM
  - Sin aceleradores, sin RAM adicional y sin caches extra
  - 0 erratas de silicio HWBugs.pdf (100% seguro en silicio Stock 1993)
  - Cartucho plano de 4 MiB firmado con jagcrypt -u (Universal Header)

Este paquete NO incluye ninguna ROM comercial con derechos de autor. Necesitas
tu propio volcado legal del cartucho original Checkered Flag (World).j64 (2 MB).

2. COMO APLICAR EL PARCHE
--------------------------------------------------------------------------------
Opcion A — Parcheador Web 1-Clic Offline (Recomendado, sin instalar programas):
  1. Haz doble clic en "index.html" para abrirlo en tu navegador.
     (Funciona 100% local y sin conexion; ningun archivo se sube a internet.)
  2. Selecciona o arrastra tu ROM original de 2 MB "Checkered Flag (World).j64".
     Acepta tambien volcados byte-swapped (.jag) o con cabecera (se normalizan
     automaticamente).
  3. Haz clic en "Parchear y Descargar ROM" para generar y verificar por CRC32
     y SHA-256 el archivo "Checkered Flag (EVO v1.1).j64" (4 MB).

Opcion B — Parcheador BPS externo (Flips / RomPatcher.js / Soft-Patch):
  1. Aplica "checkered_flag_evo_stock.bps" (1044.8 KiB) con Floating IPS (Flips) o
     RomPatcher.js sobre tu Checkered Flag (World).j64 (CRC32 FA7775AE).
  2. Verifica que la ROM resultante sea de 4.194.304 bytes con CRC32 4F4E8E34.

3. NOVEDADES PRINCIPALES EN EVO STOCK (1993)
--------------------------------------------------------------------------------
  - Direccion y fisicas suaves a 60 Hz por VBL: control preciso y consistente
    independiente de los FPS, rebote contra muros suavizado y giro de media
    vuelta en direccion contraria (WRONG WAY - PRESS A|B|C con tu boton de
    crucero configurado, C por defecto).
  - Salida Rocket Start (A exacto en luz verde), aceleracion progresiva hacia
    ~200 MPH con audio de motor suavizado y menu PAUSE/OPTION en carrera sin
    parpadeo (RESUME, RESTART, AUDIO, EXIT).
  - Selector SELECT MODE al iniciar:
      * ARCADE MODE: Carrera rapida (3 / 5 / 10 vueltas), Campeonato World Cup
        de 10 etapas (55 vueltas) con autoguardado en EEPROM 93C46 y vitrina de
        Trofeos/Rango (S/A/B/C), final de 4 actos, repeticion 3D automatica de
        la ultima vuelta con TV CAM y camara lenta 0,75x (manteniendo B), y
        Attract Mode de 5 pistas.
      * NORMAL MODE: Menus clasicos de 1994 (OPTIONS / CONFIGURE), campeonato
        de 124 vueltas y autos planos clasicos, manteniendo el manejo a 60 Hz,
        las optimizaciones de rendimiento y la pausa (pulsa PAUSE en los menus
        clasicos para volver a SELECT MODE).
  - Graficos, audio y rendimiento Stock 1993: autos F1 texturizados 32x32 en
    Arcade, Intro y Showrooms (casco 3D, llantas y luz de estudio), cielos
    nublados 16-bit CRY16 por Blitter segmentado (0 contencion OP de cielo y
    0 px de parpadeo), bufer de audio DSP ampliado 32x (512 muestras / 24,65 ms
    en SRAM libre $F1C000..$F1CFFF) + cache deslizante inline de 8 bytes por
    voz en FULSYN (10x-12x menos espera DRAM del DSP, audio limpio con musica
    en todas las vistas), derrape calibrado (-5 dB y filtro anti-disparo en
    toques leves), sincronizacion GPU G_CTRL de 32 bits en Intro/transiciones,
    vuelcos aereos 3x mas fluidos y PVS + GPU/68000 optimizados.
  - Rendimiento medido en MiSTer FPGA DE10-Nano real (modo Stock 1993, HWD1):
      * Soleado (The Hole)        : 18,40 FPS (OPmax 684/1.689, dsp_ext 0,08%)
      * Vista 1 Cockpit (Hole)    : 17,60 FPS (OPmax 679/1.689, dsp_ext 0,09%)
      * Vista 2 Cercana (Hole)    : 14,77 FPS (OPmax 668/1.689, dsp_ext 0,09%)
      * Lluvia  (Island Hop)      : 16,47 FPS (OPmax 1.073/1.689, 616 de margen)

4. ESTADO DE VERIFICACION
--------------------------------------------------------------------------------
  - Verificado en hardware real DE10-Nano MiSTer FPGA en modo Stock 1993 (audio
    limpio con musica en vistas 1/2/3, 0 fallos, 0 overruns OP), en JagLab
    (--stock --hardware-timing --strict: 0 erratas HWBugs.pdf, 0 px parpadeo)
    y en BigPEmu (arranque en frio limpio tras el fade-out de la Intro).
  - Firmado con jagcrypt -u para cartuchos flash (Jaguar GameDrive / Skunkboard).
    Nota: esta compilacion exacta (ff396158...) aun no ha sido
    probada por el autor en una consola fisica Atari Jaguar de 1993; se
    agradecen reportes de prueba en hardware original y flashcarts.

================================================================================
LEGAL NOTICE / AVISO LEGAL:
This patch contains only original modifications and differential instructions
(BPS1) and distributes no copyrighted Atari or Rebellion ROM assets. You must
own a legal copy of Checkered Flag (1994) to apply this patch.
================================================================================
