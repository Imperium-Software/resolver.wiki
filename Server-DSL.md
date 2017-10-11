This is the page where details of the server communication language are discussed.

## General Structure

All commands are structured as JSON objects of the form:

```
{
     "<COMMAND>" : {
          ...command parameters...         
     }
}
```

## Commands

The server and client require only a limited vocabulary when communicating with each other, the core communication is encapsulated in the following three commands:

- [[SOLVE]]
- [[POLL]]
- [[RESPONSE]]
