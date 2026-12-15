# Key Distribution problem 

Symmetric encryption mein Alice aur Bob dono ko same secret key chahiye.

Lekin ab ek problem dekho.

Suppose:
1. Alice ke paas secret key K hai.
2. Alice Bob ko ye key internet par bhejti hai.
3. Beech mein attacker ne key intercept kar li.
4. Ab attacker ke paas bhi secret key hai.

<img width="854" height="343" alt="image" src="https://github.com/user-attachments/assets/72fee413-2781-4557-ab36-640a14f3cbd2" />

Ab attacker bhi encrypted messages decrypt kar sakta hai!

Isliye secret key ko securely share karna ek major challenge hai.

Is problem ko Key Distribution Problem kehte hain.

Then how to solve this problem

# Diffie-Hellman Key Exchange

Secret key ko directly share karna aur dono ka ek common secret generate kar pana — ye dono alag cheezein hain.

Ek interesting mathematical technique hai jisme:
- Alice apni taraf kuch mathematical calculations karti hai.
- Bob apni taraf kuch mathematical calculations karta hai.
- Dono ek doosre ke saath kuch information exchange karte hain.
- Aur surprisingly, dono ke paas end mein ek hi secret value aa jaati hai.
- Lekin beech mein sun raha attacker us secret ko easily calculate nahi kar pata.

<img width="851" height="438" alt="image" src="https://github.com/user-attachments/assets/57c7d247-49fd-4dc3-8170-6589795ba5db" />

Ye cryptography ki ek bahut important mathematical achievement hai.


[Open the interactive quiz](https://mindhacker5960.github.io/Cryptography/Encoding-vs-Encryption-quiz/)

