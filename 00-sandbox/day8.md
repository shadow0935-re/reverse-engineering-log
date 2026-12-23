# Day 8: Pointers & Array Patterns

Today is already Day 8 of my reverse engineering journey, and today I was learning array data patterns. 

I understood *why* we even need to learn this: the CPU doesn't see any variable names or anything like that, and in the decompiled code there won't be any hints about what the data is—so you have to know the patterns. 

### Pointers (The Pizza Analogy)
The pattern is relatively simple and clear once you properly understand pointers, which I brushed up on today and finally grasped their essence. 

It's like when you and your friend have a pizza sitting in the kitchen, and your friend says, *"I want some pizza."* Obviously, you're not going to bring it to him—that takes too long, plus you waste your own resources on him. So you just tell him: *"The pizza is in the kitchen, on the table next to the fridge."* That is a **pointer**:

```nasm
LEA RDX, [0x00102004]
MOV EAX, dword ptr [RDX]
```

### The Array Pattern
Now, the array pattern is more specific: `[Base + Index * Size + Offset]`.

It's like when you also want some pizza, just not right now—or even better, I came up with a way better analogy: imagine you have a pizza with different toppings, like one part is cheese, another part is meat, and so on. And you tell your friend to grab a specific part—a specific slice:

```nasm
MOV EAX, dword ptr [RBP + RAX*0x4 + -0x30]
```

If I try to explain this a bit more technically: inside an array, the pointer points directly to a specific part of that array, and it looks like `[RBP + RAX*0x4 + -0x30]`. Meaning, it shows that a certain number of bytes away from the start (by some width) lies that specific variable. 

Maybe this isn't as precise or clear as the pizza analogy, but the main thing is that for myself, I memorized this pattern (`[RBP + RAX*0x4 + -0x30]`) and understood the logic of how it works.
