The UOR Kernel is a collection of modules that host the UOR suite of syscalls. At the heart of the UOR Kernel sits the UOR encoder, the only component of the UOR Kernel lacking a public API. All kernel modules transact in UOR Encoded data. 



 
________________________
This section needs to be reorganized by module. 


Syscalls:
- read() - Read data from a file descriptor.
- write() - Write data to a file descriptor.
- open() - Open a file descriptor.
- close() - Close a file descriptor.
- stat() - Retrieve information about a file based on its name.
- fstat() - Retrieve information about a file based on its file descriptor.
- lstat() - Retrieve information about a file, not following symlinks.
- poll() - Wait for some event on a file descriptor.
- lseek() - Reposition the read/write file offset.
- mmap() - Map files or devices into memory.
- mprotect() - Set protection on a region of memory.
- munmap() - Unmap a region of memory.
- clone() - Create a child process, similar to fork but with more control.
- fork() - Create a new process by duplicating the calling process.
- execve() - Execute a program.
- exit() - Exit the calling process.
- wait4() - Wait for a process to change state.
- kill() - Send a signal to a process.
- uname() - Get name and information about current kernel.
- getpid() - Get the process ID.
- socket() - Create a socket.
- connect() - Initiate a connection on a socket.
- accept() - Accept a connection on a socket.
- sendto() - Send a message on a socket.
- recvfrom() - Receive a message from a socket.
- sendmsg() - Send a message on a socket (more complex than sendto).
- recvmsg() - Receive a message on a socket (more complex than recvfrom).
- shutdown() - Shut down part of a full-duplex connection.
- bind() - Bind a name to a socket.
- listen() - Listen for connections on a socket.