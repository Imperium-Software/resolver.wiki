POLL is a command that is used by a client to explicitly require progress from the server. Although the server is designed to push progress periodically, a client may want immediate progress at some point. A server instance receiving the command POLL will assume that the request is referring to the current, or most recently running, GASAT session.

POLL takes no parameters. An example POLL request may look as follows:

```
{
   "POLL" : {}
}
#
```