This will be filled with documentation soon :P

# Classes

## SATServer
The server listens for new incoming connections and creates a new thread for each new connection. A higher module can request this server to broadcast data to all connected clients or send data to a single client. Clients can also send requests which will then be passed to a higher module through the server.

### Class Fields
* `socket` - The socket that accepts new connections from clients.
* `thread_id_iter` - The field that keeps track of the next thread id to assign to a new ClientThread.
* `lock` - A thread lock that 
* `threads` - An array that holds references to all created ClientThreads.

## ClientThread
A thread class that facilitates communication between a client and the server.

### Class Fields
* `conn` - A socket that has a open connection with a client.
* `thread_id` - A number which uniquely identifies a single ClientThread.
* `read_thread` - A thread that will run the `recv_from_client()` method to read data from the connected client asynchronously. 
* `server` - A reference to the server that is currently running.

### Class Methods
* `run()` - The implementation of the inherited run method from the Thread class. It runs the _recv_from_client()_ method in a thread. 
* `recv_from_client()` - Reads data sent by the client and pass it to the server's _process_message_from_client()_ method.
* `send_to_client(msg)` - Sends a message(msg) to the connected client.
* `kill()` - Closes the connection with the client.

## BColors
A simple class that defines console text formatting options as constants. It is used to format the servers logs.

### Constants
* `HEADER` - text is coloured pink
* `OKBLUE` - text is coloured blue
* `OKGREEN` - text is coloured blue
* `WARNING` - text is coloured yellow
* `FAIL` - text is coloured red
* `ENDC` - resets formatting to defaults
* `BOLD` - text is bolded
* `UNDERLINE` - text is underlined