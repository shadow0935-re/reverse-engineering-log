# Day 0: Environment Setup & First x86-64 Disassembly

**Date:** 2026-12-14  
**Tools:** MinGW-w64 (`gcc 16.2.0`), IDA Pro 9.2  
**Target:** Custom x64 PE binary (`types.exe`) compiled with `-O0 -m64`

## Objective
Set up a local Windows compilation and disassembly workflow, then observe how primitive C data types (`int`, `long long`, `char`) are allocated on the stack and passed to `printf` under the Microsoft x64 calling convention.

## Source Code (`types.c`)
```c
#include <stdio.h>

int main() {
    int a = 1337;
    long long b = 0x1122334455667788;
    char c = 'Z';
    printf("%d %llx %c\n", a, b, c);
    return 0;
}
```

## Disassembly Breakdown (`main`)
```assembly
var_11 = byte ptr -11h
var_10 = qword ptr -10h
var_4  = dword ptr -4

push    rbp
mov     rbp, rsp
sub     rsp, 40h
call    __main
mov     [rbp+var_4], 539h                 ; int a = 1337 (4 bytes)
mov     rax, 1122334455667788h
mov     [rbp+var_10], rax                 ; long long b (8 bytes, loaded via RAX)
mov     [rbp+var_11], 5Ah                 ; char c = 'Z' (1 byte)
movsx   r8d, [rbp+var_11]
mov     rdx, [rbp+var_10]
mov     eax, [rbp+var_4]
lea     rcx, Format                       ; "%d %llx %c\n"
mov     r9d, r8d                          ; 4th arg -> R9D
mov     r8, rdx                           ; 3rd arg -> R8
mov     edx, eax                          ; 2nd arg -> EDX
call    printf
mov     eax, 0                            ; return 0
add     rsp, 40h
pop     rbp
retn
```

## Key Takeaways
1. **Data Sizes in Assembly:** `byte` = 1 byte (`char`), `dword` = 4 bytes (`int`), `qword` = 8 bytes (`long long` / 64-bit pointers).
2. **64-bit Immediates:** x86-64 cannot move a 64-bit constant directly into memory; the compiler loads it into `RAX` first (`mov rax, imm64` -> `mov [mem], rax`).
3. **Memory-to-Memory Restriction:** `mov` cannot transfer data directly between two memory addresses; a general-purpose register always acts as an intermediary.
4. **Microsoft x64 Calling Convention:** The first four integer/pointer arguments are passed via `RCX`, `RDX`, `R8`, and `R9` before executing `call`.
