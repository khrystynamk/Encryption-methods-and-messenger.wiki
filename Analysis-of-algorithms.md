# Algorithms
### RSA (Rivest–Shamir–Adleman)



###  Rabin cryptosystem
The Rabin cryptosystem is an asymmetric encryption algorithm based on the computational difficulty of factoring large composite numbers into their prime factors. The algorithm returns four values, one of which is true. Because of this, the algorithm needs additional manipulations to determine the true value.

**Key Generation:**

* Private two keys: p, q (p, q are large mutually prime numbers, p ≠ q)
* Public key: N = p + q

**Encryption:**

formula: c = m^2 mod n, where  m - message

**Decryption:**

* Euclid's algorithm
* Chinese Remainder Theorem to compute four possible square roots
* Determination of the true root

### Digital Signature Algorithm (DSA)

### ElGamal encryption system

### Elliptic-curve cryptography (ECC)

# Analysis
### Time complexity vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/433b0f56-64b9-440e-b863-f67905c126a4)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/896b22a6-7609-4a18-9ce4-59ba5788bac0)

### Memory usage vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/707cc5b7-b202-484e-a6ca-c0dd101aefd9)

![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/cb626fdd-01e6-40cb-af33-8ee4681bc0fb)

### Time complexity vs file size (key generation)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/f1b1cea1-6c31-4d5e-98c8-771edc625299)

### Memory usage vs file size (key generation)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/61d79ea8-cbe6-4140-97f2-3402d8d7c0a2)

### Comparison with built-in algorithms
# Conclusions