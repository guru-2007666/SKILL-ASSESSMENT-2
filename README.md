# SKILL-ASSESSMENT-2

# LED Toggle with 5 ms Delay using Timer 1


## AIM:

Write an assembly language program in 8051 to generate a 5 ms delay using Timer 1 in Mode 1 and toggle an LED connected to Port 1.7 continuously.

## APPARATUS REQUIRED:
1.Keil µVision Software / 8051 Simulator

2.Personal Computer

## ALGORITHM:

1. Start the program.

2. Configure Timer 1 in Mode 1 (16-bit timer).

3. Load timer registers for a 5 ms delay.

4. Start Timer 1.

5. Wait for the timer overflow flag (TF1).

6. Stop and clear Timer 1, then reload initial values.

7. Toggle LED on Port 1.7.

8. Repeat steps 4–7 continuously.


## PROGRAM:
```
ORG 0000H
MAIN:  
    MOV TMOD, #10H
    CLR P1.7
LOOP:
    ACALL DELAY_5MS
    CPL P1.7
    SJMP LOOP
DELAY_5MS:
    MOV TH1, #0xEC
    MOV TL1, #0x78
    SETB TR1
WAIT:
    JNB TF1, WAIT
    CLR TR1
    CLR TF1
    RET
END

```
## OUTPUT:

![WhatsApp Image 2025-11-04 at 08 24 02_7268307b](https://github.com/user-attachments/assets/8e0fa100-a5f0-4bf7-86eb-dd39a54fe741)

![WhatsApp Image 2025-11-04 at 08 24 03_9b2d5da6](https://github.com/user-attachments/assets/9b2e8a4b-39b3-40f6-bfa2-700375525bee)


## RESULT:

Thus the assembly language program in 8051 to generate a 5 ms delay using Timer 1 in Mode 1 and toggle an LED connected to Port 1.7 continuously is executed.
