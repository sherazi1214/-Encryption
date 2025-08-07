# Encryption

## What is Encryption?
### Definition (English):
Encryption is the process of converting plain readable data (plaintext) into unreadable form (ciphertext) to protect it from unauthorized access.

### Urdu Explanation:
Encryption ek process hai jisme data ko aise badal diya jata hai ke koi bhi usay asani se na padh sake. Sirf jiske paas correct key ho, wo usay decrypt kar ke samajh sakta hai.

## Encryption Process

## Step -------------------------------	Description

1. Plaintext ------------------------------	Original readable message (اصل پیغام)
2. 
3. Encryption Algorithm -----------------------------	Mathematical formula to convert data
4. 
5. Key -------------------------------------	Secret value used in encryption
6. 
7. Ciphertext ---------------------------	Encrypted unreadable message (خفیہ اور ناقابلِ فہم ڈیٹا)

➡️ Only with the correct key and decryption, ciphertext becomes plaintext again.

## Symmetric Encryption 
### Definition:
**English:**
Symmetric encryption uses the same key for both encryption and decryption.

 **Urdu:**
Symmetric Encryption mein ek hi key se data encrypt bhi hota hai aur decrypt bhi. Dono parties ke paas same key honi chahiye.

## Symmetric Encryption Process

1️⃣	Sender encrypts message using shared key

2️⃣	Encrypted message (ciphertext) is sent

3️⃣	Receiver uses the same key to decrypt

🔐 Urdu Example:
Agar Ali aur Ahmed ke paas same key ho, to Ali message encrypt karta hai, Ahmed usi key se decrypt karta hai.

## Symmetric Algorithms

### Algorithm----------------------------------	Description

AES (Advanced Encryption Standard)--------------	Fast and strong (128/192/256-bit)

DES (Data Encryption Standard)	-------------- Old, not secure now

3DES (Triple DES) ------------------------	Improvement over DES

RC4/RC5 ----------------------------------	Stream and block ciphers

🗣️ Urdu:
Aaj kal zyada use hone wala symmetric algorithm hai AES, jo fast aur secure hai.

## Asymmetric Encryption 
### Definition:
**English:**
Asymmetric encryption uses two keys — a public key to encrypt and a private key to decrypt.

 **Urdu:**
Asymmetric Encryption mein do alag keys hoti hain:

Public key – data ko encrypt karne ke liye

Private key – data ko decrypt karne ke liye

Sirf jis ke paas private key ho, wo message ko samajh sakta hai.

## Asymmetric Encryption Process

1️⃣	Sender gets recipient’s public key

2️⃣	Encrypts message using public key

3️⃣	Only recipient can decrypt using their private key

🗣️ Urdu Example:
Ali Ahmed ko message bhejna chahta hai. Ali, Ahmed ki public key se message encrypt karta hai. Ahmed apni private key se message decrypt karta hai.

## Asymmetric Algorithms 

### Algorithm------------------------------	Description

RSA ----------------------------	Most common asymmetric algorithm

ECC (Elliptic Curve Cryptography) -----------	Smaller key size, strong security

DSA (Digital Signature Algorithm) -----------------	Used for verifying signatures

Diffie-Hellman ---------------------------	Secure key exchange (not encryption directly)

## Difference Between Symmetric and Asymmetric Encryption
### Feature	---------------------------- Symmetric ------------------------------------	Asymmetric

Keys Used ---------------------------	One key (same for encrypt/decrypt)------------	Two keys (public & private)

Speed -----------------------------------	Fast------------------------------------	Slow

Security-------------------------	Less secure for sharing keys --------------------	More secure for communication

Use Case --------------------	Data encryption (e.g., files, databases)-------------------	Secure communication (emails, SSL)

##  Summary Table
#### Topic ------------------------------------------------	Description

Encryption ------------------------	Data ko unreadable banana

Encryption-------------------------- Process	Plaintext → Ciphertext (via key & algorithm)

Symmetric Encryption------------------	One key used for both operations

Symmetric Algorithms------------------	AES, DES, 3DES

Asymmetric Encryption------------------	Public key (encrypt), Private key (decrypt)

Asymmetric Algorithms----------------	RSA, ECC, DSA
