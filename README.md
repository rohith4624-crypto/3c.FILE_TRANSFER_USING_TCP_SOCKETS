# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
server
```
import socket

s = socket.socket()
host = socket.gethostname()
port = 60000

s.bind((host, port))
s.listen(5)

print("Server waiting...")

while True:
    conn, addr = s.accept()
    print("Client connected:", addr)

    data = conn.recv(1024)
    print("Server received:", data.decode())

    filename = 'mytext.txt'

    with open(filename, 'rb') as f:
        file_data = f.read()
        conn.sendall(file_data)

    print("File sent successfully")

    conn.shutdown(socket.SHUT_WR)
    conn.close()
    break

s.close()
```
client
```
import socket

s = socket.socket()
host = socket.gethostname()
port = 60000

s.connect((host, port))

s.send("Hello server!".encode())

with open('received_file.txt', 'wb') as f:
    while True:
        data = s.recv(1024)

        if not data:
            break

        f.write(data)

print("Successfully received the file")
s.close()
print("Connection closed")
```
## OUPUT
<img width="638" height="234" alt="image" src="https://github.com/user-attachments/assets/98499cd8-0bf0-4386-ad68-92ab0ae5bbea" />
<img width="565" height="202" alt="image" src="https://github.com/user-attachments/assets/dba5aa1c-e8f3-437a-a127-820cb66bd75c" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
