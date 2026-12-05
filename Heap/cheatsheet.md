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
    |   +--------------------------------+         Newest / First                         Middle                                 Oldest / Last                      |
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
 |      +---------------------------------+               Next physical chunk                           Next physical chunk                           Next physical chunk               |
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

<details>
<summary>Glibc 2.29 - 2.40</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                        Heap memory
        ====================                        ===========

        +---------------------------------+
        | +0x000 mutex                    |
        | +0x004 flags                    |
        | +0x008 have_fastchunks (4 B)    |
        | +0x00c padding (4 B)            |
        | +0x010 fastbinsY[10]            |
        +---------------------------------+
    +-->| +0x060 top (address U)          |<---+
    |   +---------------------------------+    |
    |   | +0x068 last_remainder           |    |    No free chunks in Unsorted Bin
    |   +=================================+    |
    |   | +0x070 bins[0]: fd = U          |----+
    |   +---------------------------------+
    +---| +0x078 bins[1]: bk = U          |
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
- Both pointers refer to the same Arena sentinel.
- An empty Unsorted Bin is represented by a circular
  self-reference, not NULL pointers.
- No victim chunk is selected from an empty Unsorted Bin.
- Unsorted Bin emptiness is independent of the state
  of Tcache, Fastbins and other regular bins.


#### Case 2: One free chunk in Unsorted Bin

```text
        malloc_state (Arena)                        Heap memory
        ====================                        ===========

  +-----------------------------------------------------------------------------------------+
  |                                                                                         |
  |     +---------------------------------+                                                 |
  |     | +0x000 mutex                    |                                                 |
  |     | +0x004 flags                    |                                                 |
  |     | +0x008 have_fastchunks (4 B)    |                                                 |
  |     | +0x00c padding (4 B)            |                                                 |
  |     | +0x010 fastbinsY[10]            |         Chunk A (0x110)                         |
  |     +---------------------------------+         +---------------------------------+     |
  +---->| +0x060 top (address U)          |<-+   +->| +0x00 prev_size [A]             |<-+  |
        +---------------------------------+  |   |  +---------------------------------+  |  |
        | +0x068 last_remainder           |  |   |  | +0x08 size = 0x111              |  |  |
        +=================================+  |   |  +=================================+  |  |
        | +0x070 bins[0]: fd = A          |--x---+  | +0x10 fd = U                    |--x--+
        +---------------------------------+  |      +---------------------------------+  |
    +---| +0x078 bins[1]: bk = A          |  +------| +0x18 bk = U                    |  |
    |   +=================================+         +---------------------------------+  |
    |   | +0x080 bins[2]: fd (0x20)       |         | +0x20                           |  |
    |   | +0x088 bins[3]: bk (0x20)       |         |                                 |  |
    |   |                                 |         |         Remaining data          |  |
    |   |           Smallbins             |         |                                 |  |
    |   |               ...               |         |               ...               |  |
    |   |           Largebins             |         +=================================+  |
    |   |               ...               |         | +0x110 prev_size = 0x110        |  |
    |   | +0x858 bins[253]                |         +---------------------------------+  |
    |   +---------------------------------+         | +0x118 size (P = 0)             |  |
    |   | +0x860 binmap[4]                |         +---------------------------------+  |
    |   +---------------------------------+         Next physical chunk                  |
    |   | +0x870 next                     |                                              |
    |   | +0x878 next_free                |         Chunk A: First and last              |
    |   | +0x880 attached_threads         |                                              |
    |   | +0x888 system_mem               |                                              |
    |   | +0x890 max_system_mem           |                                              |
    |   +---------------------------------+                                              |
    |                                                                                    |
    +------------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is simultaneously the first and last chunk.
- The next physical chunk records A's chunk size.
- PREV_INUSE of the next physical chunk is cleared.
- A's fd and bk remain raw chunk pointers.
- When A is selected during an unsorted-bin scan,
  its metadata and linked-list consistency are checked.


#### Case 3: Multiple free chunks in Unsorted Bin

```text
        malloc_state (Arena)                        Heap memory
        ====================                        ===========

  +---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  |                                                                                                                                                                                 |
  |     +---------------------------------+                                                                                                                                         |
  |     | +0x000 mutex                    |                                                                                                                                         |
  |     | +0x004 flags                    |                                                                                                                                         |
  |     | +0x008 have_fastchunks (4 B)    |                                                                                                                                         |
  |     | +0x00c padding (4 B)            |                                                                                                                                         |
  |     | +0x010 fastbinsY[10]            |         Chunk A (0x110)                             Chunk B (0x500)                             Chunk C (0x190)                         |
  |     +---------------------------------+         +---------------------------------+         +---------------------------------+         +---------------------------------+     |
  +---->| +0x060 top (address U)          |<-+   +->| +0x00 prev_size [A]             |<-+   +->| +0x00 prev_size [B]             |<-+   +->| +0x00 prev_size [C]             |<-+  |
        +---------------------------------+  |   |  +---------------------------------+  |   |  +---------------------------------+  |   |  +---------------------------------+  |  |
        | +0x068 last_remainder           |  |   |  | +0x08 size = 0x111              |  |   |  | +0x08 size = 0x501              |  |   |  | +0x08 size = 0x191              |  |  |
        +=================================+  |   |  +=================================+  |   |  +=================================+  |   |  +=================================+  |  |
        | +0x070 bins[0]: fd = A          |--x---+  | +0x10 fd = B                    |--x---+  | +0x10 fd = C                    |--x---+  | +0x10 fd = U                    |--x--+
        +---------------------------------+  |      +---------------------------------+  |      +---------------------------------+  |      +---------------------------------+  |
    +---| +0x078 bins[1]: bk = C          |  +------| +0x18 bk = U                    |  +------| +0x18 bk = A                    |  +------| +0x18 bk = B                    |  |
    |   +=================================+         +---------------------------------+         +---------------------------------+         +---------------------------------+  |
    |   | +0x080 bins[2]: fd (0x20)       |         | +0x20                           |         | +0x20 fd_nextsize = NULL        |         | +0x20                           |  |
    |   | +0x088 bins[3]: bk (0x20)       |         |                                 |         +---------------------------------+         |                                 |  |
    |   |                                 |         |                                 |         | +0x28 bk_nextsize = NULL        |         |                                 |  |
    |   |           Smallbins             |         |                                 |         +---------------------------------+         |                                 |  |
    |   |               ...               |         |         Remaining data          |         | +0x30 Remaining data            |         |         Remaining data          |  |
    |   |           Largebins             |         |               ...               |         |               ...               |         |               ...               |  |
    |   |               ...               |         +=================================+         +=================================+         +=================================+  |
    |   | +0x858 bins[253]                |         | +0x110 prev_size = 0x110        |         | +0x500 prev_size = 0x500        |         | +0x190 prev_size = 0x190        |  |
    |   +---------------------------------+         +---------------------------------+         +---------------------------------+         +---------------------------------+  |
    |   | +0x860 binmap[4]                |         | +0x118 size (P = 0)             |         | +0x508 size (P = 0)             |         | +0x198 size (P = 0)             |  |
    |   +---------------------------------+         +---------------------------------+         +---------------------------------+         +---------------------------------+  |
    |   | +0x870 next                     |         Next physical chunk                         Next physical chunk                         Next physical chunk                  |
    |   | +0x878 next_free                |                                                                                                                                      |
    |   | +0x880 attached_threads         |         Small unsorted chunk                        Large unsorted chunk                        Small unsorted chunk                 |
    |   | +0x888 system_mem               |         Newest / First                              Intermediate                                Oldest / Last                        |
    |   | +0x890 max_system_mem           |                                                                                                                                      |
    |   +---------------------------------+                                                                                                                                      |
    |                                                                                                                                                                            |
    +----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk (A).
- The Arena's bk points to the last chunk (C).
- A's bk points back to the sentinel.
- C's fd points back to the sentinel.
- B connects the two neighboring chunks.
- Chunks may have different sizes.
- Large unsorted chunks have fd_nextsize and bk_nextsize
  initialized to NULL.
- The allocator normally starts scanning from C,
  the chunk referenced by the sentinel's bk pointer.
- Integrity validation takes place before normal
  processing of the selected victim.
- Safe-Linking does not encode these fd/bk pointers.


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


  Logical traversal:

  fd direction:     U ---> A ---> B ---> C ---> U

  bk direction:     U ---> C ---> B ---> A ---> U
```

Both U nodes in each logical traversal represent
the same Arena sentinel.


#### Unsorted Bin sentinel

```text
  Actual malloc_state fields         Viewed as malloc_chunk
  ==========================         ======================

  +----------------------------+     +----------------------------+
  | +0x060 top                 |     | +0x00 Header placeholder   |
  +----------------------------+     +----------------------------+
  | +0x068 last_remainder      |     | +0x08 Header placeholder   |
  +============================+     +============================+
  | +0x070 bins[0]             |     | +0x10 fd                   |
  +----------------------------+     +----------------------------+
  | +0x078 bins[1]             |     | +0x18 bk                   |
  +============================+     +============================+


  U = Arena + 0x060

  Address of U->fd = Arena + 0x070
  Address of U->bk = Arena + 0x078
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their original
meaning as Arena metadata.

U represents the address of the top field, not the
pointer value stored inside that field.


#### Changes: Unsorted Bin Integrity Validation

Glibc 2.29 contains additional consistency checks
during the unsorted-bin traversal inside _int_malloc().

These checks do not introduce any new fields into
malloc_chunk or malloc_state.

They validate existing metadata before the allocator
processes the selected free chunk.

```text
                  _int_malloc()
                        |
                        v
              +--------------------+
              |   Unsorted Bin     |
              +--------------------+
                        |
                        v
              Select chunk from bk
                        |
                        v
              +--------------------+
              | Validate victim    |
              | chunk size         |
              +--------------------+
                        |
                        v
              +--------------------+
              | Validate next      |
              | physical size      |
              +--------------------+
                        |
                        v
              +--------------------+
              | Validate boundary  |
              | tag consistency    |
              +--------------------+
                        |
                        v
              +--------------------+
              | Validate doubly    |
              | linked list        |
              +--------------------+
                        |
                        v
              +--------------------+
              | Validate next      |
              | PREV_INUSE bit     |
              +--------------------+
                        |
                        v
                 All checks pass
                        |
                        v
              Normal chunk processing


  Any detected inconsistency
              |
              v
       malloc_printerr()
              |
              v
       Process termination
```


#### Metadata involved in integrity validation

```text
       Previous logical chunk (B)           Selected victim (C)
       ==========================           ===================

       +---------------------------+        +---------------------------+
       | +0x00 prev_size           |        | +0x00 prev_size           |
       +---------------------------+        +---------------------------+
       | +0x08 size = 0x501        |        | +0x08 size = 0x191        | <-- Victim size
       +===========================+        +===========================+
       | +0x10 fd = C              |        | +0x10 fd = U              |
       +---------------------------+        +---------------------------+
       | +0x18 bk = A              |        | +0x18 bk = B              |
       +---------------------------+        +---------------------------+
       | +0x20 fd_nextsize = NULL  |        |                           |
       +---------------------------+        |                           |
       | +0x28 bk_nextsize = NULL  |        |      Remaining data       |
       +---------------------------+        |                           |
       | Remaining data            |        |            ...            |
       | ...                       |        |                           |
       +---------------------------+        +===========================+
                                            | +0x190 prev_size = 0x190  | <-- Boundary tag
                                            +---------------------------+
                                            | +0x198 size (P = 0)       | <-- Next size
                                            +---------------------------+     and P bit
                                            |                           |
                                            |          User data        |
                                            |              ...          |
                                            +---------------------------+

                                              Next physical chunk of C


  B and C are logical neighbors in the Unsorted Bin.

  The chunk following C in physical memory is a
  separate concept from C's fd pointer.
```

