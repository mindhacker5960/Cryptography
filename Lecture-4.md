# Decimal to Binary Conversion
Pichhle lesson mein humne binary numbers ko decimal mein convert karna seekha tha.

Aaj iska reverse karenge:

    Decimal → Binary

Matlab agar main tumhe decimal number 13 doon, toh tumhe batana hai ki computer mein ise binary form mein kaise represent karenge.

### 1. The basic logic
Decimal number system mein hum 10 digits use karte hain.

Binary number system mein sirf 2 digits use karte hain: 0 and 1.

Decimal se binary conversion ke liye ek common mathematical technique hai:

**Repeated Division by 2**

Ismein hum decimal number ko repeatedly 2 se divide karte hain aur remainders note karte hain.
- Quotient: Division ke baad jo answer milta hai.
- Remainder: Division ke baad jo bach jata hai.

### 2. Worked example: Convert 13 into Binary

Hume convert karna hai:

 13<sub>10</sub> = ?<sub>2</sub>

Ab ek important observation:

**Remainders ko bottom se top read karna hai.**
<img width="883" height="332" alt="image" src="https://github.com/user-attachments/assets/a0863306-4a6c-4c4f-a753-0801b75a6c7d" />

### 3. Verify our answer
Ab reverse calculation karke check karte hain.

Binary number: 1101

Place values:
<img width="932" height="333" alt="image" src="https://github.com/user-attachments/assets/a6c2e759-e82d-41cf-b824-4232660977c0" />

So our answer is correct.

Ye verification technique bahut useful hai. CTF mein calculations karte waqt apne answers verify karna achhi habit hai.


### 4. Now Easy conversion way - That I also prefer to do easy and fast
Remember the Table : 128 , 64, 32, 16, 8 , 4, 2 , 1

Now when question come fill the bit values acc. to need we just need to fulfill the number need to complete.

**For Example**, decimal no. is 43 

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 0 | 1 | 0 | 1 | 1 |

    Yhaa pr maine sbse pehle dekhaa ki mujhe konsa no. chahiye thaa 43.
    To yhaa prr 43 ya 43 se chota no. exist krta h ky - haa 32 krta h to humne usme 1 bit daaldiyaa,
    Ab 43 ke liye kitna bachaa 43 - 32 = 11
    ab next h 16 , ye 11 se jyada h to isse skip kr denge 0 daal kr fir next 8 . 
    11 se chota h to isme 1 bit bhad denge ab 11 - 8 = 3 bachaa use hum direct 2 and 1 mein bhad denge complete 43.

* **Calculation:** 32 + 8 + 2 + 1 = **43**
* **Binary Result:** `00101011` (or `101011`)


### 5. Your independent turn
  Ab tum khud ye solve karo :

      Convert decimal 25 into binary.





