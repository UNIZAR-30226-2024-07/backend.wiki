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


# Diagrama Interacción Creación y Transcurso de Partidas

- [Partidas públicas](https://app.diagrams.net/#G13T8BPZyS3_LNoz_B-uiv284yKqRw6QVl#%7B%22pageId%22%3A%22BL38K888xjQC76GutR9j%22%7D)
- [Partidas de torneo](https://app.diagrams.net/#G1hJ6CKsFCZIhHSOalctb87s3EUMQ9372u#%7B%22pageId%22%3A%22tCH-yPOtobpTjjhD5qS2%22%7D)
- [Partidas privadas](https://app.diagrams.net/#G1MUBm5rGMo1haqkbJ3FVm2aTI4S2yiKPN#%7B%22pageId%22%3A%22qcTbiWtw9bTqedKaxkVv%22%7D)

# Diagrama Interacción Chat dentro de una partida
[Diagrama aquí](https://app.diagrams.net/#G1aGePqxv9fsrI72fVzmkONutOksQVxM3R#%7B%22pageId%22%3A%22uvIJ8l0mhuSEEK0q06Ek%22%7D)