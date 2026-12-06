# Lab-Exercise---9---RSA-Algorithm

AIM

To implement RSA Encryption Algorithm in Cryptography using Python.


# ALGORITHM

1.Select two prime numbers p and q.

2.Calculate n = p × q.

3.Calculate Euler's Totient: φ(n) = (p-1) × (q-1).

4.Choose a public key e which is coprime with φ(n).

5.Calculate the private key d using modular inverse.

6.Read the plaintext message.

7.Encrypt the message using c = m^e mod n.

8.Decrypt the ciphertext using m = c^d mod n.

9.Display the encrypted and decrypted messages.

# PROGRAM

~~~
p = 3
q = 11
n = p * q
phi = (p - 1) * (q - 1)
e = 3
d = 7
print("Public Key:", (e, n))
print("Private Key:", (d, n))
message = int(input("Enter message (number): "))
cipher = pow(message, e, n)
print("Encrypted Message:", cipher)
decrypted = pow(cipher, d, n)
print("Decrypted Message:", decrypted)
~~~

# OUTPUT

<img width="826" height="430" alt="Screenshot 2026-12-04 183334" src="https://github.com/user-attachments/assets/ac7708d0-281f-4dfc-8a80-607c9cb35e7c" />


# RESULT

Thus, the RSA Encryption Algorithm was implemented and executed successfully.
