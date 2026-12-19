# Day 4: First CrackMe (`really easy` / `simp-password`)

Today is my 4th day of learning reverse engineering, and today I independently solved my first challenge on CrackMes (`really easy` by `ezloom`, binary: `simp-password`). It was pretty easy because just yesterday I was learning conditional statements and how they look in assembly.

To make the whole picture look complete, I'll describe step-by-step what I did and how I did it. This will help me look back in the future, understand what I was doing at this stage, and compare and measure my progress.

## Step-by-Step Walkthrough

1. **Initial Run:** I started by simply running the program and trying to casually guess the password. After 2–3 failed attempts, I threw the binary into a decompiler/disassembler (Ghidra) and looked at its assembly code.
2. **Patching with NOP:** There, I immediately spotted a familiar conditional check pattern. I was a bit surprised at first because instead of the familiar `CMP`, it had `TEST`, but the familiar `JNZ` instruction put everything into place. So, I simply overwrote that jump instruction with `NOP`s, and it worked!
3. **Digging Deeper for the Real Password:** Instead of stopping there, I decided to go a bit deeper and find out the actual password. At first, I tried to guess it purely by logic based on the success message the program printed after I patched the code: `"I love ice cream too!"`.
4. **Decompiling to C:** Following that logic, I figured the password was `"i love ice cream"`. I entered it into the original binary, but it turned out to be wrong. I could have just brute-forced variations of it, but I got lazy, so I decompiled (restored) the program's code into C, where I saw the real password:

```c
undefined8 main(void)
{
  long in_FS_OFFSET;
  char local_48;
  long local_10;
  
  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  printf("Enter password: ");
  __isoc99_scanf(&DAT_00102015,local_48);
  strcmp(local_48,"iloveicecream");
  puts("I love ice cream too!");
  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) {
    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return 0;
}
```

It turned out that `"iloveicecream"` just had to be written without spaces. Overall, it was really easy.

## Thoughts on Protection

Aside from just breaking it, I also thought a bit about how a program could be protected against this kind of bypass:
* **Complex Math & Encryption:** My first thought was using some complex math for encryption, where simply replacing an instruction with `NOP` wouldn't work.
* **Hashing (Anti-Tamper):** Then I realized (or rather remembered, since I already knew about this) that you can use hashing. If someone changes a line to `NOP`, the hash changes, and the program either immediately blocks execution and refuses to give the expected result, or silently logs it to ban the user's account later.

That's all for today!

**Binaries (Original & Patched):** [01-crackmes/01-really-easy](../01-crackmes/01-really-easy)
