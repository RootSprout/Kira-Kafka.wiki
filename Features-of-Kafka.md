# 🧱 1. Zero-Copy via sendfile()

🔍 What happens:

Normally, data transfer from disk to socket goes:
Disk → Kernel Buffer → User Space → Kernel Socket Buffer → NIC
Kafka uses:
sendfile(fd_socket, fd_file, &offset, len);
Which does:

Disk → Kernel Buffer → Kernel Socket Buffer → NIC
📌 OS Internals:

Uses page cache and DMA (Direct Memory Access) to eliminate user space copying.
Controlled by Linux kernel's splice, mmap, and sendfile APIs.
Kafka stores data in the OS page cache, not in user-allocated buffers.
💡 Benefit:

Saves 2 user/kernel space copies, reducing context switches, increasing throughput.