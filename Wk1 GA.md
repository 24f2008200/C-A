Let's solve each question one by one. The assignment is clearly based on **IA-32 (x86)** assembly.

---

# Q1

```asm
MOV AX, 0x08
MOV BX, 0x14
ADD AX, BX
XOR BX, BX
SUB AX, BX
```

Step by step

```
AX = 8
BX = 20
```

```
ADD AX,BX
AX = 8+20 = 28
```

```
XOR BX,BX
BX = 0
```

```
SUB AX,BX
AX = 28-0 = 28
```

### Answer

```
AX = 28 (0x1C)
BX = 0
```

---

# Q2

```asm
CLD
MOV BX,14
MOV AX,10
AND AX,BX
MOV CX,AX
SUB AX,BX
ADD CX,4
CMP BX,CX
```

We are asked:

> Which flags become **1 at any time**?

---

### CLD

Only clears DF.

No arithmetic flags affected.

---

### AND AX,BX

```
10 = 1010
14 = 1110
------------
10 = 1010
```

Result =10

Flags

* ZF=0
* SF=0
* PF=1

Parity?

```
1010
```

contains two 1s → even parity.

Therefore

```
PF=1
```

---

### SUB AX,BX

```
10-14=-4
```

Result

```
0xFFFC
```

Flags

Negative

```
SF=1
```

Borrow occurs

```
CF=1
```

Overflow?

Positive − positive = negative.

Overflow occurs only if signs differ.

No overflow.

---

### ADD CX,4

```
10+4=14
```

Nothing becomes 1.

---

### CMP BX,CX

Compare

```
14-14=0
```

Therefore

```
ZF=1
```

---

Flags that were ever set

* CF
* SF
* PF
* ZF

---

# Q3

Case 1

```
MOV ECX,2
CLD
REP MOVSB
```

Case 2

```
MOV ECX,2
REP MOVSB
```

Question:

Is CL same?

---

REP MOVSB copies

```
ECX times
```

Every iteration

```
ECX--
```

After two iterations

```
ECX=0
```

Direction flag only determines

```
increment
or
decrement
```

It does **not** affect ECX.

Therefore

```
CL=0
```

in both.

### Answer

**True**

---

# Q4

```
EDX:EAX
```

forms a 64-bit dividend.

```
EDX=1
EAX=FFFFFFFF
```

Dividend

```
0x00000001FFFFFFFF
```

Decimal

```
8589934591
```

Divide by

```
13
```

Need remainder.

Observe

```
2^33-1
```

Since

```
2^12≡1(mod13)
```

then

```
2^33
=2^(24+9)
≡2^9
=512
≡5(mod13)
```

Therefore

```
2^33-1
≡5-1
≡4(mod13)
```

Remainder =4

DIV stores

```
Quotient→EAX
Remainder→EDX
```

So

```
EDX=4
```

Hence

```
DL=4
```

---

# Q5

Memory

Addresses increase upward.

```
START_ADDR
↓
91
44
13
28
```

CLD means

```
EDI increments
```

Program

```
AL=13
EDI→91
ECX=8
```

Search

```
91
44
13 ← found
```

When found

EDI increments once more.

Hence EDI points **after 13**, not 28.

Since addresses increase upward

```
91
↑
44
↑
13
↑
28
```

After increment from 13

EDI points to 28.

Therefore statement

> EDI stores address of 28

is

### True

---

# Q6

ECX starts

```
8
```

Iterations

1

```
91
ECX=7
```

2

```
44
ECX=6
```

3

```
13
ECX=5
```

Found.

Loop exits.

Answer

```
ECX=5
```

---

# Q7

```
MOV ESI,102h
MOV EDI,203h
MOV ECX,2
REP MOVSB
```

Copies

```
2 bytes
```

from

```
DS:102
```

to

```
ES:203
```

Without seeing Array-1 and Array-2 contents, numerical answer cannot be determined.

General answer

```
Array2[203]=Array1[102]

Array2[204]=Array1[103]
```

Everything else unchanged.

---

# Q8

Address

```
[EAX+2]
```

This is

```
Base + displacement
```

addressing.

Answer

**Based with displacement**

(or Base Relative Addressing)

---

# Q9

```
DS=1600h
```

Base

```
1600h×16
=16000h
```

Offset

```
38h+2
=3Ah
```

Physical address

```
16000h+3Ah
=1603Ah
```

Answer

```
0x1603A
```

---

# Q10

Need

Fast sequential access

