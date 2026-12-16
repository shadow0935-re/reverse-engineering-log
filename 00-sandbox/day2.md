# Day 2: Format Specifiers (`printf` / `scanf`) and Registers

Today is already the second day of my reverse engineering journey. 

## Theory: Format Specifiers & Register History

Today I studied format specifiers (how `printf` and `scanf` work, how to output variables, etc.). Overall, I had already touched on this a bit yesterday, so it wasn't difficult.

Next came something way more interesting: **registers**. I watched a cool video explaining how and who invented the first processors. It was a company called **Datapoint** (*Computer Terminal Corporation*)—they developed the prototype of this chip, and later worked together with a not-yet-created **Intel** to build it. 

In the beginning, there were 4 registers:
* **A** — Accumulator
* **B** — Base
* **C** — Counter
* **D** — Data

Over time, they expanded because the number of bits expanded:
* **16-bit:** `AL` and `AH` appeared—two 8-bit parts making up 16 bits (`AX`).
* **32-bit:** Later, it was extended to `EAX`, `EDX`, etc.
* **64-bit:** And finally, `RAX`, `RDX`, etc. (there are also many additional ones, though I didn't dive too deep into them).

---

## Practice: Disassembling Generated Code

Then I generated some code and started dissecting it:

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

Looking at assembly for the third time now, it wasn't as scary as it was the first time. Overall, I immediately understood the general flow of the code on a basic level, and then broke it down in more detail to see what moves where. 

I won't go too deep into that first part because my main discovery came in the second code snippet:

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

A new variable (`code`) was added to this code. Using my experience from dissecting the first snippet, I could already understand how everything worked—and that's the exact moment I had a breakthrough thought about *why* and *how* it all works.

---

## Main Takeaway

I understood what these registers are actually for. In short: in assembly, we literally translate our C code into memory cells inside the registers—that's the whole reason they exist. Then, from those cells in the registers, our code gets translated into machine language (`0`s and `1`s).

Overall, that's everything I understood—or at least everything I recalled. I didn't fully grasp all the deep technical details, but rather understood the core essence of how it all works. I think that's exactly what I'm supposed to understand at the start of my journey.
