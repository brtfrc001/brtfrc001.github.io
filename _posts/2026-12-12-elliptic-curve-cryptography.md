---
categories: Lab Cryptography
tags:
  - elliptic-curve
toc: true
mermaid: true
image: assets/images/elliptic-curve-crypto/preview.gif
---

This is a special post where "ECC Demo Cards" - made with Canva - explains my own implementation of Elliptic Curve Cryptography (ECC). It is true that there is no need to reinvent the wheel, but hey! don't hate on me just for being enthusiast about something. 

Also, I discuss the application of it in decryption script of a cipher text.

## ECC Demo Cards

<figure class="my-3">
  <a
    href="https://manatee-4kj84d.my.canva.site/"
    target="_blank"
    rel="noopener noreferrer"
    class="d-block border rounded p-3 text-decoration-none"
    style="color: inherit;"
  >
    <strong>Elliptic Curve Cryptography</strong><br>
    <span class="small text-muted">manatee-4kj84d.my.canva.site ↗</span>
    <img
      src="{{ '/assets/img/elliptic-curve-crypto/preview.gif' | relative_url }}"
      alt="Demo cards preview"
      loading="lazy"
      class="w-100 rounded mt-3 d-block"
      style="height: auto;"
    >
  </a>
  <figcaption class="text-center">See demo cards →</figcaption>
</figure>

## ECC Script

This is the complete code, of ECC implementation, again it is explained in detail with plots and diagrams in the cards via link above.

```python
def P_at_O(P):
    x, y = P
    s=s_double(x,y)
    x3,y3=point(s,x,x,y)
    n=2

    while(x3 != x):
        s=s_add(x,y,x3,y3)
        x3,y3=point(s, x,x3,y)
        n+=1
    
    return x3, y3


def equation(x): 
    ysq = (x**3 %p + x*a%p + b) %p # y^2
    assert pow(ysq, (p-1)/2, p) == 1  # Euler criterion to ensure that y^2 is quadratic residue modulo p
    return pow(ysq, (p+1)//4, p) % p # compute y using this since p is congruent to 3 mod 4 


def equation_satisfy(P):
    x, y = P
    #y=2nd root (x^3+ax+b)
    rh = (pow(x, 3)+ (x*a) + b) % p
    lh = y**2 % p
    return lh,rh
    

def s_double(x,y):
    return ((3 * x**2 + a) * pow(2 * y, -1, p)) % p


def s_add(x1,y1,x2,y2):
    return ( (y2-y1)* pow((x2-x1), -1, p) )% p


def point(s,x1,x2,y1):
    x3=(s**2-x1-x2) % p
    y3=(s*(x1-x3)-y1) % p
    return x3, y3



def point_add(P,Q):
    if P[0]==PO[0] and P[1] != PO[1] :
        return Q
    if Q[0]==PO[0] and Q[1] != PO[1] :
        return P
    if P[0]==Q[0] and P[1] == -1*Q[1] :  # P + (-P) = O
        return P_at_O(PO)
    
    xP, yP = P
    xQ, yQ = Q

    if xP==xQ and yP==yQ :
        s= s_double(xP, yP)
    else:
        s= s_add(xP, yP, xQ, yQ)
    return point(s, xP, xQ, yP)


def scalar_mul(n, P):
    Q = P
    R = P_at_O(PO)

    while(n > 0):
        if pow(n,1,2) == 1 :
            R = point_add(R, Q)
        Q = point_add(Q, Q)
        n //= 2

    return R


a=497
b=1768
p=9739
PO = [1804,5368] # G
xQa=4726  # prev:  P = [815,3190]  # Qa
n = 6534  # nb

def main():
    yQa = equation(xQa)
    P = [xQa, yQa]
    S = scalar_mul(n, P)  # the point of shared secret
    L, R = equation_satisfy(P)
    assert L == R
    shared_secret = S[0]  # x coordinate
    return shared_secret


if __name__ == '__main__':
    shared_secret = main()
    print(f'Shared secret as x coordinate: {shared_secret}')
```

## How it works in application?

In my public gist [DecryptEllipticCurve](https://gist.github.com/brtfrc001/ac433a571b5b046baea6e3aa0c47055a#file-my_ec_calculation-py-) I shared two scripts, one is demonstrated above, the other is a decryption script of cipher text that was encrypted using AES, however the key is the value which you're supposed to arrive to, by calculating elliptic curve point addition, with a starting point P, then you find the new point Q and use its x-coordinate as the key, you see this is a shared key, but only the two parties that have 'n' - the secret value - can calculate it.

That is mainly what is meant by: Elliptic Curve Diffie-Hellman. 

Below, you can view the decryption script:

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
import hashlib
import my_EC_calculation as EC_shared_secret


def is_pkcs7_padded(message):
    padding = message[-message[-1]:]
    return all(padding[i] == len(padding) for i in range(0, len(padding)))


def decrypt_flag(shared_secret: int, iv: str, ciphertext: str):
    # Derive AES key from shared secret
    sha1 = hashlib.sha1()
    sha1.update(str(shared_secret).encode('ascii'))
    key = sha1.digest()[:16]
    # Decrypt flag
    ciphertext = bytes.fromhex(ciphertext)
    iv = bytes.fromhex(iv)
    cipher = AES.new(key, AES.MODE_CBC, iv)
    plaintext = cipher.decrypt(ciphertext)

    if is_pkcs7_padded(plaintext):
        return unpad(plaintext, 16).decode('ascii')
    else:
        return plaintext.decode('ascii')


shared_secret = EC_shared_secret.main()

iv = input("iv?")
ciphertext = input("ciphertext?")

if iv != "" and ciphertext != "":
    print(decrypt_flag(shared_secret, iv, ciphertext))
```

Note: the 'flag' is the cipher .
