# 🐧 VFAT Journaling Integration in Linux Kernel

An Operating Systems project focused on extending the VFAT file system within the **Linux Kernel Library (LKL)**. This project implements a custom kernel-level journaling/logging mechanism that tracks internal modifications and operations in real-time, providing deep visibility into the Virtual File System (VFS).

Built entirely in C, the project demonstrates low-level kernel programming, memory management, and advanced debugging techniques using GDB.

## 🛠️ Tech Stack
* **Language:** C
* **Core Technologies:** Linux Kernel Library (LKL), Virtual File System (VFS)
* **Debugging Tools:** GDB (GNU Debugger)
* **Concepts:** Kernel-space programming, File System Architecture (Superblocks, Inodes, Dentries).

## ✨ Key Features
* **Custom Kernel Logging:** Implemented a logging mechanism using `printk` and low-level file operations (`open`, `write`, `close`) to record system calls directly into a `/tmp/journal` file.
* **VFS Structure Tracking:** Actively monitors and logs the state of critical file system structures during operations, including `msdos_sb_info` (Superblock) and `msdos_inode_info` (Inodes).
* **Operation Tracing:** Intercepts and records key file system events across various core files, such as `inode.c`, `fatent.c`, `file.c`, and `namei_vfat.c`.
* **Advanced Debugging:** Utilized GDB to set breakpoints on kernel-level functions like `run_syscall` to step through and verify memory states and instruction execution.

## ⚙️ How It Works

### Compilation
The project utilizes the LKL makefile system. To compile the custom kernel library, navigate to the `tools/lkl` directory and run:

```bash
make -j8 clean
make -j8
```

### Execution
The system provides two main executables to interact with the modified VFAT file system:

1. **Disk Creation & Mount:**
   ```bash
   ./disk.sh -t vfat
   ```

2. **File Operations (Triggering the Journal):**
   Copying files into the LKL filesystem to trigger the custom logging mechanism:
   ```bash
   ./cptofs -i /tmp/disk -p -t vfat <filename> /
   ```

### Journal Output Example
Upon execution, the system generates logs detailing the modified internal states, such as:

```text
SUPERBLOCK msdos_sb_info (fs/fat/inode.c): cluster_size = 8192, cluster_bits = 13
fats = 2, fat_bits = 0, fat_start = 16
fat_length = 160, root_cluster = 0, free_clusters = -1
free_clus_valid = 0, prev_free = 2
```
