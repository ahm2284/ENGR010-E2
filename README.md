# ENGR010-E2
# Engineering Assignment 2 – Cryptography (Caesar Cipher)

This project implements a Caesar Cipher encoder/decoder using Python. The program takes user input, applies a shift to each character using ASCII values, and returns the encoded or decoded text. It also verifies correctness by reversing the operation and includes several test cases.

## Project Structure

## Objective
Replicate the Caesar Cipher by:
- Gathering user input (text, shift amount, encode/decode)
- Converting characters using ASCII values
- Applying forward or backward shifts
- Returning encoded or decoded output
- Verifying correctness by reversing the operation

## Workflow Summary

### 1. User Input
- Text to encode/decode  
- Shift amount (integer)  
- Operation: `"encode"` or `"decode"`  
- Inputs converted to lowercase for consistency

### 2. Caesar Cipher Function
- Parameters: `text`, `shift`, `code`
- If decoding → shift becomes negative  
- Loops through each character:
  - Converts letter → number → shifted letter → new string
  - Preserves spaces
- Returns encoded/decoded string

### 3. Verification
- If user encoded text → decode it to show original  
- If user decoded text → encode it to show original  

### 4. Test Cases
Includes multiple examples demonstrating:
- Encoding with different shifts  
- Decoding back to original text  
- Correct wrap‑around behavior using modulo arithmetic  

## Key Findings
- Caesar Cipher works reliably using ASCII conversions and modular arithmetic.
- Encoding and decoding are symmetric operations.
- Lowercasing input ensures consistent behavior.
- Spaces are preserved without modification.

## Sources
- https://en.wikipedia.org/wiki/Caesar_cipher  
- https://www.geeksforgeeks.org/caesar-cipher-in-cryptography/
