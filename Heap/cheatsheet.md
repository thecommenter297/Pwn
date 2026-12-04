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


<details>
<summary>Glibc 2.26 - 2.29</summary>

```bash
HEAP - GLIBC 2.26 TO 2.29

0x5c8105f42000  +---------------------------+
                | tcache_perthread_struct   |
                |                           |
                | Chunk size: 0x250         |
                | Struct size: 0x240 bytes  |
                +---------------------------+

0x5c8105f42250  +---------------------------+
                | malloc(0x80)              |
                |                           |
                | Chunk size: 0x90          |
                +---------------------------+

0x5c8105f422e0  +---------------------------+
                | Top chunk                 |
                |                           |
                | Remaining heap memory     |
                |                           |
                +---------------------------+
```

```text
=====================================================================
NOTES - GLIBC 2.26 TO 2.29
=====================================================================

1. counts[64]
   Each element is 1 byte.
   Total size: 64 * 1 = 0x40 bytes.

2. entries[64]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 64 * 8 = 0x200 bytes.

3. tcache_perthread_struct
   Struct size: 0x240 bytes.
   Chunk size:  0x250 bytes.

4. Tcache was introduced in glibc 2.26.

5. The tcache metadata chunk is allocated from the heap.

6. Tcache initialization normally occurs before the first
   user allocation is returned.

7. The diagram assumes that the heap initially contains
   no other allocated chunks.

8. All addresses are illustrative.
```

</details>

<details>
<summary>Glibc 2.30 - 2.41</summary>

```bash
HEAP - GLIBC 2.30 TO 2.41

0x5c8105f42000  +---------------------------+
                | tcache_perthread_struct   |
                |                           |
                | Chunk size: 0x290         |
                | Struct size: 0x280 bytes  |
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
                |                           |
                +---------------------------+
```

```text
=====================================================================
NOTES - GLIBC 2.30 TO 2.41
=====================================================================

1. counts[64]
   Each element is uint16_t (2 bytes).
   Total size: 64 * 2 = 0x80 bytes.

2. entries[64]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 64 * 8 = 0x200 bytes.

3. tcache_perthread_struct
   Struct size: 0x280 bytes.
   Chunk size:  0x290 bytes.

4. Beginning with glibc 2.30, counts[] uses uint16_t
   instead of the previous 1-byte element type.

5. The metadata chunk grows from 0x250 to 0x290 bytes.

6. glibc 2.32:
   Safe-Linking is introduced for tcache_entry->next.

   This does not change tcache_perthread_struct size.

7. glibc 2.34:
   tcache_entry->key changes from the tcache pointer
   to a process-wide tcache_key value.

   This does not change tcache_perthread_struct size.

8. glibc 2.41:
   calloc() gains a tcache allocation path.

   No tcache_perthread_struct layout change.

9. The metadata chunk normally precedes the first
   user allocation in a freshly initialized heap.

10. All addresses are illustrative.
```

</details>

<details>
<summary>Glibc 2.42</summary>

```bash
HEAP - GLIBC 2.42

0x5c8105f42000  +---------------------------+
                | tcache_perthread_struct   |
                |                           |
                | Chunk size: 0x300         |
                | Struct size: 0x2f8 bytes  |
                +---------------------------+

0x5c8105f42300  +---------------------------+
                | malloc(0x80)              |
                |                           |
                | Chunk size: 0x90          |
                +---------------------------+

0x5c8105f42390  +---------------------------+
                | Top chunk                 |
                |                           |
                | Remaining heap memory     |
                |                           |
                +---------------------------+
```

```text
=====================================================================
NOTES - GLIBC 2.42
=====================================================================

1. TCACHE_MAX_BINS
   Total bins: 76.

   Small bins: 64
   Large bins: 12

2. num_slots[76]
   Replaces counts[64].

   Each element is uint16_t (2 bytes).
   Total size: 76 * 2 = 0x98 bytes.

3. entries[76]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 76 * 8 = 0x260 bytes.

4. tcache_perthread_struct
   num_slots[76]: 0x098 bytes.
   entries[76]:   0x260 bytes.

   Struct size:   0x2f8 bytes.
   Chunk size:    0x300 bytes.

5. The number of tcache bins increases from 64 to 76.

6. The counter array changes from counts[] to num_slots[].

   counts[i]:
       Number of chunks currently stored.

   num_slots[i]:
       Number of additional chunks that can be stored.

7. The metadata chunk grows from 0x290 to 0x300 bytes.

8. The metadata chunk is normally initialized before
   the first user allocation is returned.

9. request2size(0x2f8) = 0x300.

   The allocated chunk can use the following chunk's
   prev_size field as part of its usable memory.

10. All addresses are illustrative.
```

</details>

<details>
<summary>Glibc 2.43 - 2.44</summary>

**Before tcache initialization:**

```bash
HEAP - GLIBC 2.43 / 2.44

0x5c8105f42000  +---------------------------+
                | malloc(0x80)              |
                |                           |
                | Chunk size: 0x90          |
                +---------------------------+

0x5c8105f42090  +---------------------------+
                | Top chunk                 |
                |                           |
                | Remaining heap memory     |
                |                           |
                +---------------------------+


tcache --> __tcache_dummy.inactive

(No tcache metadata chunk allocated yet)
```

**After tcache initialization:**

```bash
HEAP - GLIBC 2.43 / 2.44

0x5c8105f42000  +---------------------------+
                | malloc(0x80)              |
                |                           |
                | Chunk size: 0x90          |
                | Status: Freed to tcache   |
                +---------------------------+

0x5c8105f42090  +---------------------------+
                | tcache_perthread_struct   |
                |                           |
                | Chunk size: 0x300         |
                | Struct size: 0x2f8 bytes  |
                +---------------------------+

0x5c8105f42390  +---------------------------+
                | Top chunk                 |
                |                           |
                | Remaining heap memory     |
                |                           |
                +---------------------------+


tcache --> Real tcache_perthread_struct
```

```text
=====================================================================
NOTES - GLIBC 2.43 TO 2.44
=====================================================================

1. TCACHE_MAX_BINS
   Total bins: 76.

   Small bins: 64
   Large bins: 12

2. num_slots[76]
   Each element is uint16_t (2 bytes).
   Total size: 0x98 bytes.

3. entries[76]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 0x260 bytes.

4. tcache_perthread_struct
   Struct size: 0x2f8 bytes.
   Chunk size:  0x300 bytes.

   No size change compared to glibc 2.42.

5. Lazy tcache initialization
   Introduced in glibc 2.43.

   The actual tcache_perthread_struct no longer needs
   to be allocated before the first user malloc() returns.

6. __tcache_dummy
   Used to represent inactive or disabled tcache states.

   Possible states include:

       __tcache_dummy.inactive
       __tcache_dummy.disabled
       Real tcache_perthread_struct

7. Before initialization
   No actual tcache metadata chunk is allocated.

   The thread-local tcache pointer can refer to
   __tcache_dummy.inactive.

8. After initialization
   A real tcache_perthread_struct is allocated.

   The tcache pointer then refers to that structure.

9. Metadata location
   The tcache metadata chunk is not guaranteed to be
   the first allocated chunk on the heap.

   It may be created after one or more user allocations.

10. The diagrams illustrate one possible allocation order.

    Actual chunk addresses and ordering depend on the
    allocator state and the execution path.

11. Default maximum chunks per bin: 16.

12. Fastbins are removed beginning with glibc 2.43.

13. The tcache metadata structure remains the same
    size in glibc 2.44.
```

</details>


### Tcachebins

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

<details>
  <summary>Glibc 2.32 - 2.33</summary>

```bash
==============================================================================================================================
                                    TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.32 / 2.33
==============================================================================================================================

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
|                                |         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+
|                                |         |        size        |         |        size        |
|                                |         +--------------------+         +--------------------+
|  [0] Bin 0x20 -----------------+-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+
|                                |         |    key = tcache    |         |    key = tcache    |
|                                |         +--------------------+         +--------------------+
|                                |         Chunk 1                        Chunk 2
|                                |         (Last freed)                   (Freed earlier)
|                                |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     prev_size      |         |     prev_size      |                  |     prev_size      |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |        size        |         |        size        |                  |        size        |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|  [1] Bin 0x30 -----------------+-------->|    encoded next    +-------->|    encoded next    +------> ... ---->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |    key = tcache    |         |    key = tcache    |                  |    key = tcache    |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         Chunk 1                        Chunk 2                                    Chunk 7 (MAX)
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+--------> NULL
|                                |
+--------------------------------+


==============================================================================================================================
NOTES - GLIBC 2.32 / 2.33
==============================================================================================================================

1. counts[64]
   Each element is uint16_t (2 bytes).
   Total size: 64 * 2 = 0x80 bytes.
   Offset: +0x10 from chunk start.

2. entries[64]
   Each element is a tcache_entry pointer (8 bytes).
   Total size: 64 * 8 = 0x200 bytes.
   Offset: +0x90 from chunk start.

3. tcache_perthread_struct
   User-data size: 0x280 bytes.
   Chunk size:     0x290 bytes.

   No layout changes compared to glibc 2.31.

4. next (Safe-Linking)
   Beginning with glibc 2.32, next is no longer stored as a raw pointer.

   Stored value:

       encoded_next = (address_of_next >> 12) XOR real_next

   Decoded value:

       real_next = (address_of_next >> 12) XOR encoded_next

   This applies to the next field inside every tcache_entry.

5. entries[i]
   The head pointer stored inside tcache_perthread_struct is NOT Safe-Linked.

   entries[i] = raw pointer to the first tcache_entry.

6. Last entry
   Even when the logical next pointer is NULL, the stored value is encoded.

       encoded_NULL = address_of_next >> 12

   Therefore, the next field of the last chunk is normally NOT zero.

7. key = tcache
   The key field still stores the address of the current thread's
   tcache_perthread_struct.

   Safe-Linking does not encode this key field.

8. tcache_entry layout
   +0x00 : next (8 bytes, encoded)
   +0x08 : key  (8 bytes, raw tcache pointer)

9. Tcache remains LIFO.
   The most recently freed chunk becomes the list head.

10. Default maximum chunks per bin: 7.

11. The diagrams show logical links.
    The actual memory contains encoded next values.

12. Safe-Linking also introduces pointer-alignment validation on relevant
    paths when traversing or retrieving tcache entries.
```

</details>


<details>
  <summary>Glibc 2.34 - 2.41</summary>

