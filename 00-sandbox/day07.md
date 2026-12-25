# Day 7 (Week 2, Day 1): Pointers in C & Assembly

Today was the first day of my second week (Day 7 overall), and I was learning pointers. Honestly, I got flashbacks to Day 1 when nothing makes sense.

## What I Understood

I understood that pointers are needed to modify a variable. In assembly, they basically point the processor to an action on a variable:

* **Getting an address (`&`):** We can get a variable's address using `&`. In assembly, it looks like `LEA` with something in square brackets:
  ```asm
  LEA RAX, [RBP - 0x10]
  ```
* **Writing/reading by address (`*`):** We can also write a number into an address using just square brackets — meaning we go into memory at that address and write the number there:
  ```asm
  MOV dword ptr [RAX], EDX
  ```

That's pretty much everything new for today. I also refreshed my memory on data sizes: `qword` is 8 bytes (for addresses on a 64-bit CPU) and `dword` is 4 bytes (for standard `int` values).

## Practice Code I Dissected in Ghidra

```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 5;
    int y = 10;
    swap(&x, &y);
    return 0;
}
```

## Overall Thoughts

Overall, this topic didn't sink in very easily for me, so my understanding and explanations here might not be super accurate or deep yet — just documenting how I see it right now.
