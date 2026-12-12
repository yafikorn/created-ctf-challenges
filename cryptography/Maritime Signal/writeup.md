# Submarine Signal — Writeup

**Category:** Cryptography  
**Difficulty:** Easy  
**Author:** @yafikorn

## Challenge Description
A submarine was detected transmitting a visual signal through its periscope before diving back into the deep sea. Due to bad weather, the radio was down, forcing them to use a sequence of maritime signal flags. Our sonar operator managed to capture a screenshot of the signal. Can you help us decode this secret message?

*(The image of the flag can be seen in the `Flags.png` file in this folder)*

## Analysis
The provided image contains a sequence of flags. Based on visual observation, these are **International Maritime Signal Flags**. Each flag represents a letter of the alphabet or a number.

## Solution Steps
1. **Identification:** Participants search for a "Maritime Signal Flags" reference chart online (e.g., via Google or dcode.fr).
2. **Decoding:** Translate each flag from left to right.
   - The first three flags form: `C`, `S`, `C`.
   - The next symbol is a curly brace: `{`.
   - Continue decoding until the end of the message.
3. **Result:** 
   `C-S-C-{-S-!-g-n-4-L-_F-L-4-g-s-_D-3-C-0-D-3-D-}`

## Flag
```text
CSC{S!gn4L_FL4gs_D3C0D3D}