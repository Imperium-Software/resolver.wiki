# Classes

## SATServer
The server listens for new incoming connections and creates a new thread for each new connection. A higher module can request this server to broadcast data to all connected clients or send data to a single client. Clients can also send requests which will then be passed to a higher module through the server.

### Class Fields
* `socket` - The socket that accepts new connections from clients.
* `thread_id_iter` - The field that keeps track of the next thread ID to assign to a new _ClientThread_.
* `lock` - A thread lock.
* `threads` - An array that holds references to all created _ClientThread_'s.

### Class Methods
* `run()` - The implementation of the inherited run method from the Thread class. Listens for new connections and creates a ClientThread when a client connects and appends it to the _threads_ array.
* `push_to_all(msg)` - Broadcasts a message(msg) to all connected clients.
* `push_to_one(thread_id, msg)` - Sends a message to a single client provided the thread's id on which the connection to the client is open.
* `process_message_from_client(msg)` - Passes a message to the DSL interpreter(or whatever the correct term for it is) to be interpreted.
* `get_port()` - Returns the port on which the server is running on.
* `remove_thread(thread_id)` - Sets a thread given its _thread_id_ in the _threads_ array to _None_ to mark it as closed.
* `close()` - Terminates server operation.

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

# Tests

So far this is the only test:
`
server_thread = SATServer("localhost", 55555)
    server_thread.start()
    sent = False
    print(BColors.HEADER + "Hello")
    while not sent:
        if len(server_thread.threads) == 2 and not sent:
            server_thread.push_to_all("Hello you two!")
            server_thread.push_to_one(1, "Hello number 1")
            server_thread.push_to_one(2, "Hello number 2")
            sent = True
            time.sleep(2)
            server_thread.threads[1].kill()
            time.sleep(2)
            server_thread.push_to_all("Hello you two!")
            server_thread.close()
`