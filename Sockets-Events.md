# Sockets/Events
This page is a list of all the socket events we have in the project.
## Miscellaneous
| Name        | From   | Description                                                                                              |
|-------------|--------|----------------------------------------------------------------------------------------------------------|
| new-session | Server | Whenever the server receive a request, it checks for sessionId expiration and sends new one accordingly. |

## Index Events
| Name           | From   | Description                                                                       |
|----------------|--------|-----------------------------------------------------------------------------------|
| update-profile | Client | Client tells server his new profile preferences (username, character tweaks, ...) |

## Room Events
| Name                 | From   | Description                                                                 |
|----------------------|--------|-----------------------------------------------------------------------------|
| create-room          | Client | Client tells server he wants to create his own room.                        |
| join-room            | Client | Upon clicking a room link, client tells server he wants to get in the room. |
| new-room             | Server | Updates the client when a new room is created.                              |
| receive-drawing      | Server | Server broadcasts to clients the drawing received.                          |
| receive-message-room | Server | Server broadcasts to clients the message received.                          |
| send-drawing         | Client | Client sends to server the drawing he made.                                 |
| send-message-room    | Client | Client sends to server the message he wrote.                                |
| update-room          | Server | Server gives new informations about the room to clients (newcomers, ...)    |