# BHODT Hardware-Bound Cipher v7.0 🛡️

A military-grade, hardware-locked file and folder encryption tool built with Python and Tkinter. This tool ensures that encrypted files and folders can **only** be decrypted on the exact creator device using hardware fingerprints (HWID). If the encrypted data or key is moved to an unauthorized device, the decryption process will automatically fail and block access.

---

## ✨ Key Features

* **Folder & File Batch Processing:** Encrypt or decrypt entire directories or single files seamlessly with a single click.
* **Strict Hardware-Binding (HWID):** Files and decryption keys are securely bound to the host device's hardware signature (Motherboard UUID, CPU, MAC, etc.).
* **Auto Key Generation:** Automatically generates a secure hardware-locked key file (`bhodt_hardware_key.txt`) inside the destination folder during encryption.
* **Modern Cyber-Themed GUI:** Built with a custom Glassmorphism/Dark Matrix UI layout using Tkinter.
* **Cross-Format Support:** Supports standard file encryption as well as locking Python scripts into self-contained security wrappers.

---

## 🛠️ Requirements & Installation

Make sure you have **Python 3.x** installed on your system. 

1. Clone or download this repository.
2. Install the required dependencies (if any standard libraries are used, Python standard libraries are primarily utilized, but ensure Pillow is installed for logo rendering if needed):
   ```bash
   pip install pillow
