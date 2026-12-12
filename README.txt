================================================================================
  CHECKERED FLAG (EVO v2.2) — STOCK (1993) EDITION  [BPS1 PATCH RELEASE]
  Release Date : 2026-12-12
  Target System: Atari Jaguar (1993 Stock Hardware / MiSTer Stock 1993 / Emulators)
  Video Modes  : NTSC 60 Hz (320x228) & PAL 50 Hz (320x240 full-height 240p)
================================================================================

  [ENGLISH]  (Version en Espanol mas abajo / Spanish section below)

--------------------------------------------------------------------------------
1. OVERVIEW
--------------------------------------------------------------------------------
Checkered Flag (EVO v2.2) — Stock (1993) Edition is a ground-up 3D engine,
audio, visual, and playability overhaul of Atari / Rebellion's 1994 Atari Jaguar
racing game Checkered Flag, built strictly within the original 1993 Stock
Jaguar hardware envelope:

  - 26.59 MHz TOM GPU / JERRY DSP, 13.30 MHz 68000, 2 MB DRAM, 4 KB/8 KB SRAM
  - Zero hardware accelerators, zero extra RAM, zero caches, 0% overclock
  - Standard retail 10-cycle ROM timing (MEMCON1 = $1865) + GameDrive Fast Boot
    quiesce for real flashcart compatibility
  - 4 MiB flat cartridge image signed with jagcrypt -u (Universal Header)

No copyrighted game ROM is included in this package. You must supply your own
legal dump of the original 1994 retail cartridge (Checkered Flag (World).j64).
For an upgrade, apply this patch directly to the original dump. Keep your
previous EVO file separate.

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
     "Checkered Flag (EVO v2.2).j64" (4 MB).

Option B — Standalone BPS Patcher (Flips / RomPatcher.js / Soft-Patching):
  1. Use "checkered_flag_evo_stock.bps" (1,143,211 bytes / 1116.4 KiB) with:
     - Floating IPS (Flips) on Windows / macOS / Linux
     - RomPatcher.js (online or offline)
     - MiSTer / emulator BPS soft-patching (if supported)
  2. Input ROM : Checkered Flag (World).j64 (2,097,152 bytes, CRC32 FA7775AE)
  3. Output ROM: Checkered Flag (EVO v2.2).j64 (4,194,304 bytes, CRC32 7E87C90F)

--------------------------------------------------------------------------------
3. WHAT IS NEW IN CHECKERED FLAG (EVO v2.2) — STOCK (1993)
--------------------------------------------------------------------------------
Arcade racing in v2.2
  - All ten circuits have individual pace settings. Rivals carry more speed
    through The Gorge and leave more room for a comeback on Green Valley.
  - The five rivals differ in cornering, acceleration and consistency.
    Pace changes gradually with the time gap. The target adjustment is
    halved on the final lap. Normal mode keeps its previous behavior.
  - The title screen now reads "EVO V2.2".

Also included since the public v2.0 release
  - Aerodynamic Slipstream (DRAFT) & Slingshot (Arcade Mode): tuck behind a
    rival's rear wing at >=78 MPH to charge DRAFT (0->100% in ~0.85 s),
    breaking past the 163 MPH clean-air ceiling up to ~184 MPH (+21 MPH tow)
    with a ~2.1 s slingshot window when pulling out to overtake, subtle engine
    pitch surge, and a pixel-aligned cyan "DRAFT [████]" HUD gauge + cyan
    overdrive LEDs (0 extra OP objects; works in Cockpit V1 too).
  - Crisp AUTO 5th-Gear Torque, Technical-Track Grip & Cornering Scrub (Arcade):
    doubles 5th-gear pull (109->163 MPH in ~4.8 s, matched 1:1 to AI exit
    acceleration), improves Arcade turn-in & wet/fog lateral grip (understeer
    53,000 dry / 43,000 rain-fog vs 45,000/25,000), and rewards clean apexes
    with fair FPS-invariant tire scrub above |steer|>14 (0 scrub <=14).
  - Start sixth in Arcade Single Race and the first World Cup stage.
    Rivals slow down in rain and fog. A missed braking point or a slow
    exit can open a passing opportunity.
  - Realistic Arcade F1 Wheel-to-Wheel Collisions (sh_arcade_car_contact):
    replaces 1994 Rebellion's 3,000-unit circular force field, multi-frame
    swap_dirs (+-11.25 deg/frame stacked wall launches), and side_hit -> head_on
    tumble flips with an exact rectangular F1 hitbox (|fwd|<=2,250, |lat|<=1,800),
    smooth continuous lateral separation, 12-VBL (200 ms) debounced +-1.4 deg
    tactile sidepod bumps, corrected rear bump-draft speed scaling (zero
    overspeed slingshot), and true-head-on-only (>101 deg, >68 MPH) flips.
  - Strobe-Free Curbside Replay Camera (CURB, Mode 3): redesigned low kerbside
    apex tripod with 0.90 s min hold (0.75x in slow-mo), closest-approach pass
    detector, and zero strobe cuts.
  - Normal Mode (Classic 1994): stays P1 start, 1994 skill/collision constants,
    adj=13, with the FPS-invariant 16.16 AI integrator & 10 Hz check_position.

