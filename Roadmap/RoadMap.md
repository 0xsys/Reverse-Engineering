<!-- Banner (1500x500) -->
<img
  src="images/RE.png"
  width="1500"
  height="500"
  alt="Reverse Engineering vs Binary Exploitation banner"
  style="max-width:100%; height:auto; display:block; margin:0 auto; border-radius:12px;"
/>


# ROADMAP TO MASTER REVERSE ENGINEERING & BINARY EXPLOITATION

## Purpose

This roadmap takes you from fundamentals to advanced reverse engineering (RE) and binary exploitation in a structured, practical way. It focuses on legal learning environments: CTFs and crackmes designed for training.

---

## QUICK LAB SETUP (RECOMMENDED BEFORE STAGE 0)


- Create a Linux VM (Ubuntu recommended)
    
- Install essentials: `build-essential`, `gdb`, `python3`, `pip`, `git`
    

### Must-have CLI tooling

- **ELF / binutils toolbox:** `readelf`, `objdump`, `nm`, `addr2line`, `objcopy`, `strip`
    
- **Fast dynamic tracing:** `strace`, `ltrace`
    
- **Mitigation checks:** `checksec`
    
- **Multi-arch debugging:** `gdb-multiarch`
    
- **Clean Python environment:** `python -m venv <envname>`
    
- **Optional productivity:** `tmux` + a basic split layout
    

### RE tools

