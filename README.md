# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>

int main()
{
    int p = 3, q = 11;
    int n = p * q;
    int phi = (p - 1) * (q - 1);
    int e = 3, d = 7;
    int m = 4, c, r = 1, i;

    // Encryption
    for(i = 0; i < e; i++)
        r = (r * m) % n;

    c = r;
    printf("Encrypted message: %d\n", c);

    // Decryption
    r = 1;
    for(i = 0; i < d; i++)
        r = (r * c) % n;

    printf("Decrypted message: %d\n", r);

    return 0;
}
````
## Output:
<img width="243" height="109" alt="image" src="https://github.com/user-attachments/assets/1ff9204a-7151-4d45-9a7f-47aa4331937b" />



## Result:
  The program is executed successfully

