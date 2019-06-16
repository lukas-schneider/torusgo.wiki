# Torusgo Network Protocol v1.0

This protocol is based on a socket.io implementation, but may be implemented on any TCP/IP like technology.

## Sessions

A _session_ starts after the connection is established. The server accepts any incoming connections without authentication.

A session ends when either client or server terminate the connection, or when the connection times out. After that, no information concerning the client is persisted on the server. If the same client reconnects, or establishes multiple connections, the server does not identify the two connections as the same client.

## Session State

Server and client keep track of the session's _state_. Depending on the state, different actions are or aren't available.

* **Idle**: The client is not _observing_ or _playing in_ any game. Available actions are **watch** and **create**.
* **Observing** (w.r.t. a game instance): The client is observing, i.e. getting updates about a game, but not currently a player in the game. Available actions are **watch**, **join**, **leave** and **create**.
* **Playing** (w.r.t. a game instance and role): The client is currently playing in a game as white or black. Available actions are **watch**, **leave** and **create**, as well as **move** and **resign**.

On disconnect, the server removes the client from the game it is currently playing in, if any.

## Events

An _event_ consists of a name and a payload. The name is a string, while the payload is a serialized JSON Object.