The integrity checks cover five main categories:

- Validity of the selected chunk's size.
- Validity of the next physical chunk's size.
- Consistency of the boundary tag.
- Consistency of the doubly linked list.
- Consistency of the next physical chunk's PREV_INUSE bit.

The selected victim must pass these checks before
normal unsorted-bin processing continues.

These checks validate the existing data structure;
they do not change its physical layout.


#### Integrity validation and boundary tags

```text
       Consolidated free chunk
       chunksize = 0x190

       +----------------------------+
       | +0x00 prev_size            |
       +----------------------------+
       | +0x08 size = 0x191         | ---> chunksize = 0x190
       +============================+                |
       | +0x10 fd                   |                |
       +----------------------------+                |
       | +0x18 bk                   |                |
       +----------------------------+                |
       |                            |                |
       |       Remaining data       |                |
       |             ...            |                |
       |                            |                |
       +============================+                |
       | +0x190 prev_size = 0x190  | <--------------+
       +----------------------------+
       | +0x198 size (P = 0)        |
       +----------------------------+
       |                            |
       |          User data         |
       |              ...           |
       +----------------------------+

          Next physical chunk
```

The boundary tag belongs to the prev_size field of
the next physical chunk.

It records the size of the preceding consolidated
free chunk.

The PREV_INUSE bit of the next physical chunk is
cleared to describe the preceding chunk as free.


#### Changes since Glibc 2.32: Safe-Linking

Safe-Linking is introduced for the singly linked lists
used by Fastbins and Tcache.

It does not replace the raw fd and bk pointers used
by the Unsorted Bin.

```text
  Fastbin chunk             Tcache chunk              Unsorted chunk
  =============             ============              ==============

  +------------------+      +------------------+      +------------------+
  | +0x00 prev_size  |      | +0x00 prev_size  |      | +0x00 prev_size  |
  +------------------+      +------------------+      +------------------+
  | +0x08 size       |      | +0x08 size       |      | +0x08 size       |
  +==================+      +==================+      +==================+
  | +0x10 Encoded fd |      | +0x10 Enc. next  |      | +0x10 Raw fd     |
  +------------------+      +------------------+      +------------------+
  |                  |      | +0x18 key        |      | +0x18 Raw bk     |
  |                  |      +------------------+      +------------------+
  | Remaining data   |      |                  |      |                  |
  |                  |      | Remaining data   |      | Remaining data   |
  |       ...        |      |       ...        |      |       ...        |
  +------------------+      +------------------+      +------------------+

  Singly linked list        Singly linked list        Doubly linked list

  Safe-Linking: YES         Safe-Linking: YES         Safe-Linking: NO
```

The Tcache key and its implementation may vary
across releases.

For the Unsorted Bin:

- Arena sentinel pointers remain raw pointers.
- Chunk fd pointers remain raw pointers.
- Chunk bk pointers remain raw pointers.
- The circular doubly linked list remains unchanged.
- Existing doubly linked list consistency checks
  continue to apply.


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
                                             | _int_malloc()
                                             v
                                  +----------------------+
                                  | Integrity validation |
                                  +----------------------+
                                             |
                                      All checks pass
                                             |
                      +----------------------+----------------------+
                      |                      |                      |
                      v                      v                      v
                 Exact fit               Smallbin               Largebin
                      |
                      +---> Allocation
                      |
                      +---> Tcache filling when applicable
```

The diagram represents the common non-mmapped
allocation and free paths.

Special cases, including last_remainder splitting,
are omitted.

Unlike Glibc 2.41 and later, ordinary small consolidated
chunks may still be inserted into the Unsorted Bin
through the normal free path in this version group.


#### Properties

```text
  Bin index             : 1
  Arena storage         : bins[0], bins[1]
  Number of bins        : 1 per Arena

  Sentinel offset       : 0x060
  Sentinel fd offset    : 0x070
  Sentinel bk offset    : 0x078

  Data structure        : Circular doubly linked list
  Chunk size            : Variable
  Maximum chunk count   : No fixed limit

  Insertion             : fd side (front)
  Scanning              : bk side (back)
  Ordering              : FIFO-like
  Size-based sorting    : No

  Pointer type          : Raw chunk pointer
  Pointer encoding      : None
  Safe-Linking          : Not applied to Unsorted Bin
  Binmap tracking       : No

  Tcache                : Present
  Tcache interaction    : Yes
  Fastbins              : Present
  have_fastchunks       : Independent int field

  Integrity validation  : Extended since Glibc 2.29
  Boundary tag checks   : Yes
  Linked-list checks    : Yes
```


#### Version comparison

```text
  Property                   Glibc 2.27 - 2.28      Glibc 2.29 - 2.40
  ========                   =================      =================

  have_fastchunks            Present                Present
  Alignment padding          4 bytes                4 bytes

  fastbinsY offset            0x010                  0x010
  Sentinel offset             0x060                  0x060
  bins[0] offset              0x070                  0x070
  bins[1] offset              0x078                  0x078
  malloc_state size           0x898                  0x898

  Linked list                Circular DLL           Circular DLL
  fd/bk pointers             Raw                    Raw
  Chunk layout               Unchanged              Unchanged

  Tcache                     Present                Present
  Fastbins                   Present                Present

  Integrity validation       Older / backported     Extended
  Safe-Linking globally       No                     Since 2.32
  Safe-Linking in Unsorted    No                     No

  Direct Smallbin insertion   No                     No
  Arena layout change         -                      None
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
- Safe-Linking does not encode Unsorted Bin pointers.
- Some integrity checks were backported into the
  Glibc 2.28 stable branch.

</details>

<details>
<summary>Glibc 2.41 - 2.42</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                         Heap memory
        ====================                         ===========

        +-------------------------------+
        | +0x000 mutex                  |
        +-------------------------------+
        | +0x004 flags                  |
        +-------------------------------+
        | +0x008 have_fastchunks        |
        +-------------------------------+
        | +0x00c padding (4 B)          |
        +-------------------------------+
        | +0x010 fastbinsY[10]          |
        +-------------------------------+
   +--->| +0x060 top [U]                |<---+
   |    +-------------------------------+    |
   |    | +0x068 last_remainder         |    |       No free chunks
   |    +===============================+    |       in Unsorted Bin
   |    | +0x070 bins[0]: fd = U        |----+
   |    +-------------------------------+
   +----| +0x078 bins[1]: bk = U        |
        +===============================+
        | +0x080 bins[2]: fd (0x20)     |
        +-------------------------------+
        | +0x088 bins[3]: bk (0x20)     |
        +-------------------------------+
        |                               |
        |           Smallbins           |
        |              ...              |
        |                               |
        |           Largebins           |
        |              ...              |
        |                               |
        | +0x858 bins[253]              |
        +-------------------------------+
        | +0x860 binmap[4]              |
        +-------------------------------+
        | +0x870 next                   |
        +-------------------------------+
        | +0x878 next_free              |
        +-------------------------------+
        | +0x880 attached_threads       |
        +-------------------------------+
        | +0x888 system_mem             |
        +-------------------------------+
        | +0x890 max_system_mem         |
        +-------------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers refer to the same Arena sentinel.
- An empty Unsorted Bin is represented by circular
  self-references, not NULL pointers.
- The empty-bin representation remains unchanged.
- Small chunks entering the normal free path may now
  populate Smallbins without populating Unsorted Bin.
- An empty Unsorted Bin does not imply that other bins
  or Tcache are empty.


#### Case 2: One free chunk in Unsorted Bin

```text
        malloc_state (Arena)                         Heap memory
        ====================                         ===========

    +---------------------------------------------------------------------------------------+
    |                                                                                       |
    |   +-------------------------------+                                                   |
    |   | +0x000 mutex                  |                                                   |
    |   +-------------------------------+                                                   |
    |   | +0x004 flags                  |                                                   |
    |   +-------------------------------+                                                   |
    |   | +0x008 have_fastchunks        |                                                   |
    |   +-------------------------------+                                                   |
    |   | +0x00c padding (4 B)          |                                                   |
    |   +-------------------------------+            Chunk A (0x500)                        |
    |   | +0x010 fastbinsY[10]          |            First / Last                           |
    |   +-------------------------------+            +-------------------------------+      |
    +-->| +0x060 top [U]                |<-+      +->| +0x00 prev_size [A]           |<--+  |
        +-------------------------------+  |      |  +-------------------------------+   |  |
        | +0x068 last_remainder         |  |      |  | +0x08 size = 0x501            |   |  |
        +===============================+  |      |  +===============================+   |  |
        | +0x070 bins[0]: fd = A        |--x------+  | +0x10 fd = U                  |---x--+
        +-------------------------------+  |         +-------------------------------+   |
  +-----| +0x078 bins[1]: bk = A        |  +---------| +0x18 bk = U                  |   |
  |     +===============================+            +-------------------------------+   |
  |     | +0x080 bins[2]: fd (0x20)     |            | +0x20 fd_nextsize = NULL      |   |
  |     +-------------------------------+            +-------------------------------+   |
  |     | +0x088 bins[3]: bk (0x20)     |            | +0x28 bk_nextsize = NULL      |   |
  |     +-------------------------------+            +-------------------------------+   |
  |     |                               |            | +0x30                         |   |
  |     |           Smallbins           |            |                               |   |
  |     |              ...              |            |        Remaining data         |   |
  |     |                               |            |               ...             |   |
  |     |           Largebins           |            |                               |   |
  |     |              ...              |            +===============================+   |
  |     |                               |            | +0x500 prev_size = 0x500      |   |
  |     | +0x858 bins[253]              |            +-------------------------------+   |
  |     +-------------------------------+            | +0x508 size (P = 0)           |   |
  |     | +0x860 binmap[4]              |            +-------------------------------+   |
  |     +-------------------------------+              Next physical chunk               |
  |     | +0x870 next                   |                                                |
  |     +-------------------------------+              Large unsorted chunk              |
  |     | +0x878 next_free              |              chunksize = 0x500                 |
  |     +-------------------------------+                                                |
  |     | +0x880 attached_threads       |                                                |
  |     +-------------------------------+                                                |
  |     | +0x888 system_mem             |                                                |
  |     +-------------------------------+                                                |
  |     | +0x890 max_system_mem         |                                                |
  |     +-------------------------------+                                                |
  |                                                                                      |
  +--------------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is simultaneously the first and last chunk.
- Chunk A has a size of 0x500, which belongs to
  the largebin size range.
- After the normal free and consolidation path,
  such a chunk may enter Unsorted Bin.
- Both fd_nextsize and bk_nextsize are initialized
  to NULL.
- The next physical chunk records A's chunk size.
- PREV_INUSE of the next physical chunk is cleared.
- All fd and bk pointers remain raw chunk pointers.


#### Case 3: Multiple free chunks in Unsorted Bin

```text
        malloc_state (Arena)                         Heap memory (logical order)
        ====================                         ===========================

    +---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    |   +-------------------------------+                                                                                                                                             |
    |   | +0x000 mutex                  |                                                                                                                                             |
    |   +-------------------------------+                                                                                                                                             |
    |   | +0x004 flags                  |                                                                                                                                             |
    |   +-------------------------------+                                                                                                                                             |
    |   | +0x008 have_fastchunks        |                                                                                                                                             |
    |   +-------------------------------+                                                                                                                                             |
    |   | +0x00c padding (4 B)          |                                                                                                                                             |
    |   +-------------------------------+            Chunk A (0x500)                              Chunk B (0x110)                              Chunk C (0x700)                        |
    |   | +0x010 fastbinsY[10]          |            Newest / First                               Intermediate                                Oldest / Last                         |
    |   +-------------------------------+            +-------------------------------+            +-------------------------------+            +-------------------------------+      |
    +-->| +0x060 top [U]                |<-+      +->| +0x00 prev_size [A]           |<-+      +->| +0x00 prev_size [B]           |<-+      +->| +0x00 prev_size [C]           |<--+  |
        +-------------------------------+  |      |  +-------------------------------+  |      |  +-------------------------------+  |      |  +-------------------------------+   |  |
        | +0x068 last_remainder         |  |      |  | +0x08 size = 0x501            |  |      |  | +0x08 size = 0x111            |  |      |  | +0x08 size = 0x701            |   |  |
        +===============================+  |      |  +===============================+  |      |  +===============================+  |      |  +===============================+   |  |
        | +0x070 bins[0]: fd = A        |--x------+  | +0x10 fd = B                  |--x------+  | +0x10 fd = C                  |--x------+  | +0x10 fd = U                  |---x--+
        +-------------------------------+  |         +-------------------------------+  |         +-------------------------------+  |         +-------------------------------+   |
  +-----| +0x078 bins[1]: bk = C        |  +---------| +0x18 bk = U                  |  +---------| +0x18 bk = A                  |  +---------| +0x18 bk = B                  |   |
  |     +===============================+            +-------------------------------+            +-------------------------------+            +-------------------------------+   |
  |     | +0x080 bins[2]: fd (0x20)     |            | +0x20 fd_nextsize = NULL      |            | +0x20                         |            | +0x20 fd_nextsize = NULL      |   |
  |     +-------------------------------+            +-------------------------------+            |                               |            +-------------------------------+   |
  |     | +0x088 bins[3]: bk (0x20)     |            | +0x28 bk_nextsize = NULL      |            |                               |            | +0x28 bk_nextsize = NULL      |   |
  |     +-------------------------------+            +-------------------------------+            |                               |            +-------------------------------+   |
  |     |                               |            | +0x30                         |            |                               |            | +0x30                         |   |
  |     |           Smallbins           |            |                               |            |                               |            |                               |   |
  |     |              ...              |            |        Remaining data         |            |        Remaining data         |            |        Remaining data         |   |
  |     |                               |            |               ...             |            |               ...             |            |               ...             |   |
  |     |           Largebins           |            |                               |            |                               |            |                               |   |
  |     |              ...              |            +===============================+            +===============================+            +===============================+   |
  |     |                               |            | +0x500 prev_size = 0x500      |            | +0x110 prev_size = 0x110      |            | +0x700 prev_size = 0x700      |   |
  |     | +0x858 bins[253]              |            +-------------------------------+            +-------------------------------+            +-------------------------------+   |
  |     +-------------------------------+            | +0x508 size (P = 0)           |            | +0x118 size (P = 0)           |            | +0x708 size (P = 0)           |   |
  |     | +0x860 binmap[4]              |            +-------------------------------+            +-------------------------------+            +-------------------------------+   |
  |     +-------------------------------+              Next physical chunk                          Next physical chunk                          Next physical chunk               |
  |     | +0x870 next                   |                                                                                                                                          |
  |     +-------------------------------+              Large unsorted chunk                         Small unsorted chunk                         Large unsorted chunk              |
  |     | +0x878 next_free              |              chunksize = 0x500                            chunksize = 0x110                            chunksize = 0x700                 |
  |     +-------------------------------+                                                                                                                                          |
  |     | +0x880 attached_threads       |              Possible origin:                             Possible origin:                             Possible origin:                  |
  |     +-------------------------------+              Normal free path                             Split remainder                              Normal free path                  |
  |     | +0x888 system_mem             |                                                                                                                                          |
  |     +-------------------------------+                                                                                                                                          |
  |     | +0x890 max_system_mem         |                                                                                                                                          |
  |     +-------------------------------+                                                                                                                                          |
  |                                                                                                                                                                                |
  +--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk (A).