V2 3D Engine & Stock (1993) Performance:
  - Redesigned TOM GPU / Blitter / 68000 V2 pipeline (CFGEO2 s16 phrase-aligned
    geometry, Z-clip before DIV, O(1) scanline fast-forward, inline Liner,
    resident BSP_test, GPU-driven async Sky/Ground, 1-bpp OP minimap, OP CovO,
    STOREP/dual-normal/Pure-Y GPU pipeline turbo, and zero-DRAM finish spin).
  - Measured on physical DE10-Nano MiSTer FPGA (Stock 1993 core, passive HWD1):
      * Sunny (The Hole, Chase)       : 23.63 FPS (OPmax 774/1,689, 0 faults)
      * Cockpit View 1 (The Hole)     : 21.02 FPS (OPmax 1,289/1,689, 0 faults)
      * Concrete Canyon Arcade (Rain) : 20.02 FPS (OPmax 1,159/1,689, 0 faults)

Handling, Camera & Cockpit Playability:
  - 60 Hz Per-VBL Smooth Steering & Physics: steering and vehicle integration
    run every VBL with per-VBL joypad sampling, proportional fractional yaw
    steering, capped rear-shunt speed, and softened wall bounce — giving
    consistent, responsive control regardless of frame rate.
  - Smooth Arcade Dynamic Camera & Physical Suspension: road vibration moves
    the car chassis and Cockpit V1 steering wheel instead of shaking the camera,
    paired with an LED RPM shift bar, race radar, and split-time HUD.
  - Wrong-Way Turn-Around ("WRONG WAY - PRESS A|B|C", C by default), Rocket
    Start launch boost, progressive ~200 MPH top gear, and zero-flicker
    in-race OPTION / PAUSE menu (RESUME, RESTART, AUDIO, EXIT).

Visuals & CRY16 Art Direction:
  - Phrase-mode CRY16 Gouraud shading on the player F1 car and Arcade tunnels
    / track environment (smooth ceiling, walls, and neutral tunnel light pools)
    with faithful 1994 cliff & mountain palettes.
  - 12-sided rounded player wheels with calibrated matte rubber tires (Normal &
    Arcade), 32x32 CRY16 textured F1 cars, 3D driver helmet, silver-blue rain,
    polished cockpit, and full 16-bit Blitter cloudy skies (0 px jitter).
  - Modes on Boot (SELECT MODE):
      * ARCADE MODE: Single Race (3/5/10 laps), Free Practice, 10-stage 55-lap
        World Cup with 93C46 EEPROM auto-save & Trophy/Rank shelf, 4-Act Ending,
        6-camera Auto-Replay TV (hold B for 0.75x slow-mo), and 5-track Attract.
      * NORMAL MODE: Classic 1994 OPTIONS/CONFIGURE menus, 124-lap championship,
        and authentic flat-shaded 1994 track look — keeping 60 Hz handling, V2
        engine speed, 12-sided player wheels, and PAUSE (press PAUSE to return).

