# Socket File Transfer over TCP and UDP

A Python client–server file downloader with separate TCP and UDP implementations. Each client watches an `input.txt` request list and saves completed files under `downloads/`.

![Verified loopback transfers over TCP and UDP with byte-for-byte matches](docs/images/demo.png)

[Course report (PDF)](Report.pdf) · [TCP implementation](SOURCE/TCP/) · [UDP implementation](SOURCE/UDP/) · [License](LICENSE)

## Tech Stack

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white">
  <img alt="TCP sockets" src="https://img.shields.io/badge/TCP%20sockets-006D77?style=for-the-badge">
  <img alt="UDP sockets" src="https://img.shields.io/badge/UDP%20sockets-5B4B8A?style=for-the-badge">
</p>

## Try a local transfer

Use Python 3.12+ and start the server and client from their respective folders. From the repository root, start the TCP server in one terminal:

~~~sh
cd SOURCE/TCP/Server
mkdir -p server_files
printf 'FIT@HCMUS socket transfer demo
' > server_files/demo.txt
python3 server.py
~~~

In a second terminal, from the repository root:

~~~sh
cd SOURCE/TCP/Client
mkdir -p downloads
printf 'demo.txt
' > input.txt
python3 client.py
~~~

Enter `127.0.0.1` for the server and `6264` for the port, then look for `downloads/demo.txt`. For UDP, repeat with the matching `SOURCE/UDP/` folders. The bundled server scripts bind to all local interfaces on port 6264. Both transports were verified here on loopback with a byte-for-byte comparison.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Connect and request the file list
    S-->>C: Return available names and sizes
    C->>S: Request chunks for a file in input.txt
    S-->>C: Send chunk data
    Note over C: Reassemble and save to downloads/
~~~
