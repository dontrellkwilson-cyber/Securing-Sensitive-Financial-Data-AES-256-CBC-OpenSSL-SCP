# Securing Sensitive Financial Data with AES-256-CBC

<p align="center">
  <strong>Symmetric Encryption, Out-of-Band Key Exchange via SCP, NTFS Access Controls, and OpenSSL</strong>
</p>

---

## Objective

The objective of this lab was to implement a secure file-sharing workflow using **symmetric encryption (AES-256-CBC)**, **out-of-band key exchange (SCP/SSH)**, and **Windows NTFS file permissions (`icacls`)**.

The workflow included generating a cryptographically random 256-bit encryption key, transferring it securely outside of email, configuring read-only access controls, encrypting a confidential financial spreadsheet, transmitting the ciphertext via email, and decrypting and verifying the recovered workbook.

## Skills Demonstrated

- Symmetric cryptography (AES-256-CBC with `-pbkdf2`)
- Cryptographically random key generation with OpenSSL (`rand`)
- Out-of-band key transfer using SSH and SCP
- Windows NTFS access control configuration using `icacls`
- Separation of key-exchange and data-transmission channels
- Verification of decrypted spreadsheet files

## Lab Environment

| Component | Details |
|---|---|
| Sender Workstation | `ZYWIN01` (Pasha Linpa — `pasha@abctech.com`) |
| Recipient Workstation | `ZYWIN02` (Rina Kats — `rina@abctech.com`) |
| Operating System | Windows Server |
| Encryption Algorithm | AES-256-CBC (with `-pbkdf2`) |
| Target File | `financialReport.xlsx` |

## Tools Used

| Tool | Purpose |
|---|---|
| **OpenSSL** | Generated the 32-byte key and performed AES-256-CBC encryption and decryption |
| **SSH / SCP** | Created the remote key directory and securely transferred `finance.key` out-of-band |
| **`icacls`** | Configured and verified read-only (`R`) NTFS permissions for Rina on `finance.key` |
| **Mozilla Thunderbird** | Transmitted the encrypted spreadsheet (`financialReport.xlsx.enc`) via email |
| **LibreOffice Calc** | Opened and verified the decrypted `financialReport.xlsx` workbook |

## Scenario

In this lab, I acted as a cybersecurity specialist supporting **ABC Tech's** accounting department. Because recent incidents exposed risks in transmitting confidential financial reports over unsecured channels, ABC Tech mandated symmetric encryption, out-of-band key exchange, and strict key access controls.

My responsibilities were to:

1. Generate a random 256-bit symmetric key (`finance.key`) on `ZYWIN01`.
2. Transfer `finance.key` securely to `ZYWIN02` using SCP.
3. Grant Rina read-only (`R`) permission to `finance.key` on `ZYWIN02`.
4. Encrypt `financialReport.xlsx` using AES-256-CBC.
5. Email the encrypted `.enc` file to Rina.
6. Decrypt and verify `financialReport.xlsx` on `ZYWIN02`.

---

## Hands-On Walkthrough

### Part 1: Generate a Random Encryption Key

On `ZYWIN01`, I created `C:\ProgramData\EncryptionKeys` and generated a cryptographically random 32-byte (256-bit) key named `finance.key` using OpenSSL:

```cmd
mkdir C:\ProgramData\EncryptionKeys
openssl rand -out C:\ProgramData\EncryptionKeys\finance.key 32
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/ecc74663-6109-4dd6-a877-56244614f746" width="550" alt="image" />
</p>

---

### Part 2: Securely Transfer the Encryption Key via SCP

On `ZYWIN01`, I created the destination folder on `ZYWIN02` over SSH, transferred `finance.key` securely using SCP, and verified the transfer:

```cmd
ssh Rina@ZYWIN02 "mkdir C:\ProgramData\EncryptionKeys"
scp C:\ProgramData\EncryptionKeys\finance.key Rina@ZYWIN02:"C:\ProgramData\EncryptionKeys\finance.key"
ssh Rina@ZYWIN02 "dir C:\ProgramData\EncryptionKeys"
```

I then switched to `ZYWIN02` and confirmed the **32-byte** `finance.key` file existed locally:

```cmd
dir C:\ProgramData\EncryptionKeys\finance.key
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/5a448c37-f45c-4ceb-ab76-7910a2eaca5b" width="350" alt="image" />
  <img src="https://github.com/user-attachments/assets/11f7e323-bd91-443c-8c93-d783c6941ab4" width="350" alt="image" />
