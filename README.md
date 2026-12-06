# Vibecoders Collector

Herramienta de SS para Windows. Saca artefactos de ejecución, de archivos y de memoria del PC para pillar cheats, injectors, autoclickers, bypass y self-destruct, sin instalar nada ni reiniciar.

Verifica firmas digitales, calcula entropía, aplica reglas YARA y cruza las fuentes para marcar ejecuciones sospechosas, aunque el archivo ya se haya borrado.

Stack: **Tauri 2 + React + TypeScript + Tailwind** (UI) y **Rust** (motor `galium-core`).

## Descarga y uso
1. Descarga `Vibecoders-Collector.exe` de [Releases](../../releases).
2. Ábrelo: pide administrador solo (Journal, MFT, Amcache, el log de Security y el RAM Dump lo necesitan).
3. Acepta el aviso y dale a **Escanear todo**, o entra en cada módulo.

Es portable: no instala nada y no hace falta reiniciar.

## Módulos
| Módulo | Qué saca |
|---|---|
| **Prefetch** | Ejecuciones y nº de veces. Al abrir uno, panel abajo con últimas ejecuciones, archivos referenciados (firma y si sigue en disco) y datos del .pf |
| **BAM**, **UserAssist** | Últimas ejecuciones por usuario |
| **Amcache** | Inventario de ejecutables con SHA1 y publisher (lee el hive bloqueado por VSS) |
| **Journal (USN)** | Registros exactos del journal del disco que elijas, con árbol de directorios, filtros por evento y CheckDeletedUSN |
| **Replaces** | Ejecutables sobrescritos o renombrados según el journal |
| **PowerShell**, **Event Logs** | Port de EVENTVWR-Parser: 4104 reensamblado, 4688, PSReadLine, logs borrados, servicios, etc. |
| **Sysmon** | Lee Sysmon y, si no está, lo activa (Sysinternals con firma de Microsoft verificada, sin reiniciar) |
| **USB** | Todos los dispositivos (almacenamiento, ratones, teclados, móviles) con fecha de conexión y desconexión |
| **SRUM**, **Activities**, **Jump Lists**, **ShellBags** | Uso de apps, timeline, archivos abiertos y carpetas visitadas |
| **Processes** | Procesos en ejecución con firma, línea de comandos y detección de ventanas streamproof |
| **JARs** + **Decompiler** | .jar en disco y en procesos java, detección de java agents y visor de clases |
| **Autoruns** | Claves Run/RunOnce |
| **MFT** | Lectura en crudo de la $MFT del disco elegido: borrados, timestomp, ADS, descargados, huérfanos |
| **File Recovery** | Archivos borrados o versiones anteriores sacados de las shadow copies, con recuperación |
| **Papelera** | Contenido de $Recycle.Bin con restauración |
| **Everything** | Ejecutables recientes según el índice de Everything |
| **RAM Dump** | Dump con Magnet RAM Capture y **búsqueda de texto completo** en todas sus strings (comandos, `-enc`, ejecutables, `-javaagent`, URLs…) |
| **PathsParser** | Rutas y firmas a partir de un dump o .txt que le pases |
| **DNS Cache**, **Tasks** | Caché DNS y tareas programadas (XML, TaskCache, journal y eventos) |
| **Minecraft** | Argumentos JVM, analizador de mods y strings de cheat |

### RAM Dump
- Descarga Magnet RAM Capture desde la web oficial de Magnet Forensics la primera vez y verifica su SHA-256 antes de ejecutarlo.
- Barra de progreso en 3 pasos (dump, parseo, comprobación) con % y tiempo restante.
- Todas las strings del dump (ASCII y UTF-16) se guardan para buscar en ellas; cada búsqueda tarda alrededor de 1 s por cada 2 GB de strings.
- Sin búsqueda se ven las detecciones automáticas: rutas encontradas en memoria y strings de cheats/clientes.
- Si dejas `MarsPixelDumpAnalyzer.exe` junto al ejecutable, se abre con el dump listo. No se incluye ni se descarga.
- Necesita espacio libre en el disco de `%TEMP%`: el tamaño de la RAM más un 25 %.