- The Arena's bk points to the last chunk (C).
- A's bk points back to the sentinel.
- C's fd points back to the sentinel.
- B connects the two neighboring chunks.
- The list remains circular and doubly linked.
- Chunks are not sorted by size.

Chunk A and Chunk C belong to the largebin size range.
Both may originate from the normal free path.

Chunk B belongs to the smallbin size range. Although
ordinary small frees now bypass Unsorted Bin, a small
split remainder may still enter this bin.

Therefore, Unsorted Bin is not restricted exclusively
to large chunks.

The fd_nextsize and bk_nextsize fields are initialized
to NULL for large unsorted chunks. They do not form
a secondary size-ordered list inside Unsorted Bin.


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


  Logical traversal:

  fd direction:     U ---> A ---> B ---> C ---> U

  bk direction:     U ---> C ---> B ---> A ---> U
```

Both U nodes in each traversal represent the same
Arena sentinel.


#### Unsorted Bin sentinel

```text
  Actual malloc_state fields         Viewed as malloc_chunk
  ==========================         ======================

  +----------------------------+     +----------------------------+
  | +0x060 top                 |     | +0x00 Header placeholder   |
  +----------------------------+     +----------------------------+
  | +0x068 last_remainder      |     | +0x08 Header placeholder   |
  +============================+     +============================+
  | +0x070 bins[0]             |     | +0x10 fd                   |
  +----------------------------+     +----------------------------+
  | +0x078 bins[1]             |     | +0x18 bk                   |
  +============================+     +============================+


  U = Arena + 0x060

  Address of U->fd = Arena + 0x070
  Address of U->bk = Arena + 0x078
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their
original meanings as Arena metadata.

U represents the address of the top field, not
the pointer value stored inside that field.

The sentinel layout remains unchanged from Glibc
2.27 through Glibc 2.42.


#### Changes since Glibc 2.41: Direct Smallbin Insertion

Before Glibc 2.41, ordinary consolidated small and
large chunks could both enter Unsorted Bin.

Starting from Glibc 2.41, the normal free path selects
the destination bin according to the resulting chunk
size after consolidation.

```text
  Glibc <= 2.40                              Glibc >= 2.41
  =============                              =============

      Normal free path                           Normal free path
              |                                          |
              v                                          v
      +----------------+                         +----------------+
      | Consolidation  |                         | Consolidation  |
      +----------------+                         +----------------+
              |                                          |
              v                                          v
      +----------------+                         +----------------+
      | Unsorted Bin   |                         | Resulting size |
      |                |                         +----------------+
      | Small chunks   |                              /       \
      | Large chunks   |                             /         \
      +----------------+                       < 0x400       >= 0x400
              |                                     |             |
              | malloc()                            |             |
              v                                     v             v
      Examine chunks                          +-----------+ +--------------+
          /       \                           | Smallbin  | | Unsorted Bin |
         /         \                          +-----------+ +--------------+
        v           v                                              |
    Smallbin     Largebin                                          | malloc()
                                                                   v
                                                            Examine chunks
                                                              /         \
                                                             /           \
                                                            v             v
                                                       Allocation     Largebin
```

These diagrams exclude chunks merged directly into
the Top Chunk and chunks retained by Tcache or Fastbins.


#### Changes: Arena destinations after consolidation

```text
  malloc_state (Arena)                              Heap memory
  ====================                              ===========

  +-----------------------------+
  | ...                         |
  +-----------------------------+
  | +0x060 top                  |
  +-----------------------------+
  | +0x068 last_remainder       |
  +=============================+
  | bins[0]: Unsorted fd        |                     Large chunk (L)
  +-----------------------------+                    +----------------------+
  | bins[1]: Unsorted bk        |                    | prev_size [L]        |
  +=============================+                    +----------------------+
  |                             |                    | size = 0x501         |
  |          Smallbins          |                    +======================+
  |                             |                    | fd                   |
  | Bin 2  : 0x020              |                    +----------------------+
  | Bin 3  : 0x030              |                    | bk                   |
  | ...                         |                    +----------------------+
  |                             |                    | fd_nextsize = NULL   |
  | Bin 17 : 0x110              |                    +----------------------+
  | ...                         |                    | bk_nextsize = NULL   |
  | Bin 63 : 0x3f0              |                    +----------------------+
  |                             |                    | Remaining data       |
  +=============================+                    +----------------------+
  |                             |
  |          Largebins          |
  |             ...             |                     Small chunk (S)
  |                             |                    +----------------------+
  +-----------------------------+                    | prev_size [S]        |
  | binmap[4]                   |                    +----------------------+
  +-----------------------------+                    | size = 0x111         |
  | ...                         |                    +======================+
  +-----------------------------+                    | fd                   |
                                                     +----------------------+
                                                     | bk                   |
                                                     +----------------------+
                                                     | Remaining data       |
                                                     +----------------------+


                  Normal free + consolidation
                               |
                     +---------+---------+
                     |                   |
                     v                   v
              chunksize = 0x110   chunksize = 0x500
                     |                   |
                     v                   v
                Smallbin 17         Unsorted Bin
                     |                   |
                     v                   v
                Mark binmap         No binmap mark
```

For the standard x86-64 layout:

```text
  MALLOC_ALIGNMENT  = 0x10
  MINSIZE           = 0x20
  MIN_LARGE_SIZE    = 0x400

  Smallbin range:
      0x020 - 0x3f0

  Largebin range:
      0x400 and above
```

The destination is determined by the resulting
chunk size, not merely by the original malloc request.

A chunk initially within the smallbin range may become
a large chunk after merging with neighboring free chunks.


#### Changes: Small chunks in Unsorted Bin

Direct Smallbin insertion does not mean that all
small chunks are excluded from Unsorted Bin.

```text
                 Sources of Unsorted Bin chunks
                 ==============================


  Normal free path       malloc_consolidate()      malloc() splitting
          |                       |                        |
          v                       v                        v
  +---------------+       +---------------+        +---------------+
  | Consolidation |       | Consolidation |        | Split chunk   |
  +---------------+       | of Fastbins   |        +---------------+
          |               +---------------+                |
          |                       |                        |
          v                       v                        v
  +---------------+       +---------------+        +---------------+
  | Large result  |       | Small or      |        | Small or      |
  | >= 0x400      |       | large result  |        | large remainder|
  +---------------+       +---------------+        +---------------+
          |                       |                        |
          +-----------------------+------------------------+
                                  |
                                  v
                         +-----------------+
                         |  Unsorted Bin   |
                         |                 |
                         |  Small chunks   |
                         |  Large chunks   |
                         +-----------------+


  Normal free path with a small result:

          Consolidation
                 |
                 v
         chunksize < 0x400
                 |
                 v
             Smallbin
                 |
                 X
            Unsorted Bin
            (bypassed)
```

The diagram describes the ordinary bin-insertion
paths and excludes results merged into the Top Chunk.


#### Example: A small split remainder

```text
       Original free chunk
       chunksize = 0x610

       +----------------------------+
 +0x00 | prev_size                  |
       +----------------------------+
 +0x08 | size = 0x611               |
       +============================+
       | fd                         |
       +----------------------------+
       | bk                         |
       +----------------------------+
       | fd_nextsize                |
       +----------------------------+
       | bk_nextsize                |
       +----------------------------+
       |                            |
       |       Remaining data       |
       |             ...            |
       |                            |
       +============================+

                    |
                    | Allocate a normalized chunk size
                    | of 0x500 through a splitting path
                    v

       Allocated chunk
       chunksize = 0x500

       +----------------------------+
 +0x00 | prev_size                  |
       +----------------------------+
 +0x08 | size = 0x501               |
       +============================+
 +0x10 |                            |
       |         User data          |
       |             ...            |
       |                            |
       +============================+

       Free split remainder
       chunksize = 0x110

+0x500 | prev_size                  |
       +----------------------------+
+0x508 | size = 0x111               |
       +============================+
+0x510 | fd                         |
       +----------------------------+
+0x518 | bk                         |
       +----------------------------+
+0x520 |                            |
       |       Remaining data       |
       |             ...            |
       |                            |
       +============================+
+0x610 | prev_size = 0x110          |
       +----------------------------+
+0x618 | size (P = 0)               |
       +----------------------------+

         Next physical chunk


  Original size    = 0x610
  Allocated size   = 0x500
  Remainder size   = 0x110

  Remainder destination:

      malloc() splitting
               |
               v
      +------------------+
      | Remainder 0x110  |
      +------------------+
               |
               v
      +------------------+
      |   Unsorted Bin   |
      +------------------+
```

