# Reverse Engineering & Game Security Research Log

Public engineering log documenting my progression in low-level programming, binary analysis, and Windows internals with a long-term focus on **Game Security & Anti-Cheat research**.

## Focus Areas
- **Languages:** C, C++, x86-64 Assembly, Python (automation & keygens)
- **OS Internals:** Windows Architecture, PE Format, WinAPI, Process Memory, Kernel Mode (Ring 0)
- **Tooling:** IDA Pro, Ghidra, x64dbg, Cheat Engine, WinDbg

## Methodology
Following a strict **20% theory / 80% hands-on** pipeline:
`Write C/C++ source -> Compile (GCC / MSVC) -> Disassemble & Analyze -> Document Assembly Patterns`

## Roadmap Progress
- [x] **Day 0:** Toolchain setup (MinGW-w64, IDA Pro) & first x86-64 stack/register analysis
- [ ] **Phase 1:** C Data Types, Memory Layout & Basic x86-64 Instructions
- [ ] **Phase 2:** Pointers, Arrays, C-Strings & Struct Offsets
- [ ] **Phase 3:** Control Flow (`if/else`, loops), Bitwise Ops & Python Keygens
- [ ] **Phase 4:** Dynamic Debugging (x64dbg), PE Headers & Basic Memory Scanning
- [ ] **Phase 5:** C++ Internals (`this` pointer, `vtables`), DLL Injection & Inline Hooking

## Repository Structure
- `00-sandbox/` — Controlled C/C++ snippets compiled to study specific assembly patterns
- `01-crackmes/` — Reverse engineering write-ups and keygens
- `02-notes/` — Personal reference sheets (calling conventions, assembly idioms, Windows internals)
