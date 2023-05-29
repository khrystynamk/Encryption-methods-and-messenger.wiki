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
### Memory usage vs file size (encrypt and decrypt)
### Time complexity vs file size (key generation)
### Memory usage vs file size (key generation)
### Comparison with built-in algorithms
# Conclusions