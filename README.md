## Developed by :  Nirmal.M
## Reg : 212225040282
# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
## server.py
```
import socket

s = socket.socket()

s.bind(('localhost', 8001))

s.listen(5)

print("Server is waiting for connection...")

conn, addr = s.accept()

print("Connected with", addr)

data = conn.recv(1024).decode()

print("Client says:", data)

conn.send("Hello Client".encode())

conn.close()
s.close()
```
## Client.py
```
import socket

s = socket.socket()

s.connect(('localhost', 8001))

print("Connected to server")

s.send("Hello Server".encode())

data = s.recv(1024).decode()

print("Server says:", data)

s.close()
```
<img width="1920" height="1080" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/6ad392ee-cad4-4eb8-9cf8-67aa0e7207b2" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
