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
