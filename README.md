# Reverse Engineering & Game Security Research Log

Public engineering log documenting my progression in low-level programming, binary analysis, and Windows internals with a long-term focus on **Game Security & Anti-Cheat research**.

## Focus Areas
- **Languages:** C, C++, x86-64 Assembly, Python (automation & keygens)
- **OS Internals:** Windows Architecture, PE Format, WinAPI, Process Memory, Kernel Mode (Ring 0)
- **Tooling:** IDA Pro, Ghidra, x64dbg, Cheat Engine, WinDbg

## Methodology
Following a strict **20% theory / 80% hands-on** pipeline:
`Write C/C++ source -> Compile (GCC / MSVC) -> Disassemble & Analyze -> Document Assembly Patterns`

## Learning Approach (Spiral Method)

Instead of a strict linear checklist, I revisit core concepts in deeper loops—combining theory with immediate hands-on binary analysis:

* **Low-Level Basics:** C data types, stack frame layout (`RBP`/`RSP`), x86-64 registers & calling conventions.
* **Control Flow & Logic:** Conditional jumps (`CMP`, `TEST`, `JZ`/`JNZ`), loops, bitwise operations (`XOR`, shifts).
* **Binary Patching & Analysis:** Static analysis in Ghidra/IDA, patching instructions (`NOP`), understanding decompiled C vs. raw assembly.
* **Automation & Internals:** Python scripts for keygens/automation, dynamic debugging, PE/ELF structure.

> *Daily logs are tracked chronologically inside `00-sandbox/` and `01-crackmes/` — rest days are skipped.*

## Repository Structure
- `00-sandbox/` — Controlled C/C++ snippets compiled to study specific assembly patterns
- `01-crackmes/` — Reverse engineering write-ups and keygens
- `02-notes/` — Personal reference sheets (calling conventions, assembly idioms, Windows internals)
