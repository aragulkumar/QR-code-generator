# QR Code Generator (Node.js CLI)

A simple command-line QR Code Generator built using Node.js.  
This project takes a URL as user input, generates a QR code image, and saves both the QR code and the entered URL locally.

This project was built as part of my Node.js learning journey, focusing on understanding npm packages and core Node.js modules.

---

## Features

- Takes user input via the terminal  
- Generates a QR code image from a URL  
- Saves the QR code as a `.png` file  
- Stores the entered URL in a `.txt` file  
- Uses both third-party npm packages and native Node.js modules  

---

## Tech Stack

- Node.js  
- inquirer – interactive CLI input  
- qr-image – QR code generation  
- fs – native Node.js File System module  

---

## Project Structure

QR-code-generator/
│
├── index.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md


---

## Installation & Usage

### 1. Clone the repository

```bash
git clone https://github.com/aragulkumar/QR-code-generator.git

cd QR-code-generator

2. Install dependencies
npm install

3. Run the application
node index.js

4. Follow the prompt
Enter a URL in the terminal
```
- A QR code image (qr-2.png) will be generated
- The entered URL will be saved in URL.txt

# Example Output
- qr-2.png – QR code generated from the entered URL
- URL.txt – Stores the user-entered URL


Author
Ragul Kumar A
Learning Node.js by building practical projects
