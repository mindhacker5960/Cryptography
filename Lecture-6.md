# Bytes, Binary & Hexadecimal Relationship

### 1. Sabse pehle: Byte kya hota hai?
Pichhle lessons mein humne padha tha:
- 1 bit = ek binary digit (0 ya 1)
- 8 bits = 1 byte
  
Ab ise visualize karo:

<br><img width="877" height="181" alt="image" src="https://github.com/user-attachments/assets/6d008103-d46f-47a1-b9a5-1e9fb29642be" /><br>

Ek byte ki value range hoti hai:

<br><img width="275" height="145" alt="image" src="https://github.com/user-attachments/assets/6c78dc6f-6545-4a29-9e3e-ef25a46f9036" />

Matlab ek byte mein total 256 possible values ho sakti hain.

---

### 2. Ab Hexadecimal ka connection samjho

Yaad hai humne padha tha:

**4 binary bits = 1 hexadecimal digit**

Example:

    Binary:       1111 1111
                    ↓    ↓
    Hexadecimal:     F    F

Toh:

  $11111111_2 = FF_{16}$
    
Aur dono ki decimal value 255 hai.

Iska matlab:

<img width="883" height="261" alt="image" src="https://github.com/user-attachments/assets/32fce4e2-0766-4200-88c9-ce6a1ef7636a" />

---

### 3. CTF mein iska use kyun hai?
CTF challenges mein tumhe aise data mil sakte hain:

    48 65 6C 6C 6F

Ye hexadecimal representation mein bytes hain.



# Hexadecimal → Binary Conversion

Example: 3C

Har hex digit ko uske 4-bit binary equivalent se replace karenge:

<img width="502" height="123" alt="image" src="https://github.com/user-attachments/assets/c133fea8-09c8-4c60-9468-893e7e00584b" />

Isliye:

    Hex:     3       C
             ↓       ↓
    Binary: 0011    1100

$$3C_{16}=00111100_2$$



# Binary → Hexadecimal Conversion

Abhi humne Hex → Binary seekha. Ab iska reverse seekhenge.

**Rule:** Binary number ko right se 4-4 bits ke groups mein divide karo. Har group ko hexadecimal digit mein convert karo.

**Example:** `11010110`

Pehle 4-4 bits ke groups:

    Binary:  1101  0110
               ↓     ↓
    Hex:       D     6

<img width="747" height="263" alt="image" src="https://github.com/user-attachments/assets/07e089fb-550f-4544-b1a1-0b9d3049a6a0" />

**Agar 4 bits complete na hon?**
Example: `10101`

Right se grouping:

    1  0101

Left group mein zero add karenge:

    0001  0101
      1     5

Answer = `15`.


# Hexadecimal → Readable Text (ASCII)

### ASCII characters aur Bytes ka connection

**1. Pehle ek cheez samjho**

Computer internally text ko bhi numbers ke form mein represent karta hai.

Example: Letter A ko computer ek number assign karta hai.

ASCII naam ke character encoding standard mein:

<img width="823" height="270" alt="image" src="https://github.com/user-attachments/assets/9ae57e43-c852-42ad-a3df-1d45c874ea9e" />

Notice karo:

    Character:        A
                      ↓
    Decimal:         65
                      ↓
    Hexadecimal:     41
                      ↓
    Binary:       01000001

Ye chaar alag representations hain, lekin information same hai.

**2. Ab actual hexadecimal data dekho**

Suppose kisi CTF challenge mein tumhe ye diya:

    48 69

Ye hexadecimal bytes hain.

Har two-digit hex value ek byte represent karti hai.

<img width="923" height="510" alt="image" src="https://github.com/user-attachments/assets/a0c32253-237a-4bb0-8898-367906b46ff6" /><br>


Abhi tak humne dekha:

48 49 (Hex) → Hi (Text)

Lekin computer internally text ko hexadecimal mein store nahi karta. Computer data ko bits (0 aur 1) ke form mein represent karta hai.

**Example:** Character A

<img width="836" height="524" alt="image" src="https://github.com/user-attachments/assets/59784cfd-ecef-46e5-8b99-6ce44ffe9353" /><br>

Ye chaar alag characters nahi hain. Ye ek hi value ko represent karne ke chaar tareeke hain.


### UTF-8

**1. ASCII ki limitation kya thi?**

ASCII mein basic English characters represent hote hain:
- A, B, C
- a, b, c
- 0–9
- Basic symbols jaise !, @, #

Lekin ASCII mein Hindi ka नमस्ते, Chinese characters ya emojis represent karne ke liye sufficient characters nahi hain.

Toh is problem ka solution hai **Unicode**.

---

**2. Unicode kya hai?**

Unicode ek universal character standard hai.

Iska purpose hai duniya ki different languages aur symbols ko unique code dena.

Examples:

<img width="502" height="224" alt="image" src="https://github.com/user-attachments/assets/23a8772f-5046-4cae-8f61-a8f7a970b28b" />

U+ ke baad hexadecimal number hota hai jo character ko identify karta hai.

---

**3. UTF-8 kya hai?**

Unicode batata hai character ka code point kya hai.

UTF-8 batata hai us character ko bytes mein kaise represent karna hai.

UTF-8 mein ek character ko **1 se 4 bytes** lag sakte hain.

<img width="885" height="319" alt="image" src="https://github.com/user-attachments/assets/3f807818-e2b1-430d-b4c0-3e5b786774d5" />

---

**4. ASCII aur UTF-8 ka connection**

UTF-8 backward-compatible hai ASCII ke saath.

Matlab ASCII ka A UTF-8 mein bhi same bytes use karta hai:

      A
      ↓
      Hex:    41
      Binary: 01000001
      Bytes:  1

