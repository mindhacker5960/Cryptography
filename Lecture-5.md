# Hexadecimal Number System

## 1. What is Hexadecimal?

Ab tak hum Binary number system padh chuke hain, jisme sirf 0 aur 1 use hote hain.

Hexadecimal ek **Base-16 number system** hai.

Ismein total 16 symbols hote hain:

`0 1 2 3 4 5 6 7 8 9 A B C D E F`

Decimal mein 10 symbols hote hain (0–9), lekin hexadecimal mein 16 symbols hote hain.

### A–F ki values

| Hexadecimal | Decimal |
|:---:|:---:|
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 14 |
| F | 15 |

Jab 0–9 khatam ho jaate hain, hexadecimal mein A se counting continue hoti hai.

---

## 2. Why A–F? Why These Letters?

Ek doubt tha: hexadecimal mein A, B, C, D, E, F hi kyun use hote hain?

Iska answer ye hai ki ye koi mathematical necessity nahi hai.

Hexadecimal ko 16 different symbols ki zaroorat thi. 0–9 ke baad remaining 6 values represent karne ke liye A–F convention ke roop mein adopt kiye gaye.

Kisi aur notation ka use theoretically possible tha, lekin A–F standard ban gaya.

---

## 3. What Comes After F?

Hexadecimal mein:

- A = 10
- B = 11
- C = 12
- D = 13
- E = 14
- F = 15

Ab F ke baad kya aayega?

Answer: `10`

Lekin yahan ek important difference samajhna hai:

| Number | Value in Decimal |
|:---:|:---:|
| `10` in Decimal | 10 |
| `10` in Hexadecimal | 16 |

Aisa isliye hota hai kyunki hexadecimal Base-16 hai.

Isliye hexadecimal mein F ke baad `10` aata hai, bilkul waise hi jaise decimal mein 9 ke baad 10 aata hai.

---

## 4. Why Is Hexadecimal Useful?

Computers binary use karte hain, lekin binary numbers kaafi lambe ho sakte hain.

Example:

Binary:

`11111111`

Hexadecimal:

`FF`

Dono same value represent karte hain:

\[
11111111_2 = FF_{16} = 255_{10}
\]

Hexadecimal ka main advantage hai ki ye binary data ko short aur readable form mein represent karta hai.

---

## 5. Relationship Between Binary and Hexadecimal

Ab sabse important relationship:

\[
16 = 2^4
\]

Iska matlab hai ki **4 binary bits exactly 1 hexadecimal digit represent kar sakte hain.**

Example:

\[
1111_2 = 15_{10} = F_{16}
\]

Yaani binary ke 4 bits ko ek hexadecimal digit mein represent kiya ja sakta hai.

### Complete 4-bit Mapping

| Binary | Decimal | Hexadecimal |
|:---:|:---:|:---:|
| `0000` | 0 | 0 |
| `0001` | 1 | 1 |
| `0010` | 2 | 2 |
| `0011` | 3 | 3 |
| `0100` | 4 | 4 |
| `0101` | 5 | 5 |
| `0110` | 6 | 6 |
| `0111` | 7 | 7 |
| `1000` | 8 | 8 |
| `1001` | 9 | 9 |
| `1010` | 10 | A |
| `1011` | 11 | B |
| `1100` | 12 | C |
| `1101` | 13 | D |
| `1110` | 14 | E |
| `1111` | 15 | F |

Is table ko samajhna important hai, kyunki binary aur hexadecimal conversion mein iska use hoga.

---

## 6. How 8 Bits Become 2 Hexadecimal Digits

Hum jaante hain:

- 1 Byte = 8 Bits
- 1 Hexadecimal Digit = 4 Bits

Toh ek byte ko do groups mein divide kiya ja sakta hai.

Example:

Binary:

`11111111`

Ab 4-4 bits ke groups banate hain:

| First Group | Second Group |
|:---:|:---:|
| `1111` | `1111` |
| F | F |

Final Hexadecimal:

`FF`

### Another Example

Binary:

`01001111`

4-4 bits mein divide karo:

`0100 | 1111`

Ab mapping table dekho:

- `0100` = 4
- `1111` = F

Final answer:

`4F`

Yaani:

**8 binary bits = 2 hexadecimal digits = 1 byte**

---

## 7. Hexadecimal in CTF Cryptography

CTF challenges mein hexadecimal frequently dikhta hai.

Examples:

`4F`

`48656C6C6F`

`5f4dcc3b5aa765d61d8327deb882cf99`

Hexadecimal ka use commonly hota hai:

- Cryptographic keys
- Hash outputs
- Ciphertext
- Byte sequences
- AES-related data

### Important CTF Observation

Agar kisi challenge mein hexadecimal-looking string mile, toh pehle identify karo ki woh kis type ka data hai.

Har hexadecimal string automatically encrypted message nahi hoti.

Kuch strings encoded data, hashes, keys ya raw bytes represent kar sakti hain.

---

## Lesson 5 — Quick Revision

| Concept | Value |
|---|---|
| Hexadecimal Base | 16 |
| Total Symbols | 16 |
| Symbols | 0–9 and A–F |
| A | 10 |
| F | 15 |
| `10` in Hexadecimal | 16 in Decimal |
| 4 Binary Bits | 1 Hexadecimal Digit |
| 8 Binary Bits | 2 Hexadecimal Digits |
| 1 Byte | 8 Bits |

### Lesson 5 Completed

Is lesson mein humne hexadecimal fundamentals, A–F representation, binary ke saath relationship aur 8-bit grouping cover ki.

**Next Topic: Hexadecimal to Decimal Conversion**
