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
### Client
```python
import socket

s = socket.socket()
host = socket.gethostname()  # Replace with server's IPv4 string (e.g., '192.168.1.x') if running across two devices
port = 60000

s.connect((host, port))
s.send("Hello server!".encode())

with open('received_file', 'wb') as f:
    while True:
        print('receiving data...')
        data = s.recv(1024)
        print('data=%s' % data)
        if not data:
            break
        f.write(data)

print('Successfully got the file')
s.close()
print('connection closed')
```
### Server

```python
import socket

port = 60000
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

host = '0.0.0.0'
s.bind((host, port))
s.listen(5)

print(f'Server listening on port {port}...')

while True:
    conn, addr = s.accept()
    print('Got connection from', addr)
    data = conn.recv(1024)
    print('Server received', repr(data))

    filename = 'mytext.txt'
    try:
        with open(filename, 'rb') as f:
            l = f.read(1024)
            while l:
                conn.sendall(l)
                print('Sent', repr(l))
                l = f.read(1024)
        print('Done sending')
    except FileNotFoundError:
        print(f'Error: {filename} not found in the current directory.')
    finally:
        conn.close()
```
## OUPUT
<img width="1916" height="975" alt="3 c 1" src="https://github.com/user-attachments/assets/677a0388-af07-4385-8cfa-75a346ba564f" />

<img width="1917" height="1018" alt="3 c 2" src="https://github.com/user-attachments/assets/7c88d9e0-b18e-482c-bb3d-4b715139408e" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
