# nucleo — las reglas de CHIN

Lógica pura: **sin nodos, sin escenas, sin sonidos, sin imágenes y sin red**.
Se puede probar sin abrir ninguna pantalla. Solo el servidor lo ejecuta para decidir.

| Carpeta | Responsabilidad |
|---|---|
| `modelo/` | Qué cosas existen: carta, mazo, carril, espacios, jugador, estado |
| `reglas/` | Una regla del reglamento por archivo |
| `fichas/` | Fichas y apuestas (opcional en la partida) |
| `flujo/` | Motor, fases de la ronda y partida completa |
| `mensajes/` | Acciones que piden los jugadores y eventos que resultan |

**Regla de oro:** nada de acá puede usar algo de `cliente/`, `servidor/`, `red/` o `assets/`.
Entra una *acción*, se valida, cambia el *estado* y salen *eventos*.
