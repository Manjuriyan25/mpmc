# Square-Cube-of-a-number-using-8051
# 8051 Square  Program

## AIM
To write and execute an Assembly language program for finding the square of a given data using 8051 microcontroller in Keil software.

## APPARATUS REQUIRED
- Personal computer
- Keil μVision IDE

## ALGORITHM
1. Enter the Assembly language program.
2. Provide the input value to Port 0 (P0).
3. Execute the program.
4. The output square value is stored in Port 2 (P2).

## PROGRAM
```
ORG 0000H

MOV A, #05H       ; Load number 5 into accumulator
MOV B, A          ; Copy number into B register
MUL AB            ; Multiply A and B (5 × 5)

MOV 30H, A        ; Store lower byte of result
MOV 31H, B        ; Store higher byte of result

HERE: SJMP HERE   ; Stop program

END
```


## OUTPUT
<img width="1920" height="1020" alt="Screenshot 2026-11-18 105125" src="https://github.com/user-attachments/assets/4317487c-295a-494f-834b-87d3079ba405" />


## RESULT
Thus, the square of the given data is calculated using 8051 Keil.

# 8051 Cube  Program

## AIM
To write and execute an Assembly language program for finding the cube of a given data using 8051 microcontroller in Keil software.

## APPARATUS REQUIRED
- Personal computer
- Keil μVision IDE

## ALGORITHM
1. Enter the Assembly language program.
2. Provide the input value.
3. Execute the program.
4. The output cube value is stored in a memory location.

## PROGRAM
```
ORG 0000H

MOV A, #05H       ; Load number 5
MOV B, A          ; Copy A into B
MUL AB            ; A = 5 × 5 = 25

MOV B, #05H       ; Load number 5 into B
MUL AB            ; A = 25 × 5 = 125

MOV 30H, A        ; Store lower byte
MOV 31H, B        ; Store higher byte

HERE: SJMP HERE

END

```


## OUTPUT
<img width="1920" height="1020" alt="Screenshot 2026-11-18 105842" src="https://github.com/user-attachments/assets/47cad22b-d3f5-4c9e-9a87-108f5c400d94" />

## RESULT
Thus, the cube of the given data is calculated using 8051 Keil.


