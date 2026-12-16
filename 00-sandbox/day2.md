# Day 2: Input/Output (`printf` & `scanf`) and x86-64 Registers

Today is already the second day of my reverse engineering journey. 

## Theory: Format Specifiers & Register Evolution

First, I reviewed standard input/output functions—specifically how `printf` and `scanf` work with format specifiers to display and read variables. Since I had already touched on this yesterday, it wasn't difficult to grasp.

Next came something much more interesting: **registers**. I watched a great video explaining the history of how the first microprocessors were invented. It started with a company called **Datapoint** (*Computer Terminal Corporation*), which designed the architecture prototype and later worked together with a newly formed **Intel** to build the actual chip.

Initially, there were 4 main registers:
* **A** — Accumulator
* **B** — Base
* **C** — Counter
* **D** — Data

Over time, they expanded as bit-width increased:
1. **16-bit:** Split into high and low 8-bit parts like `AL` and `AH` (making up the 16-bit `AX`).
2. **32-bit:** Extended to `EAX`, `EDX`, etc.
3. **64-bit:** Expanded to the final `RAX`, `RDX`, etc. (along with additional registers like `R8`, `R9`, `R10`, though I didn't dive too deep into those yet).

---

## Practice: Analyzing Assembly in IDA

After the theory, I wrote a small C program and opened it in IDA to analyze the disassembly:

```c
#include <stdio.h>

int main() {
    int pin = 0;
    printf("Enter PIN: ");
    scanf("%d", &pin);
    printf("Your PIN is: %d\n", pin);
    return 0;
}
```

Looking at assembly for the third time, it didn't feel nearly as intimidating as it did at the very beginning. I was able to intuitively follow the general flow of the code right away, and then broke down the details of what moves where. 

However, my biggest breakthrough happened when I modified the code by adding a second variable (`code`) and analyzed it again:

```c
#include <stdio.h>

int main() {
    int pin = 0;
    int code = 777;
    printf("Enter PIN: ");
    scanf("%d", &pin);
    printf("PIN: %d, Code: %d\n", pin, code);
    return 0;
}
```

Using the experience from dissecting the first snippet, I could immediately trace how everything worked. That was the turning point where the big picture clicked for me.

---

## Key Takeaway

I finally understood the core purpose of registers. In short: in assembly, we are literally translating our high-level C code by moving variables and arguments into small, fast memory cells inside the CPU—the registers. That is the whole reason they exist. From those registers, the instructions are translated directly into machine code (`0`s and `1`s) that the hardware can execute.

I didn't master every low-level technical nuance today, and that's fine—I grasped the core essence of how it all fits together, which is exactly what I need at the start of this path.
