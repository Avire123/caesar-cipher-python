# Caesar Cipher 🔐

A simple Python implementation of the Caesar Cipher encryption and decryption algorithm.

## Features

- Encrypt text
- Decrypt text
- Supports uppercase and lowercase letters
- Custom shift values
- Command-line usage

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/caesar-cipher.git
cd caesar-cipher
```

## Usage

```python
from caesar_cipher import encrypt, decrypt

text = "Hello World"

encrypted = encrypt(text, 3)
print(encrypted)

decrypted = decrypt(encrypted, 3)
print(decrypted)
```

## Example

Input:

```text
Hello
```

Encrypted:

```text
Khoor
```

Decrypted:

```text
Hello
```

## Algorithm

The Caesar Cipher shifts each letter by a fixed number of positions in the alphabet.

Example with shift = 3:

```
A → D
B → E
C → F
```

## License

MIT License.
