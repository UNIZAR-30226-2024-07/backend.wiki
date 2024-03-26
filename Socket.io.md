# Socket.io (Cliente)

La documentación de Socket.io es bastante buena. Esto es un resumen de lo que se utiliza en el servidor. La información se extrajo de https://socket.io/

**Import necesario:**

```js
import io from "socket.io-client"
```



# Socket.io (Servidor)

La documentación de Socket.io es bastante buena. Esto es un resumen de lo que se utiliza en el servidor. La información se extrajo de https://socket.io/

- `socket.on("event", callback)`: establece un listener para el evento "event" y se ejecuta *callback* tras recibirlo.
- `socket.emit("evento")`: manda a todos los procesos abiertos el evento "evento".
- `socket.join("room")`: mete a la conexión actual en una especie de sala. Esto sirve para poder enviar mensajes a un determinado grupo de conexiones.
- `io.to("room").emit("evento")`: manda el evento "evento" a todos los participantes presentes en la sala "room".

El manejo de eventos en el servidor se realiza de la siguiente manera:

```js
io.on("connection", async (socket) => {
    socket.on("evento1", callback1)
    socket.on("evento2", callback2)
    ...
}
```