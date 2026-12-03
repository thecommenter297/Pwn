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

## 1. Phân tích chương trình

### **`+) main`**
Challenge cung cấp một binary `chall_patched` cùng với `libc.so.6` và `ld-linux-x86-64.so.2`. Kiểm tra thư viện cho thấy chương trình sử dụng **glibc 2.31**.

Đọc hàm `main` ta thấy người dùng có thể tương tác với priority queue thông qua các chức năng `insert`, `delete`, `peek`, `edit` và `count`.

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char s1[8]; // [rsp+0h] [rbp-20h] BYREF
  __int64 v5; // [rsp+8h] [rbp-18h]
  char *s; // [rsp+10h] [rbp-10h]
  FILE *stream; // [rsp+18h] [rbp-8h]

  setbuf(stdin, 0);
  setbuf(stdout, 0);
  setbuf(stderr, 0);
  stream = fopen("flag.txt", "r");
  if ( stream )
  {
    s = malloc(0x64u);
    fgets(s, 100, stream);
    fclose(stream);
  }
  array = calloc(8u, 8u);
  capacity = 8;
  size = 0;
  puts("=== Welcome to the priority queue interface ===");
  while ( 1 )
  {
    while ( 1 )
    {
      while ( 1 )
      {
        while ( 1 )
        {
          while ( 1 )
          {
            while ( 1 )
            {
              puts("Operation (insert/delete/peek/edit/count/quit): ");
              *s1 = 0;
              v5 = 0;
              __isoc99_scanf("%15s", s1);
              if ( strcmp(s1, "insert") )
                break;
              insert();
            }
            if ( strcmp(s1, "delete") )
              break;
            delete();
          }
          if ( strcmp(s1, "peek") )
            break;
          peek();
        }
        if ( strcmp(s1, "edit") )
          break;
        edit();
      }
      if ( strcmp(s1, "count") )
        break;
      count();
    }
    if ( !strcmp(s1, "quit") )
      break;
    puts("Invalid operation!");
  }
  puts("Bye!");
  return 0;
}
```

Quan sát tổng quan chương trình bằng `Function Calls`:

```
Address	Called function
.text:0000000000001727	call    _setbuf
.text:000000000000173B	call    _setbuf
.text:000000000000174F	call    _setbuf
.text:0000000000001762	call    _fopen
.text:0000000000001777	call    _malloc
.text:0000000000001790	call    _fgets
.text:000000000000179C	call    _fclose
.text:00000000000017AB	call    _calloc
.text:00000000000017D2	call    _puts
.text:00000000000017DE	call    _puts
.text:0000000000001806	call    ___isoc99_scanf
.text:0000000000001819	call    _strcmp
.text:0000000000001822	call    insert
.text:0000000000001837	call    _strcmp
.text:0000000000001840	call    delete
.text:0000000000001855	call    _strcmp
.text:000000000000185E	call    peek
.text:0000000000001876	call    _strcmp
.text:000000000000187F	call    edit
.text:0000000000001897	call    _strcmp
.text:00000000000018A0	call    count
.text:00000000000018B8	call    _strcmp
.text:00000000000018C8	call    _puts
.text:00000000000018DB	call    _puts
```


* Ta thấy chương trình đọc flag vào một vùng nhớ được cấp phát bằng `malloc(0x64)` ngay từ khi khởi động. Con trỏ này được lưu trong biến cục bộ của `main()`. Như vậy flag đã nằm trên heap, ta có thể hướng đến việc đọc vùng nhớ này.

```c
stream = fopen("flag.txt", "r");
if ( stream )
{
  s = malloc(0x64u);
  fgets(s, 100, stream);
  fclose(stream);
}
```

* Tiếp theo chương trình khởi tạo một array nằm trên sách gồm 8 phần tử, mỗi phần tử có size là 8 byte.

```c
array = calloc(8u, 8u);
capacity = 8;
size = 0;
```

Ở đây ta cũng chưa rõ lắm về vai trò của `array`, `capacity` và `size`. Để tìm hiểu đoạn mơ hồ này ta có thể dùng tool `ObjectFlow` để tra xem `array` và các biến kia được sử dụng thế nào. Nên chọn chế độ Direct trong `ObjectFlow` để phân tích trước, tránh bị nhiễu loạn bởi các giá trị ảnh hưởng gián tiếp.

Khá nhiều lệnh hỗn độn. Tạm để sau với `array` vậy.

<img width="1535" height="718" alt="image" src="https://github.com/user-attachments/assets/832d7610-9f08-44ae-b459-3e8513c2d082" />

Đến đây có thể tạm hiểu rõ hơn phần nào vai trò của `capacity` và `size`, chắc hẳn nó có liên quan đến cái `array` kia trong việc quản lý số lượng phần tử của `array`. (Đây là lúc viết mình cứ nói vậy chứ còn phải đến lúc debug động mình mới hiểu ra đấy 🥲)

* Alright, phần còn lại là các hàm chức năng `insert`, `delete`, `peek`, `edit`, `count`. Ta sẽ đi vào phân tích từng hàm.

###  **`+) insert`**

Trong `insert()`, chương trình đọc chuỗi vào một buffer trên stack, sau đó cấp phát bộ nhớ dựa trên độ dài thực tế của chuỗi.

```c
int insert()
{
  size_t v0; // rax
  int i; // eax
  char s[8]; // [rsp+0h] [rbp-A0h] BYREF
  __int64 v4; // [rsp+8h] [rbp-98h]
  __int64 v5; // [rsp+10h] [rbp-90h]
  __int64 v6; // [rsp+18h] [rbp-88h]
  __int64 v7; // [rsp+20h] [rbp-80h]
  __int64 v8; // [rsp+28h] [rbp-78h]
  __int64 v9; // [rsp+30h] [rbp-70h]
  __int64 v10; // [rsp+38h] [rbp-68h]
  __int64 v11; // [rsp+40h] [rbp-60h]
  __int64 v12; // [rsp+48h] [rbp-58h]
  __int64 v13; // [rsp+50h] [rbp-50h]
  __int64 v14; // [rsp+58h] [rbp-48h]
  __int64 v15; // [rsp+60h] [rbp-40h]
  __int64 v16; // [rsp+68h] [rbp-38h]
  __int64 v17; // [rsp+70h] [rbp-30h]
  __int64 v18; // [rsp+78h] [rbp-28h]
  void *dest_1; // [rsp+88h] [rbp-18h]
  int capacity; // [rsp+94h] [rbp-Ch]
  char *dest; // [rsp+98h] [rbp-8h]

  puts("Message: ");
  *s = 0;
  v4 = 0;
  v5 = 0;
  v6 = 0;
  v7 = 0;
  v8 = 0;
  v9 = 0;
  v10 = 0;
  v11 = 0;
  v12 = 0;
  v13 = 0;
  v14 = 0;
  v15 = 0;
  v16 = 0;
  v17 = 0;
  v18 = 0;
  __isoc99_scanf("%127s", s);
  v0 = strlen(s);
  dest = malloc(v0 + 1);
  strcpy(dest, s);
  if ( capacity == size )
  {
    capacity = 2 * capacity;
    dest_1 = calloc(2 * capacity, 8u);
    memcpy(dest_1, array, 8LL * capacity);
    free(array);
    array = dest_1;
    capacity = capacity;
  }
  *(array + size) = dest;
  i = size++;
  return move_up(i);
}
```

- Ta thấy `malloc()` chỉ cấp phát đúng `strlen(buf) + 1` byte. Chẳng hạn, khi insert chuỗi `"a"`, chương trình chỉ yêu cầu 2 byte, tương ứng với một chunk có kích thước thực tế `0x20` trên glibc x86-64.

- Sau khi thêm phần tử vào mảng, `move_up()` được gọi để khôi phục tính chất min-heap. Vì vậy, nếu insert lần lượt các chuỗi `"c"`, `"b"`, `"a"` thì phần tử đầu tiên sẽ là `"a"`, mặc dù `"a"` được cấp phát sau cùng.