- Ghidra: [https://github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)
    

### Workflow hygiene

- Create one “practice” folder and keep everything in Git (notes, writeups, scripts).
    
- Keep a consistent notes template and a scripts folder for helpers.
    

Outcome: You can reproduce the same environment, tools, and results reliably.

---

## STAGE 0: PREREQUISITES

Master these before going deep into RE and exploitation.

### Topics

- Linux basics and command line (files, permissions, processes)
    
- C programming + a bit of C++
    
- Assembly and calling conventions (x86, x86_64)
    
- Computer architecture (stack, heap, registers, memory layout)
    
- Basic debugging with GDB or LLDB
    

### Linking & Loading basics

- Static vs dynamic linking (practical implications)
    
- ELF basics:
    
    - sections vs segments
        
    - symbols and “stripped” impact
        
    - relocations (concept-level)
        
- Dynamic loader behavior: resolving imported symbols at runtime
    
- PLT/GOT fundamentals (how to recognize them and why they exist)
    

### Compiler optimizations

- Compare `-O0` vs `-O2` effects:
    
    - inlining
        
    - dead-code elimination
        
    - register allocation changes
        
    - altered stack frames and missing “obvious” locals
        
    - control-flow simplification
        

### Mini-projects

- Write small C programs using arrays, structs, pointers, function pointers.
    
- Compile with and without symbols; compare behavior in a debugger.
    
- Recreate simple functions from disassembly (e.g., strcmp-like logic, checksum).
    
- Compile the same program with `-O0` and `-O2`, then compare:
    
    - disassembly structure
        
    - decompiler output differences
        
    - what gets inlined/removed
        
- Build a tiny dynamically linked program and identify:
    
    - imported functions
        
    - PLT/GOT-style call sites
        

### Milestones

- You can explain stack frames and how arguments/returns work in x86_64.
    
- You can debug a simple program and track variables in registers/memory.
    
- You understand what changes when a binary is stripped.
    
- You can explain (high level) how dynamic linking resolves external calls (PLT/GOT concept).
    
- You can recognize typical signs of compiler optimization in RE output.
    

---

## STAGE 1: INTRODUCTION TO REVERSE ENGINEERING

Goal: Learn how to understand an unknown binary using static + dynamic analysis.

### Topics

- Static vs dynamic analysis (when to use each)
    
- Disassembly vs decompilation (and why decompiler output isn’t “truth”)
    
- File formats: ELF first (Linux), then PE later (Windows)
    
- Control flow navigation: xrefs, strings, imports/exports, function boundaries
    
- Basic obfuscation patterns (concept-level): string obfuscation, flattened control flow
    

### Patch, Diff, and Instrumentation

**Binary patching**

- Patch trivial checks/branches (flip jumps, NOP checks, tweak constants)
    
- Re-run and validate behavior changes
    
- Document the patch intent and effect
    

**Binary diffing**

- Compare two versions (v1 vs v2):
    
    - identify changed functions
        
    - summarize behavioral impact
        

**Dynamic instrumentation**

- Use when classic debugging is painful (heavy optimization/anti-debug patterns)
    
- Tool options: Frida / DynamoRIO / Intel PIN
    
- Typical use: hook functions, log args/returns, trace execution paths
    

### Tools

- Ghidra (primary): [https://github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)
    
- IDA Free (optional): [https://hex-rays.com/ida-free](https://hex-rays.com/ida-free)
    

### Practice platforms

- [https://crackmes.one/](https://crackmes.one/)
    
- [https://pwn.college/](https://pwn.college/)
    
- [https://app.hackthebox.com/](https://app.hackthebox.com/)
    

### Milestones

- You can take a beginner unknown binary and explain:
    
    - main logic, key functions, input validation, important constants
        
    - where strings come from, and what key branches do
        
- You can rename functions/structures in Ghidra to produce readable pseudocode.
    
- You can write a short analysis report describing behavior and decision points.
    
- You can use `strace/ltrace` to infer I/O behavior quickly.
    
- You can patch a trivial check in a training binary and verify the effect.
    
- You can diff two binaries and summarize functional changes.
    

---

## STAGE 2: BINARY EXPLOITATION BASICS (LABS/CTFS)

Goal: Understand how common memory bugs impact control flow under real constraints.

### Topics

- Stack overflows and basic control-flow concepts (in training targets)
    
- Buffer overflows (concepts and lab practice)
    
- Format string vulnerabilities
    
- Return-Oriented Programming (ROP) fundamentals
    
- Shellcode basics (conceptually; focus on constraints and mitigations)
    

### Tools

- GDB + pwndbg:
- pwntools (CTF scripting):
    - [https://docs.pwntools.com/en/stable/](https://docs.pwntools.com/en/stable/)


### Milestones

- You can explain mitigations: NX/DEP, ASLR, stack canaries (what they stop and what they don’t).
    
- You can solve beginner memory-corruption challenges end-to-end in a CTF VM.
    
- You can write clean, reproducible solve scripts for training challenges.
    

---

## STAGE 3: INTERMEDIATE RE & EXPLOITATION

Goal: Level up to real-world complexity: stripped binaries, heap concepts, automation.

### Topics

- Advanced ROP chains (cleaner chains, libc calls in lab challenges)
    
- Working with mitigations in CTF targets (constraints and exploitability)
    
- Heap exploitation fundamentals (glibc malloc concepts, tcache, fastbins)
    
- Stripped binary reversing (recovering structure without symbols)
    
- Symbolic execution and automation (angr + scripting)
    

### Milestones

- You can reverse and solve mid-level CTF binaries with mitigations enabled.
    
- You can explain heap chunk life-cycle at a high level and recognize common bug classes.
    
- You can write small automation scripts (pwntools/angr) to speed up analysis.
    

---

## STAGE 4: ADVANCED TOPICS (PICK ONE TRACK FIRST)

### Track A: Malware Reverse Engineering (defensive / analyst path)

Training:

* https://cyberdefenders.org/

Outcome: You can triage samples safely, extract configs/IOCs, explain behavior, and build detection rules.

### Track B: Windows RE + Exploit Development

Core topics

- PE internals basics, Windows APIs, debugging workflows
    
- Exceptions and SEH (learning level)
    
- Mitigations conceptually (e.g., CFG and related defenses)
    

Outcome: You can reverse Windows binaries comfortably and debug complex control flow.

### Track C: Kernel Exploitation (advanced, slow path)

Requirements

- Strong OS internals: syscalls, memory management, drivers
    

Outcome: You can analyze kernel bugs, understand impact, and reason about mitigations.

---

## DAILY PRACTICE & COMMUNITY

### Daily (60–120 minutes)

- 1 RE exercise (small binary) OR 1 exploitation challenge
    
- Write notes


### Weekly

- Publish one short write-up (private notes are fine at first)
    
- Improve one mini-project (Ghidra script, angr helper, pwntools template)
    

### Monthly

- One bigger target:
    
    - multi-stage crackme
        
    - a small “malware-like” training sample (defensive)
        
    - a CTF pwn chain
        

### Platforms

- [https://ctftime.org/](https://ctftime.org/)
    
- [https://www.hackthebox.com/](https://www.hackthebox.com/)
    
- [https://tryhackme.com/](https://tryhackme.com/)
    

---

## FINAL GOAL: Crack and Pwn like a Boss
