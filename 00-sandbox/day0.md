# Day 0: First Look at Assembly

**Date:** 2026-12-14  
**Tools:** MinGW-w64 (`gcc`), IDA Pro  

## Notes
To be completely honest, this feels pretty complicated and confusing right now. 

The things I understood intuitively are just the names of the commands in assembly—like `mov`, `call`, `retn`, `push`—purely as words. After getting a bit of explanation on what they actually mean, I got that everything happens in two steps: there is the main command (or whatever it's called) and some addition to it, like a specific action or target. 

I realized that this is genuinely hard because here you are dealing directly with allocating bytes and stuff like that, but I'm gonna keep working on it.

## Code (`types.c`)
(I didn't write this snippet myself—just used it to test the compiler and see how it looks in IDA:)*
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