```bash
==============================================================================================================================
                                    TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.34 TO 2.41
==============================================================================================================================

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
|                                |         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+
|                                |         |        size        |         |        size        |
|                                |         +--------------------+         +--------------------+
|  [0] Bin 0x20 -----------------+-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+
|                                |         Chunk 1                        Chunk 2
|                                |         (Last freed)                   (Freed earlier)
|                                |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     prev_size      |         |     prev_size      |                  |     prev_size      |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |        size        |         |        size        |                  |        size        |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|  [1] Bin 0x30 -----------------+-------->|    encoded next    +-------->|    encoded next    +------> ... ---->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |                  |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         Chunk 1                        Chunk 2                                    Chunk 7 (MAX)
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+--------> NULL
|                                |
+--------------------------------+


==============================================================================================================================
NOTES - GLIBC 2.34 TO 2.41
==============================================================================================================================

1. counts[64]
   Each element is uint16_t (2 bytes).
   Total size: 0x80 bytes.
   Offset: +0x10.

2. entries[64]
   Each element is an 8-byte pointer.
   Total size: 0x200 bytes.
   Offset: +0x90.

3. tcache_perthread_struct
   User-data size: 0x280 bytes.
   Chunk size:     0x290 bytes.

   The overall layout remains unchanged.

4. next
   Still protected by Safe-Linking.

       encoded_next = (address_of_next >> 12) XOR real_next

5. entries[i]
   Still contains a raw pointer to the list head.

6. key = tcache_key
   Introduced in glibc 2.34.

   The key field no longer contains the address of tcache_perthread_struct.

   Instead, the field stores a process-wide random value:

       static uintptr_t tcache_key;

7. tcache_entry
   +0x00 : next (8 bytes, Safe-Linked)
   +0x08 : key  (8 bytes, tcache_key)

   On x86-64:

       sizeof(tcache_entry) = 0x10

8. Double-free detection
   The key is used as a preliminary indicator.

   If e->key == tcache_key, glibc performs additional checks by
   traversing the relevant tcache bin.

   A matching key alone does not prove a double-free.

9. Key cleanup
   When a chunk is removed from tcache for allocation:

       e->key = 0;

10. Tcache remains LIFO.

11. Default maximum chunks per bin: 7.

12. glibc 2.41
    calloc() gains a tcache allocation path.

    This affects allocation behavior but does not change either
    tcache_perthread_struct or tcache_entry memory layout.
```

</details>

<details>
  <summary>Glibc 2.42</summary>

```bash
=================================================================================================================================
                                         TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.42
=================================================================================================================================

    tcache_perthread_struct
    (Chunk size: 0x300)

+--------------------------------+
| prev_size : 0x0000000000000000 | +0x00
+--------------------------------+
| size      : 0x0000000000000301 | +0x08
+--------------------------------+
| num_slots[76]                  | +0x10
|                                |
|  [0]  Bin 0x20 : 5 slots left  |
|  [1]  Bin 0x30 : 0 slots left  |
|  ...                           |
|  [63] Bin 0x410                |
|                                |
|  [64] Large Bin : 4 slots left |
|  [65] Large Bin                |
|  ...                           |
|  [75] Large Bin                |
+--------------------------------+
| entries[76]                    | +0xA8
|                                |         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+
|                                |         |     size: 0x21     |         |     size: 0x21     |
|                                |         +--------------------+         +--------------------+
|  [0] Bin 0x20 -----------------+-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+
|                                |         Chunk 1                        Chunk 2
|                                |         (Last freed)                   (Freed earlier)
|                                |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     prev_size      |         |     prev_size      |                  |     prev_size      |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     size: 0x31     |         |     size: 0x31     |                  |     size: 0x31     |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|  [1] Bin 0x30 -----------------+-------->|    encoded next    +-------->|    encoded next    +------> ... ---->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |                  |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         Chunk 1                        Chunk 2                                    Chunk 7 (MAX)
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+--------> NULL
|                                |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |    size: 0x4a1     |         |    size: 0x601     |         |    size: 0x701     |
|                                |         +--------------------+         +--------------------+         +--------------------+
|  [64] Large Bin ---------------+-------->|    encoded next    +-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         Chunk size: 0x4a0              Chunk size: 0x600              Chunk size: 0x700
|                                |                         (Same large tcache bin - increasing chunk size)
|                                |
|  [65] Large Bin ---------------+--------> NULL
|                                |
|  ...                           |
|                                |
|  [75] Large Bin ---------------+--------> NULL
|                                |
+--------------------------------+


=================================================================================================================================
NOTES - GLIBC 2.42
=================================================================================================================================

1. TCACHE_MAX_BINS
   Total bins: 76.

   TCACHE_SMALL_BINS = 64
   TCACHE_LARGE_BINS = 12

   TCACHE_MAX_BINS = 64 + 12 = 76

2. num_slots[76]
   Replaces counts[].

   Each element is uint16_t (2 bytes).
   Total size: 76 * 2 = 0x98 bytes.
   Offset: +0x10.

   num_slots[i] indicates how many additional chunks can be stored.

   Example (default capacity = 7):

       Empty bin:   num_slots[i] = 7
       2 chunks:    num_slots[i] = 5
       5 chunks:    num_slots[i] = 2
       Full bin:    num_slots[i] = 0

   On insertion:

       --tcache->num_slots[tc_idx];

   On removal:

       ++tcache->num_slots[tc_idx];

3. entries[76]
   Each element is a tcache_entry pointer (8 bytes).

   Total size: 76 * 8 = 0x260 bytes.
   Offset: +0xA8.

   All list-head pointers remain raw pointers.

4. tcache_perthread_struct
   num_slots[76]: 0x098 bytes
   entries[76]:   0x260 bytes

   Struct size:   0x2f8 bytes
   Chunk size:    0x300 bytes

   Note:
   The allocated chunk can overlap the following chunk's prev_size field.
   This is why request2size(0x2f8) produces 0x300 rather than 0x310.

5. Small Tcache Bins
   64 exact-size bins.

   [0]  = Chunk size 0x20
   [1]  = Chunk size 0x30
   ...
   [63] = Chunk size 0x410

   Small tcache still uses LIFO ordering.

6. Large Tcache Bins
   12 additional bins.

   [64] - [75]

   Unlike small tcache, a large bin may contain different chunk sizes.

   Example:

       Bin [64]:
       Chunk 0x4a0 -> Chunk 0x600 -> Chunk 0x700 -> NULL

   The chunks are sorted in increasing chunk-size order.

7. Large bin index
   Uses logarithmic size classes rather than exact-size classes.

   Relevant function:

       large_csize2tidx(nb)

   Different chunk sizes can produce the same large tcache index.

8. Large tcache insertion
   Uses:

       tcache_location_large()
       tcache_put_large()

   An insertion location is selected based on the chunk size.

   Therefore, large tcache is NOT a simple LIFO list.

9. Large tcache allocation
   Uses:

       tcache_get_large()

   In glibc 2.42, this path may select a chunk whose size is
   greater than or equal to the requested normalized chunk size.

   This behavior is corrected in glibc 2.43.

10. Default maximum chunks per bin: 7.

11. Large tcache availability
    Large tcache is not enabled by default for large requests.

    The default maximum cached allocation remains around 1 KiB.

    To cache larger chunks, glibc.malloc.tcache_max must be increased.

    Large-tcache support extends the configurable limit up to 4 MiB.

    The large-bin example in the diagram assumes an appropriately
    increased tcache_max.

12. next
    Still protected by Safe-Linking.

        encoded_next = (address_of_next >> 12) XOR real_next

    This applies to both small and large tcache entries.

13. key
    Still uses the process-wide tcache_key value.

14. Double-free verification
    Starting in glibc 2.42, suspicious double-free verification
    traverses all tcache bins instead of only the size-corresponding bin.

    This helps detect a chunk that was already cached but whose
    size metadata was modified before another free().

15. tcache_entry layout
    +0x00 : next (8 bytes, Safe-Linked)
    +0x08 : key  (8 bytes, tcache_key)

    The entry layout itself remains unchanged.
```

</details>

<details>
  <summary>Glibc 2.43</summary>

```bash
=================================================================================================================================
                                         TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.43
=================================================================================================================================

    tcache_perthread_struct
    (Chunk size: 0x300 - when initialized)

+--------------------------------+
| prev_size : 0x0000000000000000 | +0x00
+--------------------------------+
| size      : 0x0000000000000301 | +0x08
+--------------------------------+
| num_slots[76]                  | +0x10
|                                |
|  [0]  Bin 0x20 : 14 slots left |
|  [1]  Bin 0x30 : 0 slots left  |
|  ...                           |
|  [63] Bin 0x410                |
|                                |
|  [64] Large Bin                |
|  ...                           |
|  [75] Large Bin                |
+--------------------------------+
| entries[76]                    | +0xA8
|                                |         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+
|                                |         |     size: 0x21     |         |     size: 0x21     |
|                                |         +--------------------+         +--------------------+
|  [0] Bin 0x20 -----------------+-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+
|                                |         Chunk 1                        Chunk 2
|                                |         (Last freed)                   (Freed earlier)
|                                |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     prev_size      |         |     prev_size      |                  |     prev_size      |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     size: 0x31     |         |     size: 0x31     |                  |     size: 0x31     |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|  [1] Bin 0x30 -----------------+-------->|    encoded next    +-------->|    encoded next    +------> ... ---->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |                  |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         Chunk 1                        Chunk 2                                    Chunk 16 (MAX)
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+--------> NULL
|                                |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |    size: 0x4a1     |         |    size: 0x601     |         |    size: 0x701     |
|                                |         +--------------------+         +--------------------+         +--------------------+
|  [64] Large Bin ---------------+-------->|    encoded next    +-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         Chunk size: 0x4a0              Chunk size: 0x600              Chunk size: 0x700
|                                |                          (Ordered by increasing chunk size)
|                                |
|  [65] Large Bin ---------------+--------> NULL
|                                |
|  ...                           |
|                                |
|  [75] Large Bin ---------------+--------> NULL
|                                |
+--------------------------------+


=================================================================================================================================
NOTES - GLIBC 2.43
=================================================================================================================================

1. TCACHE_MAX_BINS
   Total bins: 76.

   64 small tcache bins.
   12 large tcache bins.

2. num_slots[76]
   Each element is uint16_t (2 bytes).
   Total size: 0x98 bytes.
   Offset: +0x10.

   The counter still represents remaining capacity.

3. entries[76]
   Each element is an 8-byte pointer.
   Total size: 0x260 bytes.
   Offset: +0xA8.

4. tcache_perthread_struct
   Struct size: 0x2f8 bytes.
   Chunk size:  0x300 bytes.

   No structural size change compared to glibc 2.42.

5. Default tcache capacity
   Increased from 7 to 16 chunks per bin.

       glibc 2.42: TCACHE_FILL_COUNT = 7
       glibc 2.43: TCACHE_FILL_COUNT = 16

   Example:

       Empty bin:   num_slots[i] = 16
       2 chunks:    num_slots[i] = 14
       7 chunks:    num_slots[i] = 9
       Full bin:    num_slots[i] = 0

6. Fastbins removed
   glibc 2.43 removes the fastbin infrastructure.

   Consequently, chunks that cannot enter tcache are handled
   through the remaining arena allocation/free mechanisms.

   This changes free() behavior for small chunks.

7. Small tcache
   Still uses LIFO ordering.

   Most recently inserted chunk becomes the head.

8. Large tcache
   Still uses size-ordered linked lists.

   Multiple sizes can belong to the same large tcache bin.

9. Exact-size matching
   The glibc 2.42 large-tcache allocation behavior is corrected.

   In glibc 2.43:

       requested chunk size == cached chunk size

   is required for a normal large-tcache allocation hit.

   A larger chunk in the same bin is not automatically returned.

10. Safe-Linking
    Still protects next pointers.

11. key
    Still stores tcache_key.

12. Double-free verification
    Still checks all tcache bins when the key indicates
    a potentially duplicated tcache entry.

13. Lazy tcache initialization
    glibc no longer necessarily allocates the actual
    tcache_perthread_struct before the first user allocation.

    Initialization can be delayed until an allocator path needs it.

14. __tcache_dummy
    Introduced to represent inactive and disabled tcache states.

    The thread-local tcache pointer is no longer normally NULL.

    It points to either:

        __tcache_dummy.inactive
        __tcache_dummy.disabled
        Actual tcache_perthread_struct

15. Metadata location
    The actual tcache metadata chunk is not guaranteed to be
    the first chunk allocated on the heap.

    Therefore, the conventional glibc 2.31 heap layout cannot
    be assumed for glibc 2.43.
```

