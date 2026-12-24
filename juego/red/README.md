# red
Comunicación entre cliente y servidor. No decide ninguna regla.
Depende de `nucleo/mensajes`, `nucleo/modelo` y `compartido/`.

- `canal_red.gd` es el autoload `Red` y el **único archivo con funciones `@rpc`**
  (así la ruta del nodo es igual en cliente y servidor).
- `vista_jugador.gd` recorta el estado: un cliente **nunca** recibe el orden del mazo
  ni las cartas en mano del rival.
