# Algorithms
### RSA (Rivest–Shamir–Adleman)

RSA algorithm is an asymmetric cryptography algorithm. Asymmetric actually means that it works on two different keys i.e. Public Key and Private Key. As the name describes that the Public Key is given to everyone and the Private key is kept private.

**Algorithm:**
**Public key:**
Select two prime numbers. Suppose P = 53 and Q = 59.
Now First part of the Public key: n = P*Q = 3127.
 We also need a small exponent say e : 
But e Must be an integer and not be a factor of Φ(n). 
1 < e < Φ(n)
Our Public Key is made of n and e.
**Private key:**
We need to calculate Φ(n) :
Such that Φ(n) = (P-1)(Q-1) so,  Φ(n) = 3016
Now calculate Private Key, d : 
d = (k*Φ(n) + 1) / e for some integer k.
For k = 2, the value of d is 2011.

Now we are ready with our – Public Key ( n = 3127 and e = 3) and Private Key(d = 2011)

**Pros of RSA:**
1. Security: RSA provides a high level of security due to the mathematical properties of factoring large prime numbers. The encryption and decryption keys are mathematically related but computationally difficult to derive one from the other.
2. Public-Key Cryptography: RSA uses a public-key system, where the encryption key is made public, allowing anyone to encrypt data. The corresponding decryption key is kept private by the recipient. This enables secure communication over insecure channels without the need for a shared secret key.
3. Digital Signatures: RSA can be used to generate digital signatures, which are used for authentication and integrity verification of messages. Digital signatures provide a way to verify the authenticity of the sender and ensure that the message has not been tampered with during transmission.
4. Wide Adoption: RSA has been widely adopted and implemented in various cryptographic systems, making it interoperable across different platforms and technologies. It is supported by numerous software libraries and cryptographic standards.

**Cons of RSA:**
1. Computational Intensity: RSA encryption and decryption operations involve large prime number calculations, which can be computationally intensive and slow for very large numbers. This can impact performance in resource-constrained environments or when processing a large volume of data.
2. Key Length: The security of RSA relies on the difficulty of factoring large prime numbers. As computing power increases over time, longer key lengths are required to maintain the same level of security. Longer key lengths result in the larger ciphertext and slower operations.
3. Key Management: RSA requires careful management of keys. The private key must be kept secret to maintain security, while the public key can be freely distributed. Key distribution and key storage can be challenging in certain scenarios, especially when dealing with a large number of users or devices.
4. Vulnerability to Quantum Computing: RSA is vulnerable to attacks by quantum computers capable of efficiently factoring large numbers. As quantum computing technology advances, it poses a potential threat to RSA's security. Post-quantum cryptography algorithms are being developed as a potential replacement.

**RSA (Rivest-Shamir-Adleman)** is a popular public-key encryption algorithm widely used in modern cryptography. It is based on the mathematical difficulty of factoring large prime numbers. The algorithm offers several advantages, including high security, public-key cryptography, and support for digital signatures. RSA enables secure communication over insecure channels without the need for a shared secret key and allows for authentication and integrity verification of messages through digital signatures. However, RSA does have some drawbacks, such as its computational intensity, key length requirements, key management challenges, and vulnerability to quantum computing attacks. Despite these limitations, RSA remains widely adopted and implemented in various cryptographic systems, ensuring interoperability and compatibility across different platforms and technologies. It's important to consider RSA's pros and cons, as well as alternative encryption algorithms when choosing the most suitable cryptographic solution for specific requirements and contexts.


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
The Digital Signature Algorithm (DSA) is a public-key cryptosystem, based on the mathematical concept of modular exponentiation and the discrete logarithm problem (DLP). The problem is believed to be difficult, and it has been proved as such (and therefore secure) for more than 30 years. The algorithm can only be used for authentication (digital signature) and cannot be used for confidentiality (encryption). Different signers can share the same domain parameters with no security concerns. Their security relies on the discrete logarithm problem in a prime finite field (the original DSA) or in an elliptic curve field (ECDSA, faster and with smaller keys, to be used in new applications).

