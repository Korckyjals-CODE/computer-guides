# Encryption: Technical Worksheet

**Grade 11 · Worksheet · About 25 minutes**\
*Work with pen and paper. Use color pencils if you like. You do not need a computer or the internet.*

---

**Name:** _________________________\
**Grade/Section:** _________________________\
**Date:** _________________________

---

## How to use this worksheet

- Do the parts **in order** from top to bottom.
- Each part has a **time** so you know how long to spend.
- Read every instruction before you write. You can do this on your own.

---

## Part 1 – What you will learn (about 3 minutes)

**What you will learn:** **Encryption** transforms readable plaintext into ciphertext using an algorithm and a key; decryption with the suitable key recovers plaintext. A key is a value used by the encryption/decryption process.

**Do this:**

1. If the original message HELLO is shifted forward by three places into KHOOR, identify plaintext and ciphertext.

   _________________________

   _________________________

---

## Part 2 – Toy cipher (about 5 minutes)

For paper illustration only, use the toy alphabet shift: encode A→B, B→C ... Z→A; decode by shifting backward, so A→Z. Only 26 shifts are possible, so it is not secure encryption. Never use a toy cipher for real private data.

**Do this:**

1. Encode CAT and decode EPH with the toy shift of one. Explain why so few possible shifts make it weak.

   _________________________

   _________________________

   _________________________

---

## Part 3 – Key control (about 5 minutes)

With **symmetric encryption**, authorized parties use a shared secret key. In a simplified **public-key encryption** model, a verified public key encrypts data for its corresponding private-key holder; the private key must remain secret.

**Do this:**

1. Explain which key must stay secret in each model. Do not include a real key.

   _________________________

   _________________________

---

## Part 4 – Different protections (about 5 minutes)

Encryption protects confidentiality (preventing unauthorized reading) when keys and implementation are secure. Encryption alone does not guarantee integrity (detecting alterations), authentication (checking source/identity) or availability (access when needed). Use integrity checks and authenticated protection as appropriate.

**Do this:**

1. A ciphertext arrives but is corrupted or from an unknown sender. Name two protections beyond confidentiality and explain their purposes.

   _________________________

   _________________________

---

## Part 5 – Diagram protected communication (about 5 minutes)

A conceptual path is plaintext, encryption, ciphertext, decryption and recovered plaintext. The key is managed separately.

**Do this:**

1. Draw plaintext → encryption → ciphertext → decryption → plaintext. Mark the shared secret key used by authorized parties at both ends, and mark that it is not sent publicly. Do not invent or write real keys.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish plaintext and ciphertext.
- [ ] I can explain an encryption key.
- [ ] I can illustrate a toy cipher.
- [ ] I can distinguish symmetric and public-key concepts.
- [ ] I can explain why encryption alone is insufficient.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Encryption (Technical). Central topic: Encryption. Main technology area: Encryption and secure data concepts.*
