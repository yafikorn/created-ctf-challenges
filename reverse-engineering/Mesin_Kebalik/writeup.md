# Mesin Kebalik — Writeup

**Category:** Reverse Engineering  
**Difficulty:** Easy  
**Author:** @yafikorn

## Challenge Description
The challenge provides a binary file that seemingly asks for an "Admin Key". The main objective is to analyze the binary using reverse engineering techniques to find the hidden flag.

**Note:** The binary file (`chall.exe`) is available for download here: [Download Here](https://drive.google.com/drive/folders/1B5WE8TrqdCkh708J-vx8zibIgYb9fMJe?usp=sharing)

## Solution Steps

### 1. Import Binary to Ghidra
- Open Ghidra and create a new Non-Shared Project.
- Import `chall.exe` and click **Analyze** to start automatic analysis.
- Function: Ghidra will read the binary structure and display assembly along with decompiled code.

![Ghidra Analysis](./ghidra-analysis.png)

### 2. Navigate to the Main Function
- Open: `Symbol Tree -> Functions -> main`
- Function: `main` is the entry point of the program where the main logic runs.

![Main Function](./ghidra-main.png)

### 3. Assembly Analysis
Inside the `main` function, instructions like the following are found:

```assembly
MOV byte ptr [RBP + ...], 0x43
MOV byte ptr [RBP + ...], 0x53
MOV byte ptr [RBP + ...], 0x43
MOV byte ptr [RBP + ...], 0x7b
```

### 4. Extract and Combine Hex
From the analysis, the following `hex string` is obtained:
```
4353437b695f6861636b65645f7468655f62696e6172797d
```
(Extracted by taking the last 2 hex characters of each instruction, e.g., 0x43 becomes 43, and concatenating them).

### 5. Decode Hex to ASCII
Use the following command in your terminal:
```
echo "4353437b695f6861636b65645f7468655f62696e6172797d" | xxd -r -p
```
`xxd -r -p converts hex into plain text.`

![Terminal Output](./output.png)

## Flag
```text
CSC{i_hacked_the_binary}