All offsets in the lower diagram are relative to
the original chunk address.

Although the resulting remainder belongs to the
smallbin size range, it may still enter Unsorted Bin.

The example represents splitting a regular-bin
victim, not splitting the Top Chunk.


#### Changes since Glibc 2.42: Large Tcache

Glibc 2.42 extends Tcache to support larger chunks
when configured.

This changes the number of chunks that may reach
the normal free path, but does not modify the
physical structure of Unsorted Bin.

```text
  Glibc 2.41                         Glibc 2.42
  ==========                         ==========

  tcache_perthread_struct            tcache_perthread_struct

  +------------------------+        +------------------------+
  | counts[64]             |        | num_slots[76]          |
  +------------------------+        +------------------------+
  | entries[64]            |        | entries[76]            |
  +------------------------+        +------------------------+
              |                                 |
              v                                 |
     +------------------+                       |
     | Small Tcache     |            +----------+----------+
     | Indices 0 - 63   |            |                     |
     +------------------+            v                     v
                            +------------------+  +------------------+
                            | Small Tcache     |  | Large Tcache     |
                            | Indices 0 - 63   |  | Indices 64 - 75  |
                            +------------------+  +------------------+

  counts[]                           num_slots[]

  Number of cached chunks            Remaining available slots
```

Large Tcache support must be enabled through an
appropriate tcache_max configuration.

The supported maximum can be increased to
approximately 4 MiB.

By default, Tcache retains its small-size coverage.

The term "Small Tcache" must not be confused with
the allocator's Smallbin size range.


#### Changes: Large Tcache and Unsorted Bin interaction

```text
                        free()
                           |
                           v
                 +---------------------+
                 | Tcache can accept?  |
                 +---------------------+
                       /         \
                     YES          NO
                      |            |
                      v            v
               +------------+  +-------------------+
               |   Tcache   |  | Fastbin eligible? |
               +------------+  +-------------------+
                 /      \          /          \
                /        \       YES           NO
               v          v       |             |
           Small        Large     v             v
           Tcache       Tcache  Fastbin    Consolidation
                          *                     |
                                                v
                                        +---------------+
                                        | Resulting     |
                                        | chunk         |
                                        +---------------+
                                         /      |      \
                                        /       |       \
                                       v        v        v
                                   Smallbin  Unsorted   Top
                                             Bin       Chunk


  * Large Tcache requires an appropriate configuration.
```

A large chunk retained in Tcache does not immediately
enter the normal consolidation path.

Large Tcache does not replace Unsorted Bin or Largebins.

Unsorted Bin continues to manage chunks that reach
the Arena's corresponding bin-insertion paths.


#### Allocation and Tcache filling

The exact-fit handling inside the unsorted-bin scan
still supports Tcache filling in this version group.

```text
                       _int_malloc()
                             |
                             v
                     +--------------+
                     | Unsorted Bin |
                     +--------------+
                             |
                             v
                      Select victim
                             |
                             v
                 +----------------------+
                 | Integrity validation |
                 +----------------------+
                             |
                             v
                       Exact fit?
                        /      \
                      YES       NO
                       |         |
                       v         v
                +-------------+ Regular binning
                | Tcache can  |      /    \
                | cache here? |     /      \
                +-------------+    v        v
                  /       \    Smallbin  Largebin
                YES        NO
                 |          |
                 v          v
             Cache chunk  Allocation
                 |
                 v
             Continue scan
                 |
                 v
             Return cached
             chunk when applicable
```

In Glibc 2.42, the prefill branch inside the
unsorted-bin scan remains restricted to eligible
small-Tcache indices.

The addition of Large Tcache does not mean this
particular scan automatically fills large-Tcache bins.

The diagram omits special cases such as
last_remainder splitting.


#### Integrity validation

The integrity-validation mechanism introduced in
earlier releases remains present.

```text
                Select unsorted victim
                          |
                          v
                 Validate chunk size
                          |
                          v
                 Validate next size
                          |
                          v
                 Validate boundary tag
                          |
                          v
                 Validate linked list
                          |
                          v
                 Validate next P bit
                          |
                          v
                   Normal processing
```

These checks do not change the physical layout
of the Unsorted Bin.

Safe-Linking still does not encode the fd and bk
pointers belonging to this doubly linked list.


#### Properties

```text
  Bin index                : 1
  Arena storage            : bins[0], bins[1]
  Number of bins           : 1 per Arena

  Sentinel offset          : 0x060
  Sentinel fd offset       : 0x070
  Sentinel bk offset       : 0x078

  Data structure           : Circular doubly linked list
  Chunk size               : Variable
  Maximum chunk count      : No fixed limit

  Insertion                : fd side (front)
  Scanning                 : bk side (back)
  Ordering                 : FIFO-like
  Size-based sorting       : No

  Pointer type             : Raw chunk pointer
  Pointer encoding         : None
  Safe-Linking             : Not applied to Unsorted Bin
  Binmap tracking          : No

  Tcache                   : Present
  Fastbins                 : Present
  have_fastchunks          : Independent int field

  Direct Smallbin insertion: Yes
  Small split remainders   : May enter Unsorted Bin
  Fastbin consolidation    : May enter Unsorted Bin

  Large Tcache             : Since Glibc 2.42
  Integrity validation     : Present
```


#### Version comparison

```text
  Property                   Glibc 2.40     Glibc 2.41     Glibc 2.42
  ========                   ==========     ==========     ==========

  have_fastchunks            Present        Present        Present
  fastbinsY                  Present        Present        Present

  fastbinsY offset           0x010          0x010          0x010
  Sentinel offset            0x060          0x060          0x060
  bins[0] offset             0x070          0x070          0x070
  bins[1] offset             0x078          0x078          0x078
  malloc_state size          0x898          0x898          0x898

  Linked list                Circular DLL   Circular DLL   Circular DLL
  fd/bk pointers             Raw            Raw            Raw
  Chunk layout               Unchanged      Unchanged      Unchanged

  Direct Smallbin insertion  No             Yes            Yes

  Small split remainders     Yes            Yes            Yes
  Fastbin consolidation      Yes            Yes            Yes

  Small Tcache bins          64             64             64
  Large Tcache bins          0              0              12
  Tcache counter             counts[]       counts[]       num_slots[]

  Integrity validation       Yes            Yes            Yes
  Safe-Linking in Unsorted    No             No             No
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
- Chunk sizes and their origins are illustrative.
- Small chunks can still exist in Unsorted Bin.
- Large Tcache and Largebins are distinct data structures.
- The Unsorted Bin sentinel and its fd/bk pointers
  remain unchanged throughout this version group.

</details>

<details>
<summary>Glibc 2.43</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                    Heap memory
        ====================                    ===========

        +-----------------------------+
        | +0x000 mutex (4 B)          |
        | +0x004 flags (4 B)          |
        +-----------------------------+
    +-->| +0x008 top [U]              |<--+
    |   +-----------------------------+   |
    |   | +0x010 last_remainder       |   |
    |   +=============================+   |
    |   | +0x018 bins[0]: fd = U      |---+      No free chunks in Unsorted Bin
    |   +-----------------------------+
    +---| +0x020 bins[1]: bk = U      |
        +=============================+
        | +0x028 bins[2]: fd          |
        | +0x030 bins[3]: bk          |
        |                             |
        |   Smallbins (2..63)         |
        |          ...                |
        |   Largebins (64..126)       |
        |          ...                |
        |   Bin 127 (unused)          |
        | +0x800 bins[253]            |
        +-----------------------------+
        | +0x808 binmap[4]            |
        +-----------------------------+
        | +0x818 next                 |
        | +0x820 next_free            |
        | +0x828 attached_threads     |
        | +0x830 system_mem           |
        | +0x838 max_system_mem       |
        +-----------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers refer to the same Arena sentinel.
- The sentinel is now located at Arena + 0x008.
- Empty Unsorted Bin still uses circular self-references.
- No NULL head or tail pointer is used.
- Fastbins and have_fastchunks no longer exist.
- An empty Unsorted Bin does not imply that Tcache,
  Smallbins or Largebins are empty.


#### Case 2: One free chunk in Unsorted Bin

```text
   +---------------------------------------------------------------------------------+
   |    malloc_state (Arena)                    Heap memory (logical order)          |
   |    +-----------------------------+                                              |
   |    | +0x000 mutex (4 B)          |         Chunk A (0x500)                      |
   |    | +0x004 flags (4 B)          |         First / Last                         |
   |    +-----------------------------+         +-----------------------------+      |
   +--->| +0x008 top [U]              |<-+   +->| +0x00 prev_size [A]         |<-+   |
        +-----------------------------+  |   |  +-----------------------------+  |   |
        | +0x010 last_remainder       |  |   |  | +0x08 size = 0x501          |  |   |
        +=============================+  |   |  +=============================+  |   |
        | +0x018 bins[0]: fd = A      |--x---+  | +0x10 fd = U                |--x---+
        +-----------------------------+  |      +-----------------------------+  |
     +--| +0x020 bins[1]: bk = A      |  +------| +0x18 bk = U                |  |
     |  +=============================+         +-----------------------------+  |
     |  | +0x028 bins[2]: fd          |         | +0x20 fd_nextsize = NULL    |  |
     |  | +0x030 bins[3]: bk          |         +-----------------------------+  |
     |  |   Smallbins (2..63)         |         | +0x28 bk_nextsize = NULL    |  |
     |  |   Largebins (64..126)       |         +-----------------------------+  |
     |  |   Bin 127 (unused)          |         | +0x30 Remaining data        |  |
     |  | +0x800 bins[253]            |         |   ...                       |  |
     |  +-----------------------------+         +=============================+  |
     |  | +0x808 binmap[4]            |         | +0x500 prev_size = 0x500    |  |
     |  +-----------------------------+         +-----------------------------+  |
     |  | +0x818 next                 |         | +0x508 size (P = 0)         |  |
     |  | +0x820 next_free            |         +-----------------------------+  |
     |  | +0x828 attached_threads     |          Next physical chunk              |
     |  | +0x830 system_mem           |                                          |
     |  | +0x838 max_system_mem       |                                          |
     |  +-----------------------------+                                          |
     |                                                                           |
     +---------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is simultaneously the first and last chunk.
- Both Arena pointers refer to Chunk A.
- Both chunk pointers refer back to the Arena sentinel.
- Chunk A belongs to the largebin size range.
- fd_nextsize and bk_nextsize are initialized to NULL.
- The next physical chunk records A's chunk size.
- PREV_INUSE of the next physical chunk is cleared.
- All fd and bk pointers remain raw chunk pointers.

The removal of Fastbins does not modify the physical
layout of an Unsorted Bin chunk.


#### Case 3: Multiple free chunks in Unsorted Bin

