# Simple TCP Chat Server
This project is a small educational example demonstrating how a basic TCP server can be implemented using **Berkeley sockets** and the `select()` system call in C++.  
The goal is to show, in the simplest possible form, how multiple clients can connect, send messages, and interact without threads or external libraries.

---

## 1. How to Build
```bash
g++ -O2 -Wall -o main.elf main.cpp
```

## 2. How to Run
```bash
./main.elf &
```

## 3. How to Use
```bash
telnet 127.0.0.1 1337
```
