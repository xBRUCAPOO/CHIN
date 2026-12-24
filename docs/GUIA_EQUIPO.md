# Guía para trabajar entre varios

## Quién toca qué
| Rol | Carpetas |
|---|---|
| Reglas | `juego/nucleo/`, `juego/pruebas/nucleo/` |
| Red y servidor | `juego/red/`, `juego/servidor/` |
| Interfaz y animación | `juego/cliente/` |
| Arte y sonido | `arte_fuente/`, `juego/assets/` |

## Convenciones
- Archivos y carpetas en `snake_case`, en español, sin tildes ni ñ.
- Nodos en `PascalCase`; constantes en `MAYUSCULAS`.
- Cada escena junto a su script, en la carpeta de su función.
- Cada cambio de código lleva un comentario: qué hace y para qué sirve.
- Colores solo en `estilo/paleta.gd`; tipografías solo en `estilo/tipografias.gd`.

## Git
- Una rama por tarea; `main` siempre tiene que abrir en Godot.
- No editar la misma escena `.tscn` entre dos personas a la vez.
- Mover o renombrar archivos **desde el editor de Godot**, no desde el explorador.
- Si el repositorio pesa mucho, evaluar Git LFS para imágenes y audio.

## Orden sugerido
1. `nucleo/modelo` y `escaleras`, con sus pruebas.
2. Resto de las reglas.
3. Red y servidor con una mesa sin arte.
4. Interfaz, animaciones y sonido.