</details>

<details>
  <summary>Glibc 2.44</summary>

```bash
=================================================================================================================================
                                         TCACHE MEMORY MAP AND LINKED LISTS - GLIBC 2.44
=================================================================================================================================

    tcache_perthread_struct
    (Chunk size: 0x300 - when initialized)

+--------------------------------+
| prev_size : 0x0000000000000000 | +0x00
+--------------------------------+
| size      : 0x0000000000000301 | +0x08
+--------------------------------+
| num_slots[76]                  | +0x10
|                                |
|  [0]  Bin 0x20 : 14 slots left |
|  [1]  Bin 0x30 : 0 slots left  |
|  ...                           |
|  [63] Bin 0x410                |
|                                |
|  [64] Large Bin                |
|  ...                           |
|  [75] Large Bin                |
+--------------------------------+
| entries[76]                    | +0xA8
|                                |         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+
|                                |         |     size: 0x21     |         |     size: 0x21     |
|                                |         +--------------------+         +--------------------+
|  [0] Bin 0x20 -----------------+-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+
|                                |         Chunk 1                        Chunk 2
|                                |         (Last freed)                   (Freed earlier)
|                                |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     prev_size      |         |     prev_size      |                  |     prev_size      |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |     size: 0x31     |         |     size: 0x31     |                  |     size: 0x31     |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|  [1] Bin 0x30 -----------------+-------->|    encoded next    +-------->|    encoded next    +------> ... ---->|    encoded next     +-------> NULL
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |                  |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+                  +--------------------+
|                                |         Chunk 1                        Chunk 2                                    Chunk 16 (MAX)
|                                |
|  ...                           |
|                                |
|  [63] Bin 0x410 ---------------+--------> NULL
|                                |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |     prev_size      |         |     prev_size      |         |     prev_size      |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |    size: 0x4a1     |         |    size: 0x601     |         |    size: 0x701     |
|                                |         +--------------------+         +--------------------+         +--------------------+
|  [64] Large Bin ---------------+-------->|    encoded next    +-------->|    encoded next    +-------->|    encoded next    +-------> NULL
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         |  key = tcache_key  |         |  key = tcache_key  |         |  key = tcache_key  |
|                                |         +--------------------+         +--------------------+         +--------------------+
|                                |         Chunk size: 0x4a0              Chunk size: 0x600              Chunk size: 0x700
|                                |                          (Ordered by increasing chunk size)
|                                |
|  [65] Large Bin ---------------+--------> NULL
|                                |
|  ...                           |
|                                |
|  [75] Large Bin ---------------+--------> NULL
|                                |
+--------------------------------+


=================================================================================================================================
NOTES - GLIBC 2.44
=================================================================================================================================

1. TCACHE_MAX_BINS
   76 total bins.

   Small bins: 64
   Large bins: 12

2. num_slots[76]
   Each element is uint16_t (2 bytes).
   Total size: 0x98 bytes.
   Offset: +0x10.

3. entries[76]
   Each element is an 8-byte pointer.
   Total size: 0x260 bytes.
   Offset: +0xA8.

4. tcache_perthread_struct
   Struct size: 0x2f8 bytes.
   Chunk size:  0x300 bytes.

5. Default maximum chunks per bin: 16.

6. Small tcache
   64 exact-size bins.
   LIFO ordering.

7. Large tcache
   12 logarithmic size-class bins.
   Chunks sorted by increasing size within each bin.

8. Large tcache allocation
   Exact normalized chunk-size matching is required.

9. Safe-Linking
   All tcache_entry->next pointers remain encoded.

10. entries[i]
    Still stores a raw head pointer.

11. key
    Still uses the process-wide tcache_key.

12. Double-free verification
    Continues to inspect all tcache bins when a suspicious key matches.

13. Lazy initialization
    The tcache pointer can reference __tcache_dummy.inactive,
    __tcache_dummy.disabled or an allocated tcache_perthread_struct.

14. Fastbins
    Remain removed, as in glibc 2.43.

15. Unsorted bin interaction
    Unused tcache-related processing during unsorted-bin scanning
    is removed.

    The obsolete tcache_unsorted_limit tunable is also removed.

    This affects allocation-flow behavior, not the metadata layout.

16. tcache_entry layout
    +0x00 : next (8 bytes, Safe-Linked)
    +0x08 : key  (8 bytes, tcache_key)
```

</details>

## Fastbins

### Fastbins

<details>
<summary>Glibc 2.23 - 2.25</summary>

```text
  malloc_state (Arena)                 Heap memory
  ====================                 ===========

  +-------------------------+
  | mutex                   |
  | flags                   |
  +-------------------------+
  | fastbinsY[10]           |
  +-------------------------+       Chunk A               Chunk B
  |                         |     +----------------+    +----------------+
  | [0] Bin 0x20 ---------------->| prev_size      | +->| prev_size      |
  |     (0 - 24 bytes)      |     +----------------+ |  +----------------+
  |                         |     | size = 0x21    | |  | size = 0x21    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |       Last freed          Freed earlier
  |                         |
  |                         |       Chunk C               Chunk D
  |                         |     +----------------+    +----------------+
  | [1] Bin 0x30 ---------------->| prev_size      | +->| prev_size      |
  |     (25 - 40 bytes)     |     +----------------+ |  +----------------+
  |                         |     | size = 0x31    | |  | size = 0x31    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  | [2] Bin 0x40 ----------------> NULL
  |     (41 - 56 bytes)     |
  |                         |
  | [3] Bin 0x50 ----------------> NULL
  |     (57 - 72 bytes)     |
  |                         |
  | [4] Bin 0x60 ----------------> NULL
  |     (73 - 88 bytes)     |
  |                         |
  | [5] Bin 0x70 ----------------> NULL
  |     (89 - 104 bytes)    |
  |                         |
  | [6] Bin 0x80 ----------------> NULL
  |     (105 - 120 bytes)   |
  |-------------------------| <--- Default limit: 0x80
  |                         |
  | [7] Bin 0x90 ----------------> NULL
  |     (121 - 136 bytes)   |
  |                         |
  | [8] Bin 0xa0 ----------------> NULL
  |     (137 - 152 bytes)   |
  |-------------------------| <--- Maximum limit: 0xa0
  |                         |
  | [9] Bin 0xb0 ----------------> NULL
  |     (Unused slot)       |
  +-------------------------+
  | top                     |
  | last_remainder          |
  | bins[254]               |
  | ...                     |
  +-------------------------+


  Global variable (outside Arena)

  +-------------------------+
  | global_max_fast = 0x80  |  8 bytes
  +-------------------------+
```

- Singly linked list.
- LIFO (Last In, First Out).
- `fd` stores a raw chunk pointer.
- No Tcache.
- No Safe-Linking.
- No fixed limit on the number of chunks per bin.
- Consolidation is deferred until `malloc_consolidate()`.
- `fastbinsY` offset: `0x08`.

</details>


<details>
<summary>Glibc 2.26</summary>

```text
  malloc_state (Arena)                 Heap memory
  ====================                 ===========

  +-------------------------+
  | mutex                   |
  | flags                   |
  +-------------------------+
  | fastbinsY[10]           |
  +-------------------------+       Chunk A               Chunk B
  |                         |     +----------------+    +----------------+
  | [0] Bin 0x20 ---------------->| prev_size      | +->| prev_size      |
  |     (0 - 24 bytes)      |     +----------------+ |  +----------------+
  |                         |     | size = 0x21    | |  | size = 0x21    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  |                         |       Chunk C               Chunk D
  |                         |     +----------------+    +----------------+
  | [1] Bin 0x30 ---------------->| prev_size      | +->| prev_size      |
  |     (25 - 40 bytes)     |     +----------------+ |  +----------------+
  |                         |     | size = 0x31    | |  | size = 0x31    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  | [2] Bin 0x40 ----------------> NULL
  |     (41 - 56 bytes)     |
  |                         |
  | [3] Bin 0x50 ----------------> NULL
  |     (57 - 72 bytes)     |
  |                         |
  | [4] Bin 0x60 ----------------> NULL
  |     (73 - 88 bytes)     |
  |                         |
  | [5] Bin 0x70 ----------------> NULL
  |     (89 - 104 bytes)    |
  |                         |
  | [6] Bin 0x80 ----------------> NULL
  |     (105 - 120 bytes)   |
  |-------------------------| <--- Default limit: 0x80
  |                         |
  | [7] Bin 0x90 ----------------> NULL
  |     (121 - 136 bytes)   |
  |                         |
  | [8] Bin 0xa0 ----------------> NULL
  |     (137 - 152 bytes)   |
  |-------------------------| <--- Maximum limit: 0xa0
  |                         |
  | [9] Bin 0xb0 ----------------> NULL
  |     (Unused slot)       |
  +-------------------------+
  | top                     |
  | last_remainder          |
  | bins[254]               |
  | ...                     |
  +-------------------------+


  Global variable (outside Arena)

  +-------------------------+
  | global_max_fast = 0x80  |  8 bytes
  +-------------------------+
```

**Changes: Tcache introduction**

```text
  free(chunk)
       |
       v
  Tcache eligible and has space?
       |
       +--- YES ---> Tcache
       |
       NO
       |
       v
  Fastbin eligible?
       |
       +--- YES ---> Fastbin
       |
       NO
       |
       v
  Normal free path
```

