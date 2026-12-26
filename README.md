# ⚙️ MIPS Architecture Projects
> *Computer Engineering Coursework • University of Bergamo (UniBG)*

---

### 💻 Overview
Low-level MIPS32 assembly exercises and coursework developed for the Computer Architecture labs at UniBG, focused on register management, stack frames, memory addressing, and MARS syscalls.

> **Note:** Replace the placeholder directory entries below with the actual `.asm` files present in `mips-assembly-exercises/` (including any standalone system such as the Library & Loan Management System, macros, and flowcharts) so the index matches the repository contents.

---

### 🛠️ Environment & Core Architecture

| Category | Technical Specification |
| :--- | :--- |
| **Architecture** | MIPS32 (RISC) |
| **Simulator** | MARS (MIPS Assembler and Runtime Simulator) |
| **Core Primitives** | Load/store (`lw`, `sw`, `lb`, `sb`), arithmetic/logical ops, branches/jumps (`beq`, `bne`, `jal`, `jr`), macros, and `syscall` I/O |

---

### 📂 Project Directory (`mips-assembly-exercises/`)

- **Library & Loan Management System** — Menu-driven MIPS32 program using macros, jump/dispatch logic, and memory-backed records.
- **Arithmetic & Control Flow Exercises** — Input validation, range checks, loops, and formatted console output via MARS syscalls.
- **Arrays & Memory Offsets** — Contiguous buffer traversal, base+offset addressing, and basic aggregations.
- **String & Character Routines** — Null-terminated byte scanning, character classification, and in-place transformations.
- **Subroutines & Stack Frames** — Caller/callee register preservation (`$s0–$s7`, `$ra`, `$sp`) and recursive patterns.

---

### 🎯 Coding & Engineering Standards
- **Register Discipline:** Uses `$t*` for scratch values, `$s*` for values preserved across calls, and `$a*`/`$v*` for arguments and return values.
- **Bounds & Input Guards:** Checks indices, divisors, and buffer limits before branching or writing to memory.
- **Documentation:** Inline comments mapping assembly blocks to control flow and data layouts.
