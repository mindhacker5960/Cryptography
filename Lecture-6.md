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

---

# Hexadecimal → Binary Conversion

Example: 3C

Har hex digit ko uske 4-bit binary equivalent se replace karenge:

<img width="502" height="123" alt="image" src="https://github.com/user-attachments/assets/c133fea8-09c8-4c60-9468-893e7e00584b" />

Isliye:

    Hex:     3       C
             ↓       ↓
    Binary: 0011    1100

$$3C_{16}=00111100_2$$

---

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
