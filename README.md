# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
### Serevr:
```
import os
import socket

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
INDEX_FILE = os.path.join(BASE_DIR, "index.html")

HOST = "localhost"
PORT = 8080

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind((HOST, PORT))
server.listen(5)

print(f"Server is running on {HOST}:{PORT}")
print("Serving file:", INDEX_FILE)
print("Waiting for clients... (press Ctrl+C to stop)")

try:
    while True:                      
        conn, addr = server.accept()
        print("\nClient connected:", addr)

        request = conn.recv(1024).decode(errors="replace")
        print("Request received:")
        print(request.split("\r\n")[0])          
        try:
            with open(INDEX_FILE, "rb") as f:
                body = f.read()
            status = "200 OK"
        except FileNotFoundError:
            body = b"<h1>404 - index.html not found</h1>"
            status = "404 Not Found"

        response = (
            f"HTTP/1.1 {status}\r\n"
            "Content-Type: text/html; charset=utf-8\r\n"
            f"Content-Length: {len(body)}\r\n"
            "Connection: close\r\n"
            "\r\n"
        ).encode() + body

        conn.sendall(response)
        print("Webpage sent:", status)
        conn.close()
except KeyboardInterrupt:
    print("\nServer stopped.")
finally:
    server.close()
```
### Client:
```
import os
import socket
import subprocess
import webbrowser
from pathlib import Path

BASE_DIR = os.path.dirname(os.path.abspath(__file__))

HOST = "localhost"
PORT = 8080


def dechunk(body: bytes) -> bytes:
    """Remove chunk markers (like 241 and 0) from a chunked response body."""
    out = b""
    while body:
        size_line, _, body = body.partition(b"\r\n")
        size_text = size_line.split(b";")[0].strip()
        if not size_text:
            break
        size = int(size_text, 16)
        if size == 0:
            break
        out += body[:size]
        body = body[size + 2:]
    return out


print(f"Connecting to {HOST}:{PORT} ...")
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.settimeout(10)

try:
    client.connect((HOST, PORT))
except ConnectionRefusedError:
    print("Could not connect. Is server.py running? Start it first.")
    raise SystemExit(1)

request = f"GET / HTTP/1.1\r\nHost: {HOST}\r\nConnection: close\r\n\r\n"
client.sendall(request.encode())

data = b""
while True:
    part = client.recv(4096)
    if not part:
        break
    data += part
client.close()

if b"\r\n\r\n" not in data:
    print("Invalid response from server:", data)
    raise SystemExit(1)

headers, webpage = data.split(b"\r\n\r\n", 1)
print("Response headers:")
print(headers.decode(errors="replace"))

if b"transfer-encoding: chunked" in headers.lower():
    webpage = dechunk(webpage)

filename = os.path.join(BASE_DIR, "download.html")
with open(filename, "wb") as f:
    f.write(webpage)

filepath = Path(filename).resolve()
print("\nSaved to:", filepath)
print("Page content:")
print(webpage.decode(errors="replace"))

file_uri = filepath.as_uri()
if os.name == "nt":
    subprocess.Popen(["cmd", "/c", "start", "msedge", file_uri])
else:
    webbrowser.open(file_uri)
print("Webpage opened in browser!")
```

## OUTPUT
<img width="2852" height="1704" alt="image" src="https://github.com/user-attachments/assets/3e28a269-8bf5-49bd-84b4-e995b69935c4" />
<img width="2866" height="1702" alt="image" src="https://github.com/user-attachments/assets/e1528a0e-9571-4a9c-bda8-bcba7f314c29" />


## Result
Thus the socket for HTTP for web page upload and download created and Executed