Clean-Room Audio & Full PAL 50 Hz + Real-Hardware Compatibility:
  - EVO-MIX Clean-Room JERRY DSP Mixer (940 B in SRAM, aligned 32-bit sample
    cache, zero uncached loadb/loadw): crisp, chirp-free playback of all 13
    MIDI scores, engine/SFX, calibrated tire-skid, and 6 Arcade voice clips.
  - Retail 10-cycle ROM timing (MEMCON1 = $1865) + GameDrive Fast Boot quiesce
    for RetroHQ Jaguar GameDrive and Skunkboard flashcarts.
  - Full PAL 50 Hz 240p Support: exact full-height 240p PAL window (VDB=64,
    VDE=546), 240-line PAL menus, pixel-aligned PAL Cockpit/mirrors/wheel,
    fixed 1993 Rebellion PDRAW.GAS Y=240 texture-table overwrite, and restored
    Hall of Fame / Top 5 fontaz glyphs after Attract Mode demos.

--------------------------------------------------------------------------------
4. QUICK CONTROLS (ATARI JAGUAR C - B - A LAYOUT)
--------------------------------------------------------------------------------
  Menus (Arcade / Results) : B = Confirm / Start, C = Back / Menu, A = Replay
  Normal Mode Menus        : OPTION = OPTIONS <-> CONFIGURE, PAUSE = Back to Mode
  In-Race (Default)        : A = Accelerate, B = Brake, C = Cruise / Wrong-Way
                             Keypad 1-6 = Camera Views (1 = Cockpit),
                             OPTION or PAUSE = Pause Menu, 0 = Cycle Audio
  3D Replay                : A / D-Pad = Switch Camera (6 TV cams),
                             Hold B = 0.75x Slow-Mo, C / PAUSE / OPTION = Exit

--------------------------------------------------------------------------------
5. COMPATIBILITY & VERIFICATION STATUS
--------------------------------------------------------------------------------
  - v2.0 baseline (fd01359a..., identical TOM GPU / JERRY DSP / OP / MEMCON1
    pipeline) is hardware-verified on DE10-Nano Ultimate MiSTer FPGA running the
    Stock 1993 Jaguar core in both NTSC 60 Hz and PAL 50 Hz 240p (0 faults,
    0 OP overruns, 0 audio underruns, owner on-screen & audio verified) and on
    BigPEmu.
  - For v2.2 (9b0e7abc...), the Arcade balance review covered
    all ten tracks in three-lap races. JagLab confirmed the Stock title
    screen. The race code and track settings match the final playtest build.
    The hardware measurements above refer to the earlier engine baseline.
  - Signed with jagcrypt -u as a 4 MiB flat cartridge with standard 10-cycle
    MEMCON1 ($1865) for real 1993 Jaguar flashcarts (GameDrive / Skunkboard).
    Community test reports on physical MiSTer, original 1993 consoles,
    flashcarts, and Batocera / BigPEmu / Virtual Jaguar are very welcome!

--------------------------------------------------------------------------------
6. CHECKSUMS & INTEGRITY
--------------------------------------------------------------------------------
  Required Input ROM (user-supplied, NOT included):
    Checkered Flag (World).j64
    Size   : 2,097,152 bytes (2 MiB)
    CRC32  : FA7775AE
    SHA-256: eaf8b877f6799012004cd42cd7efa00ca0c70991c7bcc0fbd8377103c65a035f

  Expected Output ROM (generated by patch):
    Checkered Flag (EVO v2.2).j64
    Size   : 4,194,304 bytes (4 MiB)
    CRC32  : 7E87C90F
    SHA-256: 9b0e7abcc6ef09567d828b175bac12d00d9aa892283a1df0d88ab11b0d4ebad2

  Files in this package:
    checkered_flag_evo_stock.bps
      Size   : 1,143,211 bytes (1116.4 KiB)
      CRC32  : 2144DF1C
      SHA-256: cc47bb2d1b3eae459bee2609e53e527f05ec85f9c011f40f61f9eca5fff665c1
    index.html
      Size   : 1,566,325 bytes (1529.6 KiB)
      SHA-256: cc6b0763778b4feb98eaa9159f885e7a41121e0db907a835bc7800fb1b704466

================================================================================
  [ESPANOL]  CHECKERED FLAG (EVO v2.2) — EDICION STOCK (1993)  [PARCHE BPS1]
================================================================================

