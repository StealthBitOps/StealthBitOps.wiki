---

#### 🧭 Objectives
* Master foundational vocabulary and key terms used throughout the field of cryptography.
* Understand why secure communication is essential to protect data from disclosure or modification by adversaries.
* Identify core security properties: confidentiality, integrity, and authenticity.
* Learn the mechanics of the Caesar cipher and modern symmetric and asymmetric encryption models.
* Apply fundamental mathematical operations, specifically XOR and modulo arithmetic, to cryptographic techniques.

#### 🧠 Skills Explored
* **Data Transformation**: Converting plaintext into unreadable ciphertext and back again using ciphers and keys.
* **Algorithmic Analysis**: Comparing symmetric encryption (_fast, bulk encryption_) with asymmetric encryption (_public/private key pairs_).
* **Security Evaluation**: Recognising insecure historical methods and deprecated standards like DES and 3DES.
* **Mathematical Computation**: Performing bitwise XOR operations and calculating remainders using modulo arithmetic.
* **Compliance Awareness**: Understanding regulatory requirements such as PCI DSS for payment data and GDPR or the UK DPA for medical data.

#### 🛠️ Tools Overview
* **Cryptii**: An interactive web tool used to experiment with Caesar cipher shifts.
* **Python / WolframAlpha**: Computational resources recommended for calculating large integers in modulo arithmetic.
* **Linux Command Line**: Basic skills required to engage with this introductory cryptography series.
* **Standard Algorithms**: Practical application of modern protocols like AES (_128/192/256-bit keys_) and RSA.

#### 🔄 Steps to Remember (_Crypto Concepts_)
1. **Encryption Cycle**: Plaintext is processed by a cipher and key to produce ciphertext; the correct key reverses this via decryption.
2. **Cipher Transparency**: Assume the algorithm (_cipher_) is public knowledge, but the key must remain a secret.
3. **Symmetric vs Asymmetric**: Use symmetric for speed and efficiency (_same key_) and asymmetric for secure key exchange (_key pairs_).
4. **Bitwise Logic**: In XOR encryption, ciphertext ($C$) equals plaintext ($P$) $\oplus$ key ($K$), expressed as $C = P \oplus K$.
5. **Modulo Range**: The operation $a \pmod n$ always produces a value in the range $0$ to $n-1$.

---

### ✅ Summary
Cryptography is a vital, often invisible component of modern security that enables secure communication across digital networks. By ensuring confidentiality, integrity, and authenticity, it protects everything from online banking sessions to sensitive medical records and payment card data.

This foundational module introduces the transition from simple historical ciphers to the complex mathematical operations that define modern encryption standards like AES and ECC.

---
> ← [Back to Home](Home) | [Next → TryHackMe Labs: Breaking RSA](Breaking-RSA) 