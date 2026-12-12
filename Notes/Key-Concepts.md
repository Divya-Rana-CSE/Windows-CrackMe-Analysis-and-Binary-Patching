# Key Concepts – Windows Reverse Engineering

## 1. Reverse Engineering
Reverse engineering is the process of analysing compiled software to understand its internal logic, structure, and behaviour without relying on its original source code.

## 2. Dynamic Analysis
Dynamic analysis involves running a program and observing its behaviour during execution. In this exercise, x64dbg was used to inspect instructions, registers, and program flow.

## 3. x64dbg
x64dbg is a Windows debugger used to analyse 32-bit and 64-bit applications. It helps inspect assembly instructions, registers, memory, and execution flow.

## 4. Windows PE Format
PE (Portable Executable) is the file format used by Windows executables and DLLs.

Common PE sections include:

- `.text` – Contains executable code.
- `.data` – Stores initialized global and static variables.
- `.rdata` – Stores read-only data, such as constants and strings.
- `.rsrc` – Contains resources such as icons and application metadata.

## 5. CPU Registers
Registers are small, high-speed storage locations inside the CPU.

Some important x86-64 registers:

- `RAX` – Commonly used for return values and arithmetic operations.
- `RBX` – General-purpose register.
- `RIP` – Holds the address of the next instruction to execute.
- `RSP` – Points to the top of the stack.
- `RBP` – Commonly used as a stack-frame reference.

## 6. String Comparison – strcmp()
`strcmp()` is a C library function used to compare two strings.

- Returns `0` when both strings are equal.
- Returns a non-zero value when they differ.

In this exercise, `strcmp()` was used to compare the entered password with the reference password.

## 7. TEST Instruction and Zero Flag
The `TEST` instruction performs a bitwise AND operation to update CPU flags without storing the result.

Example:

```asm
test eax, eax
```

If `EAX` is zero, the Zero Flag (ZF) is set to `1`. Otherwise, ZF is set to `0`.

## 8. Conditional Jump – JNE
`JNE` stands for Jump if Not Equal.

- Jumps when ZF = 0.
- Does not jump when ZF = 1.

In the CrackMe exercise, `JNE` controlled the program's password-validation flow by directing execution towards the failure path when the strings did not match.

## 9. Binary Patching
Binary patching involves modifying executable instructions or bytes to change a program's behaviour.

In this exercise, the conditional jump displacement was modified using x64dbg's Assemble feature.

- Original bytes: `75 2A`
- Modified bytes: `75 00`

The modified instruction made the branch target the next instruction, allowing execution to continue into the success path.

## 10. Control Flow Analysis
Control flow analysis involves understanding how instructions, conditions, and branches determine the order in which a program executes.

It helps identify important decision points, success paths, failure paths, and function calls.

## 11. Runtime Verification
Runtime verification involves executing a program to confirm whether an observed or modified behaviour works as expected.

The patched executable was tested with an incorrect password and successfully reached the application's success message.

## 12. Security Observation
The exercise demonstrated that authentication checks implemented entirely inside a local executable can be bypassed through binary modification.

Sensitive authentication decisions should be enforced on a trusted server rather than relying only on client-side checks.

---

## Tools Used

- **x64dbg:** Dynamic debugging and instruction-level analysis.
- **Windows x64:** Analysis environment.
- **x86-64 Assembly:** Understanding program instructions and execution flow.

## Learning Outcome

Gained foundational practical experience in Windows executable analysis, debugging, assembly inspection, conditional branching, control-flow analysis, and binary patching through a CrackMe practice exercise.
