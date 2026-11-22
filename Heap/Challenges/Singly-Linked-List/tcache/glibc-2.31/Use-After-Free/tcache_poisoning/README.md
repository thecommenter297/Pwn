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

## Example

You really should try debugging it yourself so you can get a better understanding.

Source: https://github.com/shellphish/how2heap/blob/master/glibc_2.31/tcache_poisoning.c

<details>
  <summary>Source code C</summary>

**tcache_poisoning.c**

```tcache_poisoning.c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <assert.h>

int main()
{
        // disable buffering
        setbuf(stdin, NULL);
        setbuf(stdout, NULL);

        printf("This file demonstrates a simple tcache poisoning attack by tricking malloc into\n"
                   "returning a pointer to an arbitrary location (in this case, the stack).\n"
                   "The attack is very similar to fastbin corruption attack.\n");
        printf("After the patch https://sourceware.org/git/?p=glibc.git;a=commit;h=77dc0d8643aa99c92bf671352b0a8adde705896f,\n"
                   "We have to create and free one more chunk for padding before fd pointer hijacking.\n\n");

        size_t stack_var;
        printf("The address we want malloc() to return is %p.\n", (char *)&stack_var);

        printf("Allocating 2 buffers.\n");
        intptr_t *a = malloc(128);
        printf("malloc(128): %p\n", a);
        intptr_t *b = malloc(128);
        printf("malloc(128): %p\n", b);

        printf("Freeing the buffers...\n");
        free(a);
        free(b);

        printf("Now the tcache list has [ %p -> %p ].\n", b, a);
        printf("We overwrite the first %lu bytes (fd/next pointer) of the data at %p\n"
                   "to point to the location to control (%p).\n", sizeof(intptr_t), b, &stack_var);
        b[0] = (intptr_t)&stack_var;
        printf("Now the tcache list has [ %p -> %p ].\n", b, &stack_var);

        printf("1st malloc(128): %p\n", malloc(128));
        printf("Now the tcache list has [ %p ].\n", &stack_var);

        intptr_t *c = malloc(128);
        printf("2nd malloc(128): %p\n", c);
        printf("We got the control\n");

        assert((long)&stack_var == (long)c);
        return 0;
}
```
</details>

<details>
  <summary>Debugging script with Python+Pwntools+Pwndbg</summary>

**debug.py**

```debug.py
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
from pwn import *

exe = context.binary = ELF(args.EXE or './tcache_poisoning_patched')




def start(argv=[], *a, **kw):
    '''Start the exploit against the target.'''
    if args.GDB:
        return gdb.debug([exe.path] + argv, gdbscript=gdbscript, *a, **kw)
    else:
        return process([exe.path] + argv, *a, **kw)

gdbscript = '''
b *main+132
b *main+170
b *main+222
b *main+234
b *main+311
b *main+347
b *main+401
'''.format(**locals())

# -- Exploit goes here --

io = start()

io.interactive()
```

```bash
./debug.py GDB
```
</details>
