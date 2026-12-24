# Day 9: Memory Allocation, Stack Frames, and Loops in Assembly

Today is already Day 9 of my reverse engineering journey. Actually, starting last night, I slightly changed my study plan and my attitude toward AI. 

The main change is in my weekly roadmap: instead of using the spiral method, I started strictly sticking to phases and going through them step-by-step, closing each one out completely. On top of that, I stopped using AI as a mentor. Now I ask it neutral questions without giving away the full context and switch chats frequently so it doesn't solve the problem for me, acting purely as an upgraded search engine instead. 

That’s it for the updates—let’s get to what I actually learned today. I split my study session into two parts.

---

## Part 1: How the Machine Allocates Memory (The Shelf & Nail Analogy)

In the afternoon, I studied how the machine allocates memory for functions, variables, and so on. I understood it using an analogy with shelves and a nail:
* **`RBP`** is the main "nail" of the function (the base anchor).
* **`RSP`** is the movable border (the edge of the stack).

Let’s look at this example from my disassembly (`code7.c`):

```asm
PUSH RBP
MOV  RBP, RSP
SUB  RSP, 0x10
```

Here, you can see how at the very beginning, the old nail of the previous function is hammered in (`PUSH RBP`) to save it as a base support. Then, right at the current border, a new nail is hammered in (`MOV RBP, RSP`), and after that, the border is pushed down (`SUB RSP, 0x10`) to allocate cells/shelves for variables, function values, etc.

After that, I quickly skimmed through `if / else` checks—I covered those a long time ago, so I won't focus on them here.

---

## Part 2: How Loops Work Under the Hood

My battery is super low right now, so I'll go through this quickly. The core idea of a loop is to check if a condition is true and keep running in circles as long as it stays true. 

Here is an example of one of those loops (`code7.c`):

```asm
    MOV  dword ptr [RBP + i], 0x0
    JMP  LAB_00101167

LAB_0010114a:
    MOV  EAX, dword ptr [RBP + i]
    LEA  RDX, [DAT_00102004]
    MOV  ESI, EAX
    MOV  RDI, RDX
    MOV  EAX, 0x0
    CALL printf
    ADD  dword ptr [RBP + i], 0x1

LAB_00101167:
    CMP  dword ptr [RBP + i], 0x9
    JLE  LAB_0010114a
    MOV  EAX, 0x0
    LEAVE
    RET
```

### How the circle flows:
1. First, our `i` is assigned the value `0` at its memory address (`MOV dword ptr [RBP + i], 0x0`).
2. Next, a jump (`JMP LAB_00101167`) is executed, throwing us straight into the condition check.
3. The condition is checked (`CMP dword ptr [RBP + i], 0x9`), and if `i` meets the condition (`JLE LAB_0010114a`), it jumps back up to the output block and prints the value (`CALL printf`).
4. After printing, it moves to the action we set inside the loop—incrementing `i` (`ADD dword ptr [RBP + i], 0x1`).
5. Then it goes right back into the condition check, then to the output, and keeps going in a circle until the condition stops being true.

What's really cool about this is that the output (`printf`) literally executes on every single lap of the circle, yet in the terminal, it feels like we see it all happen at once.

That’s all for today!