## Privacidad
- Solo lectura: no borra ni modifica nada del PC.
- Solo escribe temporales en `%TEMP%`. El dump de RAM se borra nada más parsearlo y sus strings al cerrar la app (o al volver a abrirla si se cerró a la fuerza).
- Red: solo para actualizar el detector de streamproof, descargar Magnet RAM Capture y, si lo activas, Sysmon desde Sysinternals. No se sube nada del PC.

## Rendimiento
- En reposo gasta ~0,3 % de un núcleo.
- Al escanear usa la mitad de los núcleos a prioridad baja, para que el juego del que pasa la SS no vaya a tirones.
- **Modo rendimiento** (abajo a la izquierda, en Apariencia): quita el fondo, el desenfoque y las animaciones para PCs flojos.

## Compilar
Requisitos: Windows 10/11, [Node 20+](https://nodejs.org), [Rust (MSVC)](https://rustup.rs), WebView2 (viene con Windows 11).

```
npm install
npm run release
```
El ejecutable queda en `src-tauri\target\release\Vibecoders-Collector.exe` (portable, pide administrador al abrir).
Instalador opcional: `npm run installer`.

También se compila solo en GitHub subiendo un tag `v*` (por ejemplo `v1.1.0`): el `.exe` queda adjunto a la Release.

## Desarrollo
```
npm run dev          # solo la UI en el navegador, con datos de ejemplo
npm run tauri dev    # app real con backend (sin elevar; algunos módulos darán acceso denegado)
npm run typecheck    # chequeo de tipos de la UI
```
Tests del motor: `cd src-tauri/core && cargo test --lib`

CLI del motor: `cd src-tauri/core && cargo run --release --bin galium-cli -- --scope quick --output reporte.txt --yara-dir ..\..\rules`

## Estructura
```
src/                  UI (React): componentes, i18n, filtros
src/assets/           fondo y logo
src-tauri/            app Tauri (comandos, manifest de administrador, iconos)
src-tauri/core/       galium-core: parsers, firmas, entropía, YARA, RAM Dump, correlación
src-tauri/scripts/    StreamproofDetector (embebido en el exe)
rules/                reglas YARA (opcional)
```

## Idioma y apariencia
El idioma sigue al del sistema (ES, EN, PT, FR, DE, IT, RU, TR; selector con banderas abajo a la izquierda; lo que no está traducido sale en inglés). Paletas de color y modo rendimiento en **Apariencia**.

## Créditos
- Detect It Easy © hors (horsicq), licencia MIT.
- Magnet RAM Capture © Magnet Forensics: se descarga de su web oficial y no se redistribuye.
- MarsPixelDumpAnalyzer (zedoon): no se incluye.
- Sysmon © Microsoft Sysinternals: se descarga de su web oficial solo si lo activas.
- JVM-Inspector y MeowModAnalyzer de [MeowTonynoh](https://github.com/MeowTonynoh) (módulo Minecraft).
- Heurísticas de tareas basadas en ScheduledTasks.ps1 de AguaConGas17 y ManualTasks.ps1 de nolww.
- MFT basado en [MFTParser](https://github.com/pablorelojeroo/MFTParser) de pablorelojeroo.
- Phosphor Icons y country-flag-icons, licencia MIT.

## Aviso
Es una herramienta de apoyo: una señal (sin firma, entropía alta, ventana excluida de captura, una string en RAM) necesita contexto y no prueba por sí sola el uso de cheats. Las rutas de red (`\\IP\…`) que salen en el RAM Dump suelen venir de firmas del antivirus cargadas en memoria.

Made by diquuu & Scaan · vibecoding.win
