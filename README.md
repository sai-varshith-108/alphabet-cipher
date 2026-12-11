# The Alphabet Cipher

The Alphabet Cipher is a simple browser-based tool that implements the **Vigenère Cipher**, a classical encryption technique based on alphabetic substitution and modular arithmetic.

The project allows users to encode and decode messages using a keyword.

## Background

This project originated from a classroom activity involving the Vigenère cipher.

While exploring the mathematical logic behind the cipher, I developed a small HTML-based tool to automate the encoding and decoding process. The tool was subsequently used by my teacher to check coded messages created by students.

This project represents one of my early experiments in translating mathematical concepts into practical software.

## Features

- Encode messages using a keyword.
- Decode previously encoded messages.
- Preserve spaces and punctuation.
- Simple browser-based interface.
- No installation or external libraries required.

## Technologies Used

- HTML – Page structure
- CSS – Styling and layout
- JavaScript – Cipher logic and user interaction

## How to Run

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Select Code or Decode.
4. Enter a keyword and your message.
5. Click Submit to view the result.

## Example

Consider the following input:

| Parameter | Value |
|---|---|
| Operation | Encode |
| Keyword | KEY |
| Message | HELLO |

The keyword is repeated to match the message length:

```text
Message: H E L L O
Key:     K E Y K E
```

Each message letter is shifted according to its corresponding keyword letter.

The resulting ciphertext is:

```text
RIJVS
```

To decode the message, select **Decode**, enter `KEY` as the keyword and `RIJVS` as the message. The original message, `HELLO`, is recovered.

## About the Cipher

The Vigenère cipher uses a repeating keyword to determine the alphabetic shift applied to each letter.

Encryption:

`C = (P + K) mod 26`

Decryption:

`P = (C - K + 26) mod 26`

Where:
- P represents the plaintext letter value.
- K represents the keyword letter value.
- C represents the resulting ciphertext letter value.

## Note

This project is intended for educational purposes and demonstrates a classical cipher. It is not suitable for securing sensitive information.

---

*An early experiment in mathematics, logic and programming.*
*Originally Developed: October 18, 2024*
