# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
### Server Program:
```
import socket

s = socket.socket()
s.bind(('localhost', 12345))
s.listen(1)

print("Server waiting...")
c, addr = s.accept()
print("Client connected")

while True:
    msg = c.recv(1024).decode()

    if msg == "exit":
        break

    print("Client:", msg)
    c.send(msg.encode())

c.close()
s.close()

```
### client program:
```
import socket

s = socket.socket()
s.connect(('localhost', 12345))

while True:
    msg = input("Enter message: ")
    s.send(msg.encode())

    if msg == "exit":
        break

    data = s.recv(1024).decode()
    print("Echo:", data)

s.close()
```
## OUPUT
<img width="778" height="255" alt="Screenshot 2026-11-21 091318" src="https://github.com/user-attachments/assets/d3091937-e2ec-47b2-9e33-b7328c393f7d" />
<img width="765" height="298" alt="image" src="https://github.com/user-attachments/assets/514d416c-7de7-4bf4-9e78-5581cf16dd94" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
