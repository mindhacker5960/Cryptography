# Binary: How Computers Understand Information
Aaj hum ek fundamental concept samjhenge: Binary Number System.

Cryptography mein aage XOR, bytes, hexadecimal, AES aur bahut saari mathematical operations aayengi. In sabko samajhne ke liye Binary clear hona zaroori hai.

Bilkul zero se start karte hain.

---

### 1. First, how does a computer understand information?
Suppose tum apne computer par ye message type karte ho:

    HELLO

Tumhe screen par HELLO dikhai deta hai.

Lekin computer internally information ko tumhari tarah English letters ke form mein process nahi karta.

Computer electronic circuits ke through information represent karta hai.

Simplified form mein, hum do states imagine kar sakte hain:
- 0 = OFF
- 1 = ON
In do values ki help se computer information represent kar sakta hai.

Isi system ko Binary Number System kehte hain.

<!-- <img width="2048" height="1340" alt="image" src="https://github.com/user-attachments/assets/f2a4034c-b2dd-4263-9022-af9a31c25030" /><br> -->

---

### 2. What is Binary?
Binary ek number system hai jisme sirf do digits hote hain:
<img width="853" height="222" alt="image" src="https://github.com/user-attachments/assets/431e9129-9d96-456d-b4fd-e1012756563e" /><br>

Binary mein har individual digit ko bit kehte hain.

Bit ka full form hai Binary Digit.

Examples:
- 0 = 1 bit
- 1 = 1 bit
- 101 = 3 bits
- 10110110 = 8 bits
  
**Important:** 8 bits milkar 1 Byte banate hain.

<img width="843" height="138" alt="image" src="https://github.com/user-attachments/assets/e55d5815-eed0-48bc-838d-1dca3260d0ff" /><br>

---

### 3. How does Binary represent numbers?
Ab ek interesting cheez samjho.

Hum normally decimal number system use karte hain.

Decimal mein 10 digits hote hain:

    0 1 2 3 4 5 6 7 8 9

Binary mein sirf 2 digits:

    0 1

Lekin dono systems mein numbers represent karne ka logic similar hai.
Decimal example:

    352 = 3(100)+5(10)+2(1)

Har position ki apni value hoti hai.

Binary mein bhi har position ki value hoti hai, bas difference ye hai ki positions powers of 2 follow karti hain.

Right se left:

<img width="920" height="509" alt="image" src="https://github.com/user-attachments/assets/2b230f86-5cc1-49e6-89ff-7ec1fda29fa8" /><br>

**Worked example**
Suppose binary number hai:

    00000101
Isko decimal mein convert karte hain.
<img width="975" height="506" alt="image" src="https://github.com/user-attachments/assets/c9c44cad-2f3d-4a35-908f-49b0e10c6995" /><br>

So:

    (00000101)_2=(5)_{10}
Yaani binary 00000101 ka decimal value 5 hai.

---

### 4. Let's connect Binary with Cryptography
Ab ek important connection.

Computers characters ko bhi numerical representations ke through store karte hain.

For example, English letter **A** ka ASCII decimal value 65 hai.

Aur 65 ka binary representation:

    65 = 01000001

Yaani:
<br><img width="855" height="258" alt="image" src="https://github.com/user-attachments/assets/e4e77e79-e317-4ab0-8261-f23a5c57cecb" /><br>
Iska matlab hai ki computer ek letter ko bhi binary representation mein represent kar sakta hai.

Aur yehi reason hai ki cryptography mein binary bahut important hai.

Aage hum dekhenge ki cryptographic algorithms data ke bits aur bytes par mathematical operations kaise perform karte hain.

Lekin abhi us taraf nahi jayenge.


