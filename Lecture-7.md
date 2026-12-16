# XOR

### 1. XOR hota kya hai?
XOR ka full form hai **Exclusive OR**.

Ye ek logical operation hai jo do bits ko compare karta hai aur result mein ek bit deta hai.

Iska simple rule:
- Dono bits different hain → 1
- Dono bits same hain → 0
  
XOR Truth Table
<img width="457" height="234" alt="image" src="https://github.com/user-attachments/assets/755825af-17f0-4c17-832a-4d6e2a37fd83" />
Is symbol ⊕ ka matlab XOR hai.

### 2. Ek example samjho

Maan lo:

    A =  1010
    B =  1100

Ab har position par bits compare karenge:

     1 0 1 0
     1 1 0 0
     -------
     0 1 1 0

Step-by-step:

<img width="755" height="226" alt="image" src="https://github.com/user-attachments/assets/9f151a81-6a8a-4974-8768-e1d16ef37275" />

Final answer:

    1010 XOR 1100 = 0110

<img width="879" height="166" alt="image" src="https://github.com/user-attachments/assets/e5387d48-2ed3-4e5e-ab8e-e429a2c7e93f" />

Abhi bas itna concept samjho. XOR ki cryptography mein importance aur uski properties hum alag-alag seekhenge.

## XOR is Commutative

Commutative ka simple matlab: operation mein values ka order change karne se answer change nahi hota.

Addition mein bhi aisa hota hai:

    5 + 3  = 3 + 5 = 8

XOR mein bhi same rule hai:

    \[
A\oplus B=B\oplus A
\]
