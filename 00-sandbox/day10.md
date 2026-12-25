# Day 10: My First Self-Cracked CrackMe (`level1`)

Wow, it's already Day 10—time flies so fast! Today, I completely cracked a simple CrackMe all on my own (links to both the [original file](/01-crackmes/04-sudo0x18's-Level1/level1) and the [cracked version](/01-crackmes/04-sudo0x18's-Level1/level1_0.2) are right here if you want to check them out). It's simple at its core, but put together in a pretty interesting way. 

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

![Assembly Listing Part 1](path/to/your/first_assembly_screenshot.png)
![Assembly Listing Part 2](path/to/your/second_assembly_screenshot.png)

Way too many checks, isn't it? 

## 3. Patching the Binary (The Easy Way)

Cracking this was actually super easy. All I had to do was basically wipe out each check—and besides taking a bit of time, it didn't cause me any trouble at all. Everything worked, and now **any** secret passes in the [patched binary](/01-crackmes/04-sudo0x18's-Level1/level1_0.2)! *(If you don't know what "wiping out" means here: it's replacing the jump/check instructions with `NOP`s).*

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
