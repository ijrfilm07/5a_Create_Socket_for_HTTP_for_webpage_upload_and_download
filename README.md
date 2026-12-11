# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm
1. Start the program.
2. Import the socket module in Python.
3. Create a socket on the server side using the socket module.
4. Bind the server socket to the IP address and port number.
5. Make the server listen for incoming client connections.
6. Accept the client connection and receive the HTTP request.
7. If the request is GET, read the HTML webpage and send it to the client.
8. If the request is POST, receive the data from the client and save it into a file.
9. Send an HTTP response to the client indicating successful upload or download.
10. Close the client connection.
11. Stop the program.

## Program 
## server.py
```

import socket

s = socket.socket()
s.bind(("127.0.0.1", 12345))
s.listen(5)

print("HTTP Server running...")

while True:
    c, addr = s.accept()
    print("Client connected:", addr)

    request = b""

    while b"\r\n\r\n" not in request:
        request += c.recv(1)

    headers, body = request.split(b"\r\n\r\n", 1)
    headers = headers.decode()

    if "GET" in headers:
        with open("index.html", "r") as f:
            data = f.read()

        response_body = data.encode()

        response = (
            "HTTP/1.1 200 OK\r\n"
            "Content-Type: text/html\r\n"
            "Content-Length: " + str(len(response_body)) + "\r\n"
            "Connection: close\r\n\r\n"
        ).encode() + response_body

        c.sendall(response)
        print("Webpage sent successfully!")

    elif "POST" in headers:
        content_length = 0

        for line in headers.split("\r\n"):
            if line.lower().startswith("content-length:"):
                content_length = int(line.split(":")[1].strip())

        while len(body) < content_length:
            body += c.recv(content_length - len(body))

        with open("upload.txt", "wb") as f:
            f.write(body[:content_length])

        response_body = b"File Uploaded Successfully"

        response = (
            "HTTP/1.1 200 OK\r\n"
            "Content-Type: text/plain\r\n"
            "Content-Length: " + str(len(response_body)) + "\r\n"
            "Connection: close\r\n\r\n"
        ).encode() + response_body

        c.sendall(response)
        print("File uploaded successfully!")

    c.close()

```

## client.py
```

import socket

s = socket.socket()
s.connect(("127.0.0.1", 12345))

ch = input("1. Download  2. Upload: ")

if ch == "1":
    req = (
        "GET / HTTP/1.1\r\n"
        "Host: localhost\r\n"
        "Connection: close\r\n\r\n"
    )

    s.sendall(req.encode())

    data = b""
    while True:
        part = s.recv(1024)
        if not part:
            break
        data += part

    print(data.decode())

else:
    msg = input("Enter data to upload: ")
    body = msg.encode()

    req = (
        "POST / HTTP/1.1\r\n"
        "Host: localhost\r\n"
        "Content-Length: " + str(len(body)) + "\r\n"
        "Content-Type: text/plain\r\n"
        "Connection: close\r\n\r\n"
    ).encode() + body

    s.sendall(req)

    data = b""
    while True:
        part = s.recv(1024)
        if not part:
            break
        data += part

    print(data.decode())

s.close()

```

## index.html
```

<html>
<head>
    <title>My Page</title>
</head>
<body>
    <h1>Hello from HTTP Server</h1>
    <p>This page is sent from Python socket server.</p>
</body>
</html>

```

## OUTPUT
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/e74a0ad5-38c2-4af3-9325-cf8f9b1d63d7" />
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/4560874b-a27e-4bbd-b007-9707132bcfcd" />


## Result
Thus the socket for HTTP for web page upload and download created and Executed
