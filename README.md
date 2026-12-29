# Reverse Engineering & Game Security Research Log

Public engineering log documenting my progression in low-level programming, binary analysis, and Windows internals with a long-term focus on **Game Security & Anti-Cheat research**.

## Focus Areas
- **Languages:** C, C++, x86-64 Assembly, Python (automation & keygens)
- **OS Internals:** Windows Architecture, PE Format, WinAPI, Process Memory, Kernel Mode (Ring 0)
- **Tooling:** IDA Pro, Ghidra, x64dbg, Cheat Engine, WinDbg

## Methodology
Following a strict **20% theory / 80% hands-on** pipeline:
`Write C/C++ source -> Compile (GCC / MSVC) -> Disassemble & Analyze -> Document Assembly Patterns`

## Repository Structure
- `00-sandbox/` — Controlled C/C++ snippets compiled to study specific assembly patterns
- `01-crackmes/` — Reverse engineering write-ups and keygens
- `02-notes/` — Personal reference sheets (calling conventions, assembly idioms, Windows internals)

## 🎯 Current Focus: Legacy x86 Game Engine Case Study (Days 13–19)

Transitioning from synthetic CrackMes (`01-crackmes`) to real-world target analysis. Over the next week, I am conducting a deep-dive practical research project on a legacy x86 game engine (**FIFA 14**, offline single-player environment).

### 🔍 Research Objectives

* **Configuration & Scripting Layer:** Analyzing how game logic, career parameters, and scouting data structures are parsed from external configuration files.
* **Dynamic Memory & Structure Analysis:** Using **Cheat Engine** and **x32dbg** to locate runtime match objects, trace memory offsets (`base + offset`), and analyze control flow.
* **Static Analysis & Binary Patching:** Decompiling target functions in **Ghidra** to study conditional checks (e.g., match substitution limits) and testing non-destructive binary patches / DLL hooks.

> **📝 Logging Note:**  
> To maintain deep focus during active debugging and reverse engineering, daily incremental logs are paused for this week. All raw findings, failed hypotheses, memory offsets, Ghidra screenshots, and methodology breakdowns will be compiled and published as a single comprehensive **Case Study Write-Up** upon completion.
