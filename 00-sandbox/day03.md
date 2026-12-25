# Day 3: Reverse Engineering

Today is already Day 3 of my reverse engineering journey, and today was the last day of theory for this week. Starting tomorrow, I will begin doing my first crackme challenges. But first, let's break down what I understood today.

Today I learned, in simple terms, conditions in assembly — specifically `cmp`, `jnz`, and `jz` (jmz). I understood how these checks work: right from the start, our code/values are copied into registers and set up so that toward the end something gets subtracted (I didn't fully understand what exactly), and the remainder is checked. Depending on that remainder, a check is performed — whether it's right or wrong. Overall, in terms of theory, that's everything I understood.

Now let's move on to the more interesting part: the fact that I practically correctly disassembled and analyzed the assembly code (here is the C code that AI generated for me, which I analyzed):

```c
#include <stdio.h>

int main() {
    int pin;
    printf("Enter PIN: ");
    scanf("%d", &pin);

    if (pin == 1337) {
        printf("Access GRANTED!\n");
    } else {
        printf("Access DENIED!\n");
    }

    return 0;
}
```

Looking at assembly for the fourth time, not only am I not scared anymore, I'm actually starting to understand things better and better.

First, I analyzed and understood that what was in front of me was copying (basically preparation) for `printf` and its subsequent call:

```nasm
00101169  PUSH       RBP
0010116a  MOV        RBP, RSP
0010116d  SUB        RSP, 0x10
00101171  MOV        RAX, qword ptr FS:[0x28]
0010117a  MOV        qword ptr [RBP + local_10], RAX
0010117e  XOR        EAX, EAX
00101180  LEA        RAX, [s_Enter_PIN:_00102004]
00101187  MOV        RDI, RAX
0010118a  MOV        EAX, 0x0
0010118f  CALL       <EXTERNAL>::printf
```

And next comes the most interesting part — the check:

```nasm
001011af  MOV        EAX, dword ptr [RBP + local_14]
001011b2  CMP        EAX, 0x539
001011b7  JNZ        LAB_001011ca
001011b9  LEA        RAX, [s_Access_GRANTED!_00102013]
001011c0  MOV        RDI, RAX
001011c3  CALL       <EXTERNAL>::puts
001011c8  JMP        LAB_001011d9
```

You can spot this by the familiar `cmp` and `jnz` / `jz` instructions. That is, we see that at first there is a check for "not equal": if the condition at the top ends up with a remainder of zero, our `jnz` jumps us to another line where "Access DENIED" gets called, and if there is a remainder (like `1`, I think — I didn't quite catch the exact mechanics of how it subtracts and clears there).

Overall, that's everything. I wouldn't say I understood every single technical detail with 100% precision, but for Day 3, this is normal, and I think it will all catch up with practice.

**Update:** I figured out that the logic with `jnz` actually works the other way around — when the result after `cmp` is zero (`ZF = 1`), `jnz` does not jump and lets execution go into `Access GRANTED`, and when it's not zero (`ZF = 0`), it jumps to `Access DENIED`.