```text
   +-----------------------------------------------------------------------------------------------------------------------------------------------------------------+
   |    malloc_state (Arena)                    Heap memory (logical order)                                                                                          |
   |    +-----------------------------+                                                                                                                              |
   |    | +0x000 mutex (4 B)          |         Chunk A (0x500)                         Chunk B (0x110)                         Chunk C (0x700)                      |
   |    | +0x004 flags (4 B)          |         First                                   Middle                                  Last                                 |
   |    +-----------------------------+         +-----------------------------+         +-----------------------------+         +-----------------------------+      |
   +--->| +0x008 top [U]              |<-+   +->| +0x00 prev_size [A]         |<-+   +->| +0x00 prev_size [B]         |<-+   +->| +0x00 prev_size [C]         |<-+   |
        +-----------------------------+  |   |  +-----------------------------+  |   |  +-----------------------------+  |   |  +-----------------------------+  |   |
        | +0x010 last_remainder       |  |   |  | +0x08 size = 0x501          |  |   |  | +0x08 size = 0x111          |  |   |  | +0x08 size = 0x701          |  |   |
        +=============================+  |   |  +=============================+  |   |  +=============================+  |   |  +=============================+  |   |
        | +0x018 bins[0]: fd = A      |--x---+  | +0x10 fd = B                |--x---+  | +0x10 fd = C                |--x---+  | +0x10 fd = U                |--x---+
        +-----------------------------+  |      +-----------------------------+  |      +-----------------------------+  |      +-----------------------------+  |
     +--| +0x020 bins[1]: bk = C      |  +------| +0x18 bk = U                |  +------| +0x18 bk = A                |  +------| +0x18 bk = B                |  |
     |  +=============================+         +-----------------------------+         +-----------------------------+         +-----------------------------+  |
     |  | +0x028 bins[2]: fd          |         | +0x20 fd_nextsize = NULL    |         | +0x20 Remaining data        |         | +0x20 fd_nextsize = NULL    |  |
     |  | +0x030 bins[3]: bk          |         +-----------------------------+         |                             |         +-----------------------------+  |
     |  |   Smallbins (2..63)         |         | +0x28 bk_nextsize = NULL    |         |                             |         | +0x28 bk_nextsize = NULL    |  |
     |  |   Largebins (64..126)       |         +-----------------------------+         |                             |         +-----------------------------+  |
     |  |   Bin 127 (unused)          |         | +0x30 Remaining data        |         |                             |         | +0x30 Remaining data        |  |
     |  | +0x800 bins[253]            |         |   ...                       |         |   ...                       |         |   ...                       |  |
     |  +-----------------------------+         +=============================+         +=============================+         +=============================+  |
     |  | +0x808 binmap[4]            |         | +0x500 prev_size = 0x500    |         | +0x110 prev_size = 0x110    |         | +0x700 prev_size = 0x700    |  |
     |  +-----------------------------+         +-----------------------------+         +-----------------------------+         +-----------------------------+  |
     |  | +0x818 next                 |         | +0x508 size (P = 0)         |         | +0x118 size (P = 0)         |         | +0x708 size (P = 0)         |  |
     |  | +0x820 next_free            |         +-----------------------------+         +-----------------------------+         +-----------------------------+  |
     |  | +0x828 attached_threads     |          Next physical chunk                     Next physical chunk                     Next physical chunk              |
     |  | +0x830 system_mem           |                                                                                                                          |
     |  | +0x838 max_system_mem       |          Large unsorted chunk                    Small unsorted chunk                    Large unsorted chunk             |
     |  +-----------------------------+          Normal free path                        Split remainder                         Normal free path                 |
     |                                                                                                                                                           |
     +-----------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk (A).
- The Arena's bk points to the last chunk (C).
- A's bk points back to the sentinel.
- C's fd points back to the sentinel.
- B connects its two logical neighbors.
- All eight fd/bk links form a circular doubly linked list.
- Chunks are not sorted by size.
- Large chunks have both nextsize pointers set to NULL.

Chunk A and Chunk C belong to the largebin size range
and may originate from the normal free path.

Chunk B belongs to the smallbin size range and may
originate from a chunk-splitting operation.

Unlike previous versions, Chunk B cannot originate
from Fastbin consolidation because Fastbins and
malloc_consolidate() have been removed.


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


  Logical traversal:

  fd direction:     U ---> A ---> B ---> C ---> U

  bk direction:     U ---> C ---> B ---> A ---> U
```

Both U nodes in each traversal represent the same
Arena sentinel.


#### Unsorted Bin sentinel

```text
  Actual malloc_state fields         Viewed as malloc_chunk
  ==========================         ======================

  +----------------------------+     +----------------------------+
  | +0x008 top                 |     | +0x00 Header placeholder   |
  +----------------------------+     +----------------------------+
  | +0x010 last_remainder      |     | +0x08 Header placeholder   |
  +============================+     +============================+
  | +0x018 bins[0]             |     | +0x10 fd                   |
  +----------------------------+     +----------------------------+
  | +0x020 bins[1]             |     | +0x18 bk                   |
  +============================+     +============================+


  U = Arena + 0x008

  Address of U->fd = Arena + 0x018
  Address of U->bk = Arena + 0x020
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their
original meanings as Arena metadata.

U represents the address of the top field, not
the pointer value stored inside that field.

Although the sentinel has moved, its fd and bk
offsets relative to U remain unchanged.


#### Changes: Arena metadata after Fastbin removal

```text
       Glibc 2.42                           Glibc 2.43
       ==========                           ==========

       malloc_state                         malloc_state

       +---------------------------+        +---------------------------+
 0x000 | mutex                     |  0x000 | mutex                     |
       +---------------------------+        +---------------------------+
 0x004 | flags                     |  0x004 | flags                     |
       +---------------------------+        +---------------------------+
 0x008 | have_fastchunks           |  0x008 | top [U]                   |
       +---------------------------+        +---------------------------+
 0x00c | padding                   |  0x010 | last_remainder            |
       +---------------------------+        +===========================+
 0x010 | fastbinsY[0]              |  0x018 | bins[0]: fd               |
       +---------------------------+        +---------------------------+
 0x018 | fastbinsY[1]              |  0x020 | bins[1]: bk               |
       +---------------------------+        +===========================+
       |                           |  0x028 | bins[2]: fd               |
       |            ...            |  0x030 | bins[3]: bk               |
       |                           |        |            ...            |
       +---------------------------+        |                           |
 0x058 | fastbinsY[9]              |  0x800 | bins[253]                 |
       +---------------------------+        +---------------------------+
 0x060 | top [U]                   |  0x808 | binmap[4]                 |
       +---------------------------+        +---------------------------+
 0x068 | last_remainder            |  0x818 | next                      |
       +===========================+        +---------------------------+
 0x070 | bins[0]: fd               |  0x820 | next_free                 |
       +---------------------------+        +---------------------------+
 0x078 | bins[1]: bk               |  0x828 | attached_threads          |
       +===========================+        +---------------------------+
 0x080 | bins[2]: fd               |  0x830 | system_mem                |
 0x088 | bins[3]: bk               |        +---------------------------+
       |            ...            |  0x838 | max_system_mem            |
       |                           |        +---------------------------+
 0x858 | bins[253]                 |
       +---------------------------+
 0x860 | binmap[4]                 |
       +---------------------------+
 0x870 | next                      |
       +---------------------------+
 0x878 | next_free                 |
       +---------------------------+
 0x880 | attached_threads          |
       +---------------------------+
 0x888 | system_mem                |
       +---------------------------+
 0x890 | max_system_mem            |
       +---------------------------+


  sizeof(malloc_state) = 0x898              sizeof(malloc_state) = 0x840
                       = 2200 bytes                              = 2112 bytes
```

Removed Arena fields:

```text
  have_fastchunks       0x04 bytes
  alignment padding     0x04 bytes
  fastbinsY[10]         0x50 bytes
                        ----------
  Total reduction       0x58 bytes
```

The top field and all subsequent fields move
backward by 0x58 bytes.

The bins array retains the same number of elements.

```text
  NBINS                = 128
  bins array length    = NBINS * 2 - 2
                       = 254 pointers

  sizeof(bins)         = 254 * 8
                       = 2032 bytes
                       = 0x7f0
```

The physical location of the Unsorted Bin changes,
but its bin index and linked-list structure do not.


#### Changes: Removed Fastbin infrastructure

```text
  Arena metadata
  ==============

      malloc_state
           |
           +--- have_fastchunks       [REMOVED]
           |
           +--- fastbinsY[10]         [REMOVED]


  Global variables
  ================

      global_max_fast                 [REMOVED]


  Internal functions and macros
  =============================

      malloc_consolidate()            [REMOVED]

      fastbin_index()                 [REMOVED]

      get_max_fast()                  [REMOVED]

      set_max_fast()                  [REMOVED]

      NFASTBINS                       [REMOVED]
```

The ordinary backward and forward consolidation
mechanisms remain present.

Removing malloc_consolidate() does not mean
that chunk consolidation has been removed.

It means that the dedicated Fastbin consolidation
infrastructure is no longer necessary.


#### Changes: Free path

```text
  Glibc 2.42                             Glibc 2.43
  ==========                             ==========

       free()                                 free()
          |                                      |
          v                                      v
   Tcache can accept?                     Tcache can accept?
       /        \                             /        \
     YES         NO                         YES         NO
      |           |                          |           |
      v           v                          v           v
   Tcache    Fastbin eligible?            Tcache    Consolidation
                 /       \                               |
               YES        NO                             v
                |          |                      Consolidation result
                v          v                        /     |     \
             Fastbin   Consolidation              /       |       \
                |          |                     v        v        v
                |          |                 Smallbin  Unsorted   Top
                v          |                           Bin       Chunk
       malloc_consolidate()|
                |          |
                +----+-----+
                     |
                     v
               Bin insertion
               or Top Chunk
```

The Glibc 2.42 diagram combines two different
consolidation paths for comparison.

The Glibc 2.43 normal free path has no intermediate
Fastbin storage.

After consolidation, the allocator distinguishes
between small and large resulting chunks.

```text
              Normal free path
                      |
                      v
               Consolidation
                      |
                      v
            Merged with Top Chunk?
                   /       \
                 YES        NO
                  |          |
                  v          v
              Top Chunk   Resulting size
                            /       \
                           /         \
                      < 0x400       >= 0x400
                         |              |
                         v              v
                     Smallbin      Unsorted Bin
```

The diagram applies to ordinary arena-managed chunks.

Directly mmapped chunks follow a different free path.


#### Changes: Sources of Unsorted Bin chunks

```text
  Glibc 2.42
  ==========

      Normal free path     Fastbin consolidation     malloc() splitting
              |                      |                       |
              v                      v                       v
         Large result          Small or large          Small or large
          >= 0x400                  result                remainder
              |                      |                       |
              +----------------------+-----------------------+
                                     |
                                     v
                             +---------------+
                             | Unsorted Bin  |
                             +---------------+


  Glibc 2.43
  ==========

      Normal free path     Fastbin consolidation     malloc() splitting
              |                      X                       |
              v                   REMOVED                    v
         Large result                                  Small or large
          >= 0x400                                        remainder
              |                                              |
              +----------------------+-----------------------+
                                     |
                                     v
                             +---------------+
                             | Unsorted Bin  |
                             +---------------+
```

Unsorted Bin no longer receives chunks from
Fastbin consolidation.

Ordinary small consolidated chunks are still
inserted directly into Smallbins.

Small split remainders can still enter Unsorted Bin.

The diagram excludes chunks merged into Top Chunk
and special allocation paths.


#### Small split remainders remain possible

```text
       Original free chunk (0x610)

       +----------------------------+
 +0x00 | prev_size                  |
       +----------------------------+
 +0x08 | size = 0x611               |
       +============================+
 +0x10 | fd                         |
       +----------------------------+
 +0x18 | bk                         |
       +----------------------------+
 +0x20 | fd_nextsize                |
       +----------------------------+
 +0x28 | bk_nextsize                |
       +----------------------------+
 +0x30 | Remaining data             |
       | ...                        |
       +============================+

                     |
                     | Regular-bin splitting
                     v

       Allocated chunk (0x500)

       +----------------------------+
 +0x00 | prev_size                  |
       +----------------------------+
 +0x08 | size = 0x501               |
       +============================+
 +0x10 |                            |
       |         User data          |
       |             ...            |
       +============================+

       Free split remainder (0x110)

