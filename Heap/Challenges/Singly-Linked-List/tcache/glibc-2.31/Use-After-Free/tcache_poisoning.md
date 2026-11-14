## Theory
* **Stage 1**: `malloc(128)` and `free()` twice.
```bash
                  +-----------------+          +-----------------+
                  |    prev_size    |          |    prev_size    |
                  +-----------------+          +-----------------+
                  |  size (0x91)    |          |  size (0x91)    |
                  +-----------------+          +-----------------+
[7] Bin 0x90 ---->|    next (fd)    +--------->|    next (fd)    +---------> NULL (0x00)
(<= 136 bytes)    +-----------------+          +-----------------+
                  |  key = tcache   |          |  key = tcache   |
                  +-----------------+          +-----------------+
                  |   ... (data)    |          |   ... (data)    |
                  |   120 bytes     |          |   120 bytes     |
                  +-----------------+          +-----------------+
                  Chunk 1 (Last freed)         Chunk 2 (Freed earlier)

```

* **Stage 2**: Tcache poisoning (Overwriting fd/next pointer via Use-After-Free)

```bash
                  +-----------------+          +-----------------+
                  |    prev_size    |          |    prev_size    |
                  +-----------------+          +-----------------+
                  |  size (0x91)    |          |  size (0x91)    |
                  +-----------------+          +-----------------+
[7] Bin 0x90 ---->|    next (fd)    +--------->| Target Address  |
(<= 136 bytes)    +-----------------+          | (Stack / GOT /  |
                  |  key = tcache   |          |  __free_hook)   |
                  +-----------------+          +-----------------+
                  |   ... (data)    |
                  |   120 bytes     |
                  +-----------------+
                  Chunk 1 (Last freed)           Fake Chunk

```

* **Stage 3**: Calling `malloc()` twice

  * **3.1**: `malloc(128)` to take the head chunk out of the tcachebin

```bash
  [Returned to program]                                         [Head of Tcache Bin]
  +-----------------+                                           +-----------------+
  |    prev_size    |                                           |    prev_size    |
  +-----------------+                                           +-----------------+
  |  size (0x91)    |                                           |  size (0x91)    |
  +-----------------+           [7] Bin 0x90 (<= 136 bytes) --> +-----------------+
  |  User Data      |                                           | Target Address  |
  |  (Chunk 1)      |                                           | (Stack / GOT /  |
  |                 |                                           |  __free_hook)   |
  |  136 bytes      |                                           +-----------------+
  +-----------------+                                                Fake Chunk
  (DONT CARE ABOUT THIS CHUNK)                                  (PAY ATTENTION TO THIS CHUNK)
```

  * **3.2**: `malloc(128)` again to take control of Target Address

```bash
                                          [Returned to program -> Arbitrary Write!]
                                          +-----------------+
                                          |    prev_size    |
                                          +-----------------+
                                          |  size (0x91)    |
                                          +-----------------+   <----- User pointer returned by void *p = malloc(128)
  [7] Bin 0x90 ----> (Corrupted / Trash)  | Target Address  |
  (<= 136 bytes)                          | (Stack / GOT /  |
                                          |  __free_hook)   |
                                          +-----------------+
                                               Fake Chunk

```
