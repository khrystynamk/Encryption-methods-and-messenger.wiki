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
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/f1b1cea1-6c31-4d5e-98c8-771edc625299)

As we can see, the rate of key generation in Rabin Cryptosystem and ElGamal fluctuates slightly, while in RSA the generation time increases proportionally with the increase of the key length.

### Memory usage vs file size (key generation)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/61d79ea8-cbe6-4140-97f2-3402d8d7c0a2)

* Rabin Cryptosystem: The memory usage during RabinCryptosystem key generation is  low since it primarily involves generating prime numbers.

* RSA: RSA key generation requires more memory compared to RabinCryptosystem due to the need for larger prime numbers and additional calculations. The memory usage can increase with larger file sizes during key generation due to the increased computational requirements.

# Conclusions