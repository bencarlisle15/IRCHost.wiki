As mentioned in the requests protocol section, there are 4 types of requests: register, login, send_message, and ping. Each have slightly differing protocols.

In this guide, the single quotes in 'data' symbolize that it is a string, if there are no quotes then it is a variable with the specified information. ['data'] symbolizes the string data, being encoded with an aes key and ('data') symbolizes the string data being encoded with an rsa key.

Note: this guide talks about validity among requests, if a request is created correctly, this should not be needed.

A request should always be a json string containing a rsa encrypted indentifier (could either be an aes key or a username, and an aes encrypted data section.