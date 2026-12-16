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

$$A \oplus B = B \oplus A$$

Example:

      1010          1100
    ⊕ 1100        ⊕ 1010
    ------        ------
      0110          0110

Dono ka answer **0110** aaya.

Ab tak XOR ki 3 important properties :

### 1. XOR with 0

$$A \oplus 0 = A$$

Matlab kisi bhi binary value ka XOR **0000** se karoge, toh wahi original value milegi.

Example:

      1011
    ⊕ 0000
    ------
      1011

### 2. XOR with itself

$$A \oplus A = 0$$

Matlab kisi value ka XOR usi value ke saath karoge, toh result zero aayega.

Example:

      1011
    ⊕ 1011
    ------
      0000

### 3. Commutative property

$$A \oplus B = B \oplus A$$

Matlab XOR mein values ka order change karne se answer nahi badalta.

Example:

      1011          0101
    ⊕ 0101        ⊕ 1011
    ------        ------
      1110          1110


## Associative Property

Iska simple meaning hai: XOR mein grouping change karne se answer change nahi hota.

Maan lo hamare paas 3 binary values hain:

    A = 1010
    B = 1100
    C = 0110

Ab do tareekon se calculate karte hain.

**Method 1: Pehle A aur B**

      1010
    ⊕ 1100
    ------
      0110
    
    Ab result ka C ke saath XOR:
    
      0110
    ⊕ 0110
    ------
      0000

**Method 2: Pehle B aur C**

      1100
    ⊕ 0110
    ------
      1010
    
    Ab result ka A ke saath XOR:
    
      1010
    ⊕ 1010
    ------
      0000

Dono methods mein answer 0000 aaya.

Matlab XOR mein grouping badal sakte ho, result nahi badlega.



# XOR Encryption

### 1. Sabse pehle 3 terms samjho

Maan lo tum kisi message ko secret rakhna chahte ho.
**Plaintext** : Original readable message.

Example:

    A

**Key**: Secret value jiska use message ko transform karne ke liye hota hai.

Example:

    K

**Ciphertext** : Encryption ke baad milne wala result.

### 2. XOR encryption kaise hoti hai?

Hum abhi ek simple example lenge jisme plaintext aur key dono ek byte ke hain.

Character A ka ASCII hexadecimal 41 hai.

Character K ka ASCII hexadecimal 4B hai.

Inhe binary mein convert karte hain:
    
    Plaintext (A) = 01000001
    Key (K)       = 01001011

Ab dono ka XOR karenge:

      01000001
    ⊕ 01001011
    ----------
      00001010

Result:

    Ciphertext = 00001010

<img width="882" height="342" alt="image" src="https://github.com/user-attachments/assets/a9b52649-f507-43ab-9e2c-4271ef85dfdd" />

Notice: Ciphertext zaroori nahi ki readable character ho. Ye ek raw byte hai.

### 3. Decryption kaise hogi?
Ab receiver ke paas ciphertext aur original key dono hain.

Woh same key se dobara XOR karega:

    Ciphertext = 00001010
    Key        = 01001011
                 --------
    Plaintext  = 01000001


01000001 = ASCII A.

Original message wapas mil gaya!

Ye kaam kyun karta hai?

Kyunki humne pehle seekha tha:

    A XOR B XOR B = A

Same key dobara apply karne par original plaintext recover ho jata hai.


# Multi-byte XOR Encryption

### 1. Ab tak humne kya kiya tha?

Ek character encrypt kiya tha:

    Plaintext = A
    Key       = K

Dono ke ASCII hexadecimal values:

    A = 41
    K = 4B

XOR:

    41 XOR 4B = 0A

Ab isi process ko multiple characters par apply karenge.

### 2. Example: CAT ko encrypt karna

Maan lo:

- Plaintext = CAT
- Key = KEY
  
Pehle dono ko hexadecimal mein convert karte hain:

<img width="907" height="320" alt="image" src="https://github.com/user-attachments/assets/0a417249-7a6a-4c28-8787-94a7c09611c6" />

### 3. Ab har corresponding byte ka XOR hoga

Dhyan do: C ka XOR K ke saath, A ka XOR E ke saath aur T ka XOR Y ke saath hoga.

Pehla byte:

      43
    ⊕ 4B
    ----
      08

Doosra byte:

      41
    ⊕ 45
    ----
      04

Teesra byte:

      54
    ⊕ 59
    ----
      0D

<img width="884" height="144" alt="image" src="https://github.com/user-attachments/assets/56909951-1fde-4fac-bcd9-bc5e111465e9" />

Dekha? Poore message ko encrypt karne ke liye humne wahi XOR operation repeat kiya, bas har byte ke corresponding key byte ke saath.

### 4. Ek important rule

Is example mein plaintext aur key dono 3 bytes ke the.

Isliye har plaintext byte ke liye ek key byte available tha.

Aage hum seekhenge ki agar key chhoti ho aur message bada ho, toh kya hota hai. Isse Repeating-key XOR kehte hain.

# XOR using Python

### 1. Python mein XOR operator

Python mein XOR ke liye ^ operator use hota hai.

Example:

```python
a = 10
b = 12

result = a ^ b

print(result)
```

Output:

    6

Yahan **^** XOR perform karta hai, power nahi.

### 2. Ek byte par XOR

Ab hexadecimal values use karte hain:

```python
plaintext = 0x48
key = 0x4E

ciphertext = plaintext ^ key

print(hex(ciphertext))
```

Output:

    0x6