</p>

---

### Part 3: Grant Rina Read-Only Permission to the Encryption Key

On `ZYWIN02`, I configured NTFS permissions using `icacls` to grant Rina read-only (`R`) access to `finance.key`, then verified the ACL entry confirmed `ZYWIN02\Rina:(R)`:

```cmd
icacls C:\ProgramData\EncryptionKeys\finance.key /grant Rina:R
icacls C:\ProgramData\EncryptionKeys\finance.key
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/17ddb810-fd8f-4f5e-aaab-dc53f20d7474" width="350" alt="image" />
  <img src="https://github.com/user-attachments/assets/e75ebddc-0181-4f8f-adb8-fe05cf5ecb0d" width="350" alt="image" />
</p>

---

### Part 4: Encrypt the Sensitive Financial Report

On `ZYWIN01`, I encrypted `financialReport.xlsx` using AES-256-CBC with `-pbkdf2` and `finance.key`, saving the encrypted output as `financialReport.xlsx.enc` (**10,576 bytes**):

```cmd
openssl enc -aes-256-cbc -pbkdf2 -in C:\Users\Pasha\Documents\financialReport.xlsx -out C:\Users\Pasha\Documents\financialReport.xlsx.enc -pass file:C:\ProgramData\EncryptionKeys\finance.key
dir C:\Users\Pasha\Documents\financialReport.xlsx.enc
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/d466c75b-a98f-4590-add1-7fa459acd7ca" width="550" alt="image" />
</p>

---

### Part 5: Email the Encrypted Financial Report to Rina

From Thunderbird on `ZYWIN01`, I composed an email to `rina@abctech.com`, attached `C:\Users\Pasha\Documents\financialReport.xlsx.enc` (**10.3 KB**), and sent it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bdddf749-11ee-4990-9370-3c66415cc1db" width="550" alt="image" />
</p>

On `ZYWIN02`, I opened Rina's inbox and saved the encrypted attachment into `C:\Users\Rina\Documents\financialReport.xlsx.enc`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fa250316-2735-4868-be4a-a6618d5de753" width="350" alt="image" />
  <img src="https://github.com/user-attachments/assets/ffd0ab15-3929-4056-a403-1585f2e761ad" width="350" alt="image" />
</p>

---

### Part 6: Decrypt and Verify the Financial Report

On `ZYWIN02`, I decrypted `financialReport.xlsx.enc` using the shared `finance.key` and verified the recovered file (`financialReport.xlsx` at **10,557 bytes**):

```cmd
openssl enc -d -aes-256-cbc -pbkdf2 -in C:\Users\Rina\Documents\financialReport.xlsx.enc -out C:\Users\Rina\Documents\financialReport.xlsx -pass file:C:\ProgramData\EncryptionKeys\finance.key
dir "C:\Users\Rina\Documents\financialReport.xlsx"
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/db04ac3e-14ea-43a9-9ea4-9a9aa7830811" width="550" alt="image" />
</p>

Finally, I opened `C:\Users\Rina\Documents\financialReport.xlsx` in LibreOffice Calc to confirm the financial transactions table rendered cleanly and intact.

<p align="center">
  <img src="https://github.com/user-attachments/assets/441775e2-2f03-409f-b9af-cdf4fc74e34e" width="550" alt="image" />
</p>

## Key Takeaways

- Symmetric encryption (AES-256-CBC) is well suited for larger binary files such as spreadsheets because it is fast and has no plaintext size cap.
- Sending the shared key out-of-band via SCP rather than in the same email thread reduces the risk of both the key and ciphertext being exposed together.
- Applying least-privilege NTFS permissions (`icacls /grant Rina:R`) helps protect shared cryptographic keys from accidental or unauthorized modification.

## Conclusion

This lab demonstrated a complete symmetric encryption workflow using OpenSSL, SCP, and Windows NTFS permissions. Separating key exchange from encrypted file transmission, enforcing read-only key access, and verifying the decrypted spreadsheet all reinforced core data-protection practices.

---

> **Note:** This repository documents work completed in an authorized educational lab environment. All company names, user accounts, and financial transaction records shown are fictional and used strictly for cybersecurity training.
