# Arithmetic-operation-using-8086
# 8086 Assembly Language Programs for Arithmetic Operations

## AIM

To write and execute Assembly Language Programs to perform arithmetic operations for the 8086 microprocessor.

---

## APPARATUS REQUIRED

* Personal Computer with MASM Software

---

## 1. ADDITION

#### Algorithm

1. Initialize memory location in HL register.
2. Store 1st data.
3. Increment HL to enter 2nd data.
4. Move 2nd number to accumulator.
5. Decrement HL.
6. Add value in memory with accumulator.
7. Store result.
8. Stop.


## FLOW CHART
<img width="707" height="1024" alt="image" src="https://github.com/user-attachments/assets/b5a7062d-e294-47cd-9683-a40de25e82de" />


#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV CL,00H
MOV AX,[SI]
MOV BX,[SI+02H]
ADD AX,BX
JNC L1
INC CL
L1:
MOV [SI+04H],AX
MOV [SI+06H],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|<img width="637" height="430" alt="Screenshot 2025-09-21 202627" src="https://github.com/user-attachments/assets/8b9b9303-e909-44e3-9697-c922c78541df" />|<img width="639" height="428" alt="Screenshot 2025-09-21 202734" src="https://github.com/user-attachments/assets/a19bff28-6ff1-4994-918a-a812f919d07c" />|

#### Manual Calculations

(Add your calculation here)
![WhatsApp Image 2025-09-21 at 20 24 18_7240b9c0](https://github.com/user-attachments/assets/85b71c73-6073-43d9-a07b-ddb2dd4b6b3a)


---

## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="639" height="428" alt="Screenshot 2025-09-21 202734" src="https://github.com/user-attachments/assets/3460ea9e-a8af-4100-a0a1-e11ccdbd12ee" />

## 2. SUBTRACTION

#### Algorithm

1. Initialize memory and store 1st data.
2. Increment to get 2nd data.
3. Move 2nd data to accumulator.
4. Subtract memory content.
5. Store result.

## FLOWCHART

<img width="578" height="797" alt="image" src="https://github.com/user-attachments/assets/564c3c7a-33ce-4a1c-8920-beb5c24b9b47" />


#### Program
```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV CL,00H
MOV AX,[SI]
MOV BX,[SI+02H]
SUB AX,BX
JNC L1
INC CL
L1:
MOV [SI+04H],AX
MOV [SI+06H],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```


#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|<img width="639" height="428" alt="Screenshot 2025-09-21 203037" src="https://github.com/user-attachments/assets/031436fd-077b-4bc6-9d49-fc0aecbb7a5e" />|<img width="638" height="429" alt="Screenshot 2025-09-21 202947" src="https://github.com/user-attachments/assets/0c606a46-1f97-4f56-8001-1de26bce46fd" />|

#### Manual Calculations

(Add your calculation here)
![WhatsApp Image 2025-09-21 at 20 24 18_76702228](https://github.com/user-attachments/assets/4aefb816-d905-4397-8145-5c26e3c07bfc)


---


## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="638" height="429" alt="Screenshot 2025-09-21 202947" src="https://github.com/user-attachments/assets/b82e2e6b-43fa-4e0e-9c4c-2a6020c66f41" />


## 3. MULTIPLICATION

#### Algorithm

1. Initialize memory and store operands.
2. Move operands to registers.
3. Multiply.
4. Store result.

##FLOWCHART

<img width="569" height="906" alt="image" src="https://github.com/user-attachments/assets/88be88ff-2896-4a88-b73d-84ccffd2fcf9" />



#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
MUL BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|<img width="636" height="423" alt="Screenshot 2025-09-21 203152" src="https://github.com/user-attachments/assets/f066dc95-2fa9-4da6-9809-68e02bc18a9e" />|<img width="635" height="425" alt="Screenshot 2025-09-21 203437" src="https://github.com/user-attachments/assets/c587664f-572e-43ae-b9b8-8e07d43fd0b9" />|

#### Manual Calculations

(Add your calculation here)
![WhatsApp Image 2025-09-21 at 20 24 17_f66bcdb6](https://github.com/user-attachments/assets/f59930c7-11f1-41b0-84f8-d02e56303495)


---

## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="635" height="425" alt="Screenshot 2025-09-21 203437" src="https://github.com/user-attachments/assets/e1f1676e-9a4b-4e22-87ab-766ad9d8eec8" />

## 4. DIVISION

#### Algorithm

1. Load memory location of operands.
2. Perform division.
3. Store result.

   ## FLOWCHART
<img width="1065" height="802" alt="image" src="https://github.com/user-attachments/assets/25b4a483-0d42-494b-8639-1af3ea17191b" />


#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
DIV BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

| MEMORY LOCATION (INPUT) | MEMORY LOCATION (OUTPUT) |
| ----------------------- | ------------------------ |
|<img width="635" height="424" alt="Screenshot 2025-09-21 203905" src="https://github.com/user-attachments/assets/b7af875f-9378-4359-9416-88bf545449cc" />|<img width="628" height="422" alt="Screenshot 2025-09-21 203717" src="https://github.com/user-attachments/assets/126ffe5c-183c-4063-acc3-1dfaddb7ab6c" />|

#### Manual Calculations

(Add your calculation here)
![WhatsApp Image 2025-09-21 at 20 24 17_5a9f1672](https://github.com/user-attachments/assets/7b9c0fd2-0eda-4dd6-a372-a68c5f03ec53)


---
## OUTPUT FROM MASM SOFTWARE
<img width="628" height="422" alt="Screenshot 2025-09-21 203717" src="https://github.com/user-attachments/assets/6c7a16a1-e89d-4855-9aae-ecaef6282f72" />




## RESULT

Thus, the Assembly Language Programs for 8086 to perform arithmetic operations (Addition, Subtraction, Multiplication, and Division) using both direct and indirect methods were successfully written and executed using MASM.

