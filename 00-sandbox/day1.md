# Day 1: C Data Types & Seeing Them in IDA Pro

So today I watched a short video on data types in C. I realized that every data type has its own specific format specifier — idk how to explain it better, like in `printf` where you use `%c` for a character and so on. I also got that each data type gets a specific amount of bytes allocated to it. I don't want to go too deep into exact byte counts for every single type because this isn't a textbook, it's my personal notes.

Still, just to make it clear for anyone reading this, let's take `short` as an example: it's a basic integer where you can store any number roughly from `-32k` to `32k`. If you slap `unsigned` on it (meaning no sign), the range shifts from `0` to `64k` — basically non-negative numbers only. To print it out, you use `%d`. All the other data types work on pretty much the same logic. Oh, almost forgot to mention: `short` takes up **2 bytes** of memory. That's pretty much it for the theory part.

Next, I generated a simple piece of C code and tore it apart in IDA:

```c
#include <stdio.h>

int main() {
    char a = 'A';                 // 1 byte (0x41 in ASCII)
    short b = 1000;               // 2 bytes (0x3E8)
    int c = 100000;               // 4 bytes (0x186A0)
    long long d = 5000000000;     // 8 bytes (0x12A05F200)

    printf("Sizes: %zu, %zu, %zu, %zu\n", sizeof(a), sizeof(b), sizeof(c), sizeof(d));
    printf("Values: %c, %d, %d, %lld\n", a, b, c, d);
    return 0;
}
```

Compared to yesterday, there's actual progress — I started understanding assembly a bit and managed to read this code right off the disassembly: like when stuff gets copied around and when functions get called. For example, right before the first `printf` call, you can clearly see how `mov` connects the function arguments with our values:

```asm
mov     [rsp+40h+var_20], 8
mov     r9d, 4
mov     r8d, 2
mov     edx, 1
lea     rax, Format     ; "Sizes: %zu, %zu, %zu, %zu\n"
mov     rcx, rax
call    printf
```

Also, right at the very top of the function, you can see all the local variables laid out and immediately tell what data types we're dealing with:

```asm
var_10 = qword ptr -10h
var_8  = dword ptr -8
var_4  = word ptr -4
var_1  = byte ptr -1
```

You can visually see how many bytes are allocated per variable:
* `byte` = **1 byte**
* `word` = **2 bytes**
* `dword` = **4 bytes**
* `qword` = **8 bytes**

We can also see the hexadecimal representation of our character/number (like `41h` for `'A'`). There's a special table for translating these codes — it's called the **ASCII** table.

Overall, that's a wrap for today. Not sure if everything I wrote here makes total sense, cuz lol I'm neither a teacher nor a poet.
