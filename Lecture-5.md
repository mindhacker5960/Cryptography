# Hexadecimal Number System

### 1. Hexadecimal kya hai?
Abhi tak humne do number systems dekhe:
- Decimal: 10 digits (0–9)
- Binary: 2 digits (0–1)
Ab teesra number system samjho: **Hexadecimal**, jise short mein Hex bhi kehte hain.

Hexadecimal mein total **16 symbols** hote hain.

<img width="549" height="350" alt="image" src="https://github.com/user-attachments/assets/fa586754-1985-44fe-8dd1-8eefe5ab6725" /><br>
Yaani hexadecimal mein A ka matlab letter A nahi, balki decimal value 10 hai.

---

### 2. Hexadecimal ki zaroorat kyun padi?
Ek example dekho:

Decimal 255 ka binary representation:

    11111111

Ye 8 bits hain.

Lekin hexadecimal mein:

    FF

Sirf 2 symbols!

Dono same value represent karte hain:

$255_{10} = 11111111_2 = FF_{16}$

Hexadecimal ka major advantage hai ki ye lengthy binary representations ko compact aur readable bana deta hai.

---

### 3. Ek important observation
Hexadecimal ka base 16 hai, aur binary ka base 2.
$16 = 2^4$

Iska matlab hai ki 4 binary bits exactly 1 hexadecimal digit represent kar sakte hain.

Example:

    Binary:  1111
    Decimal: 15
    Hex:     F

Ye relationship cryptography mein bahut kaam aayega, especially bytes, XOR aur AES samajhne mein.

---

# Hexadecimal → Decimal Conversion

Pehle ek baat samjho: Decimal mein place values 10 ki powers hoti hain.

Example:

$345_{10} = 3 \times 100 + 4 \times 10 + 5 \times 1$

Hexadecimal mein bhi same logic hai, bas place values 16 ki powers hoti hain.

### 1. Hexadecimal ki place values

Right se left dekho:

<img width="925" height="222" alt="image" src="https://github.com/user-attachments/assets/afc2660d-e230-4f53-942e-8b2b78872980" />

### 2. Example: 2A ko Decimal mein convert karo

Sabse pehle digits ki values:
- 2 = 2
- A = 10
  
Ab place values ke saath arrange karo:

<img width="893" height="530" alt="image" src="https://github.com/user-attachments/assets/6eeae9d2-14d8-4ee3-b88c-75142cdba690" />

# Decimal → Hexadecimal Conversion

Ismein hum decimal number ko hexadecimal mein convert karna seekhenge.

Binary mein place values:

    128, 64, 32, 16, 8, 4, 2, 1

Hexadecimal mein bhi same approach use kar sakte hain, bas place values hongi:

    4096, 256, 16, 1

Kyunki hexadecimal base 16 hai.

### Decimal → Hexadecimal

**Ek example lete hain: $42_{10}$**

Humein 42 ko 16 aur 1 ki place values mein represent karna hai.

<img width="924" height="645" alt="image" src="https://github.com/user-attachments/assets/2db812f0-e1de-4ac1-a6dc-5edc57aa8864" /><br>
<img width="954" height="522" alt="image" src="https://github.com/user-attachments/assets/7fd25f7f-47dd-4850-a7a0-8082889b8949" />

Aur 10 ko hexadecimal mein A likhte hain.

Isliye answer 2A hai.