1. DESCRIPCION GENERAL
--------------------------------------------------------------------------------
Checkered Flag (EVO v2.2) — Edicion Stock (1993) es un rediseno integral del
motor 3D, audio, graficos y jugabilidad de Checkered Flag (Atari / Rebellion,
1994), construido estrictamente dentro del hardware original de Atari Jaguar
de 1993:

  - TOM GPU / JERRY DSP a 26,59 MHz, 68000 a 13,30 MHz, 2 MB DRAM, 4/8 KB SRAM
  - Sin aceleradores, sin RAM adicional, sin caches extra y 0% overclock
  - Timing ROM retail estandar de 10 ciclos (MEMCON1 = $1865) + quiesce de
    arranque rapido para compatibilidad con RetroHQ Jaguar GameDrive
  - Cartucho plano de 4 MiB firmado con jagcrypt -u (Universal Header)

Este paquete NO incluye ninguna ROM comercial con derechos de autor. Necesitas
tu propio volcado legal del cartucho original Checkered Flag (World).j64 (2 MB).
Para actualizar, aplica este parche directamente a la ROM original de 1994.
Conserva tu versión anterior de EVO por separado.

2. COMO APLICAR EL PARCHE
--------------------------------------------------------------------------------
Opcion A — Parcheador Web 1-Clic Offline (Recomendado, sin instalar programas):
  1. Haz doble clic en "index.html" para abrirlo en tu navegador.
     (Funciona 100% local y sin conexion; ningun archivo se sube a internet.)
  2. Selecciona o arrastra tu ROM original de 2 MB "Checkered Flag (World).j64".
     Acepta tambien volcados byte-swapped (.jag) o con cabecera (se normalizan
     automaticamente).
  3. Haz clic en "Parchear y Descargar ROM" para generar y verificar por CRC32
     y SHA-256 el archivo "Checkered Flag (EVO v2.2).j64" (4 MB).

Opcion B — Parcheador BPS externo (Flips / RomPatcher.js / Soft-Patch):
  1. Aplica "checkered_flag_evo_stock.bps" (1116.4 KiB) con Floating IPS (Flips) o
     RomPatcher.js sobre tu Checkered Flag (World).j64 (CRC32 FA7775AE).
  2. Verifica que la ROM resultante sea de 4.194.304 bytes con CRC32 7E87C90F.

