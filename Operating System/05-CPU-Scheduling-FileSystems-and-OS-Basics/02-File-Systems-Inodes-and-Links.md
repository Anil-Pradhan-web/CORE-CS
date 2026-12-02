# File Systems, Inodes & Links

## 1. 30-Second Interview Answers

- **Virtual File System (VFS) & Inode:** *"VFS is the Linux kernel abstraction layer that lets syscalls like `open()`, `read()`, and `write()` work seamlessly across different filesystems (`ext4`, `XFS`, `NFS`). An **Inode** is the data structure that stores a file's metadata and disk block pointers—everything except the filename itself, which is stored in the parent directory."*
- **Hard Link vs Soft Link:** *"A **Hard Link** is another directory entry pointing directly to the exact same Inode number—deleting the original filename still leaves the data accessible via the hard link. A **Soft (Symbolic) Link** has its own Inode storing a text path to the target—so deleting the original file leaves a broken/dangling symlink."*

---

## 2. Virtual File System (VFS)

Why can your Python or C program call the exact same `open("/path/file")` whether the file lives on an `ext4` SSD, a `FAT32` USB stick, an `NFS` network drive, or `/proc` (in-memory kernel stats)?
Because the **VFS** provides a common interface (`inode`, `dentry`, `file`, `superblock` objects) that translates generic syscalls into filesystem-specific driver calls!

---

## 3. Inodes & Directories (Where Does the Filename Live?)

Every file on Linux/UNIX has an **Inode (Index Node)** identified by a unique integer (`ls -i`).

### What an Inode Stores vs Does NOT Store
- **STORES:**
  - File type (regular file, directory, symlink, socket)
  - Permissions (`rwxr-xr-x`) & Owner (`UID` / `GID`)
  - File size in bytes
  - Timestamps: `atime` (access), `mtime` (content modify), `ctime` (metadata/inode change)
  - **Hard link count** (how many directory names point to this inode)
  - Pointers / extents to actual **Data Blocks** on disk
- **DOES NOT STORE:**
  - **The filename!** (Wait—really? YES! Think about why: two hard links have *two different filenames* for the *same single inode*!)

### How Directories Work
A **Directory** is simply a special file containing a lookup table of **`Filename → Inode Number`**:

```text
Directory: /home/user/
+------------------+--------------+
| Filename         | Inode Number |
+------------------+--------------+
| notes.txt        | 40219        | ---+
| notes_backup.txt | 40219        | ---+---> [ Inode #40219 ] ---> [ Disk Data Blocks ]
| shortcut.txt     | 51008        | -------> [ Inode #51008 ] (Stores text: "notes.txt")
+------------------+--------------+
```

---

## 4. Hard Links vs Soft (Symbolic) Links

| Feature | Hard Link (`ln src dst`) | Soft / Symbolic Link (`ln -s src dst`) |
| :--- | :--- | :--- |
| **What is it?** | Another directory name pointing directly to the **same Inode** | A separate file (own Inode) storing the **string path** to target |
| **Inode Number** | **Identical** to original file | **Different** (has its own Inode) |
| **If original is deleted (`rm src`)** | **Data stays safe!** `dst` still reads the file (`link_count` drops `2 → 1`) | **Broken / Dangling link!** Opening `dst` fails (`No such file`) |
| **Cross different filesystems/drives?** | **No** (Inode numbers are unique only within one filesystem) | **Yes** (it's just a path string) |
| **Can link to a Directory?** | **No** (blocked to prevent infinite directory loops!) | **Yes** (very common, e.g., `/var/www/current -> /releases/v2`) |
| **File size of link** | Same size (points to same data) | Tiny (just length of target path string) |

### When Is a File's Disk Space Actually Freed?
A file is **only deleted from disk** when **BOTH** reach zero:
1. **`Hard Link Count == 0`** (all filenames unlinked), **AND**
2. **`Open File Descriptor Count == 0`** (no running process still holds it open!).

---

## 5. Journaling File Systems (`ext4`, `XFS`)

Suppose you create or move a file. The filesystem must update multiple disk blocks: (1) free inode bitmap, (2) directory table, (3) inode block pointers, (4) data blocks.
**What if power fails halfway through?** The filesystem ends up corrupted (e.g., an allocated block with no directory entry), forcing a slow full-disk `fsck` scan on reboot!

### How Journaling Fixes It (Just Like Database WAL!)
Before modifying actual filesystem structures in place, a **Journaling FS (`ext4`)** writes a log entry of the metadata changes to a dedicated **Journal** area on disk:
1. Write intent record to **Journal**.
2. Update actual Inodes / Directory blocks on disk.
3. Mark journal transaction **committed / cleared**.
4. On sudden crash, reboot simply **replays the tiny Journal in 1–2 seconds** instead of scanning terabytes!

---

## 6. Most Asked Interview Questions & Answers

### Q1. Where is a file's name stored in Linux—inside its Inode or somewhere else?
**Interview Answer:**
The filename is **not** stored inside the Inode! It lives inside the parent **Directory**, which maps `filename → inode number`. Separating names from inodes is what makes **Hard Links** (multiple names for one file) and atomic file renames possible.

### Q2. What is the difference between a Hard Link and a Soft (Symbolic) Link?
**Interview Answer:**
A **Hard Link** creates another directory entry pointing to the exact same Inode, so deleting the original filename leaves the data intact via the hard link—though hard links can't span across different filesystems or link directories. A **Soft Link** is a separate inode containing a path string like a shortcut; it works across filesystems and for directories, but breaks if the target file is deleted or moved.

### Q3. What happens if `df -h` says 30% disk space is free, yet creating a tiny 1 KB file fails with `"No space left on device"`?
**Interview Answer:**
**Inode exhaustion!** Every file needs one Inode, and traditional filesystems like `ext4` allocate a fixed number of Inodes at format time. Millions of tiny 100-byte cache/session/mail files can consume **100% of Inodes (`df -i` = 100%)** while gigabytes of data blocks remain unused!

### Q4. Why does Linux forbid users from creating Hard Links to directories?
**Interview Answer:**
Allowing hard links to directories could create **cycles in the directory graph** (e.g., folder A pointing back to parent folder B). Tools like `find`, `tar`, `du`, and backup scripts—as well as link-count garbage collection—rely on the directory hierarchy being a strict tree (DAG for files, tree for directories) without cycles!

### Q5. How does a Journaling File System prevent corruption after a power outage?
**Interview Answer:**
Similar to a database's Write-Ahead Log (WAL), a journaling filesystem (`ext4`, `XFS`) records metadata changes in a sequential journal first before applying them across scattered filesystem blocks. On reboot after a crash, it replays or discards unfinished journal entries in seconds rather than scanning the entire disk.
