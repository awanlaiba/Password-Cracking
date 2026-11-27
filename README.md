# Password-Cracking

This repo documents two hands-on labs completed. Both labs focus on the same core skill — recovering the password of an encrypted PDF file — but use two different toolsets:

1. **Project Module 1** — Cracking a PDF password using **John the Ripper (JTR)** + **Johnny GUI**
2. **Project Module 2** — Cracking the same type of PDF password using **Networkwalks' own online Hash Calculator & Password Cracker** tools

> ⚠️ **Disclaimer:** This was a controlled, educational lab performed on a sample file (`My Locked PDF1.pdf`) with explicit permission to test it. Password cracking should only ever be performed on files/systems you own or are authorized to test.

---

## 📌 Background

When a file like a PDF, ZIP, or Office document is password-protected, the password itself isn't stored directly — instead a **hash** (a scrambled, one-way representation of the password) is stored inside the file. To recover the password, you:

1. Extract the hash from the encrypted file.
2. Run the hash through a cracking tool that tries candidate passwords (dictionary attack) until one matches.

This exercise demonstrates why **short/common passwords are cracked almost instantly**, reinforcing the importance of strong, unique passwords.

---

## 🧩 Task 1 — Password Cracking with John the Ripper (JTR + Johnny GUI)

**Goal:** Crack the password of `My Locked PDF1.pdf` using JTR's command-line tool (`john`) and its GUI front-end (`Johnny`) on Windows.

### Steps Performed
1. Downloaded **John the Ripper (jumbo build)** from the official Openwall site.
2. Downloaded and installed **Johnny**, the GUI wrapper for JTR.
3. Pointed Johnny to the `john.exe` executable under *Settings*.

   ![Johnny settings — pointing to the John the Ripper executable](https://github.com/awanlaiba/Password-Cracking/blob/main/JTR%20settings.png?raw=true)

4. Extracted a crackable hash from the encrypted PDF using the **Online Hash Crack — PDF Hash Extractor** tool (`pdf2john` under the hood), producing a hash starting with `$pdf$...`.

   ![PDF hash extracted in $pdf$... format using the online hash extractor](https://github.com/awanlaiba/Password-Cracking/blob/main/Online%20Hash%20for%20JTR.png?raw=true)

5. Saved the hash into a `hash1.txt` file and loaded it into Johnny via *Open password file*.
6. Clicked **Start new attack** and let JTR run its dictionary/wordlist attack.
7. JTR cracked the password successfully:

   ![Johnny GUI showing the cracked password "good-luck" at 100% progress](https://github.com/awanlaiba/Password-Cracking/blob/main/Password%20cracked%20with%20JTR.png?raw=true)

8. Opened the PDF in Adobe Reader using the recovered password and captured the flag.

   ![Recovered PDF opened successfully after entering the cracked password](https://github.com/awanlaiba/Password-Cracking/blob/main/PDF%20recovered%20with%20JTR.png?raw=true)

### Result
✅ Password cracked successfully using JTR/Johnny — file unlocked and flag captured.

---

## 🧩 Task 2 — Password Cracking with Networkwalks Online Tools

**Goal:** Crack the password of the same locked PDF using Networkwalks' **browser-based** tools — no software installation required.

### Steps Performed
1. Opened the **Networkwalks Hash Calculator** (`networkwalks.com/hash-calculator`) and uploaded the locked PDF under the **PDF** tab.
2. The tool parsed the file locally in-browser and extracted a `pdf2john`/hashcat-compatible hash (`$pdf$4*4*128*...`), along with metadata: **Revision R4, Version V4, 128-bit key**.

   ![Networkwalks Hash Calculator extracting the PDF hash locally in the browser](https://github.com/awanlaiba/Password-Cracking/blob/main/Networkwalks%20Hash%20Calculator.png?raw=true)

3. Copied the full hash and pasted it into the **Networkwalks Password Cracker** (`networkwalks.com/password-cracker`), which runs a dictionary attack (the same concept JTR uses) using a built-in 100-word list.

   ![Networkwalks Password Cracker running a dictionary attack against the extracted hash](https://github.com/awanlaiba/Password-Cracking/blob/main/Networkwalks%20Password%20Calculator.png?raw=true)

4. The tool worked through the candidate list and found a match:

   **Cracked password: `password1`**

5. Opened the PDF with the recovered password and captured the flag.

   ![PDF recovered and opened using the password cracked via Networkwalks tools](https://github.com/awanlaiba/Password-Cracking/blob/main/PDF%20recovered%20with%20networkwalks%20pwd%20cracker%20.png?raw=true)

### Result
✅ Password cracked successfully using Networkwalks' online Hash Calculator + Password Cracker — no local installation needed.

---

## 🔑 Key Takeaways

- **Hashing vs. Encryption:** Encryption is reversible with the right key; hashing is one-way, which is why cracking relies on guessing/matching rather than decrypting directly.
- **Dictionary attacks** are fast against weak/common passwords (`password1`, `good-luck`) but become impractical against long, random, mixed-character passwords.
- The **same underlying technique** (extract hash → dictionary attack) works whether you use a heavyweight offline tool like **John the Ripper** or a lightweight **browser-based tool** — the choice depends on convenience, platform, and scale of the attack.
- Real-world breach stats reinforce the stakes: billions of credentials are already circulating from past breaches, and reused/weak passwords are a major attack vector across industries (including several recent African telecom/financial sector breaches referenced in the lab material).

---

## 🛠️ Tools Used
- [John the Ripper (Jumbo)](https://www.openwall.com/john/)
- [Johnny GUI](https://openwall.info/wiki/john/johnny)
- [Online Hash Crack — PDF Hash Extractor](https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php)
- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
- Adobe Acrobat Reader DC

---
