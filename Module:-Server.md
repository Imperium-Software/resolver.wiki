This will be filled with documentation soon :P

# Classes

## SATServer
The server listens for new incoming connections and creates a new thread for each new connection. A higher module can request this server to broadcast data to all connected clients or send data to a single client. Clients can also send requests which will then be passed to a higher module through the server.

## ClientThread
A thread class that will facilitate communication between a client and the server.

## BColors