+0x500 | prev_size                  |
       +----------------------------+
+0x508 | size = 0x111               |
       +============================+
+0x510 | fd                         |
       +----------------------------+
+0x518 | bk                         |
       +----------------------------+
+0x520 | Remaining data             |
       | ...                        |
       +============================+

+0x610 | prev_size = 0x110          |
       +----------------------------+
+0x618 | size (P = 0)               |
       +----------------------------+

          Next physical chunk


  Original chunksize   : 0x610
  Allocated chunksize  : 0x500
  Remainder chunksize  : 0x110

  Remainder destination:

        Small split remainder
                  |
                  v
           +--------------+
           | Unsorted Bin |
           +--------------+
```

All offsets are relative to the original chunk address.

The example represents splitting a regular-bin
victim, rather than splitting the Top Chunk.

The presence of small chunks in Unsorted Bin
does not require Fastbins.


#### Allocation and Tcache filling

Glibc 2.43 retains the Tcache-filling branch
inside the Unsorted Bin scan.

```text
                        malloc()
                           |
                           v
                  +------------------+
                  | Tcache lookup    |
                  +------------------+
                      /          \
                    HIT          MISS
                     |             |
                     v             v
                 Allocation   Arena allocation
                                   |
                                   v
                            Smallbin lookup
                            when applicable
                                   |
                                   v
                            +--------------+
                            | Unsorted Bin |
                            +--------------+
                                   |
                                   v
                            Select victim
                                   |
                                   v
                         Integrity validation
                                   |
                                   v
                              Exact fit?
                               /      \
                             YES       NO
                              |         |
                              v         v
                        Tcache can    Regular binning
                        cache here?      /       \
                          /    \        /         \
                        YES     NO     v           v
                         |       |  Smallbin    Largebin
                         v       v
                    Cache chunk Allocation
                         |
                         v
                    Continue scan
                         |
                         v
                    Return cached
                    chunk when applicable
```

The Unsorted Bin Tcache-filling branch remains
restricted to eligible small-Tcache size classes.

Large Tcache support remains available separately.

The diagram omits special cases such as
last_remainder splitting and system allocation.


#### Changes: Safe-Linking after Fastbin removal

```text
  Glibc 2.42
  ==========

  Fastbin chunk          Tcache chunk           Unsorted chunk

  +----------------+     +----------------+     +----------------+
  | prev_size      |     | prev_size      |     | prev_size      |
  +----------------+     +----------------+     +----------------+
  | size           |     | size           |     | size           |
  +================+     +================+     +================+
  | Encoded fd     |     | Encoded next   |     | Raw fd         |
  +----------------+     +----------------+     +----------------+
  |                |     | key            |     | Raw bk         |
  | Remaining data |     +----------------+     +----------------+
  | ...            |     | Remaining data |     | Remaining data |
  +----------------+     +----------------+     +----------------+

  Safe-Linking: YES      Safe-Linking: YES      Safe-Linking: NO


  Glibc 2.43
  ==========

  Fastbin chunk          Tcache chunk           Unsorted chunk

                         +----------------+     +----------------+
                         | prev_size      |     | prev_size      |
                         +----------------+     +----------------+
                         | size           |     | size           |
                         +================+     +================+
      [REMOVED]          | Encoded next   |     | Raw fd         |
                         +----------------+     +----------------+
                         | key            |     | Raw bk         |
                         +----------------+     +----------------+
                         | Remaining data |     | Remaining data |
                         +----------------+     +----------------+

                         Safe-Linking: YES      Safe-Linking: NO
```

Tcache continues to use Safe-Linking.

Unsorted Bin continues to use ordinary raw pointers.

The removal of Fastbins does not introduce pointer
encoding into the Unsorted Bin.


#### Integrity validation

```text
                 _int_malloc()
                       |
                       v
               Select unsorted victim
                       |
                       v
               Validate chunk size
                       |
                       v
               Validate next size
                       |
                       v
               Validate boundary tag
                       |
                       v
               Validate linked list
                       |
                       v
               Validate next P bit
                       |
                       v
                Normal processing
```

The existing Unsorted Bin integrity checks remain
applicable after the Arena layout changes.

They validate the chunk metadata and linked-list
consistency without introducing additional fields
into the Unsorted Bin structure.


#### Properties

```text
  Bin index                : 1
  Arena storage            : bins[0], bins[1]
  Number of bins           : 1 per Arena

  Sentinel offset          : 0x008
  Sentinel fd offset       : 0x018
  Sentinel bk offset       : 0x020

  malloc_state size        : 0x840 bytes
  bins array size          : 0x7f0 bytes
  bins array elements      : 254

  Data structure           : Circular doubly linked list
  Chunk size               : Variable
  Maximum chunk count      : No fixed limit

  Insertion                : fd side (front)
  Scanning                 : bk side (back)
  Ordering                 : FIFO-like
  Size-based sorting       : No

  Pointer type             : Raw chunk pointer
  Pointer encoding         : None
  Safe-Linking             : Not applied to Unsorted Bin
  Binmap tracking          : No

  Tcache                   : Present
  Large Tcache             : Supported
  Tcache filling           : Present for eligible small indices

  Fastbins                 : Removed
  have_fastchunks          : Removed
  global_max_fast          : Removed
  malloc_consolidate()     : Removed

  Normal consolidation     : Present
  Direct Smallbin insertion: Present
  Small split remainders   : May enter Unsorted Bin
  Integrity validation     : Present
```


#### Version comparison

```text
  Property                    Glibc 2.42       Glibc 2.43
  ========                    ==========       ==========

  mutex                       Present          Present
  flags                       Present          Present
  have_fastchunks             Present          Removed
  fastbinsY                   Present          Removed

  top offset                  0x060            0x008
  last_remainder offset       0x068            0x010
  Sentinel offset             0x060            0x008

  bins[0] offset              0x070            0x018
  bins[1] offset              0x078            0x020
  bins[253] offset            0x858            0x800

  binmap offset               0x860            0x808
  next offset                 0x870            0x818
  next_free offset            0x878            0x820
  attached_threads offset     0x880            0x828
  system_mem offset           0x888            0x830
  max_system_mem offset       0x890            0x838

  malloc_state size           0x898            0x840

  Linked list                 Circular DLL     Circular DLL
  fd/bk pointers              Raw              Raw
  Chunk layout                Unchanged        Unchanged

  Tcache                      Present          Present
  Large Tcache support        Present          Present
  Fastbins                    Present          Removed

  malloc_consolidate()        Present          Removed
  Normal consolidation        Present          Present

  Direct Smallbin insertion   Yes              Yes
  Small split remainders      Yes              Yes
  Fastbin consolidation       Yes              No

  Integrity validation        Yes              Yes
  Safe-Linking in Unsorted     No               No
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
- All offsets assume the standard x86-64 layout.
- The three cases represent independent states of the same bin.
- Chunk sizes and their origins are illustrative.
- Small chunks can still exist in Unsorted Bin.
- Fastbin consolidation is no longer a source of
  Unsorted Bin chunks.
- Normal chunk consolidation remains present.
- The sentinel has moved, but the circular doubly
  linked list structure remains unchanged.

</details>

<details>
<summary>Glibc 2.44</summary>

#### Case 1: Empty Unsorted Bin

```text
        malloc_state (Arena)                       Heap memory
        ====================                       ===========

        +--------------------------------+
        | +0x000 mutex (4 B)             |
        | +0x004 flags (4 B)             |
        +--------------------------------+
   +--->| +0x008 top [U]                 |<---+
   |    +--------------------------------+    |
   |    | +0x010 last_remainder          |    |    No free chunks
   |    +================================+    |    in Unsorted Bin
   |    | +0x018 bins[0]: fd = U         |----+
   |    +--------------------------------+
   +----| +0x020 bins[1]: bk = U         |
        +================================+
        | +0x028 bins[2]: fd (0x20)      |
        | +0x030 bins[3]: bk (0x20)      |
        |                                |
        |       Smallbins (2..63)        |
        |             ...                |
        |                                |
        |       Largebins (64..126)      |
        |             ...                |
        |                                |
        |       Bin 127 (unused)         |
        | +0x800 bins[253]               |
        +--------------------------------+
        | +0x808 binmap[4]               |
        +--------------------------------+
        | +0x818 next                    |
        | +0x820 next_free               |
        | +0x828 attached_threads        |
        | +0x830 system_mem              |
        | +0x838 max_system_mem          |
        +--------------------------------+
```

- `U->fd = U`
- `U->bk = U`
- Both pointers refer to the same Arena sentinel.
- An empty Unsorted Bin is represented by circular
  self-references, not NULL pointers.
- The sentinel remains at Arena + 0x008.
- No victim is selected during the unsorted-bin scan.
- Fastbins and have_fastchunks remain absent.
- An empty Unsorted Bin does not imply that Tcache,
  Smallbins or Largebins are empty.


#### Case 2: One free chunk in Unsorted Bin

```text
  +-----------------------------------------------------------------------------------------+
  |     malloc_state (Arena)                        Chunk A (0x500)                         |
  |     +--------------------------------+          First / last                            |
  |     | +0x000 mutex (4 B)             |                                                  |
  |     | +0x004 flags (4 B)             |                                                  |
  |     +--------------------------------+          +--------------------------------+      |
  +---->| +0x008 top [U]                 |<-+   +-->| +0x00 prev_size [A]            |<-+   |
        +--------------------------------+  |   |   +--------------------------------+  |   |
        | +0x010 last_remainder          |  |   |   | +0x08 size = 0x501             |  |   |
        +================================+  |   |   +================================+  |   |
        | +0x018 bins[0]: fd = A         |--x---+   | +0x10 fd = U                   |--x---+
        +--------------------------------+  |       +--------------------------------+  |
     +--| +0x020 bins[1]: bk = A         |  +-------| +0x18 bk = U                   |  |
     |  +================================+          +--------------------------------+  |
     |  | +0x028 bins[2]: fd (0x20)      |          | +0x20 fd_nextsize = NULL       |  |
     |  | +0x030 bins[3]: bk (0x20)      |          +--------------------------------+  |
     |  | Smallbins / Largebins ...      |          | +0x28 bk_nextsize = NULL       |  |
     |  | +0x800 bins[253]               |          +--------------------------------+  |
     |  +--------------------------------+          | +0x30 Remaining data           |  |
     |  | +0x808 binmap[4]               |          | ...                            |  |
     |  +--------------------------------+          +================================+  |
     |  | +0x818 next                    |          | +0x500 prev_size = 0x500       |  |
     |  | +0x820 next_free               |          +--------------------------------+  |
     |  | +0x828 attached_threads        |          | +0x508 size (P = 0)            |  |
     |  | +0x830 system_mem              |          +--------------------------------+  |
     |  | +0x838 max_system_mem          |          Next physical chunk                 |
     |  +--------------------------------+                                              |
     |                                              Normal free path                    |
     |                                                                                  |
     +----------------------------------------------------------------------------------+
```

- `U->fd = A`
- `U->bk = A`
- `A->fd = U`
- `A->bk = U`
- Chunk A is simultaneously the first and last chunk.
- Both Arena pointers refer to Chunk A.
- Both chunk pointers refer back to the Arena sentinel.
- Chunk A belongs to the largebin size range.
- fd_nextsize and bk_nextsize are initialized to NULL.
- The next physical chunk records A's chunk size.
- PREV_INUSE of the next physical chunk is cleared.
- All fd and bk pointers remain raw chunk pointers.

If Chunk A is selected as an exact-fit victim during
the unsorted-bin scan, it is returned directly after
the required allocator operations.