- Fastbin structure remains unchanged.
- Tcache is introduced.
- Eligible chunks are cached in Tcache first.
- Fastbins belong to an Arena.
- Tcache belongs to a thread.
- `fastbinsY` offset: `0x08`.

</details>


<details>
<summary>Glibc 2.27 - 2.31</summary>

```text
  malloc_state (Arena)                 Heap memory
  ====================                 ===========

  +-------------------------+
  | mutex                   | +0x00
  | flags                   | +0x04
  +-------------------------+
  | have_fastchunks         | +0x08  <--- New field
  | padding                 | +0x0c
  +-------------------------+
  | fastbinsY[10]           | +0x10
  +-------------------------+       Chunk A               Chunk B
  |                         |     +----------------+    +----------------+
  | [0] Bin 0x20 ---------------->| prev_size      | +->| prev_size      |
  |     (0 - 24 bytes)      |     +----------------+ |  +----------------+
  |                         |     | size = 0x21    | |  | size = 0x21    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  |                         |       Chunk C               Chunk D
  |                         |     +----------------+    +----------------+
  | [1] Bin 0x30 ---------------->| prev_size      | +->| prev_size      |
  |     (25 - 40 bytes)     |     +----------------+ |  +----------------+
  |                         |     | size = 0x31    | |  | size = 0x31    |
  |                         |     +----------------+ |  +----------------+
  |                         |     | fd             |-+  | fd             |---> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  | [2] Bin 0x40 ----------------> NULL
  |     (41 - 56 bytes)     |
  |                         |
  | [3] Bin 0x50 ----------------> NULL
  |     (57 - 72 bytes)     |
  |                         |
  | [4] Bin 0x60 ----------------> NULL
  |     (73 - 88 bytes)     |
  |                         |
  | [5] Bin 0x70 ----------------> NULL
  |     (89 - 104 bytes)    |
  |                         |
  | [6] Bin 0x80 ----------------> NULL
  |     (105 - 120 bytes)   |
  |-------------------------| <--- Default limit: 0x80
  |                         |
  | [7] Bin 0x90 ----------------> NULL
  |     (121 - 136 bytes)   |
  |                         |
  | [8] Bin 0xa0 ----------------> NULL
  |     (137 - 152 bytes)   |
  |-------------------------| <--- Maximum limit: 0xa0
  |                         |
  | [9] Bin 0xb0 ----------------> NULL
  |     (Unused slot)       |
  +-------------------------+
  | top                     | +0x60
  | last_remainder          | +0x68
  | bins[254]               | +0x70
  | ...                     |
  +-------------------------+


  Global variable (outside Arena)

  +-------------------------+
  | global_max_fast = 0x80  |  8 bytes
  +-------------------------+
```

**Changes: have_fastchunks**

```text
  Arena initialization
           |
           v
  have_fastchunks = 0
           |
           | Insert into Fastbin
           v
  have_fastchunks = 1
           |
           | malloc_consolidate()
           v
  have_fastchunks = 0
```

- `have_fastchunks` becomes a separate 4-byte field.
- Previously, Fastbin state was represented in `flags`.
- `have_fastchunks` is an approximate state indicator, not a counter.
- Arena contains 4 bytes of alignment padding.
- `fastbinsY` offset changes from `0x08` to `0x10`.
- Raw `fd` pointers are still used.
- No Safe-Linking.

</details>


<details>
<summary>Glibc 2.32 - 2.36</summary>

```text
  malloc_state (Arena)                 Heap memory
  ====================                 ===========

  +-------------------------+
  | mutex                   | +0x00
  | flags                   | +0x04
  +-------------------------+
  | have_fastchunks         | +0x08
  | padding                 | +0x0c
  +-------------------------+
  | fastbinsY[10]           | +0x10
  +-------------------------+       Chunk A               Chunk B
  |                         |     +----------------+    +----------------+
  | [0] Bin 0x20 ---------------->| prev_size      | .->| prev_size      |
  |     (0 - 24 bytes)      |     +----------------+ :  +----------------+
  |                         |     | size = 0x21    | :  | size = 0x21    |
  |                         |     +----------------+ :  +----------------+
  |                         |     | Encoded fd     |.'  | Encoded fd     |...> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  |                         |       Chunk C               Chunk D
  |                         |     +----------------+    +----------------+
  | [1] Bin 0x30 ---------------->| prev_size      | .->| prev_size      |
  |     (25 - 40 bytes)     |     +----------------+ :  +----------------+
  |                         |     | size = 0x31    | :  | size = 0x31    |
  |                         |     +----------------+ :  +----------------+
  |                         |     | Encoded fd     |.'  | Encoded fd     |...> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  | [2] Bin 0x40 ----------------> NULL
  |     (41 - 56 bytes)     |
  |                         |
  | [3] Bin 0x50 ----------------> NULL
  |     (57 - 72 bytes)     |
  |                         |
  | [4] Bin 0x60 ----------------> NULL
  |     (73 - 88 bytes)     |
  |                         |
  | [5] Bin 0x70 ----------------> NULL
  |     (89 - 104 bytes)    |
  |                         |
  | [6] Bin 0x80 ----------------> NULL
  |     (105 - 120 bytes)   |
  |-------------------------| <--- Default limit: 0x80
  |                         |
  | [7] Bin 0x90 ----------------> NULL
  |     (121 - 136 bytes)   |
  |                         |
  | [8] Bin 0xa0 ----------------> NULL
  |     (137 - 152 bytes)   |
  |-------------------------| <--- Maximum limit: 0xa0
  |                         |
  | [9] Bin 0xb0 ----------------> NULL
  |     (Unused slot)       |
  +-------------------------+
  | top                     | +0x60
  | last_remainder          | +0x68
  | bins[254]               | +0x70
  | ...                     |
  +-------------------------+


  Global variable (outside Arena)

  +-------------------------+
  | global_max_fast = 0x80  |  8 bytes
  +-------------------------+


  Legend:
  ----> Raw pointer
  ....> Decoded pointer
```

**Changes: Safe-Linking**

```text
  Before Glibc 2.32

  fastbinsY[0] ----> [ A ] ----> [ B ] ----> NULL


  Since Glibc 2.32

  fastbinsY[0] ----> [ A ] ....> [ B ] ....> NULL
                       |           |
                       v           v
                   Encoded fd   Encoded fd
```

- Safe-Linking is introduced.
- `fd` stores an encoded pointer.
- Arena head pointers remain raw pointers.
- The last chunk contains an encoded NULL pointer.
- Additional alignment checks are introduced.
- Physical chunk layout remains unchanged.
- `fastbinsY` offset: `0x10`.

</details>


<details>
<summary>Glibc 2.37 - 2.42</summary>

```text
  malloc_state (Arena)                 Heap memory
  ====================                 ===========

  +-------------------------+
  | mutex                   | +0x00
  | flags                   | +0x04
  +-------------------------+
  | have_fastchunks         | +0x08
  | padding                 | +0x0c
  +-------------------------+
  | fastbinsY[10]           | +0x10
  +-------------------------+       Chunk A               Chunk B
  |                         |     +----------------+    +----------------+
  | [0] Bin 0x20 ---------------->| prev_size      | .->| prev_size      |
  |     (0 - 24 bytes)      |     +----------------+ :  +----------------+
  |                         |     | size = 0x21    | :  | size = 0x21    |
  |                         |     +----------------+ :  +----------------+
  |                         |     | Encoded fd     |.'  | Encoded fd     |...> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  |                         |       Chunk C               Chunk D
  |                         |     +----------------+    +----------------+
  | [1] Bin 0x30 ---------------->| prev_size      | .->| prev_size      |
  |     (25 - 40 bytes)     |     +----------------+ :  +----------------+
  |                         |     | size = 0x31    | :  | size = 0x31    |
  |                         |     +----------------+ :  +----------------+
  |                         |     | Encoded fd     |.'  | Encoded fd     |...> NULL
  |                         |     +----------------+    +----------------+
  |                         |     | Remaining data |    | Remaining data |
  |                         |     +----------------+    +----------------+
  |                         |
  | [2] Bin 0x40 ----------------> NULL
  |     (41 - 56 bytes)     |
  |                         |
  | [3] Bin 0x50 ----------------> NULL
  |     (57 - 72 bytes)     |
  |                         |
  | [4] Bin 0x60 ----------------> NULL
  |     (73 - 88 bytes)     |
  |                         |
  | [5] Bin 0x70 ----------------> NULL
  |     (89 - 104 bytes)    |
  |                         |
  | [6] Bin 0x80 ----------------> NULL
  |     (105 - 120 bytes)   |
  |-------------------------| <--- Default limit: 0x80
  |                         |
  | [7] Bin 0x90 ----------------> NULL
  |     (121 - 136 bytes)   |
  |                         |
  | [8] Bin 0xa0 ----------------> NULL
  |     (137 - 152 bytes)   |
  |-------------------------| <--- Maximum limit: 0xa0
  |                         |
  | [9] Bin 0xb0 ----------------> NULL
  |     (Unused slot)       |
  +-------------------------+
  | top                     | +0x60
  | last_remainder          | +0x68
  | bins[254]               | +0x70
  | ...                     |
  +-------------------------+


  Global variable (outside Arena)

  +------+
  | 0x80 | <--- global_max_fast (uint8_t)
  +------+
   1 byte


  Legend:
  ----> Raw pointer
  ....> Decoded pointer
```

**Changes: global_max_fast**

```text
  Glibc <= 2.36
  INTERNAL_SIZE_T global_max_fast

  +------+------+------+------+------+------+------+------+
  | 0x80 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 |
  +------+------+------+------+------+------+------+------+
  |                                                       |
  +---------------------- 8 bytes ------------------------+


  Glibc >= 2.37
  uint8_t global_max_fast

  +------+
  | 0x80 |
  +------+
   1 byte
```

- `global_max_fast` changes from 8 bytes to 1 byte.
- Default limit remains `0x80`.
- Maximum configurable chunk-size limit remains `0xa0`.
- Fastbin structure remains unchanged.
- Safe-Linking remains enabled.
- Glibc 2.42 expands Tcache but retains Fastbins.
- Glibc 2.42 is the last version containing Fastbins.

</details>


<details>
<summary>Glibc 2.43 - 2.44</summary>

**Fastbins removed since Glibc 2.43.**

```text
       Glibc 2.42                    Glibc 2.43+
       ==========                    ===========

       malloc_state                  malloc_state

       +-------------------+         +-------------------+
 0x00  | mutex             |   0x00  | mutex             |
       +-------------------+         +-------------------+
 0x04  | flags             |   0x04  | flags             |
       +-------------------+         +-------------------+
 0x08  | have_fastchunks   |   0x08  | top               |
       +-------------------+         +-------------------+
 0x0c  | padding           |   0x10  | last_remainder    |
       +-------------------+         +-------------------+
 0x10  | fastbinsY[0]      |   0x18  | bins[0]           |
       +-------------------+         +-------------------+
 0x18  | fastbinsY[1]      |         | bins[1]           |
       +-------------------+         +-------------------+
       | ...               |         | ...               |
       +-------------------+         +-------------------+
 0x58  | fastbinsY[9]      |
       +-------------------+
 0x60  | top               |
       +-------------------+
 0x68  | last_remainder    |
       +-------------------+
 0x70  | bins[0]           |
       +-------------------+
       | ...               |
       +-------------------+
```