**Key generation steps:**
The signer holds a value x (0<x<q-1) as private key, and its public key (y where 𝑦=𝑔𝑥 mod 𝑝) is distributed. The values (p,q,g) are called domain parameters; they are not sensitive but must be shared by both parties (the signer and the verifier).
 - Choose a L-bit prime p, such that it satisfies the rules (512 <= L <= 1024, 64 divides L, p-1 has a 160-bit prime factor, eg. q.)
 - Choose g =  t^((p-1) // q) mod(p)
 - A random number chosen from (2, q - 1) is a **private key**
 - Computed g^signing_key mod(p) is **public_key**

**Signing process:**
The input to this algorithm is a message and encoded tuple, which represents a signature.
- Choose a random element r in (1, p-1)
- Compute C1 = ( g^r mod p) mod q
- Compute C2 = (int(SHA1(F)) + aC1)r^-1 mod(q)
- If C1=0 or C2=0, a new random value of r should be chosen and C1, C2 to be recomputed.
- Output (C1, C2) as signature on the file F.

**Verification process:**
The input to this algorithm is a message, encoded tuple of C1 and C2, which represents a signature.
- Compute t1 = int(SHA256(message))C2^-1 mod(q)
- Compute t2 = (C2^-1 * C1) mod(q)
- By comparing (g^t1 * h^t2 mod(p)) mod(q)  and  C1, determine whether it is a valid signature or not

**DSA benefits:**
- Message authentication
- Integrity verification
- Non-repudiation (the assurance that someone cannot deny the validity of something)

### ElGamal encryption system

The ElGamal algorithm is an alternative to RSA for public key encryption, based on the complexity of computing discrete logarithms, namely: it is based on the Diffie-Hellman principle. It uses the mathematical properties of primes and primitive roots to ensure data privacy and message integrity. The cryptosystem includes an encryption algorithm and a digital signature algorithm.

ELGamal algorithm description for example with Alice and Bob users:

Parameter generation:

A large number p is randomly chosen to serve as a module.

An integer a for Alice and b for Bob is randomly chosen, such that 1 < = a, b < = p-2 and a, b are mutually positive with p-1.

Public keys are calculated:

For Alice: A = g^a mod p, where g is a primitive root modulo p.

For Bob: B = g^b mod p.

Encryption:
* key is a random number that is mutually simple with the module. The key for each message is regenerated.
* public_key - the public key of the interlocutor

* Compute key for encryption - public_key ^ key mod p
* open_key - g^key mod p, a public key that is transmitted along with the message to the interlocutor.

Decoding:
* back_key = open_key^secret_key mod p

Message decrypted.

### Elliptic-curve cryptography (ECC)
Elliptic curve cryptography (ECC) is a method based on elliptic curves to determine a public key used for encryption, key exchange, digital signatures, and more. 

The security of elliptic curve cryptography is based on the complexity of solving the discrete logarithm (DLP) problem. Given a point P on an elliptic curve and another point Q, finding an integer k such that kP = Q is computationally impracticable. This is the basis for key exchange and digital signatures. 

ECC offers the advantage of smaller key sizes compared to alternatives like RSA, reducing resource requirements. Common curves include secp256r1, secp384r1, and secp521r1. Elliptic curve is described by such equation y^2 = x^3 + ax + b.The coordinates here are to be chosen from a fixed finite field of characteristic not equal to 2 or 3, or the curve equation will be somewhat more complicated.

The speed and efficiency of ECC depend on factors like curve selection, implementation optimizations, and underlying hardware.

**How does encryption work?**

We have our users Alice and Bob, each of them generates a pair of private and public keys. 

The next stage is the generation of a shared secret. To do this, Alice needs to get Bob's public key and multiply it with her private key. This process follows the Diffie-Hellman protocol, which allows two participants with no prior knowledge of each other to obtain a shared secret key using an insecure communication channel. 

Alice then generates an encryption key and an impersonation key (to generate authentication data) using the shared secret. It encodes messages using a symmetric encryption algorithm, in our case AES (Advanced Encrypting Standard). This algorithm has 4 main operations: byte swapping, row shifting, column shuffling, and adding a round key. Alice then creates a tag and sends the tag, public key, and encrypted message to Bob. 

It repeats the algorithm and compares the tags. If they match, he can decode the message, otherwise the excavation will not take place.


**Advantages:**

* Strong Security: ECC provides robust security with smaller key sizes, making it computationally efficient and suitable for resource-constrained devices.

* Efficiency: ECC requires fewer computational resources for key operations, resulting in faster computations and reduced storage requirements.

* Bandwidth and Storage Efficiency: ECC's smaller key sizes reduce bandwidth and storage requirements for transmitting and managing cryptographic data.

* Scalability: ECC is scalable, allowing for a wide range of key sizes and curves to meet varying security requirements.

* Future-Proofing: ECC offers potential resistance to attacks from quantum computers, making it a candidate for post-quantum cryptography.

**Considerations:**

* Complexity: ECC implementation and parameter selection require specialized knowledge and expertise to avoid vulnerabilities.

* Limited Standardization: Careful selection of standardized curves is essential for interoperability and security.

* Implementation Vulnerabilities: ECC implementations may be susceptible to side-channel attacks or implementation-specific flaws.

* Key Distribution: Secure key distribution mechanisms must be established to ensure the confidentiality of keys.

* Adoption and Interoperability: ECC adoption has been slower compared to other algorithms, and interoperability challenges may arise when integrating systems using different cryptographic algorithms.

# Analysis
### Time complexity vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/cf0bab7b-02fc-4b00-845e-34386ee5f4bb)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/311c6a0d-b1ab-458f-9800-2d78ffb83d69)


* Rabin: The encryption time increases slightly with the file size, but the decryption time increases significantly

* RSA: Сompared to all algorithms, RSA encryption works the slowest, but decryption is faster, about the same as in ElGamal and ECC.


* ElGamal: The encryption and decryption time is proportionally insignificant with the size of the file.

* ECC: The fastest algorithm.

### Memory usage vs file size (encrypt and decrypt)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/c6a21f83-b9cc-486d-aa25-f7ec62f21d8b)
![image](https://github.com/khrystynamk/Encryption-methods-and-messenger/assets/116711583/c3d673aa-4eb0-439a-a6d5-000e17307779)


* Rabin: RabinCryptosystem: RabinCryptosystem typically has low memory usage since it involves modular arithmetic operations and does not require large storage for encryption and decryption keys. The memory usage is generally not significantly affected by the file size.

* RSA: RSA generally requires more memory compared to RabinCryptosystem due to the need for larger key sizes. The memory usage also increase with larger files since they require more operations during encryption and decryption.

* ECC: ECC is known for its compactness, resulting in lower memory usage compared to RSA. ECC utilizes smaller key sizes, which contributes to reduced memory requirements. The memory usage does not scale significantly with the file size.

* ElGamal: Uses a lot of memory for encoding, but similar to ESS works for decryption.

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
**Rabin Cryptosystem**

+The advantage of the algorithm is the simple generation of the key and the difficulty of decoding,  that could be proven to be as hard as factoring.

-The algorithm returns four roots, one of which is true, which requires additional algorithms to determine the true root.

In general, this algorithm is used more for educational purposes and research than in practice. For this, there are more effective algorithms for practical use.

**ECC**

+ECC offers the advantage of smaller key sizes compared to other public key algorithms like RSA, resulting in faster computations, reduced storage requirements, and improved efficiency, especially for resource-constrained devices.

+ECC can provide the same level of security as RSA with significantly smaller key sizes.

+Also, ECC is considered more resistant to attacks from quantum computers compared to traditional algorithms like RSA.

-But all of this requires some complex mathematical calculations and specialized knowledge.


**ELGamal**

+Security depends on the complexity of decomposing large integers.

+The security of the ElGamal algorithm depends on the complexity of calculating large simple modules.

+In the El-Gamal encryption process, a new random k is chosen for each message, which is used to calculate the encrypted values, so the resulting ciphertext will be different. This randomness of the choice of k makes El-Gamal's scheme more resistant to cryptanalytic attacks, particularly attacks based on statistical analyzes or the use of repeated encryptions with the same key.

-The disadvantage of ElGamal is that the encrypted text is twice as large as the plaintext.
-Key Management: ElGamal Encryption requires the management of large keys, which can be difficult to distribute and store securely.

**DSA**
uses mathematical functions and calculations to create a digital signature consisting of two 160-bit numbers, which are created by using message digest and private key. The verification is done by using the public key.

DSA benefits:
- Message authentication
- Integrity verification
- Non-repudiation (the assurance that someone cannot deny the validity of something)