The allocator no longer attempts to cache this victim
through the old unsorted-bin Tcache-filling branch.


#### Case 3: Multiple free chunks in Unsorted Bin

```text
  +---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  |     malloc_state (Arena)                        Chunk A (0x500)                             Chunk B (0x110)                             Chunk C (0x700)                         |
  |     +--------------------------------+          First (newest)                              Intermediate                                Last (oldest)                           |
  |     | +0x000 mutex (4 B)             |                                                                                                                                          |
  |     | +0x004 flags (4 B)             |                                                                                                                                          |
  |     +--------------------------------+          +--------------------------------+          +--------------------------------+          +--------------------------------+      |
  +---->| +0x008 top [U]                 |<-+   +-->| +0x00 prev_size [A]            |<-+   +-->| +0x00 prev_size [B]            |<-+   +-->| +0x00 prev_size [C]            |<-+   |
        +--------------------------------+  |   |   +--------------------------------+  |   |   +--------------------------------+  |   |   +--------------------------------+  |   |
        | +0x010 last_remainder          |  |   |   | +0x08 size = 0x501             |  |   |   | +0x08 size = 0x111             |  |   |   | +0x08 size = 0x701             |  |   |
        +================================+  |   |   +================================+  |   |   +================================+  |   |   +================================+  |   |
        | +0x018 bins[0]: fd = A         |--x---+   | +0x10 fd = B                   |--x---+   | +0x10 fd = C                   |--x---+   | +0x10 fd = U                   |--x---+
        +--------------------------------+  |       +--------------------------------+  |       +--------------------------------+  |       +--------------------------------+  |
     +--| +0x020 bins[1]: bk = C         |  +-------| +0x18 bk = U                   |  +-------| +0x18 bk = A                   |  +-------| +0x18 bk = B                   |  |
     |  +================================+          +--------------------------------+          +--------------------------------+          +--------------------------------+  |
     |  | +0x028 bins[2]: fd (0x20)      |          | +0x20 fd_nextsize = NULL       |          | +0x20 Remaining data           |          | +0x20 fd_nextsize = NULL       |  |
     |  | +0x030 bins[3]: bk (0x20)      |          +--------------------------------+          |                                |          +--------------------------------+  |
     |  | Smallbins / Largebins ...      |          | +0x28 bk_nextsize = NULL       |          | ...                            |          | +0x28 bk_nextsize = NULL       |  |
     |  | +0x800 bins[253]               |          +--------------------------------+          |                                |          +--------------------------------+  |
     |  +--------------------------------+          | +0x30 Remaining data           |          |                                |          | +0x30 Remaining data           |  |
     |  | +0x808 binmap[4]               |          | ...                            |          | ...                            |          | ...                            |  |
     |  +--------------------------------+          +================================+          +================================+          +================================+  |
     |  | +0x818 next                    |          | +0x500 prev_size = 0x500       |          | +0x110 prev_size = 0x110       |          | +0x700 prev_size = 0x700       |  |
     |  | +0x820 next_free               |          +--------------------------------+          +--------------------------------+          +--------------------------------+  |
     |  | +0x828 attached_threads        |          | +0x508 size (P = 0)            |          | +0x118 size (P = 0)            |          | +0x708 size (P = 0)            |  |
     |  | +0x830 system_mem              |          +--------------------------------+          +--------------------------------+          +--------------------------------+  |
     |  | +0x838 max_system_mem          |          Next physical chunk                         Next physical chunk                         Next physical chunk                 |
     |  +--------------------------------+                                                                                                                                      |
     |                                              Normal free path                            Split remainder                             Normal free path                    |
     |                                                                                                                                                                          |
     +--------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

- The Arena's fd points to the first chunk (A).
- The Arena's bk points to the last chunk (C).
- A's bk points back to the sentinel.
- C's fd points back to the sentinel.
- B connects its two logical neighbors.
- All eight fd/bk links form a circular doubly linked list.
- Chunks are not sorted by size.
- Large chunks have both nextsize pointers set to NULL.
- The allocator starts scanning from the bk side.

Chunk A and Chunk C belong to the largebin size range
and may originate from the normal free path.

Chunk B belongs to the smallbin size range and may
originate from a regular-bin splitting operation.

Small chunks can still reside in the Unsorted Bin.

However, exact-fit victims selected during the scan
are no longer used to prefill Tcache.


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


  Logical traversal:

  fd direction:     U ---> A ---> B ---> C ---> U

  bk direction:     U ---> C ---> B ---> A ---> U
```

Both U nodes in each traversal represent the same
Arena sentinel.


#### Unsorted Bin sentinel

```text
  Actual malloc_state fields         Viewed as malloc_chunk
  ==========================         ======================

  +----------------------------+     +----------------------------+
  | +0x008 top                 |     | +0x00 Header placeholder   |
  +----------------------------+     +----------------------------+
  | +0x010 last_remainder      |     | +0x08 Header placeholder   |
  +============================+     +============================+
  | +0x018 bins[0]             |     | +0x10 fd                   |
  +----------------------------+     +----------------------------+
  | +0x020 bins[1]             |     | +0x18 bk                   |
  +============================+     +============================+


  U = Arena + 0x008

  Address of U->fd = Arena + 0x018
  Address of U->bk = Arena + 0x020
```

The sentinel is not a real heap chunk.

The top and last_remainder fields retain their
original meanings as Arena metadata.

U represents the address of the top field, not
the pointer value stored inside that field.

The Arena layout remains unchanged from Glibc 2.43.


#### Changes: Unsorted Bin Scan Simplification

Starting from Glibc 2.44, the allocator no longer
prefills Tcache with exact-fit chunks encountered
during the Unsorted Bin scan.

```text
  Glibc 2.43                          Glibc 2.44
  ==========                          ==========

     Unsorted Bin                        Unsorted Bin
           |                                   |
           v                                   v
     Select victim                       Select victim
           |                                   |
           v                                   v
   Integrity validation                Integrity validation
           |                                   |
           v                                   v
   Last remainder case?                Last remainder case?
       /         \                         /         \
     YES          NO                     YES          NO
      |            |                      |            |
      v            v                      v            v
   Split and    Exact fit?             Split and    Exact fit?
   return        /     \               return        /     \
               YES      NO                         YES      NO
                |        |                          |        |
                v        v                          v        v
          Tcache can   Regular                   Return    Regular
          accept here? binning                   victim    binning
            /    \         |                                  |
          YES     NO       |                                  |
           |       |       |                                  |
           v       v       |                                  |
        Cache    Return    |                                  |
        victim   victim    |                                  |
           |               |                                  |
           +-------+-------+                                  |
                   |                                          |
                   v                                          v
             Continue scan                              Continue scan
                   |
                   v
            Return cached
            chunk if applicable
```

The Glibc 2.44 scan no longer needs to accumulate
matching victims in Tcache.

An exact-fit victim is taken directly from the
Unsorted Bin after validation and removal.

A non-exact-fit victim is normally moved into its
corresponding Smallbin or Largebin.

The last_remainder special case remains present.

These diagrams omit allocation paths occurring
before and after the unsorted-bin scan.


#### Changes: Exact-fit victim handling

```text
  Selected victim
  =================

  +-----------------------------+
  | prev_size                   |
  +-----------------------------+
  | size                        | ---> chunksize == nb
  +=============================+
  | fd                          |
  +-----------------------------+
  | bk                          |
  +-----------------------------+
  |                             |
  |       Remaining data        |
  |             ...             |
  |                             |
  +=============================+
  | prev_size                   |
  +-----------------------------+
  | size (P = 0)                |
  +-----------------------------+
    Next physical chunk


  Glibc 2.43
  ==========

        Exact-fit victim
                |
                v
        Remove from Unsorted Bin
                |
                v
        Mark chunk as in-use
                |
          +-----+------+
          |            |
          v            v
       Tcache       Return to user
       filling
          |
          v
     Continue scan
          |
          v
     Return cached chunk
     when applicable


  Glibc 2.44
  ==========

        Exact-fit victim
                |
                v
        Remove from Unsorted Bin
                |
                v
        Mark chunk as in-use
                |
                v
        Restore Arena flag
        when applicable
                |
                v
        Allocation bookkeeping
                |
                v
        Return chunk2mem(victim)
```

The victim's fd and bk fields are no longer active
linked-list metadata after the victim is allocated.

The former free-chunk data area becomes available
as user memory.


#### Changes: Removed unsorted-bin Tcache infrastructure

The removal affects both the internal scanning logic
and the corresponding configuration parameter.

```text
  _int_malloc()
       |
       +--- tcache_nb
       |        [REMOVED from unsorted-bin scan]
       |
       +--- tc_idx
       |        [REMOVED from unsorted-bin scan]
       |
       +--- return_cached
       |        [REMOVED]
       |
       +--- tcache_unsorted_count
       |        [REMOVED]
       |
       +--- tcache_put() prefill branch
       |        [REMOVED from unsorted-bin scan]
       |
       +--- tcache_get() cached-return branch
                [REMOVED from unsorted-bin scan]


  malloc_par (mp_)
       |
       +--- tcache_unsorted_limit
                [REMOVED]


  Internal tunable handler
       |
       +--- do_set_tcache_unsorted_limit()
                [REMOVED]


  GLIBC_TUNABLES
       |
       +--- glibc.malloc.tcache_unsorted_limit
                [REMOVED]
```

The removal of these components does not eliminate
Tcache from the allocator.

It eliminates the old Tcache-prefilling mechanism
associated specifically with Unsorted Bin scanning.


#### Changes: malloc_par metadata

```text
  Glibc 2.43                      Glibc 2.44
  ==========                      ==========

  malloc_par (mp_)                malloc_par (mp_)

  +--------------------------+    +--------------------------+
  | ...                      |    | ...                      |
  +--------------------------+    +--------------------------+
  | tcache_small_bins        |    | tcache_small_bins        |
  +--------------------------+    +--------------------------+
  | tcache_max_bytes         |    | tcache_max_bytes         |
  +--------------------------+    +--------------------------+
  | tcache_count             |    | tcache_count             |
  +--------------------------+    +--------------------------+
  | tcache_unsorted_limit    |                |
  +--------------------------+                |
                |                             |
                v                             v
       Controls the old               No unsorted-bin
       unsorted prefill               prefill configuration
       scan limit
```

The removed tcache_unsorted_limit field belongs to
malloc_par, not malloc_state.

Therefore, removing it does not shift the Arena's
Unsorted Bin sentinel or its fd/bk fields.

The physical layout of malloc_state remains unchanged.


#### Changes: Scan limits

```text
  Glibc 2.43
  ==========

       Unsorted Bin scan
               |
               +--- MAX_ITERS
               |      General iteration limit
               |
               +--- tcache_unsorted_count
               |      Prefill-related counter
               |
               +--- tcache_unsorted_limit
                      Configurable prefill-related limit


  Glibc 2.44
  ==========

       Unsorted Bin scan
               |
               +--- MAX_ITERS
               |      General iteration limit
               |
               +--- tcache_unsorted_count
               |      [REMOVED]
               |
               +--- tcache_unsorted_limit
                      [REMOVED]
```

The removal of tcache_unsorted_limit does not mean
that the general Unsorted Bin iteration limit has
been removed.

MAX_ITERS remains a separate mechanism.


#### Last remainder special case

The last_remainder optimization remains present
in Glibc 2.44.