**Removed components**

```text
  malloc_state
      |
      +-- have_fastchunks       [REMOVED]
      |
      +-- fastbinsY[10]         [REMOVED]


  Global variables
      |
      +-- global_max_fast       [REMOVED]


  Functions and macros
      |
      +-- malloc_consolidate()  [REMOVED]
      |
      +-- fastbin_index()       [REMOVED]
      |
      +-- get_max_fast()        [REMOVED]
      |
      +-- set_max_fast()        [REMOVED]
      |
      +-- NFASTBINS             [REMOVED]
```

**Free path (simplified, non-mmapped chunks)**

```text
  Glibc <= 2.42
  =============

  free()
     |
     +---> Tcache
     |
     +---> Fastbin
     |
     +---> Normal free path


  Glibc >= 2.43
  =============

  free()
     |
     +---> Tcache
     |
     +---> Normal free path
              |
              +---> Consolidation when applicable
              |
              +---> Regular bins / Top chunk
```

- Fastbins are completely removed.
- Fastbin-specific deferred consolidation is removed.
- Tcache continues to use Safe-Linking.

</details>

### Unsortedbins

<details>
<summary>Glibc 2.23</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                       Heap memory
        ====================                       ===========

        +----------------------------------+
        | +0x000 mutex                     |
        | +0x004 flags                     |
        +----------------------------------+
        | +0x008 fastbinsY[10]             |
        +----------------------------------+
   +--->| +0x058 top [U]                   |<---+
   |    +----------------------------------+    |
   |    | +0x060 last_remainder            |    |      No free chunks
   |    +==================================+    |
   |    | +0x068 bins[0]: fd = U           |----+
   |    +----------------------------------+
   +----| +0x070 bins[1]: bk = U           |
        +==================================+
        | +0x078 bins[2]                   |
        | +0x080 bins[3]                   |
        |                                  |
        |          Smallbins               |
        |              ...                 |
        |                                  |
        |          Largebins               |
        |              ...                 |
        |                                  |
        | +0x850 bins[253]                 |
        +----------------------------------+
        | +0x858 binmap[4]                 |
        +----------------------------------+
        | +0x868 next                      |
        +----------------------------------+
        | +0x870 next_free                 |
        +----------------------------------+
        | +0x878 attached_threads          |
        +----------------------------------+
        | +0x880 system_mem                |
        +----------------------------------+
        | +0x888 max_system_mem            |
        +----------------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers point back to the sentinel.
- An empty Unsorted Bin does not use NULL pointers.

#### Case 2: One free chunk in Unsorted Bin

```text
        malloc_state (Arena)                           Heap memory
        ====================                           ===========

    +------------------------------------------------------------------------------------+
    |                                                                                    |
    |   +----------------------------------+                                             |
    |   | +0x000 mutex                     |                                             |
    |   | +0x004 flags                     |           Chunk A (0x110)                   |
    |   +----------------------------------+           First and last                    |
    |   | +0x008 fastbinsY[10]             |                                             |
    |   +----------------------------------+           +------------------------+        |
    +-->| +0x058 top [U]                   |<--+   +-->| +0x00 prev_size [A]    |<---+   |
        +----------------------------------+   |   |   +------------------------+    |   |
        | +0x060 last_remainder            |   |   |   | +0x08 size = 0x111     |    |   |
        +==================================+   |   |   +========================+    |   |
        | +0x068 bins[0]: fd = A           |---x---+   | +0x10 fd = U           |----x---+
        +----------------------------------+   |       +------------------------+    |
  +-----| +0x070 bins[1]: bk = A           |   +-------| +0x18 bk = U           |    |
  |     +==================================+           +------------------------+    |
  |     | +0x078 bins[2]                   |           | +0x20                  |    |
  |     | +0x080 bins[3]                   |           |                        |    |
  |     |                                  |           |     Remaining data     |    |
  |     |          Smallbins               |           |                        |    |
  |     |              ...                 |           |           ...          |    |
  |     |                                  |           |                        |    |
  |     |          Largebins               |           |                        |    |
  |     |              ...                 |           |                        |    |
  |     |                                  |           +========================+    |
  |     | +0x850 bins[253]                 |           | +0x110 prev_size       |    |
  |     +----------------------------------+           |        = 0x110         |    |
  |     | +0x858 binmap[4]                 |           +------------------------+    |
  |     +----------------------------------+           | +0x118 size (P = 0)    |    |
  |     | +0x868 next                      |           +------------------------+    |
  |     +----------------------------------+             Next physical chunk         |
  |     | +0x870 next_free                 |                                         |
  |     +----------------------------------+                                         |
  |     | +0x878 attached_threads          |                                         |
  |     +----------------------------------+                                         |
  |     | +0x880 system_mem                |                                         |
  |     +----------------------------------+                                         |
  |     | +0x888 max_system_mem            |                                         |
  |     +----------------------------------+                                         |
  |                                                                                  |
  +----------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is both the first and the last chunk.
- The next physical chunk records the size of Chunk A.
- PREV_INUSE of the next physical chunk is cleared.

#### Case 3: Multiple free chunks in Unsorted Bin

```text
        malloc_state (Arena)                           Heap memory
        ====================                           ===========

    +--------------------------------------------------------------------------------------------------------------------------------------------------------------+
    |                                                                                                                                                              |
    |   +----------------------------------+                                                                                                                       |
    |   | +0x000 mutex                     |                                                                                                                       |
    |   | +0x004 flags                     |           Chunk A (0x110)                      Chunk B (0x500)                      Chunk C (0x190)                   |
    |   +----------------------------------+           Newest / First                       Middle                               Oldest / Last                     |
    |   | +0x008 fastbinsY[10]             |                                                                                                                       |
    |   +----------------------------------+           +------------------------+           +------------------------+           +------------------------+        |
    +-->| +0x058 top [U]                   |<--+   +-->| +0x00 prev_size [A]    |<--+   +-->| +0x00 prev_size [B]    |<--+   +-->| +0x00 prev_size [C]    |<---+   |
        +----------------------------------+   |   |   +------------------------+   |   |   +------------------------+   |   |   +------------------------+    |   |
        | +0x060 last_remainder            |   |   |   | +0x08 size = 0x111     |   |   |   | +0x08 size = 0x501     |   |   |   | +0x08 size = 0x191     |    |   |
        +==================================+   |   |   +========================+   |   |   +========================+   |   |   +========================+    |   |
        | +0x068 bins[0]: fd = A           |---x---+   | +0x10 fd = B           |---x---+   | +0x10 fd = C           |---x---+   | +0x10 fd = U           |----x---+
        +----------------------------------+   |       +------------------------+   |       +------------------------+   |       +------------------------+    |
  +-----| +0x070 bins[1]: bk = C           |   +-------| +0x18 bk = U           |   +-------| +0x18 bk = A           |   +-------| +0x18 bk = B           |    |
  |     +==================================+           +------------------------+           +------------------------+           +------------------------+    |
  |     | +0x078 bins[2]                   |           | +0x20                  |           | +0x20 fd_nextsize      |           | +0x20                  |    |
  |     | +0x080 bins[3]                   |           |                        |           |       = NULL           |           |                        |    |
  |     |                                  |           |                        |           +------------------------+           |                        |    |
  |     |          Smallbins               |           |                        |           | +0x28 bk_nextsize      |           |                        |    |
  |     |              ...                 |           |     Remaining data     |           |       = NULL           |           |     Remaining data     |    |
  |     |                                  |           |                        |           +------------------------+           |                        |    |
  |     |          Largebins               |           |                        |           | +0x30                  |           |                        |    |
  |     |              ...                 |           |                        |           |     Remaining data     |           |                        |    |
  |     |                                  |           |          ...           |           |          ...           |           |          ...           |    |
  |     | +0x850 bins[253]                 |           |                        |           |                        |           |                        |    |
  |     +----------------------------------+           +========================+           +========================+           +========================+    |
  |     | +0x858 binmap[4]                 |           | +0x110 prev_size       |           | +0x500 prev_size       |           | +0x190 prev_size       |    |
  |     +----------------------------------+           |        = 0x110         |           |        = 0x500         |           |        = 0x190         |    |
  |     | +0x868 next                      |           +------------------------+           +------------------------+           +------------------------+    |
  |     +----------------------------------+           | +0x118 size (P = 0)    |           | +0x508 size (P = 0)    |           | +0x198 size (P = 0)    |    |
  |     | +0x870 next_free                 |           +------------------------+           +------------------------+           +------------------------+    |
  |     +----------------------------------+             Next physical chunk                  Next physical chunk                  Next physical chunk         |
  |     | +0x878 attached_threads          |                                                                                                                   |
  |     +----------------------------------+             Small unsorted chunk                 Large unsorted chunk                 Small unsorted chunk        |
  |     | +0x880 system_mem                |                                                                                                                   |
  |     +----------------------------------+                                                                                                                   |
  |     | +0x888 max_system_mem            |                                                                                                                   |
  |     +----------------------------------+                                                                                                                   |
  |                                                                                                                                                            |
  +------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk.
- The Arena's bk points to the last chunk.
- The first chunk's bk points back to the sentinel.
- The last chunk's fd points back to the sentinel.
- Intermediate chunks link to their logical neighbors.
- Chunks in Unsorted Bin may have different sizes.
- Large unsorted chunks have both nextsize pointers set to NULL.

#### Pointer relationships

```text
                   Empty        One chunk       Multiple chunks
                   =====        =========       ===============

  U->fd              U              A                  A
  U->bk              U              A                  C

  A->fd              -              U                  B
  A->bk              -              U                  U

  B->fd              -              -                  C
  B->bk              -              -                  A

  C->fd              -              -                  U
  C->bk              -              -                  B
```

#### Unsorted Bin sentinel

```text
  malloc_state                  Viewed as malloc_chunk
  ============                  ======================

  +----------------------+      +----------------------+
  | top                  |      | Header placeholder   | +0x00
  +----------------------+      +----------------------+
  | last_remainder       |      | Header placeholder   | +0x08
  +======================+      +======================+
  | bins[0]              |      | fd                   | +0x10
  +----------------------+      +----------------------+
  | bins[1]              |      | bk                   | +0x18
  +======================+      +======================+


  U = Arena + 0x58

  Address of U->fd = Arena + 0x68
  Address of U->bk = Arena + 0x70
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their original
meaning as Arena metadata.

#### Properties

```text
  Bin index           : 1
  Arena storage       : bins[0], bins[1]
  Number of bins      : 1 per Arena

  Data structure      : Circular doubly linked list
  Chunk size          : Variable
  Maximum chunk count : No fixed limit

  Insertion           : fd side (front)
  Scanning            : bk side (back)
  Ordering            : FIFO-like
  Size-based sorting  : No

  Pointer type        : Raw chunk pointer
  Safe-Linking        : No
  Binmap tracking     : No
  Tcache              : Not present
