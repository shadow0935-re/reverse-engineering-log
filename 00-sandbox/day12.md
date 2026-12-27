# Day 12: Bit Off More Than I Could Chew (Shellcoding)

Today is already Day 12 of my reverse engineering journey, and let's just say today I went after a fish way too big for my size. After easily solving two crackmes (difficulty 1.1 and 1.2, which are documented in the previous days — you can check out the earlier folders in my [reverse-engineering-log repository](https://github.com)), I thought I was super smart and decided to jump straight into a 1.5 difficulty challenge. 

Turns out, I picked the wrong kind of challenge for my current level — **toasterbirb's shellcoding** (where you actually have to write shellcode). At first, I didn't get that at all, so I classically started patching and NOPing out everything in sight. All my failed patched binaries (`shellcoding_2.0` through `shellcoding_2.8`) and test files (`get_number.png`) are saved right inside the [06-toasterbirb's-shellcoding folder](https://github.com), so I think it makes sense to keep everything I tried there.

After hitting a dead end, I started asking AI neutral questions about basic things — like how to find the `main` function, what functions like `fopen` and `fread` actually do, and so on. That's when it finally clicked that I'm not supposed to patch anything here at all. Honestly, I leaned on AI a bit to figure out what to do next, and that's how I realized the program checks for a specific external file (`get_number.png`), checks its contents (making sure it's not empty), and verifies that the first byte equals `-112`.

I don't want to try over-explaining everything I saw because it doesn't really make sense right now — I only caught pieces of it, like the fact that in the end, the whole final formula has to equal `6`. Damn, I genuinely feel sorry for anyone reading this because it probably looks super weird and out of context, since I basically tried to do something that's still a bit above my skill level and can't even properly explain everything I walked through.

### What I actually managed to grasp today (honest breakdown):
* **Finding `main` (with a nudge from AI):** You have to go into `entry`, and on the very first line there's a reference to it. In my case, it was just some `&LAB_...` label, and double-clicking it led me straight to `main` (though I also partly figured this out by following the logic).
* **No patching allowed (figured this out myself):** I actually read in the description when downloading the challenge that patching isn't the goal here, I just didn't pay attention to it at first before realizing how it connects to the code.
* **The final check equals `6` (with AI help):** I managed to find the final condition with AI's help and understood that the whole check at the end has to evaluate to `6` to pass.

*(Note: Stuff like how `fopen`/`fread` work under the hood, converting `-112` to `0x90`, and writing actual assembly/shellcode bytes is still way over my head, so I'm leaving this one unfinished for now until I properly learn assembly and shellcoding).*
