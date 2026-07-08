# 🖼️ PNG Steganography Toolkit - PowerShell

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-PowerShell-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Image-PNG-success?style=for-the-badge" />
</p>

<p align="center">
  <b>PowerShell functions for hiding and extracting text inside PNG images using Least Significant Bit (LSB) steganography.</b>
</p>

---

## ⚠️ Disclaimer

> **For educational purposes only**

- ❌ Do not use this project to conceal malicious content or evade security controls.
- ✅ Use only for learning, research, or authorized testing.
- ⚖️ The author assumes no responsibility for misuse of this project.

---

# 📖 Overview

This project contains two PowerShell functions implementing **Least Significant Bit (LSB)** steganography.

- **Hide-Text** embeds a UTF-8 text message inside a PNG image.
- **Get-Text** extracts the hidden message from the modified image.

The implementation stores one bit of information in the least significant bit of the **blue channel** of each pixel.

---

## 🔄 Hide Message Flow

```text
Original PNG
      │
      ▼
UTF-8 Encode Message
      │
      ▼
Append NULL Terminator
      │
      ▼
Read Pixels
      │
      ▼
Modify Blue Channel LSB
      │
      ▼
Save New PNG
```

---

## 🔄 Extract Message Flow

```text
PNG Image
      │
      ▼
Read Pixels
      │
      ▼
Read Blue Channel LSB
      │
      ▼
Rebuild Bytes
      │
      ▼
NULL Terminator Found
      │
      ▼
Decode UTF-8 Text
```

---

# ⚡ Quick Start

## 1️⃣ Import the Functions

```powershell
. .\Hide-Text.ps1
. .\Get-Text.ps1
```

---

## 2️⃣ Hide a Message

```powershell
Hide-Text `
    -ImagePath ".\image.png" `
    -Message "Hello World" `
    -ImageOutput ".\hidden.png"
```

---

## 3️⃣ Extract the Message

```powershell
Get-Text -ImagePath ".\hidden.png"
```

---

# 📂 Project Structure

| File | Description |
|------|-------------|
| `Hide-Text.ps1` | Hide text inside a PNG image |
| `Get-Text.ps1` | Extract hidden text from a PNG image |
| `README.md` | Project documentation |

---

# 🔧 Implementation Details

## Hide-Text

The function performs the following steps:

1. Loads the PNG image.
2. Converts the message to UTF-8.
3. Appends a NULL terminator (`0x00`).
4. Iterates through every pixel.
5. Replaces the least significant bit (LSB) of the blue channel.
6. Saves the modified image as PNG.

---

## Get-Text

The extraction process:

1. Loads the PNG image.
2. Reads the least significant bit from each blue pixel.
3. Reconstructs each byte.
4. Stops when a NULL byte is found.
5. Returns the recovered UTF-8 string.

---

# 🛠 Technologies Used

| Component | Purpose |
|----------|---------|
| `System.Drawing.Bitmap` | Read and modify pixels |
| `System.Drawing.Image` | Load image |
| UTF-8 Encoding | Encode and decode text |
| LSB Steganography | Hide information inside pixels |

---

# 📋 Requirements

- 🪟 Windows
- ⚡ PowerShell 5.1 or newer
- 📚 .NET Framework / System.Drawing
- 🖼 PNG images

---

# ⚠️ Limitations

- ✅ PNG images only.
- ❌ JPEG/JPG images are not supported because lossy compression destroys hidden data.
- One bit of data is stored per pixel.
- Very large messages require larger images.

---

# 🎯 Example

Original message:

```text
Secret Message
```

Hide it:

```powershell
Hide-Text `
    -ImagePath ".\cat.png" `
    -Message "Secret Message" `
    -ImageOutput ".\cat_hidden.png"
```

Recover it:

```powershell
Get-Text ".\cat_hidden.png"
```

Output:

```text
Secret Message
```

---

# 🌟 Features

- Pure PowerShell implementation
- No external dependencies
- UTF-8 support
- PNG lossless format
- LSB steganography
- Easy to integrate into other scripts

---

# ✅ Compatibility

| Operating System | Status |
|-----------------|--------|
| Windows 10 | ✔️ Supported |
| Windows 11 | ✔️ Supported |
| Windows Server | ✔️ Supported |

---

<p align="center">
Made for educational purposes 📚
</p>