```

#### Chunk movement

```text
     Normal free path       malloc_consolidate()
             |                       |
             v                       v
       Consolidation         Fastbin consolidation
             |                       |
             +-----------+-----------+
                         |
                         v
                  +--------------+
                  | Unsorted Bin | <----- Split remainder
                  +--------------+
                         |
                         | malloc()
                         v
                  Process chunks
                         |
            +------------+------------+
            |            |            |
            v            v            v
        Allocation    Smallbin     Largebin
```

Chunks merged into the Top Chunk do not enter Unsorted Bin.

The allocation diagram is simplified and does not show
all special cases.

#### Legend

```text
  [U]   : Unsorted Bin sentinel address
  [A]   : Chunk A base address
  [B]   : Chunk B base address
  [C]   : Chunk C base address

  --->  : Raw pointer
  <---  : Raw pointer
  x     : Crossing lines (not connected)
  +     : Connection or corner
  ====  : Metadata / data separator or physical chunk boundary

  P     : PREV_INUSE
```

- Chunk boxes are not drawn to scale.
- Logical neighbors are not necessarily physical neighbors.
- Newest / Oldest refer to insertion order.
- All offsets assume the standard x86-64 layout.
- The three cases represent independent states of the same bin.

</details>


<details>
<summary>Glibc 2.26</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                      Heap memory
        ====================                      ===========

        +--------------------------------+
        | +0x000 mutex                   |
        +--------------------------------+
        | +0x004 flags                   |
        +--------------------------------+
        | +0x008 fastbinsY[10]           |
        +--------------------------------+
  +---->| +0x058 top [U]                 |<--+
  |     +--------------------------------+   |
  |     | +0x060 last_remainder          |   |    No free chunks in bin
  |     +================================+   |
  |     | +0x068 bins[0]: fd = U         |---+
  |     +--------------------------------+
  +-----| +0x070 bins[1]: bk = U         |
        +================================+
        | +0x078 bins[2]                 |
        | +0x080 bins[3]                 |
        |                                |
        |           Smallbins            |
        |               ...              |
        |                                |
        |           Largebins            |
        |               ...              |
        |                                |
        | +0x850 bins[253]               |
        +--------------------------------+
        | +0x858 binmap[4]               |
        +--------------------------------+
        | +0x868 next                    |
        +--------------------------------+
        | +0x870 next_free               |
        +--------------------------------+
        | +0x878 attached_threads        |
        +--------------------------------+
        | +0x880 system_mem              |
        +--------------------------------+
        | +0x888 max_system_mem          |
        +--------------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers refer to the sentinel.
- An empty Unsorted Bin does not use NULL pointers.
- The presence of Tcache does not change the empty-bin representation.
- An empty Unsorted Bin does not imply that Tcache, Fastbins or other bins are empty.

#### Case 2: One free chunk in Unsorted Bin

```text
    +---------------------------------------------------------------------------------+
    |                                                                                 |
    |   malloc_state (Arena)                       Heap memory                        |
    |   ====================                       ===========                        |
    |                                                                                 |
    |   +--------------------------------+                                            |
    |   | +0x000 mutex                   |                                            |
    |   | +0x004 flags                   |         Chunk A (0x110)                    |
    |   +--------------------------------+         First / Last                       |
    |   | +0x008 fastbinsY[10]           |                                            |
    |   +--------------------------------+         +----------------------------+     |
    +-->| +0x058 top [U]                 |<-+  +-->| +0x00 prev_size [A]        |<-+  |
        +--------------------------------+  |  |   +----------------------------+  |  |
        | +0x060 last_remainder          |  |  |   | +0x08 size = 0x111         |  |  |
        +================================+  |  |   +============================+  |  |
        | +0x068 bins[0]: fd = A         |--x--+   | +0x10 fd = U               |--x--+
        +--------------------------------+  |      +----------------------------+  |
 +------| +0x070 bins[1]: bk = A         |  +------| +0x18 bk = U               |  |
 |      +================================+         +----------------------------+  |
 |      | +0x078 bins[2]                 |         | +0x20                      |  |
 |      | +0x080 bins[3]                 |         |                            |  |
 |      |                                |         |                            |  |
 |      |           Smallbins            |         |      Remaining data        |  |
 |      |               ...              |         |                            |  |
 |      |                                |         |            ...             |  |
 |      |           Largebins            |         |                            |  |
 |      |               ...              |         +============================+  |
 |      |                                |         | +0x110 prev_size = 0x110   |  |
 |      | +0x850 bins[253]               |         +----------------------------+  |
 |      +--------------------------------+         | +0x118 size (P = 0)        |  |
 |      | +0x858 binmap[4]               |         +----------------------------+  |
 |      +--------------------------------+         |                            |  |
 |      | +0x868 next                    |         |          User data         |  |
 |      +--------------------------------+         |             ...            |  |
 |      | +0x870 next_free               |         +----------------------------+  |
 |      +--------------------------------+           Next physical chunk           |
 |      | +0x878 attached_threads        |                                         |
 |      +--------------------------------+                                         |
 |      | +0x880 system_mem              |                                         |
 |      +--------------------------------+                                         |
 |      | +0x888 max_system_mem          |                                         |
 |      +--------------------------------+                                         |
 |                                                                                 |
 +---------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is both the first and the last chunk.
- The next physical chunk records the size of Chunk A.
- PREV_INUSE of the next physical chunk is cleared.
- Chunk A belongs to the Unsorted Bin, not Tcache.
- Its fd and bk fields remain regular chunk pointers.

#### Case 3: Multiple free chunks in Unsorted Bin

```text
    +---------------------------------------------------------------------------------------------------------------------------------------------------------------+
    |                                                                                                                                                               |
    |   malloc_state (Arena)                       Heap memory                                                                                                      |
    |   ====================                       ===========                                                                                                      |
    |                                                                                                                                                               |
    |   +--------------------------------+                                                                                                                          |
    |   | +0x000 mutex                   |                                                                                                                          |
    |   | +0x004 flags                   |         Chunk A (0x110)                        Chunk B (0x500)                        Chunk C (0x190)                    |
    |   +--------------------------------+         Newest / First                         Middle                                 Oldest / Last                     |
    |   | +0x008 fastbinsY[10]           |                                                                                                                          |
    |   +--------------------------------+         +----------------------------+         +----------------------------+         +----------------------------+     |
    +-->| +0x058 top [U]                 |<-+  +-->| +0x00 prev_size [A]        |<-+  +-->| +0x00 prev_size [B]        |<-+  +-->| +0x00 prev_size [C]        |<-+  |
        +--------------------------------+  |  |   +----------------------------+  |  |   +----------------------------+  |  |   +----------------------------+  |  |
        | +0x060 last_remainder          |  |  |   | +0x08 size = 0x111         |  |  |   | +0x08 size = 0x501         |  |  |   | +0x08 size = 0x191         |  |  |
        +================================+  |  |   +============================+  |  |   +============================+  |  |   +============================+  |  |
        | +0x068 bins[0]: fd = A         |--x--+   | +0x10 fd = B               |--x--+   | +0x10 fd = C               |--x--+   | +0x10 fd = U               |--x--+
        +--------------------------------+  |      +----------------------------+  |      +----------------------------+  |      +----------------------------+  |
 +------| +0x070 bins[1]: bk = C         |  +------| +0x18 bk = U               |  +------| +0x18 bk = A               |  +------| +0x18 bk = B               |  |
 |      +================================+         +----------------------------+         +----------------------------+         +----------------------------+  |
 |      | +0x078 bins[2]                 |         | +0x20                      |         | +0x20 fd_nextsize = NULL   |         | +0x20                      |  |
 |      | +0x080 bins[3]                 |         |                            |         +----------------------------+         |                            |  |
 |      |                                |         |                            |         | +0x28 bk_nextsize = NULL   |         |                            |  |
 |      |           Smallbins            |         |                            |         +----------------------------+         |                            |  |
 |      |               ...              |         |      Remaining data        |         | +0x30                      |         |      Remaining data        |  |
 |      |                                |         |                            |         |                            |         |                            |  |
 |      |           Largebins            |         |                            |         |      Remaining data        |         |                            |  |
 |      |               ...              |         |            ...             |         |                            |         |            ...             |  |
 |      |                                |         |                            |         |            ...             |         |                            |  |
 |      | +0x850 bins[253]               |         |                            |         |                            |         |                            |  |
 |      +--------------------------------+         +============================+         +============================+         +============================+  |
 |      | +0x858 binmap[4]               |         | +0x110 prev_size = 0x110   |         | +0x500 prev_size = 0x500   |         | +0x190 prev_size = 0x190   |  |
 |      +--------------------------------+         +----------------------------+         +----------------------------+         +----------------------------+  |
 |      | +0x868 next                    |         | +0x118 size (P = 0)        |         | +0x508 size (P = 0)        |         | +0x198 size (P = 0)        |  |
 |      +--------------------------------+         +----------------------------+         +----------------------------+         +----------------------------+  |
 |      | +0x870 next_free               |         |                            |         |                            |         |                            |  |
 |      +--------------------------------+         |          User data         |         |          User data         |         |          User data         |  |
 |      | +0x878 attached_threads        |         |             ...            |         |             ...            |         |             ...            |  |
 |      +--------------------------------+         +----------------------------+         +----------------------------+         +----------------------------+  |
 |      | +0x880 system_mem              |           Next physical chunk                   Next physical chunk                   Next physical chunk           |
 |      +--------------------------------+                                                                                                                       |
 |      | +0x888 max_system_mem          |           Small unsorted chunk                  Large unsorted chunk                  Small unsorted chunk           |
 |      +--------------------------------+                                                                                                                       |
 |                                                                                                                                                               |
 +---------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk.
- The Arena's bk points to the last chunk.
- The first chunk's bk points back to the sentinel.
- The last chunk's fd points back to the sentinel.
- Intermediate chunks point to their logical neighbors.
- Unsorted chunks may have different sizes.
- Large unsorted chunks have both nextsize pointers initialized to NULL.
- Tcache does not change the circular doubly linked list structure.

#### Pointer relationships

```text
                   Empty        One chunk       Multiple chunks
                   =====        =========       ===============

  U->fd              U              A                  A
  U->bk              U              A                  C

  A->fd              -              U                  B
  A->bk              -              U                  U

  B->fd              -              -                  C
  B->bk              -              -                  A

  C->fd              -              -                  U
  C->bk              -              -                  B
