# Day 6: First KeygenMe (`easy keyg3nme` by `ezman`)

Today is the last day of my first week of learning reverse engineering (Day 6 overall, and my 3rd day of hands-on practice). I wouldn't say today was mind-blowingly exciting, as I raised the bar a bit and decided to look at a CrackMe (or more accurately, a KeygenMe) rated at difficulty `1.3`.

## Black-Box Testing & Accidental Bypass

At first, as always, I tried casual brute-forcing/guessing and immediately matched a valid key due to a flaw in the author's code. Then I threw in a few more test inputs to get a clearer picture of what works, and I realized that you can enter practically anything—the main condition is just that the first character isn't a digit.

## Decompiling `main` & Finding `validate_key`

Next, I went straight to decompiling the binary in Ghidra. Inside `main`, I saw a basic check, and more importantly, I spotted a call to another function (`validate_key`):

**Decompiled C (`main`):**
```c
printf("Enter your key:  ");
__isoc99_scanf(&DAT_0010201a,&local_14);
iVar1 = validate_key(local_14);
if (iVar1 == 1) {
  puts("Good job mate, now go keygen me.");
}
else {
  puts("nope.");
}
```

**Assembly (`main`):**
```asm
00101188  CALL   <EXTERNAL>::printf
0010118d  LEA    RAX=>local_14,[RBP + -0xc]
...
001011af  CALL   validate_key
001011b4  CMP    EAX,0x1
```

Then I opened that function (`validate_key`). I wouldn't say the assembly gave me much insight this time—I didn't really see a clear structure there, just some basic stuff and a lot of repeated copying/math instructions (basic compiler patterns):

**Assembly (`validate_key`):**
```asm
001011ee  PUSH   RBP
001011ef  MOV    RBP,RSP
001011f2  MOV    dword ptr [RBP + local_c],EDI
001011f5  MOV    ECX,dword ptr [RBP + local_c]
001011f8  MOV    EDX,0x1acb0aad
001011fd  MOV    EAX,ECX
001011ff  IMUL   EDX
00101201  SAR    EDX,0x7
00101204  MOV    EAX,ECX
00101206  SAR    EAX,0x1f
00101209  SUB    EDX,EAX
0010120b  MOV    EAX,EDX
0010120d  IMUL   EAX,EAX,0x4c7
00101213  SUB    ECX,EAX
00101215  MOV    EAX,ECX
00101217  TEST   EAX,EAX
```

The main thing I looked at was the decompiled C code:

**Decompiled C (`validate_key`):**
```c
bool validate_key(int param_1)
{
  return param_1 % 0x4c7 == 0;
}
```

Here we can clearly see that the variable entered by the user (the key) has to be evenly divisible by `0x4c7` (which is **1223** in normal decimal numbers).

## The Bug & How to Fix It

However, there is a bug here: if the user enters letters or symbols, the check doesn't actually validate the input properly. Instead of loading the key entered by the user to check it, `scanf` fails on non-digits and leaves `0` in the variable—and `0` divided by `1223` gives a remainder of `0`, which is why any non-digit input passes the check.

Overall, this could be fixed simply by adding a condition that the key must consist strictly of digits (or checking the return value of `scanf`), and throwing an error whenever letters or symbols are entered.

That's all for today!

**Binary:** [01-crackmes/03-easy-keygenme](../01-crackmes/03-easy-keygenme)
