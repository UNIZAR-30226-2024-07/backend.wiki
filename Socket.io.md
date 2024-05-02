# ESTA PÁGINA DE LA WIKI CONTIENE ALGÚN COMENTARIO INDICANDO QUE ALGUNA COSA NO ESTÁ ACABADA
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

---
# Diagrama Interacción Creación y Transcurso de Partidas

- [Partidas públicas](https://app.diagrams.net/#G13T8BPZyS3_LNoz_B-uiv284yKqRw6QVl#%7B%22pageId%22%3A%22BL38K888xjQC76GutR9j%22%7D)
- [Partidas de torneo](https://app.diagrams.net/#G1hJ6CKsFCZIhHSOalctb87s3EUMQ9372u#%7B%22pageId%22%3A%22tCH-yPOtobpTjjhD5qS2%22%7D)
- [Partidas privadas](https://app.diagrams.net/#G1MUBm5rGMo1haqkbJ3FVm2aTI4S2yiKPN#%7B%22pageId%22%3A%22qcTbiWtw9bTqedKaxkVv%22%7D)

Aunque aquí están descritos los flujos de interacción entre Backend y Frontend, en apartados posteriores se explica en detalle los argumentos de cada evento así como su orden.

---
# Diagrama Interacción Chat dentro de una partida
[Diagrama aquí](https://app.diagrams.net/#G1aGePqxv9fsrI72fVzmkONutOksQVxM3R#%7B%22pageId%22%3A%22uvIJ8l0mhuSEEK0q06Ek%22%7D)

---
# Chat
**1. Envío de mensajes**: <type> es { tournament | public | private } dependiendo el tipo de partida en el que nos encontremos

```jsx
socket.emit("new <type> message", { body: { boardId: boardId,
                                                userId: user._id,
                                                message: newMessage }})
```

**2. Recibo de mensaje**:

```jsx
socket.on("new message", (args) => {
    // args tiene tres campos: message, name y userId
    const message = args.message // Cuerpo del mensaje recibido
    const name = args.name // Nick del usuario que emite el mensaje recibido
    const userId = args.userId // Id del usuario que emite el mensaje recibido

    // Se añade al messages el mensaje message junto con su emisor
    setMessages(prevMessages => [
        ...prevMessages,
        { message, name, userId }
    ])
})
```

**3. IMPORTANTE:** a la hora de mostrar los mensajes, lo que habíamos pensado es que se muestre el nickname del usuario si es distinto del nick del jugador. Si son iguales, es decir, el mensaje que llega lo he enviado yo mismo, mostrar un "Yo".

```jsx
{/* Renderizar cada mensaje */}
{messages.map((message, index) => (
    <div className="message" key={index}>
        <p className="emitter">{message.userId === user._id ? 'Yo' : message.name }</p>
        <p className="msg-text">{message.message}</p>
    </div>
))}
```

---

# Partidas Privadas

> Ejemplo en React:
> - Pagina: [PrivateBoard.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/PrivateBoard/PrivateBoard.jsx)
> - Funciones: [PrivateBoardFunctions.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/PrivateBoard/PrivateBoardFunctions.jsx)

A una partida privada se puede acceder de dos modos distintos (1.1.1. y 1.1.2.):

**1. Acceso a partida privada**

**1.1. Petición**

**1.1.1. Creación de partida privada**

```js
// userId es del usuario que solicita
socket.emit("create private board", { body: { name: ..., 
                                              password: ...,
                                              bankLevel: ...,
                                              numPlayers: ...,
                                              bet: ...,
                                              userId: ... }})
```

**1.1.2. Petición de entrada a partida privada**

```js
// userId es del usuario que solicita
socket.emit("enter private board", { body: { name: ..., 
                                             password: ...,
                                             userId: ... }})
```

**1.2. Respuesta**: solo se recibe respuesta en caso de error. Si el usuario queda esperando correctamente a jugadores para comenzar la partida, no se recibe respuesta alguna.

```js
socket.on("error", (args) => {
   // Campos de args: status, message
}
```

**2. Recibo de evento de inicio de partida**: se recibe el siguiente evento significando esto que ya existe el número mínimo de jugadores necesario para comenzar la partida

```js
socket.on("starting private board", (boardId) => {
   ...
}
```

**3. Partida establecida**: una vez se tiene el boardId, se deberá hacer una petición corriente a la BD: boardById (ver Documentación). Si el usuario tiene el campo guest a **true**, entonces este tendrá que emitir el siguiente evento:

```js
socket.emit("players private ready", { body: { boardId: ... } })
```

**4. Inicio de ronda**: la partida está lista para comenzar. A partir del momento en el que los usuarios reciben este evento, tendrán 30 segundos para jugar y confirmar su jugada (en el siguiente punto se explica cómo se juega y confirma):

``` js
// Contenido de initCards: Es un vector de:

userId: // id del usuario. En el caso de que sea la información inicial de la banca será "Bank"
cards: // es un vector de cards (2 cartas en los jugadores y 1 carta en la banca)
totalCards: // es un entero que representa la puntuación de las cartas iniciales
blackJack: // true si en cards hay blackJack. Es decir, si esas dos cartas suman 21. (Habrá que "esconder" todos los botones, puesto que la jugada se habrá confirmado)

```
```js
socket.on("play hand", (initCards) => {
      // Rellenar información inicial de los jugadores. Rellenar solamente la primera mano
}) 
```

**5. Realizar jugada**: existen todas estas funciones disponibles en la Documentación del Backend. Recalcar que estas funciones NO usan Socket.io. Aquí se hace un breve resumen:

- **drawCard**: devuelve una carta, es decir, el usuario solicita una carta.
- **double**: se dobla la apuesta, se recibe una carta y se planta el jugador (no deberá pedir plantarse porque ya se ha planteado). Solo es posible de realizar en la primera jugada (no se ha realizado ninguna acción). **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de doblar no estuviera presente cuando no se puede realizar la acción. Tener en cuenta que si se divide una jugada, se puede doblar en la primera acción de cada una de las dos jugadas divididas.
- **split**: si las dos cartas iniciales son iguales, se podrá tener dos jugadas en la misma mano. Una mano dividida no puede volver a ser dividida. **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de dividir no estuviera presente cuando no se puede realizar la acción.
- **stick**: confirma la jugada.

**6. Eliminación usuarios inactivos**: si algún usuario ha sido eliminado por dos jugadas inactivo, se recibirá este evento informando de qué usuarios han sido expulsados. Este evento solo se recibirá por tanto si algún usuario es expulsado.

```js
socket.emit("players deleted", (playersToDelete) => {
   // playersToDelete es un vector de userId
})
```

Si uno de los usuarios expulsados eres tú mismo, en Frontend deberá de salirse de la partida.

**7. Recibo de resultados de mano**: se recibe el resultado de la mano finalizada en el siguiente.

``` js
// Contenido de results: Es un vector de:

userId:      // Id del usuario
userNick:   // Nick del usuario
cards:    // [[ cards ]]  Es un vector de vectores de cartas. Es decir habrá: cards[0] (cartas mano 1) y cards[1] (cartas mano 2). 
//Si está alguno de los vectores vacío significa que el jugador no ha confirmado dicha la jugada (no actualizar info dicho jugador, sino en vez de seguir con las cartas iniciales del jugador, se actualizará y se perderá dicha información)
total:   // [ totalCards ]   Es un vector de enteros. Es decir: total[0] (puntuación cartas mano 1) y total[1] (puntuación cartas mano 2)
coinsEarned:   // [ coinsEarned ]  Es un vector de enteros. Es decir: coinsEarned[0] (monedas ganadas en la mano 0) y coinsEarned[1] (monedas ganadas en la mano 1)
currentCoins: es un entero. Las monedas que tiene actualmente el usuario.

// Una componente del vector results será así:

userId: "Bank",   // Id banca
userNick: "Bank",     // Nick banca
cards:   // [ cards ]  Las cartas que tiene la banca después de su jugada. (Es un vector de cartas)
total:  // Es la puntuación de dichas cartas

```

```js
socket.on("hand results", (results) => {
....
}
```

**8.** Mientras que no se reciba el evento del punto 9, se volverá al del punto 4.

**9. Fin de partida**: se recibe el evento que indica fin de partida.
```js
socket.on("finish board", () => {
....
})
```

---

# Partidas Públicas

> Ejemplo en React:
> - Pagina: [PublicBoard.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/PublicBoard/PublicBoard.jsx)
> - Funciones: [PublicBoardFunctions.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/PublicBoard/PublicBoardFunctions.jsx)

**1. Acceso a partida pública**

**1.1. Petición de entrada a partida pública**

```js
// userId es del usuario que solicita
socket.emit("enter public board", { body: { typeId: ..., 
                                            userId: ... }})
```

**1.2. Respuesta**: solo se recibe respuesta en caso de error. Si el usuario queda esperando correctamente a jugadores para comenzar la partida, no se recibe respuesta alguna.

```js
socket.on("error", (args) => {
   // Campos de args: status, message
}
```

**2. Recibo de evento de inicio de partida**: se recibe el siguiente evento significando esto que ya existe el número mínimo de jugadores necesario para comenzar la partida

```js
socket.on("starting public board", (boardId) => {
   ...
}
```

**3. Partida establecida**: una vez se tiene el boardId, se deberá hacer una petición corriente a la BD: boardById (ver Documentación). Si el usuario tiene el campo guest a **true**, entonces este tendrá que emitir el siguiente evento:

```js
socket.emit("players public ready", { body: { boardId: ... } })
```

**4. Inicio de ronda**: la partida está lista para comenzar. A partir del momento en el que los usuarios reciben este evento, tendrán 30 segundos para jugar y confirmar su jugada (en el siguiente punto se explica cómo se juega y confirma):

``` js
// Contenido de initCards: Es un vector de:

userId: // id del usuario. En el caso de que sea la información inicial de la banca será "Bank"
cards: // es un vector de cards (2 cartas en los jugadores y 1 carta en la banca)
totalCards: // es un entero que representa la puntuación de las cartas iniciales
blackJack: // true si en cards hay blackJack. Es decir, si esas dos cartas suman 21. (Habrá que "esconder" todos los botones, puesto que la jugada se habrá confirmado)

```
```js
socket.on("play hand", (initCards) => {
      // Rellenar información inicial de los jugadores. Rellenar solamente la primera mano
}) 
```

**5. Realizar jugada**: existen todas estas funciones disponibles en la Documentación del Backend. Recalcar que estas funciones NO usan Socket.io. Aquí se hace un breve resumen:

- **drawCard**: devuelve una carta, es decir, el usuario solicita una carta.
- **double**: se dobla la apuesta, se recibe una carta y se planta el jugador (no deberá pedir plantarse porque ya se ha planteado). Solo es posible de realizar en la primera jugada (no se ha realizado ninguna acción). **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de doblar no estuviera presente cuando no se puede realizar la acción. Tener en cuenta que si se divide una jugada, se puede doblar en la primera acción de cada una de las dos jugadas divididas.
- **split**: si las dos cartas iniciales son iguales, se podrá tener dos jugadas en la misma mano. Una mano dividida no puede volver a ser dividida. **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de dividir no estuviera presente cuando no se puede realizar la acción.
- **stick**: confirma la jugada.

**6. Eliminación usuarios inactivos**: si algún usuario ha sido eliminado por dos jugadas inactivo, se recibirá este evento informando de qué usuarios han sido expulsados. Este evento solo se recibirá por tanto si algún usuario es expulsado.

```js
socket.emit("players deleted", (playersToDelete) => {
   // playersToDelete es un vector de userId
})
```

Si uno de los usuarios expulsados eres tú mismo, en Frontend deberá de salirse de la partida.

**7. Recibo de resultados de mano**: se recibe el resultado de la mano finalizada en el siguiente.

``` js
// Contenido de results: Es un vector de:

userId:      // Id del usuario
userNick:   // Nick del usuario
cards:    // [[ cards ]]  Es un vector de vectores de cartas. Es decir habrá: cards[0] (cartas mano 1) y cards[1] (cartas mano 2). 
//Si está alguno de los vectores vacío significa que el jugador no ha confirmado dicha la jugada (no actualizar info dicho jugador, sino en vez de seguir con las cartas iniciales del jugador, se actualizará y se perderá dicha información)
total:   // [ totalCards ]   Es un vector de enteros. Es decir: total[0] (puntuación cartas mano 1) y total[1] (puntuación cartas mano 2)
coinsEarned:   // [ coinsEarned ]  Es un vector de enteros. Es decir: coinsEarned[0] (monedas ganadas en la mano 0) y coinsEarned[1] (monedas ganadas en la mano 1)
currentCoins: es un entero. Las monedas que tiene actualmente el usuario.

// Una componente del vector results será así:

userId: "Bank",   // Id banca
userNick: "Bank",     // Nick banca
cards:   // [ cards ]  Las cartas que tiene la banca después de su jugada. (Es un vector de cartas)
total:  // Es la puntuación de dichas cartas

```

```js
socket.on("hand results", (results) => {
....
}
```

**8.** Mientras que no se reciba el evento del punto 9, se volverá al del punto 4.

**9. Fin de partida**: se recibe el evento que indica fin de partida.

```js
socket.on("finish board", () => {
....
})
```

---

# Partidas de Torneo

> Ejemplo en React:
> - Pagina: [TournamentBoard.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/TournamentBoard/TournamentBoard.jsx)
> - Funciones: [TournamentBoardFunctions.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/TournamentBoard/TournamentBoardFunctions.jsx)

**1. Acceso a partida de torneo**

**1.1. Petición de entrada a partida de torneo**

```js
// userId es del usuario que solicita
socket.emit("enter tournament board", { body: { tournamentId: tournamentID, 
                                                userId: userID }})
```

**1.2. Respuesta**: solo se recibe respuesta en caso de error. Si el usuario queda esperando correctamente a jugadores para comenzar la partida, no se recibe respuesta alguna.

```js
socket.on("error", (args) => {
   // Campos de args: status, message
}
```

**2. Recibo de evento de inicio de partida**: se recibe el siguiente evento significando esto que ya existe el número mínimo de jugadores necesario para comenzar la partida

```js
socket.on("starting tournament board", (boardId) => {
   ...
}
```

**3. Partida establecida**: una vez se tiene el boardId, se deberá hacer una petición corriente a la BD: boardById (ver Documentación). Si el usuario tiene el campo guest a **true**, entonces este tendrá que emitir el siguiente evento:

```js
socket.emit("players tournament ready", { body: { boardId: ... } })
```

**4. Inicio de ronda**: la partida está lista para comenzar. A partir del momento en el que los usuarios reciben este evento, tendrán 30 segundos para jugar y confirmar su jugada (en el siguiente punto se explica cómo se juega y confirma):

``` js
// Contenido de initCards: Es un vector de:

userId: // id del usuario. En el caso de que sea la información inicial de la banca será "Bank"
cards: // es un vector de cards (2 cartas en los jugadores y 1 carta en la banca)
totalCards: // es un entero que representa la puntuación de las cartas iniciales
blackJack: // true si en cards hay blackJack. Es decir, si esas dos cartas suman 21. (Habrá que "esconder" todos los botones, puesto que la jugada se habrá confirmado)

```
```js
socket.on("play hand", (initCards) => {
   // Rellenar información inicial de los jugadores. Rellenar solamente la primera mano
}) 
```

**5. Realizar jugada**: existen todas estas funciones disponibles en la Documentación del Backend. Recalcar que estas funciones NO usan Socket.io. Aquí se hace un breve resumen:

- **drawCard**: devuelve una carta, es decir, el usuario solicita una carta.
- **stick**: confirma la jugada.
**IMPORTANTE**: el double y el split no se pueden realizar en partidas de torneo.

**6. Eliminación usuarios inactivos**: si algún usuario ha sido eliminado por dos jugadas inactivo, se recibirá este evento informando de qué usuarios han sido expulsados. Este evento solo se recibirá por tanto si algún usuario es expulsado.

```js
socket.emit("players deleted", (playersToDelete) => {
   // playersToDelete es un vector de userId
})
```

Si uno de los usuarios expulsados eres tú mismo, en Frontend deberá de salirse de la partida.

**7. Recibo de resultados de mano**: se recibe el resultado de la mano finalizada en el siguiente evento.

``` js
// Contenido de results: Es un vector de:

userId:      // Id del usuario
userNick:   // Nick del usuario
cards:    // [ cards ]  Es un vector de cartas. 
//Si está vacío significa que el jugador no ha confirmado la jugada (no actualizar info dicho jugador, sino en vez de seguir con las cartas iniciales del jugador, se actualizará y se perderá dicha información)
total:   // Puntuación de la mano
lives: // Vidas que le quedan al jugador. (Pueden ser 0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4). Las vidas iniciales son 4

// Una componente del vector results será así:

userId: "Bank",   // Id banca
userNick: "Bank",     // Nick banca
cards:   // [ cards ]  Las cartas que tiene la banca después de su jugada. (Es un vector de cartas)
total:  // Es la puntuación de dichas cartas

```

```js
socket.on("hand results", (results) => {
....
}
```

**8.** Mientras que no se reciba el evento del punto 9, se volverá al del punto 4.

**9. Fin de partida**: se recibe el evento que indica fin de partida.
```js
socket.on("finish board", () => {
....
})
```

---

# Partidas Solitarias

## Ejemplo en Partida solitario:
> - Pagina: [SingleBoard.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/SingleBoard/SingleBoard.jsx)
> - Funciones: [SingleBoardFunctions.jsx](https://github.com/UNIZAR-30226-2024-07/Frontend_Web/blob/main/src/Pages/SingleBoard/SingleBoardFunctions.jsx)

**1. Acceso a partida solitaria**

**1.1. Petición de entrada a partida pública**

```js
// userId es del usuario que solicita
socket.emit("enter single board", { body: { bankLevel: ..., 
                                            userId: ... }})
```

**1.2. Respuesta**: solo se recibe respuesta en caso de error. Si el usuario queda esperando correctamente a jugadores para comenzar la partida, no se recibe respuesta alguna.

```js
socket.on("error", (args) => {
   // Campos de args: status, message
}
```

**2. Recibo de evento de inicio de partida**: se recibe el siguiente evento significando esto que la api está lista

```js
socket.on("starting single board", (boardId) => {
   ...
}
```

**3. Partida establecida**: una vez se tiene el boardId, se tendrá que emitir el siguiente evento:

```js
socket.emit("players single ready", { body: { boardId: ... } })
```

**4. Inicio de ronda**: la partida está lista para comenzar. A partir del momento en el que los usuarios reciben este evento, tendrán 30 segundos para jugar y confirmar su jugada (en el siguiente punto se explica cómo se juega y confirma):

``` js
// Contenido de initCards: Es un vector de:

userId: // id del usuario. En el caso de que sea la información inicial de la banca será "Bank"
cards: // es un vector de cards (2 cartas en los jugadores y 1 carta en la banca)
totalCards: // es un entero que representa la puntuación de las cartas iniciales
blackJack: // true si en cards hay blackJack. Es decir, si esas dos cartas suman 21. (Habrá que "esconder" todos los botones, puesto que la jugada se habrá confirmado)

```
```js
socket.on("play hand", (initCards) => {
      // Rellenar información inicial de los jugadores. Rellenar solamente la primera mano
}) 
```

**5. Realizar jugada**: existen todas estas funciones disponibles en la Documentación del Backend. Recalcar que estas funciones NO usan Socket.io. Aquí se hace un breve resumen:

- **drawCard**: devuelve una carta, es decir, el usuario solicita una carta.
- **double**: se dobla la apuesta, se recibe una carta y se planta el jugador (no deberá pedir plantarse porque ya se ha planteado). Solo es posible de realizar en la primera jugada (no se ha realizado ninguna acción). **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de doblar no estuviera presente cuando no se puede realizar la acción. Tener en cuenta que si se divide una jugada, se puede doblar en la primera acción de cada una de las dos jugadas divididas.
- **split**: si las dos cartas iniciales son iguales, se podrá tener dos jugadas en la misma mano. Una mano dividida no puede volver a ser dividida. **IMPORTANTE**: sería conveniente que Frontend se encargara de que el botón de dividir no estuviera presente cuando no se puede realizar la acción.
- **stick**: confirma la jugada.

**6. Recibo de resultados de mano**: se recibe el resultado de la mano finalizada en el siguiente.

``` js
// Contenido de results: Es un vector de:

userId:      // Id del usuario
userNick:   // Nick del usuario
cards:    // [[ cards ]]  Es un vector de vectores de cartas. Es decir habrá: cards[0] (cartas mano 1) y cards[1] (cartas mano 2). 
//Si está alguno de los vectores vacío significa que el jugador no ha confirmado dicha la jugada (no actualizar info dicho jugador, sino en vez de seguir con las cartas iniciales del jugador, se actualizará y se perderá dicha información)
total:   // [ totalCards ]   Es un vector de enteros. Es decir: total[0] (puntuación cartas mano 1) y total[1] (puntuación cartas mano 2)
coinsEarned:   // [ coinsEarned ]  Es un vector de enteros. Es decir: coinsEarned[0] (monedas ganadas en la mano 0) y coinsEarned[1] (monedas ganadas en la mano 1)
currentCoins: es un entero. Las monedas que tiene actualmente el usuario.

// No es necesario guardar las monedas ganadas ni las currentCoins. Pero lo pongo que devuelve eso porque realmente lo devuelve.

// Una componente del vector results será así:

userId: "Bank",   // Id banca
userNick: "Bank",     // Nick banca
cards:   // [ cards ]  Las cartas que tiene la banca después de su jugada. (Es un vector de cartas)
total:  // Es la puntuación de dichas cartas

```

```js
socket.on("hand results", (results) => {
....
}
```

**7.** Mientras que el jugador no se vaya de la partida seguirá jugando. Para salirse de la partida:

```js
// Función para abandonar la partida
// Redirige a la pantalla home del usuario (PageDashboard)
export const leave = async(event, boardId, navigate) => {
    event.preventDefault()
    try {
        const response = await axios.put('/singleBoard/leaveBoard/' + boardId)
        if (response.status !== 200) {
            console.log("Fallo: ", response);
            throw new Error('Error', response);
        } else {
            navigate(constants.root + 'PageDashboard')
        }
    } catch (e) {
        console.error("Error:", e)
    }
}
```