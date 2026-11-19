# FACTORIAL-OF-A-NUMBER
# FACTORIAL OF A NUMBER USING 8051 (Keil)

## AIM
To write and execute an Assembly language program to perform the factorial of a number using 8051 Keil.

---

## APPARATUS REQUIRED
- Personal computer with Keil software

---

## ALGORITHM
1. **Start**
2. **Input**: Read the number `n`.
3. **Initialize**:
   - Set factorial to `1`.
   - Set `i` to `1`.
4. **Loop**: While `i` is less than or equal to `n`:
   - Multiply factorial by `i`.
   - Increment `i` by `1`.
5. **Output**: Store or print the value of factorial.
6. **End**

---

## FLOWCHART
<img width="506" height="525" alt="image" src="https://github.com/user-attachments/assets/f3b47187-6f0f-490c-8704-f2973cb2b276" />

---

## PROGRAM
```asm
ORG 0000H

MOV R0, #05H       ; Load number 5
MOV A, #01H        ; Initialize factorial = 1

LOOP:
MOV B, R0
MUL AB            ; Multiply factorial by R0
DJNZ R0, LOOP     ; Decrement R0 and repeat

MOV 30H, A        ; Store factorial result

HERE: SJMP HERE

END
```
OUTPUT

<img width="1920" height="1020" alt="Screenshot 2026-11-18 110515" src="https://github.com/user-attachments/assets/e2a2e8b7-424c-4321-89c3-204b32b0c5cf" />


---
MANUAL CALCULATIONS
5!=5 * 4 * 3 * 2 * 1

5!=120
---

RESULT

Thus, the factorial of a number was calculated and executed successfully using 8051 Keil.

---