```text
        malloc_state (Arena)                       Heap memory

        +--------------------------------+
        | ...                            |         Last remainder (R)
        +--------------------------------+         chunksize = 0x300
   +--->| +0x008 top [U]                 |<---+    +-----------------------------+
   |    +--------------------------------+    | +->| +0x00 prev_size [R]         |
   |    | +0x010 last_remainder = R      |--+ | |  +-----------------------------+
   |    +================================+  | | |  | +0x08 size = 0x301          |
   |    | +0x018 bins[0]: fd = R         |--x-x-+  +=============================+
   |    +--------------------------------+  | |    | +0x10 fd = U                |--+
   +----x--------------------------------+  | +----| +0x18 bk = U                |  |
        | +0x020 bins[1]: bk = R         |  |      +-----------------------------+  |
        +================================+  |      | +0x20 Remaining data        |  |
        | Remaining bins                 |  |      | ...                         |  |
        | ...                            |  |      +=============================+  |
        +--------------------------------+  |                                       |
                                            +----> R (chunk base address)            |
                                                                                    |
                                                    Return link to sentinel U <------+
```

The pointer labels in this supplementary diagram
represent the same R and U addresses.

The last_remainder field is an additional reference
to a chunk. It is not a third Unsorted Bin list link.

The special splitting path requires a small request,
a suitable last_remainder that is the only chunk in
Unsorted Bin, and sufficient space for splitting.

An exact fit is handled by the ordinary exact-fit
branch if the special splitting condition is not met.


#### Example: Splitting last_remainder

```text
  Before allocation
  =================

    Original remainder R
    chunksize = 0x300

    +------------------------------+
    | +0x000 prev_size             |
    +------------------------------+
    | +0x008 size = 0x301          |
    +==============================+
    | +0x010 fd = U                |
    +------------------------------+
    | +0x018 bk = U                |
    +------------------------------+
    |                              |
    |        Remaining data        |
    |              ...             |
    |                              |
    +==============================+
    | +0x300 prev_size = 0x300     |
    +------------------------------+
    | +0x308 size (P = 0)          |
    +------------------------------+

                  |
                  | Allocate normalized size 0x110
                  v

  After allocation
  ================

    Allocated chunk
    chunksize = 0x110

    +------------------------------+
    | +0x000 prev_size             |
    +------------------------------+
    | +0x008 size = 0x111          |
    +==============================+
    |                              |
    |          User data           |
    |              ...             |
    |                              |
    +==============================+

    New remainder R'
    chunksize = 0x1f0

    +------------------------------+
    | +0x110 prev_size             |
    +------------------------------+
    | +0x118 size = 0x1f1          |
    +==============================+
    | +0x120 fd = U                |
    +------------------------------+
    | +0x128 bk = U                |
    +------------------------------+
    |                              |
    |        Remaining data        |
    |              ...             |
    |                              |
    +==============================+
    | +0x300 prev_size = 0x1f0     |
    +------------------------------+
    | +0x308 size (P = 0)          |
    +------------------------------+


  Arena updates:

      U->fd = R'
      U->bk = R'

      R'->fd = U
      R'->bk = U

      av->last_remainder = R'


  Original chunksize   : 0x300
  Allocated chunksize  : 0x110
  Remainder chunksize  : 0x1f0
```

All offsets in this example are relative to the
original remainder address R.

The new remainder replaces the original chunk
in the Unsorted Bin.

The optimization remains independent of the old
Unsorted Bin Tcache-prefilling mechanism.


#### Tcache filling: What remains?

```text
  Glibc 2.43
  ==========

       +--------------+
       |   Smallbin   |----------+
       +--------------+          |
                                 v
                            +----------+
                            |  Tcache  |
                            +----------+
                                 ^
       +--------------+          |
       | Unsorted Bin |----------+
       +--------------+


  Glibc 2.44
  ==========

       +--------------+
       |   Smallbin   |----------+
       +--------------+          |
                                 v
                            +----------+
                            |  Tcache  |
                            +----------+

       +--------------+
       | Unsorted Bin |-----X
       +--------------+

                         Prefill removed
```

Smallbin-to-Tcache filling remains present.

The allocator may still move additional same-sized
Smallbin chunks into Tcache when servicing a suitable
allocation request.

The removed mechanism is specifically the transfer
of exact-fit victims from the Unsorted Bin scan
into Tcache.


#### Free path

```text
                         free()
                            |
                            v
                  +-------------------+
                  | Tcache can accept?|
                  +-------------------+
                       /         \
                     YES          NO
                      |            |
                      v            v
                   Tcache    Normal free path
                                   |
                                   v
                           +---------------+
                           | Consolidation |
                           +---------------+
                                   |
                                   v
                          Merged with Top?
                              /       \
                            YES        NO
                             |          |
                             v          v
                         Top Chunk  Resulting size
                                      /        \
                                     /          \
                                 < 0x400      >= 0x400
                                    |             |
                                    v             v
                               Smallbin     Unsorted Bin
```

The diagram applies to ordinary Arena-managed chunks.

Directly mmapped chunks follow a different free path.

Fastbins remain absent.

Direct Smallbin insertion remains present.

The removal of Tcache filling from Unsorted Bin
does not change the ordinary free path shown above.


#### Sources of Unsorted Bin chunks

```text
       Normal free path                 malloc() splitting
               |                                 |
               v                                 v
       +----------------+               +----------------+
       | Consolidation  |               | Split victim   |
       +----------------+               +----------------+
               |                                 |
               v                                 v
       +----------------+               +----------------+
       | Large result   |               | Small or large |
       | >= 0x400       |               | remainder      |
       +----------------+               +----------------+
               |                                 |
               +----------------+----------------+
                                |
                                v
                        +---------------+
                        | Unsorted Bin  |
                        |               |
                        | Small chunks  |
                        | Large chunks  |
                        +---------------+


  Fastbin consolidation:

                  [REMOVED since Glibc 2.43]
```

Unsorted Bin can still contain small split remainders.

Ordinary small consolidated chunks continue to enter
Smallbins directly.

Chunks merged into Top Chunk are not inserted into
Unsorted Bin.


#### Allocation path through Unsorted Bin

```text
                         malloc()
                            |
                            v
                   +----------------+
                   | Tcache lookup  |
                   +----------------+
                       /        \
                     HIT        MISS
                      |           |
                      v           v
                  Allocation  Arena allocation
                                  |
                                  v
                           Smallbin lookup
                           when applicable
                                  |
                                  v
                          +--------------+
                          | Unsorted Bin |
                          +--------------+
                                  |
                                  v
                          Select victim
                          from bk side
                                  |
                                  v
                       Integrity validation
                                  |
                                  v
                        Last remainder
                        splitting case?
                           /        \
                         YES         NO
                          |           |
                          v           v
                     Split victim  Remove victim
                          |           |
                          v           v
                     Allocation    Exact fit?
                                    /     \
                                  YES      NO
                                   |        |
                                   v        v
                              Allocation  Regular binning
                                           /        \
                                          /          \
                                         v            v
                                     Smallbin      Largebin
                                          \          /
                                           \        /
                                            v      v
                                          Continue scan
                                                |
                                                v
                                      Further allocation paths
                                      if no victim was returned
```

This diagram represents the common allocation flow.

The Smallbin lookup has its own Tcache-prefilling
mechanism, which is not expanded in this diagram.

The Unsorted Bin exact-fit path no longer contains
a Tcache-prefilling decision.


#### Integrity validation

```text
                 _int_malloc()
                       |
                       v
               Select unsorted victim
                       |
                       v
               Validate chunk size
                       |
                       v
               Validate next size
                       |
                       v
               Validate boundary tag
                       |
                       v
               Validate linked list
                       |
                       v
               Validate next P bit
                       |
                       v
                Normal processing
                       |
          +------------+-------------+
          |            |             |
          v            v             v
     Last remainder  Exact fit   Regular binning
        splitting
          |            |
          v            v
      Allocation   Allocation


  Detected inconsistency
             |
             v
      malloc_printerr()
             |
             v
      Process termination
```

The existing Unsorted Bin integrity validation
remains present.

Removing the Tcache-prefilling branch does not
remove these consistency checks.

Safe-Linking still does not encode the fd and bk
pointers used by the circular doubly linked list.


#### Properties

```text
  Bin index                 : 1
  Arena storage             : bins[0], bins[1]
  Number of bins            : 1 per Arena

  Sentinel offset           : 0x008
  Sentinel fd offset        : 0x018
  Sentinel bk offset        : 0x020

  malloc_state size         : 0x840 bytes
  bins array size           : 0x7f0 bytes
  bins array elements       : 254

  Data structure            : Circular doubly linked list
  Chunk size                : Variable
  Maximum chunk count       : No fixed limit

  Insertion                 : fd side (front)
  Scanning                  : bk side (back)
  Ordering                  : FIFO-like
  Size-based sorting        : No

  Pointer type              : Raw chunk pointer
  Pointer encoding          : None
  Safe-Linking              : Not applied to Unsorted Bin
  Binmap tracking           : No

  Tcache                    : Present
  Large Tcache              : Supported
  Tcache filling from
  Unsorted Bin              : Removed

  Tcache filling from
  Smallbin                  : Present

  tcache_unsorted_limit     : Removed
  tcache_unsorted_count     : Removed
  return_cached             : Removed

  Fastbins                  : Removed since Glibc 2.43
  malloc_consolidate()      : Removed since Glibc 2.43

  Normal consolidation      : Present
  Direct Smallbin insertion : Present
  Small split remainders    : May enter Unsorted Bin
  Last remainder splitting  : Present
  Integrity validation      : Present

  General scan limit        : MAX_ITERS
```


#### Version comparison

```text
  Property                    Glibc 2.43       Glibc 2.44
  ========                    ==========       ==========

  mutex                       Present          Present
  flags                       Present          Present

  top offset                  0x008            0x008
  last_remainder offset       0x010            0x010
  Sentinel offset             0x008            0x008

  bins[0] offset              0x018            0x018
  bins[1] offset              0x020            0x020
  bins[253] offset            0x800            0x800

  binmap offset               0x808            0x808
  next offset                 0x818            0x818
  next_free offset            0x820            0x820
  attached_threads offset     0x828            0x828
  system_mem offset           0x830            0x830
  max_system_mem offset       0x838            0x838

  malloc_state size           0x840            0x840

  Linked list                 Circular DLL     Circular DLL
  fd/bk pointers              Raw              Raw
  Chunk layout                Unchanged        Unchanged

  Tcache                      Present          Present
  Large Tcache                Supported        Supported
  Fastbins                    Removed          Removed

  Unsorted Tcache filling     Present          Removed
  Smallbin Tcache filling     Present          Present

  tcache_unsorted_limit       Present          Removed
  tcache_unsorted_count       Present          Removed
  return_cached               Present          Removed

  MAX_ITERS                   Present          Present

  Direct Smallbin insertion   Yes              Yes
  Small split remainders      Yes              Yes
  Last remainder splitting    Yes              Yes

  Integrity validation        Yes              Yes
  Safe-Linking in Unsorted     No               No

  Arena layout change         -                None
```


#### Legend

```text
  [U]   : Unsorted Bin sentinel address
  [A]   : Chunk A base address
  [B]   : Chunk B base address
  [C]   : Chunk C base address
  [R]   : Last remainder chunk address

  --->  : Raw pointer
  <---  : Raw pointer
  x     : Crossing lines (not connected)
  +     : Connection or corner
  X     : Removed path

  ====  : Metadata / data separator or physical chunk boundary

  P     : PREV_INUSE
  nb    : Normalized requested chunk size
```

- Chunk boxes are not drawn to scale.
- Logical neighbors are not necessarily physical neighbors.
- Newest / Oldest refer to insertion order.
- All offsets assume the standard x86-64 layout.
- The three cases represent independent states of the same bin.
- Chunk sizes and their origins are illustrative.
- The Unsorted Bin sentinel remains unchanged from Glibc 2.43.
- Tcache filling from Unsorted Bin is removed.
- Tcache filling from Smallbins remains present.
- Small split remainders can still enter Unsorted Bin.
- The circular doubly linked list structure remains unchanged.

</details>