Stack A

Need

```
top only
```

Always pop.

So

```
SP
```

best.

Stack B

Need random access

Need

```
BP
```

Answer

```
Stack A → SP

Stack B → BP
```

---

# Q11

CALL performs

✔ Pushes return address

✔ Transfers control to procedure

Does **not**

* clear stack
* save registers automatically

---

# Q12

Statement

> Data bus is unidirectional but address bus is bidirectional.

Reality

Address bus

```
CPU → Memory
```

Unidirectional.

Data bus

```
CPU ↔ Memory
```

Bidirectional.

Hence statement is

### False

---

# Q13

Initial

```
ESP=A602h
```

```
PUSH EAX
```

32-bit push

```
ESP=A5FE
```

```
PUSH ECX
```

```
ESP=A5FA
```

```
POP WORD PTR [ECX]
```

Important.

Although destination is WORD,

POP pops **one operand size**.

Since architecture uses 32-bit stack,

POP pops

```
4 bytes
```

ESP

```
A5FE
```

```
ADD
```

No effect.

```
POP CX
```

Destination is 16-bit.

POP WORD

```
ESP=A600
```

Final

```
ESP=A600
```

---

# Q14

Statements

### 1

CALL pushes return address.

✔ True

---

### 2

RET clears entire stack.

❌ False

RET pops only return address (and optional immediate).

---

### 3

REP MOVSB repeats DS:SI→ES:DI.

✔ True

---

### 4

JZ jumps when ZF=1.

✔ True

---

Hence only false statement is

> **RET statement always clears the entire stack segment before returning to the caller.**

---

# Final Answers

| Q  | Answer                                                                                |
| -- | ------------------------------------------------------------------------------------- |
| 1  | AX=28 (0x1C), BX=0                                                                    |
| 2  | CF, SF, PF, ZF                                                                        |
| 3  | True                                                                                  |
| 4  | DL=4                                                                                  |
| 5  | True                                                                                  |
| 6  | ECX=5                                                                                 |
| 7  | Copies 2 bytes from DS:102–103 to ES:203–204 (array contents needed for exact values) |
| 8  | Base + displacement (Base-relative) addressing                                        |
| 9  | Physical address = **0x1603A**                                                        |
| 10 | Stack A → SP, Stack B → BP                                                            |
| 11 | Pushes return address and transfers control                                           |
| 12 | False                                                                                 |
| 13 | ESP = **0xA600**                                                                      |
| 14 | Only statement **2** is false                                                         |


You're right—**Q13 is the tricky one**. Let's analyze it carefully.

### Given

```asm
EAX = 0x23A6
ECX = 0x2B3F
ESS = 0x1021
ESP = 0xA602
```

Code:

```asm
PUSH EAX
PUSH ECX
POP WORD PTR [ECX]
ADD EAX, ECX
POP CX
```

The key question is:

> **Does `POP WORD PTR [ECX]` pop 2 bytes or 4 bytes?**

---

## Important x86 Rule

The operand is:

```asm
POP WORD PTR [ECX]
```

The destination is explicitly **WORD PTR**, i.e., **16 bits**.

For `POP r/m16`, the CPU:

* reads **2 bytes** from the stack,
* stores them into memory,
* **increments ESP by 2**.

Similarly:

* `POP r/m32` increments ESP by 4.

The operand size determines how much is popped.

---

## Step-by-step

Initial:

```
ESP = A602
```

### 1)

```asm
PUSH EAX
```

32-bit push:

```
ESP = A5FE
```

---

### 2)

```asm
PUSH ECX
```

```
ESP = A5FA
```

---

### 3)

```asm
POP WORD PTR [ECX]
```

Pops **2 bytes**:

```
ESP = A5FC
```

---

### 4)

```asm
ADD EAX, ECX
```

No effect on ESP.

---

### 5)

```asm
POP CX
```

`CX` is a 16-bit register.

So another **2-byte** pop:

```
ESP = A5FE
```

---

# Final Answer

[
\boxed{\text{ESP} = 0xA5FE}
]

---

### Why my previous answer was wrong

I incorrectly assumed the stack always popped 4 bytes because the architecture is 32-bit. However, **the operand size controls the amount popped**:

* `POP EAX` → 4 bytes
* `POP AX` or `POP WORD PTR [...]` → 2 bytes

So the correct answer is:

> **ESP = 0xA5FE**

If this is an IITM BS/NPTEL question, this is exactly the sort of detail they expect you to notice.
