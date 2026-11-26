## 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
## AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
SERVER PROGRAM:
```
import socket
s=socket.socket()
s.bind(('localhost',8001))
s.listen(5)
c,addr=s.accept()
while True:
    Client_msg=c.recv(1024).decode()
    c.send(Client_msg.encode())
```

CLIENT PROGRAM:
```
import socket
s=socket.socket()
s.connect(('localhost',8001))
while True:
    msg=input('Client>')
    s.send(msg.encode())
    print('Server>',s.recv(1024).decode())
```
## OUPUT
<img width="942" height="980" alt="image" src="https://github.com/user-attachments/assets/00e1d72d-794b-4f05-8c11-0e6506da672d" />


## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
# OUPUT


## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
