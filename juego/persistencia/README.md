# persistencia
Guarda opciones y progreso en `user://` (en Windows: `%APPDATA%/CHIN/`), fuera de la
instalación, así actualizar el juego no los borra.

- El resto del juego solo usa el autoload `Guardado`. Si algún día se cambia JSON por
  SQLite o por un servidor, solo cambia el almacén.
- Todo archivo lleva `version_esquema`. Si cambia la estructura, se agrega una migración;
  **nunca** se edita ni se borra una anterior.
- Antes de escribir se hace copia de respaldo y se escribe primero en un temporal.
