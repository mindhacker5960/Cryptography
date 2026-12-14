# What is Cryptography?

Sabse pehle ek simple situation imagine karo.

Suppose tum apne teammate ko internet par ek secret message bhejna chahte ho:

**Meet me at 10 PM.**

Lekin tumhara message internet ke through travel karega. Is journey mein koi third person tumhara message intercept karke padh sakta hai.

**Problem:** Tum message bhejna chahte ho, lekin nahi chahte ki koi unauthorized person use padh sake.

Is problem ko solve karne ke liye Cryptography use hoti hai.

**Cryptography** is the science of protecting information by transforming it into a form that unauthorized people cannot understand.

Simple language mein:

Cryptography ek technique hai jisse hum apne confidential information ko protect karte hain, taaki sirf authorized person hi us information ko samajh sake.

<img width="1500" height="844" alt="Cryptography illustration" src="https://github.com/user-attachments/assets/9876c54a-60c2-4c44-bfe1-da034a17e049" />

### Why does Cryptography exist?

Cryptography ka primary purpose hai information ko secure rakhna.

Imagine karo:

- Tum online banking kar rahe ho.
- Tum kisi ko private message bhej rahe ho.
- Tumhara password kisi website par transmit ho raha hai.
- Tum kisi server ko confidential information send kar rahe ho.

In sab situations mein information ko unauthorized access se protect karna important hai.

Cryptography information security mein multiple purposes serve karti hai, lekin abhi hum sirf ek purpose par focus karenge:

**Confidentiality:** Information ko secret rakhna, taaki unauthorized people use read na kar sakein.

### Five important terms

Ab hum Cryptography ke basic building blocks samjhenge.

Ye five terms bahut important hain.

#### A. Plaintext

Plaintext ka matlab hai original message, jo readable form mein hota hai.

Example:

<img width="371" height="103" alt="Plaintext example" src="https://github.com/user-attachments/assets/ff15f634-7d64-4f10-98d3-ea52f0da4b8c" />

Yaani jo actual information tum send karna chahte ho, woh plaintext hai.

#### B. Encryption

Encryption ek process hai jisme plaintext ko transform karke unreadable form mein convert kiya jata hai.

Is process ko perform karne ke liye ek encryption method aur key use hoti hai.

Example:

**HELLO → KHOOR**

Ab original message readable nahi raha.

#### C. Ciphertext

Encryption ke baad jo unreadable message milta hai, use ciphertext kehte hain.

<img width="424" height="108" alt="Ciphertext example" src="https://github.com/user-attachments/assets/75613342-de66-48d3-989c-e9ae0f26b78b" />

Important: Ciphertext zaroori nahi ki hamesha random-looking characters hi ho. Kabhi woh readable-looking text bhi ho sakta hai.

#### D. Decryption

Decryption encryption ka reverse process hai.

Ismein ciphertext ko wapas original plaintext mein convert kiya jata hai.

Example:

**KHOOR → HELLO**

Yaani receiver original message recover kar leta hai.

#### E. Key

Ab sabse important term.

Key ek piece of information hoti hai jo encryption aur decryption process ko control karti hai.

Ek simple example:

Suppose tumhare paas ek lock hai.

- Lock karne ke liye ek specific key chahiye.
- Unlock karne ke liye corresponding key chahiye.

Cryptography mein bhi key ka role kuch aisa hi hota hai.

Actual cryptographic systems mein keys mathematical values hoti hain, aur unka use encryption/decryption algorithms ke saath hota hai.

Abhi itna samjho: Key ke bina authorized decryption possible nahi honi chahiye, assuming a secure cryptographic system.

### Let's connect everything with one example

Suppose tum apne teammate ko secret message bhejna chahte ho.

<img width="850" height="693" alt="Encryption and decryption example" src="https://github.com/user-attachments/assets/a2ff9525-ce63-4fda-a76f-7f74d912ffc4" />

Note: This HELLO → KHOOR example is a simple educational illustration. It is not secure modern encryption.

### Remember these five definitions

<img width="603" height="257" alt="Five cryptography terms summary" src="https://github.com/user-attachments/assets/5c935fb2-e110-4b48-8447-e7352bcb6f1c" />

---

### Let's check your understanding

Abhi koi challenge nahi hai. Main bas check karna chahta hoon ki concepts genuinely clear hue hain ya nahi.

Neeche quiz open karo, options choose karo aur submit karo. Submit karne ke baad correct answers aur explanations dikhenge.

[Open the interactive quiz](https://mindhacker5960.github.io/Cryptography/intro-quiz/)
