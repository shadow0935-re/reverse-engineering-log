# Day 10: My First Self-Cracked CrackMe (`level1`)

Wow, it's already Day 10—time flies so fast! Today, I completely cracked a simple CrackMe all on my own (link to the folder is at the very bottom). It's simple at its core, but put together in a pretty interesting way. 

The main goal is to guess a secret password. I tried the classic brute-force approach by typing random stuff in, got bored quickly, and decided to decompile it right away.

## 1. Looking into `main`

When I opened the `main` function, I immediately realized that the actual password check isn't happening there—it just passes our input into another function:

```c
undefined8 main(void)
{
  int iVar1;
  undefined1 local_48;
  
  printf("Welcome to Easy Crack Me");
  printf("What is the Secret ?");
  __isoc99_scanf(&DAT_00102032,local_48);
  iVar1 = checkPass(local_48);
  if (iVar1 == 0) {
    printf("Better luck next time. :(");
  }
  else {
    printf("You are correct :)");
  }
  return 0;
}
```

## 2. Diving into `checkPass` & Assembly

So I jumped over to the verification function (`checkPass`) and was a bit surprised by what I saw:

```c
char checkPass(char *param_1)
{
  char cVar1;
  
  if (*param_1 == 's') {
    cVar1 = param_1[1];
    if (((((cVar1 == 'u') && (cVar1 = param_1[2], cVar1 == 'd')) &&
         (cVar1 = param_1[3], cVar1 == 'o')) &&
        (((cVar1 = param_1[4], cVar1 == '0' && (cVar1 = param_1[5], cVar1 == 'x')) &&
         ((cVar1 = param_1[6], cVar1 == '1' && (cVar1 = param_1[7], cVar1 == '8')))))) {
      cVar1 = '\x01';
    }
  }
  else {
    cVar1 = '\0';
  }
  return cVar1;
}
```

Looks pretty messy and complicated, right? Overall, I got the gist of it, and looking at the assembly code confirmed my thoughts:

```asm
00101149 55              PUSH       RBP
0010114a 48 89 e5        MOV        RBP,RSP
0010114d 48 89 7d f8     MOV        qword ptr [RBP + local_10],RDI
00101151 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
00101155 0f b6 00        MOVZX      EAX,byte ptr [RAX]
00101158 3c 73           CMP        AL,0x73
0010115a 75 70           JNZ        LAB_001011cc
0010115c 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
00101160 48 83 c0 01     ADD        RAX,0x1
00101164 0f b6 00        MOVZX      EAX,byte ptr [RAX]
00101167 3c 75           CMP        AL,0x75
00101169 75 68           JNZ        LAB_001011d3
0010116b 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
0010116f 48 83 c0 02     ADD        RAX,0x2
00101173 0f b6 00        MOVZX      EAX,byte ptr [RAX]
00101176 3c 64           CMP        AL,0x64
00101178 75 59           JNZ        LAB_001011d3
0010117a 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
0010117e 48 83 c0 03     ADD        RAX,0x3
00101182 0f b6 00        MOVZX      EAX,byte ptr [RAX]
00101185 3c 6f           CMP        AL,0x6f
00101187 75 4a           JNZ        LAB_001011d3
00101189 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
0010118d 48 83 c0 04     ADD        RAX,0x4
00101191 0f b6 00        MOVZX      EAX,byte ptr [RAX]
00101194 3c 30           CMP        AL,0x30
00101196 75 3b           JNZ        LAB_001011d3
00101198 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
0010119c 48 83 c0 05     ADD        RAX,0x5
001011a0 0f b6 00        MOVZX      EAX,byte ptr [RAX]
001011a3 3c 78           CMP        AL,0x78
001011a5 75 2c           JNZ        LAB_001011d3
001011a7 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
001011ab 48 83 c0 06     ADD        RAX,0x6
001011af 0f b6 00        MOVZX      EAX,byte ptr [RAX]
001011b2 3c 31           CMP        AL,0x31
001011b4 75 1d           JNZ        LAB_001011d3
001011b6 48 8b 45 f8     MOV        RAX,qword ptr [RBP + local_10]
001011ba 48 83 c0 07     ADD        RAX,0x7
001011be 0f b6 00        MOVZX      EAX,byte ptr [RAX]
001011c1 3c 38           CMP        AL,0x38
001011c3 75 0e           JNZ        LAB_001011d3
001011c5 b8 01 00 00 00  MOV        EAX,0x1
001011ca eb 07           JMP        LAB_001011d3
                     LAB_001011cc
001011cc b8 00 00 00 00  MOV        EAX,0x0
001011d1 eb 00           JMP        LAB_001011d3
                     LAB_001011d3
```

Way too many checks, isn't it? 

## 3. Patching the Binary (The Easy Way)

Cracking this was actually super easy. All I had to do was basically wipe out each check—and besides taking a bit of time, it didn't cause me any trouble at all. Everything worked, and now **any** secret passes! *(If you don't know what "wiping out" means here: it's replacing the jump/check instructions with `NOP`s).*

## 4. Finding the Actual Secret

Honestly, I could have stopped right there, but I decided to figure out the real secret anyway. It turned out to be super simple. Looking closely at the `checkPass` C code again:

```c
char checkPass(char *param_1)
{
  char cVar1;
  
  if (*param_1 == 's') {
    cVar1 = param_1[1];
    if (((((cVar1 == 'u') && (cVar1 = param_1[2], cVar1 == 'd')) &&
         (cVar1 = param_1[3], cVar1 == 'o')) &&
        (((cVar1 = param_1[4], cVar1 == '0' && (cVar1 = param_1[5], cVar1 == 'x')) &&
         ((cVar1 = param_1[6], cVar1 == '1' && (cVar1 = param_1[7], cVar1 == '8')))))) {
      cVar1 = '\x01';
    }
  }
  else {
    cVar1 = '\0';
  }
  return cVar1;
}
```

If you read carefully, it just checks every single character of `param_1` one by one. From there, you can very easily and logically put the secret together: **`sudo0x18`**. 

Everything is as simple as it gets, even though it looks interesting at first glance. Well, that's all for today!

---
If you want to check it out, here is the [folder with the original and cracked files](/01-crackmes/04-sudo0x18's-Level1).
