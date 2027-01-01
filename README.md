# Is 2027 special?
A New Year mini project exploring interesting number-theoretic properties of 2027 using Python.

## Mathematical observations
### 1. It's prime
2027 has no positive divisors other than 1 and itself.
Since \(\sqrt{2027} \approx 45.02\), checking divisibility by primes up to 43 is sufficient to establish its primality.
The previous prime year was 2017.

### 2. It's a twin prime
2029 is also prime.
Twin primes are pairs of prime numbers that differ by exactly 2. Whether infinitely many twin primes exist remains an open problem in mathematics.

### 3. Its digit sum is prime
The sum of its digits is:
2 + 0 + 2 + 7 = 11
11 is also prime.

### 4. It's a sum of three squares
2027 can be expressed as:
2027 = 45² + 1² + 1²
Interestingly, it cannot be expressed as a sum of two integer squares.
Why?
Squares modulo 4 can only leave remainders 0 or 1. Therefore, the sum of two squares can only leave a remainder of 0, 1 or 2.
But:
2027 ≡ 3 (mod 4)
Hence, such a representation is impossible.

## Is it really special?
Each individual property occurs in other numbers too. The interesting part is finding all these properties together in the year we're living in.

## Run the project
**Requirements:** Python 3 and Matplotlib.
Install the dependency:
```bash
pip install matplotlib
```
Run the script:

```bash
python is_2027_special.py
```<img width="1080" height="1350" alt="2027" src="https://github.com/user-attachments/assets/ad273cc6-7232-4c4f-8b6a-91e350cc2cb5" />
<img width="1080" height="1350" alt="2027" src="https://github.com/user-attachments/assets/342610ca-4d4c-41ae-bc1f-ffec03f92a7d" />

The script verifies the mathematical properties and generates a visualization saved as `2027.png`.
```
<img width="1080" height="1350" alt="2027" src="https://github.com/user-attachments/assets/874cac3c-006d-4692-9328-838e0115a452" />
