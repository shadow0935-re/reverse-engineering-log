# Day 8: Pointers, Array Patterns, and Little Endian

Today is already Day 8 of my reverse engineering journey, and today I was learning array data patterns and how structures sit in memory.

I finally got *why* we even need to learn this: the CPU doesn't see any variable names (`arr`, `score`, `Player`), and in a real compiled binary (especially if you run `strip` on it), the decompiled code won't give you any hints about what the data actually is. There are just raw addresses, offsets, and patterns.

### Pointers — How They Work (The Pizza Analogy)
The array pattern is pretty simple and straightforward once you actually wrap your head around pointers—which I brushed up on today and finally grasped the core idea.

Imagine you and your friend have a pizza sitting in the kitchen, and your friend says, *"I want some pizza."* Obviously, you're not going to carry the whole box across the apartment—that takes too long, plus you waste your own resources (memory and CPU time). Instead, you just tell him: *"The pizza is in the kitchen, on the table next to the fridge."* That coordinate is a **pointer**.

Here is how it looks in C and Assembly:
* **In C:** `int *p = &x;` (we save the address of variable `x` into pointer `p`), while `*p` means going to that address and grabbing the actual value.
* **In Assembly (Ghidra):**
  * `LEA RDX, [0x00102004]` — the `LEA` instruction just grabs the address (like `&` in C) without stepping inside the memory cell.
  * `MOV EAX, dword ptr [RBP + -0x30]` — the square brackets `[]` work like the `*` in C: the CPU goes to that address and pulls out the actual value.

### The Array Pattern (Grabbing a Specific Slice)
Now, the array pattern is even more precise navigation. Let's say we have a pizza with different toppings—one part is cheese, another part is meat, and so on. And you tell your friend not to take the whole pizza, but a specific part—a specific slice.

In assembly, the pattern for accessing an array element looks like this:

```nasm
MOV EAX, dword ptr [RBP + RAX*0x4 + -0x30]
```
*(General pattern formula: `[Base + Index * Element_Size + Offset]`)*

To explain it a bit more technically: inside an array, this expression points to a specific element within an allocated chunk of memory.
* `RBP + -0x30` — the start of the array (the beginning of the pizza box).
* `RAX` — the index of the element you need (the slice number).
* `* 0x4` — the width of a single element in bytes (an `int` is 4 bytes).

So the CPU sees that a few bytes away from the start of the array (stepping by the width of one element), there's the variable it needs. Maybe this sounds a bit less straightforward than the pizza example, but the main thing is that I memorized this pattern (`[RBP + RAX*0x4 + -0x30]`) for myself and understood the logic behind how it works.

### Two More Things I Locked In Today (Practicing in Ghidra)
1. **C-strings and `\0`:** A string in C is just an array of bytes (1 byte per character) ending with a null byte `0x00` (`\0`). For example, `"WIN"` in raw hex bytes looks like `57 49 4e 00`.
2. **Little Endian:** An x64 CPU writes multi-byte numbers into memory backwards byte-by-byte. For example, the number `999` (`0x000003e7`) sits in hex memory as `e7 03 00 00`.
