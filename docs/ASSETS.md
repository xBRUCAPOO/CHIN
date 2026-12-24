# Cómo reemplazar los assets temporales

## Nombres
- Minúsculas, sin espacios ni tildes: `oro_01.png`, `basto_12.png`, `comodin.png`.
- El mismo nombre en `temporal_balatro/` y en `chin/`.

## Cómo funciona
1. El código pide un nombre lógico: `Catalogo` recibe «oro_01».
2. El catálogo busca en el tema activo (`Config`).
3. Si en `chin/` todavía falta, puede usar el temporal **solo durante el desarrollo**.
4. Así se reemplaza de a un archivo, sin tocar reglas ni escenas.

## Antes de publicar
- [ ] `verificar_assets.gd` no informa faltantes en `chin/`.
- [ ] La exportación excluye `temporal_balatro/`.
- [ ] Ninguna escena apunta directo a `temporal_balatro/`.
- [ ] Fuentes de Google Fonts e iconos de Google Fonts Icons, con sus licencias.

Los recursos de Balatro pertenecen a sus autores: no publicar compilaciones ni
repositorios que los incluyan.