3. NOVEDADES PRINCIPALES EN EVO v2.2 STOCK (1993)
--------------------------------------------------------------------------------
  - Carreras Arcade en v2.2
      * Cada una de las diez pistas tiene su propio ajuste de dificultad.
        Los rivales toman las curvas de The Gorge más rápido y dejan algo
        más de margen para remontar en Green Valley.
      * Los cinco pilotos tienen estilos distintos al acelerar, tomar curvas
        y mantener el ritmo. El ajuste de ritmo es gradual y depende de la
        diferencia de tiempo. En la última vuelta se reduce a la mitad.
        El modo Normal conserva su comportamiento anterior.
      * La portada ahora muestra "EVO V2.2".
  - Otras mejoras desde la versión pública v2.0
      * Rebufo aerodinamico (DRAFT) y Slingshot (Arcade Mode): pegate al aleron
        del coche delantero a >=78 MPH para cargar DRAFT (0->100% en ~0,85 s),
        rompiendo el techo de 163 MPH en aire limpio hasta ~184 MPH (+21 MPH)
        con ventana slingshot de ~2,1 s al abrirte para adelantar, empuje de
        tono de motor y barra HUD cian "DRAFT [████]" + LEDs cian overdrive
        (0 objetos OP extra; funciona tambien en Cockpit V1).
      * 5.a marcha automatica agil, agarre en lluvia y Corner Scrub (Arcade):
        duplica el empuje de 5.a marcha (109->163 MPH en ~4,8 s, igualado 1:1
        a la IA), mejora el agarre lateral en seco y lluvia/niebla (53.000 seco
        / 43.000 mojado vs 45.000/25.000) y premia vertices limpios (0 scrub en
        |steer|<=14).
      * En Arcade sales sexto en carrera individual y en la primera etapa
        de la Copa del Mundo. Los rivales frenan más en lluvia y niebla.
        Sus errores al frenar o salir de una curva te permiten adelantar.
      * Colisiones rueda a rueda F1 realistas (Arcade Mode): reemplaza el campo
        circular de 3.000 u, el giro violento de swap_dirs hacia los muros y
        los vuelcos por roces laterales por hitbox rectangular F1 exacta,
        separacion lateral suave, toque tactil +-1,4 deg (cooldown 200 ms),
        toque trasero corregido y vuelcos solo en choques frontales (>101 deg).
      * Camara CURB de repeticion sin strobe (Modo 3): tripode a ras de piano
        con retencion minima de 0,90 s (0,75x en camara lenta) sin cortes.
      * Normal Mode (1994 clasico): mantiene salida P1, constantes 1994 y
        adj=13 con el integrador 16.16 e IA a 10 Hz.
  - Motor 3D V2 redisenado y rendimiento real medido en MiSTer FPGA DE10-Nano
    (core Stock 1993, telemetria pasiva HWD1, 0 fallos / 0 OP overruns):
      * Soleado (The Hole, Chase)       : 23,63 FPS (OPmax 774/1.689)
      * Vista 1 Cockpit (The Hole)      : 21,02 FPS (OPmax 1.289/1.689)
      * Concrete Canyon Arcade (Lluvia) : 20,02 FPS (OPmax 1.159/1.689)
  - Manejo a 60 Hz y suspension fisica: direccion y fisicas suaves a 60 Hz por
    VBL, camara Arcade dinamica, vibracion del asfalto en el chasis y volante
    de Cockpit V1, barra LED de RPM, giro Wrong-Way (C por defecto), Rocket
    Start y menu PAUSE/OPTION sin parpadeo.
  - Graficos CRY16: sombreado Gouraud en modo frase para el coche del jugador
    y tuneles/entorno Arcade (con paletas fieles de 1994 en acantilados y
    montanas), ruedas redondeadas de 12 lados con caucho mate realista, lluvia
    azul-plata, cielos nublados 16-bit por Blitter (0 px de parpadeo) y autos
    F1 texturizados 32x32.
  - Selector SELECT MODE al iniciar: ARCADE MODE (Single Race, Free Practice,
    World Cup 10 etapas con EEPROM 93C46 y trofeos, Ending 4 actos, Replay TV
    de 6 camaras con camara lenta 0,75x) y NORMAL MODE (menus y estetica plana
    clasica de 1994 manteniendo control 60 Hz y motor V2).
  - Audio EVO-MIX clean-room en JERRY DSP (940 B en SRAM, cache alineada de
    32 bits): reproduccion limpia sin chirridos de las 13 partituras MIDI,
    derrape calibrado y 6 voces Arcade.
  - Soporte completo PAL 50 Hz 240p y GameDrive: timing ROM retail 10 ciclos
    ($1865), ventana PAL 240p a altura completa (VDB=64, VDE=546), menus PAL
    de 240 lineas, Cockpit/espejos/volante PAL alineados al pixel, correccion
    del bug original de 1993 en PDRAW.GAS (Y=240) y restauracion de la fuente
    de Hall of Fame / Top 5 tras el Attract Mode.

4. ESTADO DE VERIFICACION
--------------------------------------------------------------------------------
  - La base v2.0 (fd01359a..., mismo pipeline TOM GPU / JERRY DSP / OP /
    MEMCON1) esta verificada en hardware real DE10-Nano MiSTer FPGA en modo
    Stock 1993 (NTSC 60 Hz y PAL 50 Hz 240p: 0 fallos, 0 overruns OP, 0 cortes
    de audio) y por el autor en BigPEmu.
  - En v2.2 (9b0e7abc...) se revisó la dificultad de las diez pistas
    de Arcade en carreras de tres vueltas. Se comprobó la portada Stock en
    JagLab. El código de carrera y los ajustes de las pistas coinciden con
    la última versión de prueba. Las mediciones de hardware corresponden
    a la versión anterior del motor.
  - Firmado con jagcrypt -u con timing retail 10 ciclos ($1865) para Jaguar
    GameDrive y Skunkboard. Se agradecen reportes en MiSTer fisico, consolas
    Atari Jaguar de 1993, cartuchos flash y emuladores.

================================================================================
LEGAL NOTICE / AVISO LEGAL:
This patch contains only original modifications and differential instructions
(BPS1) and distributes no copyrighted Atari or Rebellion ROM assets. You must
own a legal copy of Checkered Flag (1994) to apply this patch.
================================================================================
