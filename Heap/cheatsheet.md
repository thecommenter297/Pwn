## Chunks

* **Allocated Chunk**:

```bash
Goc nhin Glibc (Noi bo)                          Goc nhin Developer

mchunkptr p ---> +-------------------------------+ ---> Offset +0
                 | prev_size (neu P = 0)         |
                 | (hoac data cua chunk truoc)   |
                 +-------------------+---+---+---+ ---> Offset +8
                 | size              | A | M | P |
                 +-------------------+---+---+---+ <--- void *ptr = malloc(...) (Offset +16)
                 |                               |
                 |          User Data            |
                 |          (Payload)            |
                 |                               |
nextchunk   ---> +-------------------------------+
                 | prev_size cua nextchunk       | <--- (Duoc dung lam User Data
                 | (duoc chunk nay su dung)      |       o cuoi payload neu can)
                 +-------------------+---+---+---+
                 | next size         | A | M |P=1|
                 +-------------------+---+---+---+
```

* **Free chunk**:

```bash
Header (0x10 bytes)        --> +-----------------------------+
                               |          Prev size          |
                               + - - - - - - - - + - - - - - +
                               |      size       : A | M | P |
Pointer returned by malloc --> +-----------------+-----------+
                               |           FWD PTR           |  \
                               + - - - - - - - - - - - - - - +   } Bin lists pointers
                               |           BCK PTR           |  /
                               + - - - - - - - - - - - - - - +
                               |         FD_NEXTSIZE         |  \
                               + - - - - - - - - - - - - - - +   } Only used for large chunks
                               |        BCK_NEXTSIZE         |  /
                               +-----------------------------+
```

* **Top chunk**:
  
```bash
av->top (mchunkptr) --> +-------------------------------+
                        |           Prev size           |  \
                        + - - - - - - - - + - - - - - - +   } Header (0x10 bytes)
                        |      size       : A | M | P=1 |  /  (P=1 (always): prev chunk in use)
                        +-----------------+-------------+
                        |                               |  \
                        |       Unallocated Space       |   \  Carved for future malloc()
                        |         (Wilderness)          |    } (No fd/bk/nextsize;
                        |              ...              |   /   not in any bin)
                        |                               |  /
End of Heap (brk)   --> +-------------------------------+
```

## Tcache

### Tcache metadata

The tcache metadata (`tcache_perthread_struct`) is allocated on the first `malloc()` call. For example, if we **initially** allocate `0x80` bytes using `malloc(0x80)`:

```bash
HEAP - GLIBC

0x5c8105f42000  +---------------------------+
                | tcache_perthread_struct   |
                |                           |
                | Chunk size: 0x290         |
                | User data: 0x280 bytes    |
                +---------------------------+

0x5c8105f42290  +---------------------------+
                | malloc(0x80)              |
                |                           |
                | Chunk size: 0x90          |
                +---------------------------+

0x5c8105f42320  +---------------------------+
                | Top chunk                 |
                |                           |
                | Remaining heap memory     |
                | Size: 0x20ce0             |
                |                           |
                +---------------------------+
```

<details>
  <summary>Glibc 2.31</summary>

```bash
========================================================================================================================
                              TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.31
========================================================================================================================

    tcache_perthread_struct
    (Chunk size: 0x290)

+--------------------------------+
| prev_size : 0x0000000000000000 | +0x00
+--------------------------------+
| size      : 0x0000000000000291 | +0x08
+--------------------------------+
| counts[64]                     | +0x10
|  [0] Bin 0x20 : 2              |
|  [1] Bin 0x30 : 7 (MAX)        |
|  ...                           |
+--------------------------------+
| entries[64]                    | +0x90
|                                |
|                                |        +----------------+        +----------------+
|                                |        |   prev_size    |        |   prev_size    |
|                                |        +----------------+        +----------------+
|                                |        |      size      |        |      size      |
|                                |        +----------------+        +----------------+
|  [0] Bin 0x20 -----------------+------->|   next (fd)    +------->|   next (fd)    +-------> NULL (0x00)
|                                |        +----------------+        +----------------+
|                                |        | key = tcache   |        | key = tcache   |
|                                |        +----------------+        +----------------+
|                                |        Chunk 1 (Last freed)      Chunk 2 (Freed earlier)
|   (<= 24 bytes)                |
|                                |
|                                |
|                                |       +----------------+        +----------------+                 +----------------+
|                                |       |   prev_size    |        |   prev_size    |                 |   prev_size    |
|                                |       +----------------+        +----------------+                 +----------------+
|                                |       |      size      |        |      size      |                 |      size      |
|                                |       +----------------+        +----------------+                 +----------------+
|  [1] Bin 0x30 -----------------+------>|   next (fd)    +------->|   next (fd)    +-------> ... --->|   next (fd)    +-------> NULL (0x00)
|                                |       +----------------+        +----------------+                 +----------------+
|                                |       | key = tcache   |        | key = tcache   |                 | key = tcache   |
|                                |       +----------------+        +----------------+                 +----------------+
|                                |       Chunk 1 (Last freed)      Chunk 2 (Freed earlier)            Chunk 7 (MAX)
|   (<= 40 bytes)                |
|                                |
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+-------> NULL (0x00)
|                                |
|   (<= 1032 bytes)              |
+--------------------------------+


========================================================================================================================
NOTES - GLIBC 2.31
========================================================================================================================

1. counts[64]
   Each element is uint16_t (2 bytes).
   Total size: 64 * 2 = 0x80 bytes.

2. entries[64]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 64 * 8 = 0x200 bytes.

3. tcache_perthread_struct
   User-data size: 0x280 bytes.
   Chunk size:     0x290 bytes (including 0x10-byte chunk header).

4. next (fd)
   Raw pointer to the next tcache_entry.
   Safe-Linking is NOT enabled in glibc 2.31.

5. key = tcache
   Pointer to the current thread's tcache_perthread_struct.
   Used for double-free detection (introduced in glibc 2.29).

6. Tcache uses LIFO ordering.
   The most recently freed chunk becomes the first entry.

7. Default maximum number of chunks per bin: 7.

8. Bin 0x20:
   Chunk size: 0x20.
   Maximum malloc request size: 24 bytes.

9. Bin 0x30:
   Chunk size: 0x30.
   Maximum malloc request size: 40 bytes.

10. Bin 0x410:
    Chunk size: 0x410.
    Maximum malloc request size: 1032 bytes.
```

</details>
