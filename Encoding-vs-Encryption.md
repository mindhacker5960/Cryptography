# Encoding vs Encryption
Aaj ek bahut important distinction samjhenge: Encoding aur Encryption same cheez nahi hain.
CTF Cryptography mein beginners aksar in dono ko confuse kar dete hain.

### 1. First, imagine this situation
Suppose tumhare paas ek message hai:

    HELLO

Tum ise kisi doosre format mein convert karna chahte ho.

For example:

    HELLO → SEVMTE8=

Ab question: Kya tumne message encrypt kar diya?

Nahi! Tumne message encode kiya hai.

Is process ko Base64 Encoding kehte hain.

Abhi Base64 kaise work karta hai, woh nahi samjhenge. Pehle encoding ka purpose samjho.

### 2. What is Encoding?
Encoding ek process hai jisme information ko ek particular format se doosre format mein represent kiya jata hai.

Iska main purpose information ko secret banana nahi hota.

Example:

<img width="540" height="258" alt="image" src="https://github.com/user-attachments/assets/a48c9b38-aebd-41e2-807a-d61517c527fa" /><br>

Koi bhi person Base64 decoding karke original message recover kar sakta hai.

Iske liye secret key ki zarurat nahi hoti.

**Important:** Encoding ka matlab information ko unreadable banana nahi hai. Bas representation change karna hai.

### 3. Encoding vs Encryption
Ab dono ko compare karo:

<img width="745" height="223" alt="image" src="https://github.com/user-attachments/assets/fb6bece3-6a21-4552-806a-291ba378e646" />

Ek simple comparison:

<img width="831" height="542" alt="image" src="https://github.com/user-attachments/assets/190320f9-656e-4a40-8d8f-4a685cbedd2f" />

### 4. Real CTF connection
CTF challenges mein tumhe kabhi aise strings mil sakte hain:
- SEVMTE8=
- 48656c6c6f
- SGVsbG8=
Inhe dekhkar immediately encryption assume nahi karna.

Ho sakta hai ye sirf encoded data ho.

Cryptography challenges mein ek important skill hai: identify karna ki given data actually encrypted hai ya sirf encoded.



[Open the interactive quiz](https://mindhacker5960.github.io/Cryptography/Encoding-vs-Encryption-quiz/)
