# Day 5: Second CrackMe (`ZEXOR-v1` / `ZEXORv1_wayland`)

Today is my 5th day overall and my 2nd day of hands-on practice. Today I analyzed `ZEXOR-v1` by `svidnet` (binary: `ZEXORv1_wayland`). 

First, just like yesterday, I launched the program and entered a basic `1234`. The main difference between this file and yesterday's is that yesterday's was a simple console app where everything happened inside `main`. Here, things were more complicated: it's a GUI app with multiple functions, and I had to find the right ones first.

## Patching the Check (`valid` Function)

Once I realized this, I started looking for the function that performs the password check and found it (`valid`) with a little help. I immediately understood that something needed to be overwritten there. 

Interestingly, the check looked even weirder than yesterday's: instead of `CMP`, there was `TEST` again (which is how I recognized it was a check), and instead of `JNZ`, there was `SETZ AL`:

```asm
TEST EAX, EAX
SETZ AL
MOVZX EAX, AL
```

I noticed an interesting detail: the check operates on an 8-bit register (1 byte), which I recognized by `AL` (oh, and I almost forgot to mention — this 1-byte check is basically for a `true` or `false` boolean value, if I'm not mistaken). 

I successfully patched this instruction with `NOP`s:

```asm
TEST EAX, EAX
NOP
MOVZX EAX, AL
```

And it worked! However, after looking closer and reading a bit more about it, I realized that this patch might *not* have worked if the author had written one specific detail in the code slightly differently. Let's break that down next.

## Digging for the Key & Analyzing `btn_clicked`

Just like yesterday, I wanted to find the actual key. To be honest, I didn't find it completely on my own—I used a few hints. With them, I understood how the password input and the `true`/`false` return value interact, and I found the button handler function (`btn_clicked`):

**Decompiled C code (`btn_clicked`):**
```c
uVar2 = gtk_entry_get_type();
uVar2 = g_type_check_instance_cast(input_box,uVar2);
pcVar3 = (char *)gtk_entry_get_text(uVar2);
iVar1 = valid(pcVar3);
if (iVar1 == 0) {
  uVar2 = gtk_label_get_type();
  uVar2 = g_type_check_instance_cast(msg_label,uVar2);
  gtk_label_set_markup(uVar2,"<span foreground=\'red\' size=\'...
```

**Assembly snippet (`btn_clicked`):**
```asm
CALL valid
TEST EAX, EAX
SETNZ AL
TEST AL, AL
JZ LAB_00101460
```

If we look at the decompiled C code, we can see variables being set and checked, and the most critical part here is the line checking if this variable equals zero (`if (iVar1 == 0)`). This turned out to be fatal for the author: because they checked whether it is zero rather than `1`, simply overwriting the instruction with `NOP` was enough to break it. By wiping out `SETZ AL`, our raw input / any wrong key we enter ends up passing the check anyway. If the author had made it stricter and explicitly checked for `1`, a simple `NOP` wouldn't have saved us, and we would have had to find the actual password.

Speaking of which, here is the real key:
```text
AEXORRBSHA36325S33
```

At first, I didn't notice it at all, and only found it later with a bit of help—in the decompiled C code it was hidden under a weird variable name (`UH`), and in the assembly listing it looked kind of strange too (`s_AEXORRBSHA36325S33_00102008`).

## Final Thoughts

Overall, that's it for today. I'm not 100% sure all of my steps are completely clear—especially the part about why a simple `NOP` patch might not have worked—because this binary was already a bit more complex, so I didn't understand everything ideally, and explaining it was even harder.

> **Update / Reality Check:** Just a reminder—this is a learning log, not a textbook, so take my raw explanations with a grain of salt! Everything comes with experience (and hey, this is literally just Day 5). After double-checking how `strcmp` works, the register doesn't hold my raw input after the `NOP`—it holds the non-zero return code from `strcmp` (since the passwords didn't match). Because `btn_clicked` checks `if (iVar1 == 0)`, any non-zero value bypasses the error branch.

**Binaries (Original & Patched):** [01-crackmes/02-zexor-v1](../01-crackmes/02-zexor-v1)
