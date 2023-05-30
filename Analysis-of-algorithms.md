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
The Digital Signature Algorithm (DSA) is a public-key cryptosystem, based on the mathematical concept of modular exponentiation and the discrete logarithm problem (DLP). The problem is believed to be difficult, and it has been proved as such (and therefore secure) for more than 30 years.
The cryptographic strength is linked to the magnitude of p and q. The signer holds a value x (0<x<q-1) as private key, and its public key (y where 𝑦=𝑔𝑥 mod 𝑝) is distributed. In 2017, a sufficient size is deemed to be 2048 bits for p and 256 bits for q. The algorithm can only be used for authentication (digital signature) and cannot be used for confidentiality (encryption).
The values (p,q,g) are called domain parameters; they are not sensitive but must be shared by both parties (the signer and the verifier). Different signers can share the same domain parameters with no security concerns.
Their security relies on the discrete logarithm problem in a prime finite field (the original DSA) or in an elliptic curve field (ECDSA, faster and with smaller keys, to be used in new applications).


### ElGamal encryption system

### Elliptic-curve cryptography (ECC)

# Analysis
### Time complexity vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/7ca61874-a852-49fc-a632-3471f5ef2f11)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/e2499f19-2e99-4e48-8b5b-1e65cc9fc2fd)



### Memory usage vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/c00cf59f-f7ad-454a-bba7-265e41ec2a3b)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/90e5f7d3-371a-4871-a80d-4359d0cf8f7c)


### Time complexity (key generation)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/f1b1cea1-6c31-4d5e-98c8-771edc625299)

* Rabin and ElGamal: As we can see, the rate of key generation in Rabin Cryptosystem and ElGamal fluctuates slightly.

* RSA: RSA key generation time  increases proportionally with the increase of the key length.

### Memory usage  (key generation)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/61d79ea8-cbe6-4140-97f2-3402d8d7c0a2)

* Rabin Cryptosystem: The memory usage during RabinCryptosystem key generation is  low since it primarily involves generating prime numbers.

* RSA: RSA key generation requires more memory compared to RabinCryptosystem due to the need for larger prime numbers and additional calculations. The memory usage can increase with larger file sizes during key generation due to the increased computational requirements.

* ElGamal: Similar to RSA, ElGamal key generation involves generating large prime numbers and additional parameters. The memory usage during ElGamal key generation is generally higher compared to RabinCryptosystem, but lower than RSA. The memory usage does not have a significant correlation with the file size during key generation.

# Conclusions