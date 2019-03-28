Overall there are 4 types of requests: register, login, send_message, and ping. Each have slightly differing protocols.

Each request is very straightforward with the exception of the ping request.
The ping request is used to let the server know that the client is still alive.
If a client does not ping the server every five seconds (between five and six), the session will end and the user will be logged out.


In this guide, the single quotes in 'data' symbolize that it is a string, if there are no quotes then it is a variable with the specified information.
['data'] symbolizes the string data, being encoded with an aes key and ('data') symbolizes the string data being encoded with an rsa key.


The register request:
A register request should be in the format `{'key':(aesKey),'data':[{'messageType':'register','user':user,'password':password}]}`

A login request should be in the format `{'user':(user),'data':[{'messageType':'login','user':user,'password':password}]}`

A send_message request should be in the format `{'user':(user),'data':[{'messageType':'sendMessage','from':user,'to':recipient,'message':message,'sessionId':sessionId}]}`

A ping request should be in the format `{'user':(user),'data':[{'messageType':'ping','sessionId':sessionId}]}`