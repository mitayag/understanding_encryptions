# 🔐 XOR Encryption Explained (Step-by-Step)

This lesson introduces **XOR (Exclusive OR)** and demonstrates how it can be used for simple encryption and decryption of text. Perfect for beginners learning **cryptography basics**.

---

## ✨ What is XOR?
- **XOR (Exclusive OR)** is a logical operation that compares two bits:
  - If the bits are **different** → result is `1`
  - If the bits are **the same** → result is `0`

### XOR Truth Table
| A | B | A XOR B |
|---|---|----------|
| 0 | 0 |    0     |
| 0 | 1 |    1     |
| 1 | 0 |    1     |
| 1 | 1 |    0     |

---

## 🔢 Example: Encrypting "YES" with key "123"

### Step 1: Convert characters to ASCII binary
| Char | ASCII Decimal | Binary (8-bit) |
|------|---------------|----------------|
| Y    | 89            | `01011001`     |
| E    | 69            | `01000101`     |
| S    | 83            | `01010011`     |

Key `"123"`:
| Key Char | ASCII Decimal | Binary (8-bit) |
|----------|---------------|----------------|
| 1        | 49            | `00110001`     |
| 2        | 50            | `00110010`     |
| 3        | 51            | `00110011`     |

---

### Step 2: XOR each plaintext letter with its key

Y (01011001)
⊕ '1' (00110001)
= 01101000 → 104 → 'h'

E (01000101)
⊕ '2' (00110010)
= 01110111 → 119 → 'w'

S (01010011)
⊕ '3' (00110011)
= 01100000 → 96 → '`' (backtick)


**Ciphertext = `hw`**\`  

> Note: Encrypted text often looks like random or unreadable symbols.

---

### Step 3: Decrypt with the same key
XOR again with the same key:

'h' ⊕ '1' = Y
'w' ⊕ '2' = E
'`' ⊕ '3' = S


Recovered Plaintext = **"YES"** ✅

---

## ⚡ Why XOR Works
XOR has a special reversible property:
(A XOR B) XOR B = A

This makes it perfect for **encryption** and **decryption**.

---

## 📘 Binary to Decimal Refresher
Binary digits represent powers of 2:

Binary: 01101000
Places: 128 64 32 16 8 4 2 1
Value: 0 64 32 0 8 0 0 0 = 104


---

## 🔐 Applications of XOR
- **One-Time Pad Encryption**  
- **Block ciphers (AES, PRESENT, DES)**  
- **Stream ciphers**  
- **Error detection (parity bits, checksums)**  

---

## ✅ Summary
- XOR compares bits → `1` if different, `0` if same.  
- Simple, fast, and reversible.  
- Used in real cryptography for mixing keys with data.  
- Even though this demo is simple, the same principle powers **modern ciphers**.

---











