# Day 11: Quick Speedrun — YandereMia's Introduction to RE (`passguess`)

Today is Day 11, and honestly, there's nothing too exciting here—just another basic CrackMe (**YandereMia's Introduction to RE**, binary `passguess`), nothing special. Overall, I don't even see much difference between a 1.0 difficulty level and 1.2.

To keep it short—since I don't want to talk too much about it—this is a basic "guess the password" check where everything gets bypassed just by wiping out the check instruction (`NOP`). Plus, I actually spotted the password (`7Wtyr`) even faster than I found the check itself. 

Here is the final patched decompiled code and assembly listing I ended up with:

## Decompiled `main` (Patched)

```c
undefined8 main(void)
{
  long in_FS_OFFSET;
  char local_118;
  long local_10;
  
  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  printf("Guess The Pass: ");
  __isoc23_scanf("%255s",local_118);
  strcmp(local_118,"7Wtyr");
  puts("[OK] Passowrd Found");
  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
  return 0;
}
```

## Assembly Listing (Patched)

```asm
00101179 55              PUSH       RBP
0010117a 48 89 e5        MOV        RBP,RSP
0010117d 48 81 ec        SUB        RSP,0x120
         20 01 00 00
00101184 64 48 8b        MOV        RAX,qword ptr FS:[0x28]
         04 25 28 
         00 00 00
0010118d 48 89 45 f8     MOV        qword ptr [RBP + local_10],RAX
00101191 31 c0           XOR        EAX,EAX
00101193 48 8d 05        LEA        RAX,[s_7Wtyr_00102004]
         6a 0e 00 00
0010119a 48 89 85        MOV        qword ptr [RBP + local_120],RAX=>s_7Wtyr_0010
         e8 fe ff ff
001011a1 48 8d 05        LEA        RAX,[s_Guess_The_Pass:_0010200a]
         62 0e 00 00
001011a8 48 89 c7        MOV        RDI=>s_Guess_The_Pass:_0010200a,RAX
001011ab b8 00 00        MOV        EAX,0x0
         00 00
001011b0 e8 9b fe        CALL       <EXTERNAL>::printf
         ff ff
001011b5 48 8d 85        LEA        RAX=>local_118,[RBP + -0x110]
         f0 fe ff ff
001011bc 48 8d 15        LEA        RDX,[s_%255s_0010201b]
         58 0e 00 00
001011c3 48 89 c6        MOV        RSI,RAX
001011c6 48 89 c7        MOV        RDI=>s_%255s_0010201b,RDX
001011c9 b8 00 00        MOV        EAX,0x0
         00 00
001011ce e8 8d fe        CALL       <EXTERNAL>::__isoc23_scanf
         ff ff
001011d3 48 8b 95        MOV        RDX=>s_7Wtyr_00102004,qword ptr [RBP + local_
         e8 fe ff ff
001011da 48 8d 85        LEA        RAX=>local_118,[RBP + -0x110]
         f0 fe ff ff
001011e1 48 89 d6        MOV        RSI=>s_7Wtyr_00102004,RDX
001011e4 48 89 c7        MOV        RDI,RAX
001011e7 e8 84 fe        CALL       <EXTERNAL>::strcmp
         ff ff
001011ec 85 c0           TEST       EAX,EAX
001011ee 90              NOP
001011ef 48 8d 05        LEA        RAX,[s_[OK]_Passowrd_Found_00102021]
         2a 0e 00 00
001011f7 48 89 c7        MOV        RDI=>s_[OK]_Passowrd_Found_00102021,RAX
001011fa e8 31 fe        CALL       <EXTERNAL>::puts
         ff ff
001011ff eb 0f           JMP        LAB_00101210
00101201 48 8d 05        LEA        RAX,[s_[ERROR]_Password_is_incorrect_00102035
         2d 0e 00 00
00101208 48 89 c7        MOV        RDI=>s_[ERROR]_Password_is_incorrect_00102035
0010120b e8 20 fe        CALL       <EXTERNAL>::puts
         ff ff
                     LAB_00101210
00101210 b8 00 00        MOV        EAX,0x0
         00 00
00101215 48 8b 55 f8     MOV        RDX,qword ptr [RBP + local_10]
00101219 64 48 2b        SUB        RDX,qword ptr FS:[0x28]
         14 25 28 
         00 00 00
00101222 74 05           JZ         LAB_00101229
00101224 e8 17 fe        CALL       <EXTERNAL>::__stack_chk_fail
         ff ff
                     LAB_00101229
00101229 c9              LEAVE
0010122a c3              RET
```

I also noticed some interesting details under the hood—like allocating 288 bytes on the stack (`SUB RSP, 0x120`) and the stack canary / variable juggling (`in_FS_OFFSET`, `__stack_chk_fail`)—but I won't break those down here since these are personal study notes, not a reference textbook. The end result is what matters: password found, binary cracked.

That's it for today. Tomorrow I'll try to find something a bit more challenging!

---
If you want to check it out, here is the [folder with the original and cracked files](/01-crackmes/05-YandereMia's-Introduction-to-RE).