```

#### Unsorted Bin sentinel

```text
  malloc_state                  Viewed as malloc_chunk
  ============                  ======================

  +----------------------+      +----------------------+
  | top                  |      | Header placeholder   | +0x00
  +----------------------+      +----------------------+
  | last_remainder       |      | Header placeholder   | +0x08
  +======================+      +======================+
  | bins[0]              |      | fd                   | +0x10
  +----------------------+      +----------------------+
  | bins[1]              |      | bk                   | +0x18
  +======================+      +======================+


  U = Arena + 0x58

  Address of U->fd = Arena + 0x68
  Address of U->bk = Arena + 0x70
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their original
meanings as Arena metadata.

#### Properties

```text
  Bin index           : 1
  Arena storage       : bins[0], bins[1]
  Number of bins      : 1 per Arena

  Data structure      : Circular doubly linked list
  Chunk size          : Variable
  Maximum chunk count : No fixed limit

  Insertion           : fd side (front)
  Scanning            : bk side (back)
  Ordering            : FIFO-like
  Size-based sorting  : No

  Pointer type        : Raw chunk pointer
  Safe-Linking        : No
  Binmap tracking     : No

  Tcache              : Present
  Tcache interaction  : Yes
```

#### Changes: Tcache introduction

Glibc 2.26 introduces a per-thread cache.

Tcache is independent of the Arena's Unsorted Bin.
It does not add or replace any fields in the Unsorted Bin
sentinel or its doubly linked list.

```text
  Tcache                            Unsorted Bin
  ======                            ============

  Per-thread structure              Per-arena structure

  +----------------------+          +----------------------+
  | tcache               |          | malloc_state         |
  +----------+-----------+          +----------------------+
             |                      | ...                  |
             v                      +----------------------+
  +----------------------+          | top [U]              |
  | counts[64]           |          +----------------------+
  +----------------------+          | last_remainder       |
  | entries[64]          |          +======================+
  +----------------------+          | bins[0]: fd          |
                                    +----------------------+
                                    | bins[1]: bk          |
                                    +======================+

  Singly linked lists               Circular doubly linked list

  Per size class                    No fixed size class

  Thread-local cache                Arena-managed bin
```

#### Changes: Chunk movement

```text
                           free()
                              |
                              v
                  +------------------------+
                  | Tcache eligibility     |
                  | and available capacity |
                  +------------------------+
                       |              |
                      YES             NO
                       |              |
                       v              v
                   +--------+   +------------------+
                   | Tcache |   | Fastbin eligible?|
                   +--------+   +------------------+
                                     |         |
                                    YES        NO
                                     |         |
                                     v         v
                               +---------+  +----------------+
                               | Fastbin |  | Consolidation  |
                               +---------+  +----------------+
                                     |         |          |
                                     |         |          v
                                     |         |     +-----------+
                                     |         |     | Top Chunk |
                                     |         |     +-----------+
                                     v         v
                             malloc_consolidate()
                                     |         |
                                     +----+----+
                                          |
                                          v
                                   +--------------+
                                   | Unsorted Bin | <--- Split remainder
                                   +--------------+
```

The diagram represents the common non-mmapped free path.

Chunks retained in Tcache do not undergo immediate normal
consolidation.

Chunks merged into the Top Chunk do not enter Unsorted Bin.

#### Changes: Allocation and Tcache filling

```text
                       malloc()
                          |
                          v
                +------------------+
                | Check Tcache     |
                +------------------+
                    |          |
                   HIT        MISS
                    |          |
                    v          v
               Allocation   Arena allocation
                               |
                              ...
                               |
                               v
                       +--------------+
                       | Unsorted Bin |
                       +--------------+
                               |
                               v
                        Examine chunk
                               |
                   +-----------+-----------+
                   |                       |
               Exact fit              Non-exact fit
                   |                       |
                   v                       v
             +------------+          Regular binning
             | Tcache     |             /       \
             | eligible?  |            /         \
             +------------+           v           v
               |        |          Smallbin    Largebin
              YES       NO
               |        |
               v        v
          Cache chunk  Allocation
               |
               v
          Continue scan
               |
               v
          Return cached
          chunk when applicable
```

This is a simplified representation of the allocation path.

Special cases, including last_remainder splitting and
earlier Arena allocation paths, are omitted.

#### Version comparison

```text
  Property                 Glibc 2.23          Glibc 2.26
  ========                 ==========          ==========

  Sentinel offset          0x58                0x58
  bins[0] offset           0x68                0x68
  bins[1] offset           0x70                0x70

  Linked list              Circular DLL        Circular DLL
  fd/bk pointers           Raw                 Raw
  Safe-Linking             No                  No

  Tcache                   Absent              Present
  Tcache filling           No                  Yes
  Arena layout change      -                   None
```

#### Legend

```text
  [U]   : Unsorted Bin sentinel address
  [A]   : Chunk A base address
  [B]   : Chunk B base address
  [C]   : Chunk C base address

  --->  : Raw pointer
  <---  : Raw pointer
  x     : Crossing lines (not connected)
  +     : Connection or corner
  ====  : Metadata / data separator or physical chunk boundary

  P     : PREV_INUSE
```

- Chunk boxes are not drawn to scale.
- Logical neighbors are not necessarily physical neighbors.
- Newest / Oldest refer to insertion order.
- All offsets assume the standard x86-64 layout.
- The three cases represent independent states of the same bin.

</details>

<details>
<summary>Glibc 2.27 - 2.28</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                            Heap memory
        ====================                            ===========

        +---------------------------------+
        | +0x000 mutex                    |
        | +0x004 flags                    |
        +---------------------------------+
        | +0x008 have_fastchunks (4 B)    |
        | +0x00c padding (4 B)            |
        +---------------------------------+
        | +0x010 fastbinsY[10]            |
        +---------------------------------+
   +--->| +0x060 top [U]                  |<--+
   |    +---------------------------------+   |
   |    | +0x068 last_remainder           |   |          No free chunks
   |    +=================================+   |
   |    | +0x070 bins[0]: fd = U          |---+
   |    +---------------------------------+
   +----| +0x078 bins[1]: bk = U          |
        +=================================+
        | +0x080 bins[2]: fd (0x20)       |
        | +0x088 bins[3]: bk (0x20)       |
        |                                 |
        |           Smallbins             |
        |               ...               |
        |                                 |
        |           Largebins             |
        |               ...               |
        |                                 |
        | +0x858 bins[253]                |
        +---------------------------------+
        | +0x860 binmap[4]                |
        +---------------------------------+
        | +0x870 next                     |
        | +0x878 next_free                |
        | +0x880 attached_threads         |
        | +0x888 system_mem               |
        | +0x890 max_system_mem           |
        +---------------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers refer to the sentinel.
- An empty Unsorted Bin does not use NULL pointers.
- The sentinel is now located at Arena + 0x60.
- An empty Unsorted Bin does not imply that Fastbins,
  Tcache or other bins are empty.
- `have_fastchunks` is independent of the Unsorted Bin state.

#### Case 2: One free chunk in Unsorted Bin

```text
   +-------------------------------------------------------------------------------------------+
   |                                                                                           |
   |    malloc_state (Arena)                             Heap memory                           |
   |    +---------------------------------+                                                    |
   |    | +0x000 mutex                    |                                                    |
   |    | +0x004 flags                    |                                                    |
   |    +---------------------------------+                                                    |
   |    | +0x008 have_fastchunks (4 B)    |                                                    |
   |    | +0x00c padding (4 B)            |                                                    |
   |    +---------------------------------+              Chunk A (0x110)                       |
   |    | +0x010 fastbinsY[10]            |              First / last                          |
   |    +---------------------------------+              +------------------------------+      |
   +--->| +0x060 top [U]                  |<--+      +-->| +0x00 prev_size [A]          |<--+  |
        +---------------------------------+   |      |   +------------------------------+   |  |
        | +0x068 last_remainder           |   |      |   | +0x08 size = 0x111           |   |  |
        +=================================+   |      |   +==============================+   |  |
        | +0x070 bins[0]: fd = A          |---x------+   | +0x10 fd = U                 |---x--+
        +---------------------------------+   |          +------------------------------+   |
 +------| +0x078 bins[1]: bk = A          |   +----------| +0x18 bk = U                 |   |
 |      +=================================+              +------------------------------+   |
 |      | +0x080 bins[2]: fd (0x20)       |              | +0x20 Remaining data         |   |
 |      | +0x088 bins[3]: bk (0x20)       |              |                              |   |
 |      |                                 |              |                              |   |
 |      |           Smallbins             |              |                              |   |
 |      |               ...               |              |                              |   |
 |      |                                 |              | ...                          |   |
 |      |           Largebins             |              +==============================+   |
 |      |               ...               |              | +0x110 prev_size = 0x110     |   |
 |      | +0x858 bins[253]                |              +------------------------------+   |
 |      +---------------------------------+              | +0x118 size (P = 0)          |   |
 |      | +0x860 binmap[4]                |              +------------------------------+   |
 |      +---------------------------------+               Next physical chunk                |
 |      | +0x870 next                     |                                                 |
 |      | +0x878 next_free                |                                                 |
 |      | +0x880 attached_threads         |                                                 |
 |      | +0x888 system_mem               |                                                 |
 |      | +0x890 max_system_mem           |                                                 |
 |      +---------------------------------+                                                 |
 |                                                                                          |
 +------------------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is both the first and the last chunk.
- Both Arena pointers refer to the same chunk.
- Both chunk pointers refer back to the sentinel.
- The next physical chunk records the size of Chunk A.
- PREV_INUSE of the next physical chunk is cleared.
- Chunk A belongs to the Unsorted Bin, not Tcache.

#### Case 3: Multiple free chunks in Unsorted Bin

```text
   +---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   |                                                                                                                                                                                       |
   |    malloc_state (Arena)                             Heap memory                                                                                                                       |
   |    +---------------------------------+                                                                                                                                                |
   |    | +0x000 mutex                    |                                                                                                                                                |
   |    | +0x004 flags                    |                                                                                                                                                |
   |    +---------------------------------+                                                                                                                                                |
   |    | +0x008 have_fastchunks (4 B)    |                                                                                                                                                |
   |    | +0x00c padding (4 B)            |                                                                                                                                                |
   |    +---------------------------------+              Chunk A (0x110)                               Chunk B (0x500)                               Chunk C (0x190)                       |
   |    | +0x010 fastbinsY[10]            |              Newest / first                                Middle                                        Oldest / last                         |
   |    +---------------------------------+              +------------------------------+              +------------------------------+              +------------------------------+      |
   +--->| +0x060 top [U]                  |<--+      +-->| +0x00 prev_size [A]          |<--+      +-->| +0x00 prev_size [B]          |<--+      +-->| +0x00 prev_size [C]          |<--+  |
        +---------------------------------+   |      |   +------------------------------+   |      |   +------------------------------+   |      |   +------------------------------+   |  |
        | +0x068 last_remainder           |   |      |   | +0x08 size = 0x111           |   |      |   | +0x08 size = 0x501           |   |      |   | +0x08 size = 0x191           |   |  |
        +=================================+   |      |   +==============================+   |      |   +==============================+   |      |   +==============================+   |  |
        | +0x070 bins[0]: fd = A          |---x------+   | +0x10 fd = B                 |---x------+   | +0x10 fd = C                 |---x------+   | +0x10 fd = U                 |---x--+
        +---------------------------------+   |          +------------------------------+   |          +------------------------------+   |          +------------------------------+   |
 +------| +0x078 bins[1]: bk = C          |   +----------| +0x18 bk = U                 |   +----------| +0x18 bk = A                 |   +----------| +0x18 bk = B                 |   |
 |      +=================================+              +------------------------------+              +------------------------------+              +------------------------------+   |
 |      | +0x080 bins[2]: fd (0x20)       |              | +0x20 Remaining data         |              | +0x20 fd_nextsize = NULL     |              | +0x20 Remaining data         |   |
 |      | +0x088 bins[3]: bk (0x20)       |              |                              |              +------------------------------+              |                              |   |
 |      |                                 |              |                              |              | +0x28 bk_nextsize = NULL     |              |                              |   |
 |      |           Smallbins             |              |                              |              +------------------------------+              |                              |   |
 |      |               ...               |              |                              |              | +0x30 Remaining data         |              |                              |   |
 |      |                                 |              | ...                          |              | ...                          |              | ...                          |   |
 |      |           Largebins             |              +==============================+              +==============================+              +==============================+   |
 |      |               ...               |              | +0x110 prev_size = 0x110     |              | +0x500 prev_size = 0x500     |              | +0x190 prev_size = 0x190     |   |
 |      | +0x858 bins[253]                |              +------------------------------+              +------------------------------+              +------------------------------+   |
 |      +---------------------------------+              | +0x118 size (P = 0)          |              | +0x508 size (P = 0)          |              | +0x198 size (P = 0)          |   |
 |      | +0x860 binmap[4]                |              +------------------------------+              +------------------------------+              +------------------------------+   |
 |      +---------------------------------+               Next physical chunk                           Next physical chunk                           Next physical chunk                |
 |      | +0x870 next                     |                                                                                                                                             |
 |      | +0x878 next_free                |               Small unsorted chunk                          Large unsorted chunk                          Small unsorted chunk              |
 |      | +0x880 attached_threads         |                                                                                                                                             |
 |      | +0x888 system_mem               |                                                                                                                                             |
 |      | +0x890 max_system_mem           |                                                                                                                                             |
 |      +---------------------------------+                                                                                                                                             |
 |                                                                                                                                                                                      |
 +--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk.
