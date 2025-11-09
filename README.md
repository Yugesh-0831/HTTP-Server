# TCP Client-Server Socket Programming (Windows)

A basic implementation of TCP client-server communication using Windows Sockets (Winsock) API in C++.

## 📋 Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Code Explanation](#code-explanation)
- [Compilation](#compilation)
- [Running the Programs](#running-the-programs)
- [Common Errors](#common-errors)
- [Next Steps](#next-steps)
- [Learning Resources](#learning-resources)

## 🔍 Overview

This project demonstrates fundamental socket programming concepts:
- **Server**: Listens for incoming connections on port 55555
- **Client**: Connects to the server on localhost (127.0.0.1)

The programs establish a TCP connection but don't yet send/receive data (that's the next step!).

## ✅ Prerequisites

- Windows OS (Windows 7 or later)
- C++ compiler (MinGW, MSVC, or Visual Studio)
- Basic C++ knowledge
- Understanding of networking concepts (helpful but not required)

## 📁 Project Structure

```
socket-programming/
├── server.cpp          # TCP server implementation
├── client.cpp          # TCP client implementation
└── README.md          # This file
```

## ⚙️ How It Works

### Server Workflow
```
1. Initialize Winsock (WSAStartup)
2. Create socket (socket)
3. Bind socket to IP:Port (bind)
4. Listen for connections (listen)
5. Accept client connection (accept)
6. [Future: Send/Receive data]
7. Close sockets and cleanup
```

### Client Workflow
```
1. Initialize Winsock (WSAStartup)
2. Create socket (socket)
3. Connect to server (connect)
4. [Future: Send/Receive data]
5. Close socket and cleanup
```

## 📚 Code Explanation

### Key Components

#### 1. Winsock Initialization
```cpp
WORD wVersionRequested = MAKEWORD(2, 2);
WSAStartup(wVersionRequested, &wsaData);
```
- Initializes the Winsock library
- Requests version 2.2 of Winsock
- Must be called before any socket operations

#### 2. Socket Creation
```cpp
SOCKET serverSocket = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
```
- `AF_INET`: IPv4 address family
- `SOCK_STREAM`: TCP socket (reliable, connection-oriented)
- `IPPROTO_TCP`: TCP protocol

#### 3. Socket Address Structure
```cpp
sockaddr_in service;
service.sin_family = AF_INET;
service.sin_addr.s_addr = inet_addr("127.0.0.1");
service.sin_port = htons(port);
```
- `sin_family`: Address family (IPv4)
- `sin_addr`: IP address (127.0.0.1 = localhost)
- `sin_port`: Port number (55555)
- `htons()`: Converts port to network byte order

#### 4. Server-Specific Operations

**Bind**: Attaches socket to an address
```cpp
bind(serverSocket, (SOCKADDR*)&service, sizeof(service));
```

**Listen**: Makes socket ready to accept connections
```cpp
listen(serverSocket, 1);  // Backlog of 1 connection
```

**Accept**: Blocks until a client connects
```cpp
acceptSocket = accept(serverSocket, NULL, NULL);
```

#### 5. Client-Specific Operation

**Connect**: Initiates connection to server
```cpp
connect(clientSocket, (SOCKADDR*)&service, sizeof(service));
```

## 🔨 Compilation

### Using MinGW (g++)
```bash
# Compile server
g++ server.cpp -o server.exe -lws2_32

# Compile client
g++ client.cpp -o client.exe -lws2_32
```

### Using Visual Studio
```bash
# Compile server
cl server.cpp ws2_32.lib

# Compile client
cl client.cpp ws2_32.lib
```

### Using CMake (Optional)
```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.10)
project(SocketProgramming)

add_executable(server server.cpp)
add_executable(client client.cpp)

target_link_libraries(server ws2_32)
target_link_libraries(client ws2_32)
```

## 🚀 Running the Programs

**Important**: Always start the server before the client!

### Step 1: Start the Server
```bash
./server.exe
```
Expected output:
```
Winsock initialized successfully!
The status: Running
Socket created successfully!
Socket bound successfully!
Listening on socket...
```

### Step 2: Start the Client (in another terminal)
```bash
./client.exe
```
Expected output:
```
Winsock initialized successfully!
The status: Running
Socket created successfully!
Socket connected successfully!
```

Server will then show:
```
Connection accepted!
```

## ❌ Common Errors

### Error 10061: Connection refused
- **Cause**: Server is not running or wrong IP/port
- **Solution**: Start server first, verify IP and port match

### Error 10048: Address already in use
- **Cause**: Port 55555 is already in use
- **Solution**: Close other programs using that port or change port number

### Error 10013: Permission denied
- **Cause**: Firewall or insufficient permissions
- **Solution**: Run as administrator or allow through firewall

### INVALID_SOCKET on creation
- **Cause**: Winsock not initialized or system resources exhausted
- **Solution**: Check WSAStartup return value, restart program

## 🎯 Next Steps

This is a foundation. Here's what to add next:

1. **Data Transmission**
   ```cpp
   // Server sends message
   const char* msg = "Hello from server!";
   send(acceptSocket, msg, strlen(msg), 0);
   
   // Client receives message
   char buffer[512];
   recv(clientSocket, buffer, 512, 0);
   ```

2. **Multiple Clients**
   - Use threads or select() for handling multiple connections

3. **Error Handling**
   - Add comprehensive error checking and recovery

4. **Graceful Shutdown**
   - Implement proper socket closing with shutdown()

5. **Non-Blocking Sockets**
   - Use ioctlsocket() or WSAAsyncSelect()

6. **Chat Application**
   - Implement bidirectional communication

## 📖 Learning Resources

### Official Documentation
- [Microsoft Winsock Documentation](https://docs.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2)
- [Socket Function Reference](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/)

### Tutorials
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) - Excellent beginner resource
- [GeeksforGeeks Socket Programming](https://www.geeksforgeeks.org/socket-programming-cc/)

### Books
- "TCP/IP Illustrated, Volume 1" by W. Richard Stevens
- "Unix Network Programming" by W. Richard Stevens
- "Computer Networking: A Top-Down Approach" by Kurose and Ross

### Concepts to Study
- OSI Model (7 layers)
- TCP 3-way handshake
- Client-Server architecture
- Blocking vs Non-blocking I/O
- Network byte order (big-endian vs little-endian)

## 🐛 Debugging Tips

1. **Use Wireshark**: Monitor actual network traffic
2. **Check Task Manager**: Verify no orphaned processes on port 55555
3. **Enable Logging**: Add detailed console output for each step
4. **Test Locally First**: Use 127.0.0.1 before testing on network
5. **WSAGetLastError()**: Always check error codes