Yaani hexadecimal 06.

Samjho:

- 0x48 = hexadecimal 48
- 0x4E = hexadecimal 4E
- ^ = XOR
- hex() = result ko hexadecimal format mein dikhata hai.

### Multiple bytes par XOR

Ab HI ko NO se encrypt karte hain:

```python
plaintext = [0x48, 0x49]
key = [0x4E, 0x4F]

ciphertext = []

for i in range(len(plaintext)):
    result = plaintext[i] ^ key[i]
    ciphertext.append(result)

print([hex(x) for x in ciphertext])
```

Output:

    ['0x6', '0x6']

Code ko samjho

- plaintext mein message ke bytes hain.
- key mein key ke bytes hain.
- ciphertext = [] ek empty list banata hai.
- for loop har byte ko ek-ek karke process karta hai.
- ^ dono bytes ka XOR karta hai.
- append() result ko ciphertext list mein add karta hai.



# Repeating-Key XOR

### 1. Problem kya thi?

Pichhle example mein:

```python
passwd = "Th1s1spassw0rd".encode("utf-8")
key = "Th1s1sK3y".encode("utf-8")

result = bytes(i ^ j for i, j in zip(passwd, key))
```

Tumhari plaintext 14 bytes ki thi, lekin key sirf 9 bytes ki.

Problem ye thi ki zip() ne sirf 9 pairs process kiye. Baaki 5 bytes encrypt hi nahi hue.

Toh agar key chhoti ho aur plaintext badi, toh kya karein?

**Solution: Key ko repeat karo.**

### 2. Repeating key kaise kaam karti hai?

Maan lo:
    
    Plaintext = HELLO
    Key       = KEY

Plaintext mein 5 characters hain, key mein sirf 3.

Ab key repeat hogi:

    Plaintext: H E L L O
    Key:       K E Y K E

Notice karo:

- Pehla character → K
- Doosra character → E
- Teesra character → Y
- Chautha character → K (key repeat)
- Paanchva character → E (key repeat)
  
Ab corresponding bytes ka XOR hoga.

### 3. Complete encryption example

Pehle ASCII hexadecimal values:

<img width="773" height="266" alt="image" src="https://github.com/user-attachments/assets/bf51fae6-4f2c-4616-9ad7-7af1a51638e5" />

Ab XOR:

    48 XOR 4B = 03
    45 XOR 45 = 00
    4C XOR 59 = 15
    4C XOR 4B = 07
    4F XOR 45 = 0A

<img width="885" height="141" alt="image" src="https://github.com/user-attachments/assets/6b10dd12-a6d3-48ac-bce7-bc268aa25704" />

### 4. Python mein repeating key XOR

Ab important part:

```python
plaintext = b"HELLO"
key = b"KEY"

ciphertext = bytes(
    plaintext[i] ^ key[i % len(key)]
    for i in range(len(plaintext))
)

print(ciphertext.hex())
```

Output:

    030015070a

Is code mein naya kya hai?

Sabse important expression:

```python
key[i % len(key)]
```

% ka matlab modulo hai. Ye remainder deta hai.

Yahan key ki length 3 hai.


<img width="444" height="256" alt="image" src="https://github.com/user-attachments/assets/f85e2a2a-8f9e-47a9-ab53-be87c9b46314" />

Isi wajah se key repeat hoti hai.

# Repeating-Key XOR Weakness

### 1. Sabse pehle ek observation
Maan lo:

    Plaintext = HELLO
    Key       = KEYKE

Repeating key:

    Plaintext: H E L L O
    Key:       K E Y K E

Ab XOR encryption hoti hai:

    Ciphertext = Plaintext XOR Key

Ab ek interesting situation imagine karo:

Agar plaintext ke do different positions par same key byte use hua, toh kya hoga?

### 2. Same key byte ka effect

Maan lo:

    Position 1: Plaintext = A
    Position 2: Plaintext = B
    
    Key byte at both positions = K

Encryption:

    C1 = A XOR K
    C2 = B XOR K

Ab dono ciphertext bytes ka XOR karte hain:

    C1 XOR C2
    
    = (A XOR K) XOR (B XOR K)

XOR ki properties use karo:

- XOR ka order change kar sakte hain.
- Same value ka XOR do baar ho toh woh cancel ho jaati hai.
  
Isliye:

    = A XOR B XOR K XOR K
    
    = A XOR B XOR 0
    
    = A XOR B


<img width="872" height="174" alt="image" src="https://github.com/user-attachments/assets/746f954f-337e-483f-84ef-ebfa454f1bb0" />

### 3. Iska matlab kya hua?
   
Normally ciphertext dekhkar original plaintext directly nahi milta.

Lekin agar same key byte repeat hui, toh ciphertext ke do positions ko XOR karne par original plaintext ke corresponding positions ka XOR mil jaata hai.

**Dhyan rahe** : Isse directly original letters nahi milte. Lekin plaintext ke beech relationship leak ho jaata hai.

Isi wajah se repeating-key XOR mein key reuse weakness hai.

### 4. Ek numerical example
Maan lo:

    P1 = A = 41 (Hex)
    P2 = B = 42 (Hex)
    K  = K = 4B (Hex)

Encryption:

    C1 = 41 XOR 4B = 0A
    C2 = 42 XOR 4B = 09

Ab ciphertext bytes ka XOR:

    0A XOR 09 = 03

Aur original plaintext bytes ka XOR:

    41 XOR 42 = 03

Dono ka answer same!
