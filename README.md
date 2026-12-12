# Windows CrackMe Analysis & Binary Patching

A beginner-level Windows reverse engineering exercise involving dynamic debugging, password-validation analysis, conditional jump patching, and runtime verification using **x64dbg**.

## Overview

This project documents the analysis of a Windows x64 CrackMe application designed for reverse engineering practice.

The objective was to understand how the application validates user input, identify the conditional branch responsible for authentication, and modify the program's execution flow through binary patching.

## Objectives

- Understand the execution flow of a Windows executable.
- Locate the password-validation routine.
- Analyse string comparison and conditional branching.
- Identify the role of `JNE` in controlling program execution.
- Perform binary patching using x64dbg.
- Verify the modified execution flow.

## Tools & Technologies

- **x64dbg** – Dynamic debugging and assembly inspection.
- **Windows x64** – Analysis environment.
- **Assembly (x86-64)** – Instruction-level analysis.

## Analysis Workflow

### 1. Dynamic Analysis

Executed the CrackMe application under x64dbg and inspected its execution flow using the CPU and Dump views.

### 2. Password Validation Analysis

Identified the `strcmp()` routine used to compare the entered password with the reference value.

The comparison result was tested using:

```asm
test eax, eax
```

The program then used a conditional `JNE` instruction to control the success and failure paths.

### 3. Conditional Jump Patching

Used x64dbg's Assemble feature to modify the conditional jump displacement.

The original instruction bytes were:

```asm
75 2A
```

The modified instruction bytes were:

```asm
75 00
```

This neutralised the branch by making its target the next instruction, allowing execution to continue into the success path regardless of the comparison result.

### 4. Runtime Verification

Executed the modified program with an incorrect password and observed that it reached the success state.

The patch was also reviewed using x64dbg's Patches Manager and saved as a separate executable.

## Key Concepts Learned

- Windows PE executable analysis
- Dynamic debugging
- x86-64 assembly fundamentals
- String comparison using `strcmp()`
- CPU registers and flags
- Conditional branching (`JNE`)
- Control-flow analysis
- Binary patching
- Runtime verification

## Key Observation

The exercise demonstrates that authentication checks enforced entirely within a local executable can be bypassed by modifying the program's control flow.

Sensitive authentication decisions should not rely solely on client-side validation.

## Project Report

The complete assessment, including methodology, debugger screenshots, patching steps, and observations, is available here:

`Report/CrackMe_Patching_Assessment_Report.pdf`

## Disclaimer

This project was conducted strictly as an educational reverse engineering exercise on an intentionally vulnerable CrackMe practice binary in a local environment.

The techniques demonstrated should only be applied to software owned by the analyst or explicitly authorised for testing.

The original and patched executable files are not included in this repository.
