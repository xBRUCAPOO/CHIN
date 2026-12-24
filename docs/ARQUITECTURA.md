# Arquitectura de CHIN

## 1. Decisiones tomadas
| Tema | Decisión |
|---|---|
| Modo | Online, 1 vs 1 |
| Plataforma | PC con Windows |
| CHIN casi simultáneo | Se mantienen las disputas del reglamento |
| «¡Última carta!» y «Cartas en mano» | Botón manual; si se olvida, MITI |
| Autoridad | Servidor dedicado: ningún jugador hace de anfitrión |
| Persistencia | JSON local versionado; sin base de datos por ahora |

**Por qué servidor dedicado:** CHIN es de reflejos. Si un jugador fuera el anfitrión,
tendría latencia cero y ventaja en cada CHIN.

## 2. Capas y dependencias

    ┌──────────────── CLIENTE ────────────────┐
    │ menus · partida · animaciones · audio   │
    │ controlador_partida · catalogo          │──────► assets/<tema>
    └──────┬──────────────────────────┬───────┘
           │ acciones ↓  eventos ↑    │
           ▼                          ▼
          RED ◄──────────► SERVIDOR   PERSISTENCIA
           │ mensajes         │ ejecuta el motor
           ▼                  ▼
    ┌───────────────── NÚCLEO ────────────────┐
    │   flujo ──► reglas / fichas ──► modelo  │
    └─────────────────────────────────────────┘

    COMPARTIDO (config y versiones): lo usan cliente, servidor, red y persistencia.

```mermaid
graph TD
  arranque --> cliente
  arranque --> servidor
  cliente --> red
  cliente --> persistencia
  cliente --> assets
  cliente -. solo tipos y mensajes .-> nucleo
  servidor --> red
  servidor --> nucleo
  red -. mensajes y modelo .-> nucleo
  cliente --> compartido
  servidor --> compartido
  red --> compartido
  persistencia --> compartido
```

### Prohibido
- `nucleo/` no usa nada de fuera de `nucleo/`.
- `cliente/` no llama a `nucleo/reglas` ni a `nucleo/flujo`, y no usa `servidor/`.
- `servidor/` no usa `cliente/` ni `assets/`.

## Carpetas de `juego/`
| Carpeta | Para qué sirve | Archivos | Depende de |
|---|---|---|---|
| `arranque/` | Elegir cliente o servidor | `.tscn`, `.gd` | cliente, servidor |
| `compartido/` | Configuración y versiones | `.gd` | nada |
| `nucleo/` | Reglas de CHIN | `.gd` | nada |
| `red/` | Comunicación | `.gd` | nucleo, compartido |
| `servidor/` | Salas y árbitro | `.gd` | nucleo, red, compartido |
| `cliente/` | Pantallas, controles, animación y audio | `.tscn`, `.gd` | red, persistencia, assets, compartido; tipos del nucleo |
| `persistencia/` | Guardado y migraciones | `.gd` | compartido |
| `assets/` | Gráficos, audio y fuentes exportados | `.png`, `.ogg`, `.wav`, `.ttf`, `.svg` | nada |
| `pruebas/` | Pruebas de reglas y guardado | `.gd` | nucleo, persistencia |
| `herramientas/` | Utilidades de desarrollo | `.gd` | catalogo |

Las escenas y sus scripts van juntos, por función, en lugar de separar `Escenas/` y `Scripts/`:
quien trabaja en la carta encuentra todo lo de la carta en un solo sitio.

## 3. Cómo se comunican (ejemplo: tirar una carta)
1. `entrada_jugador.gd` detecta el clic y crea una acción.
2. `Red` la envía al servidor.
3. `sala.gd` la pasa por `arbitro_tiempo.gd` (orden de llegada).
4. `motor.gd` la valida con `lanzamiento.gd` y `escaleras.gd`.
5. El motor devuelve eventos (carta jugada, espacio repuesto...).
6. `vista_jugador.gd` recorta lo que cada uno puede ver y `Red` lo envía.
7. `controlador_partida.gd` dispara la animación y el sonido.

Dentro del cliente se usan **señales**: los hijos avisan hacia arriba y los padres llaman
a sus hijos. Los autoloads son solo cinco: `Config`, `Red`, `Guardado`, `Catalogo`, `Audio`.

## 4. Reglamento → archivos
| Sección | Archivo (en `juego/nucleo/`) |
|---|---|
| 03 Preparación | `flujo/ronda.gd`, `modelo/mazo.gd` |
| 05 Escaleras | `reglas/escaleras.gd` |
| 06 y 07 Ronda y carriles | `reglas/lanzamiento.gd`, `modelo/carril.gd` |
| 08 ¡CHIN! | `reglas/chin.gd` |
| 09 CHIN ilegal y disputas | `reglas/chin.gd`, `reglas/disputas.gd` |
| 10 Comodines | `reglas/comodines.gd` |
| 11 Saques | `reglas/saques.gd` |
| 12 Cartas en mano y última carta | `reglas/avisos.gd` |
| 13 MITI | `reglas/miti.gd` |
| 14 Stackear | `reglas/stackear.gd` |
| 15 Infracciones | `reglas/miti.gd` (ver PENDIENTES.md) |
| 16 y 17 Fichas y apuestas | `fichas/`, `reglas/victoria.gd` |

El anexo 19 son sugerencias de la casa, no reglas oficiales: no tiene archivo propio.

## 5. Persistencia
- **Hoy no hace falta base de datos.** Las partidas viven en la memoria del servidor y en
  la PC del jugador solo hay opciones y progreso.
- **JSON** en `user://`: se lee a simple vista y no necesita plugins.
- **No usar `.tres` para guardados:** un recurso modificado puede ejecutar código al cargarse.
- **SQLite o una base en el servidor:** recién si hay cuentas, ranking o progreso que deba
  seguir al jugador entre PCs. El progreso local se puede editar a mano.
- **No perder progreso:** carpeta de usuario fija (`CHIN`), `version_esquema`,
  migraciones acumulativas y una prueba con guardados viejos.

## 6. Multijugador
- Red de alto nivel de Godot con ENet (incluida en el motor).
- El cliente y el servidor comparten `VERSION_PROTOCOLO`; si no coincide, se pide actualizar.
- El servidor necesita una máquina que pueda dejar un programa corriendo y abrir un puerto
  UDP (un VPS, por ejemplo). Un hosting web compartido no suele permitirlo.
- La latencia de cada jugador influye en quién «llega primero». Hay que probarlo temprano.

## 7. Pantalla
- Base 640×360 con escalado entero: ×2 = 720p, ×3 = 1080p, ×4 = 1440p.
- Entran tres filas de cartas de 71×95 (285 px) y queda lugar para el HUD.
- Filtro «Nearest» para que el pixel art no se vea borroso.

## 8. Exportación (a configurar en Godot)
| Preset | Excluir |
|---|---|
| Juego (Windows) | `pruebas/*`, `herramientas/*` y, en versiones públicas, `assets/temporal_balatro/*` |
| Servidor (modo «dedicated server») | `assets/*`, `pruebas/*`, `herramientas/*` |

El preset del servidor hay que probarlo: los autoloads del cliente (`Catalogo`, `Audio`)
no deben cargar archivos cuando se corre como servidor.