- The Arena's bk points to the last chunk.
- The first chunk's bk points back to the sentinel.
- The last chunk's fd points back to the sentinel.
- Intermediate chunks point to their logical neighbors.
- Unsorted chunks may have different sizes.
- Large unsorted chunks have both nextsize pointers
  initialized to NULL.
- The doubly linked list structure remains unchanged
  from previous versions.

#### Pointer relationships

```text
                   Empty        One chunk       Multiple chunks
                   =====        =========       ===============

  U->fd              U              A                  A
  U->bk              U              A                  C

  A->fd              -              U                  B
  A->bk              -              U                  U

  B->fd              -              -                  C
  B->bk              -              -                  A

  C->fd              -              -                  U
  C->bk              -              -                  B
```

#### Unsorted Bin sentinel

```text
  malloc_state                      Viewed as malloc_chunk
  ============                      ======================

  +-------------------------+       +-------------------------+
  | +0x060 top              |       | +0x00 Header placeholder|
  +-------------------------+       +-------------------------+
  | +0x068 last_remainder   |       | +0x08 Header placeholder|
  +=========================+       +=========================+
  | +0x070 bins[0]          |       | +0x10 fd                |
  +-------------------------+       +-------------------------+
  | +0x078 bins[1]          |       | +0x18 bk                |
  +=========================+       +=========================+


  U = Arena + 0x60

  Address of U->fd = Arena + 0x70
  Address of U->bk = Arena + 0x78
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their original
meaning as Arena metadata.

The sentinel address must not be confused with the
value stored in the top pointer.

#### Changes: Arena metadata

```text
       Glibc <= 2.26                      Glibc 2.27 - 2.28
       =============                      =================

       +-------------------------+        +-------------------------+
 0x000 | mutex                   |  0x000 | mutex                   |
       +-------------------------+        +-------------------------+
 0x004 | flags                   |  0x004 | flags                   |
       +-------------------------+        +-------------------------+
 0x008 | fastbinsY[0]            |  0x008 | have_fastchunks         | <-- New
       +-------------------------+        +-------------------------+
 0x010 | fastbinsY[1]            |  0x00c | padding                 |
       +-------------------------+        +-------------------------+
       | ...                     |  0x010 | fastbinsY[0]            |
       |                         |        +-------------------------+
       |                         |  0x018 | fastbinsY[1]            |
       |                         |        +-------------------------+
       |                         |        | ...                     |
       +-------------------------+        +-------------------------+
 0x050 | fastbinsY[9]            |  0x058 | fastbinsY[9]            |
       +-------------------------+        +-------------------------+
 0x058 | top [U]                 |  0x060 | top [U]                 |
       +-------------------------+        +-------------------------+
 0x060 | last_remainder          |  0x068 | last_remainder          |
       +=========================+        +=========================+
 0x068 | bins[0]: fd             |  0x070 | bins[0]: fd             |
       +-------------------------+        +-------------------------+
 0x070 | bins[1]: bk             |  0x078 | bins[1]: bk             |
       +=========================+        +=========================+
       | ...                     |        | ...                     |
       +-------------------------+        +-------------------------+
 0x858 | binmap[4]               |  0x860 | binmap[4]               |
       +-------------------------+        +-------------------------+
 0x868 | next                    |  0x870 | next                    |
       +-------------------------+        +-------------------------+
 0x870 | next_free               |  0x878 | next_free               |
       +-------------------------+        +-------------------------+
 0x878 | attached_threads        |  0x880 | attached_threads        |
       +-------------------------+        +-------------------------+
 0x880 | system_mem              |  0x888 | system_mem              |
       +-------------------------+        +-------------------------+
 0x888 | max_system_mem          |  0x890 | max_system_mem          |
       +-------------------------+        +-------------------------+
```

- `have_fastchunks` becomes an independent int field.
- The field occupies 4 bytes.
- Alignment requires another 4 bytes of padding.
- The remaining Arena fields move forward by 8 bytes.
- The physical layout of Unsorted Bin chunks is unchanged.

#### Changes: have_fastchunks

```text
                malloc_state
                ============

                +---------------------------+
         0x000  | mutex                     |
                +---------------------------+
         0x004  | flags                     |
                +---------------------------+
         0x008  | have_fastchunks           |
                +---------------------------+
         0x00c  | padding                   |
                +---------------------------+
         0x010  | fastbinsY[10]             |
                +---------------------------+
                | ...                       |
                +---------------------------+


                 Arena initialization
                          |
                          v
                  have_fastchunks = 0
                          |
                          | Fastbin insertion
                          v
                  have_fastchunks = 1
                          |
                          | malloc_consolidate()
                          v
                  have_fastchunks = 0
```

The field is an approximate indicator of Fastbin activity.

It is not a chunk counter and does not describe the number
of chunks in either Fastbins or the Unsorted Bin.

Its purpose is to reduce unnecessary consolidation calls.

#### Chunk movement

```text
                         free()
                            |
                            v
                  Tcache can accept?
                      /          \
                    YES           NO
                     |             |
                     v             v
                  Tcache     Fastbin eligible?
                                /        \
                              YES         NO
                               |           |
                               v           v
                            Fastbin   Normal consolidation
                               |           |
                               |           |
                    malloc_consolidate()   |
                               |           |
                               +-----+-----+
                                     |
                          Consolidation result
                                     |
                            +--------+--------+
                            |                 |
                            v                 v
                        Top Chunk      Unsorted Bin <--- Split remainder
                                             |
                                             | malloc() processing
                                             |
                     +-----------------------+----------------------+
                     |                       |                      |
                     v                       v                      v
                 Allocation               Smallbin               Largebin
                     |
                     +--- Tcache filling when applicable
```

This diagram summarizes the common allocator paths.

Tcache interaction remains present, as introduced
in Glibc 2.26.

#### Properties

```text
  Bin index           : 1
  Arena storage       : bins[0], bins[1]
  Number of bins      : 1 per Arena

  Sentinel offset     : 0x060
  Sentinel fd offset  : 0x070
  Sentinel bk offset  : 0x078

  Data structure      : Circular doubly linked list
  Chunk size          : Variable
  Maximum chunk count : No fixed limit

  Insertion           : fd side (front)
  Scanning            : bk side (back)
  Ordering            : FIFO-like
  Size-based sorting  : No

  Pointer type        : Raw chunk pointer
  Safe-Linking        : No
  Binmap tracking     : No

  Tcache              : Present
  Tcache interaction  : Yes

  have_fastchunks     : Independent int field
  Arena padding       : 4 bytes
```

#### Version comparison

```text
  Property                 Glibc 2.26          Glibc 2.27 - 2.28
  ========                 ==========          =================

  have_fastchunks field     Absent              Present
  Alignment padding         -                   4 bytes

  fastbinsY offset           0x08                0x10
  Sentinel offset            0x58                0x60
  bins[0] offset             0x68                0x70
  bins[1] offset             0x70                0x78

  Linked list               Circular DLL        Circular DLL
  fd/bk pointers            Raw                 Raw
  Chunk layout              Unchanged           Unchanged

  Tcache                    Present             Present
  Safe-Linking              No                  No
```

#### Legend

```text
  [U]   : Unsorted Bin sentinel address
  [A]   : Chunk A base address
  [B]   : Chunk B base address
  [C]   : Chunk C base address

  --->  : Raw pointer
  <---  : Raw pointer
  x     : Crossing lines (not connected)
  +     : Connection or corner
  ====  : Metadata / data separator or physical chunk boundary

  P     : PREV_INUSE
```

- Chunk boxes are not drawn to scale.
- Logical neighbors are not necessarily physical neighbors.
- Newest / Oldest refer to insertion order.
- All offsets assume the standard x86-64 layout.
- The three cases represent independent states of the same bin.
- Chunk size values assume ordinary consolidated free chunks.
- Distribution-specific security backports may introduce
  additional integrity checks without changing this layout.

</details>
