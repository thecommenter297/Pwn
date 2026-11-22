# Priority Queue

## Chall

Source: https://github.com/b01lers/b01lers-ctf-2026-public/tree/main/src/pwn/priority-queue/build_out

**Patch**:

```rust
$ ls
chall  exploit.py  flag.txt  ld-linux-x86-64.so.2  libc.so.6

$ cp chall chall_patched

$ patchelf --set-interpreter ./ld-linux-x86-64.so.2 ./chall_patched

$ patchelf --set-rpath '$ORIGIN' ./chall_patched
```


