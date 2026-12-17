<div align="center">

<!-- Warm Minimalist Header matching A Basic File Encryptor UI -->
<br>

<h1>
  <img src="./assets/logo-header.svg" alt="A Basic File Encryptor" height="68">
</h1>

<p>
  <strong>Fast, private file encryptor and checksum verifier right in your browser, with no uploads, no ads, and no telemetry.</strong>
</p>

<!-- Status Badges matching the app's pill tags -->
<p>
  <img src="https://img.shields.io/badge/100%25_Local-No_Uploads-d9e8dc?style=for-the-badge&labelColor=e8f2ea&color=2d5a3c" alt="100% Local">
  <img src="https://img.shields.io/badge/Zero_Telemetry-CSP_Enforced-f5e6e0?style=for-the-badge&labelColor=faf2ef&color=8c4a32" alt="Zero Telemetry">
  <img src="https://img.shields.io/badge/Single_HTML-Offline_Ready-eceae4?style=for-the-badge&labelColor=f5f4f0&color=4a4843" alt="Single HTML File">
</p>

<br>

<!-- Primary Action Button -->
<a href="./A%20Basic%20File%20Encryptor.html">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_A_Basic_File_Encryptor-37685e?style=for-the-badge&logoColor=white" alt="Download A Basic File Encryptor" height="42">
</a>

<p>
  <sub><em>(If clicking opens the code view on GitHub, click the <strong>Download raw file</strong> button on the right side to save it.)</em></sub>
</p>

<br>

</div>

---

## Features at a Glance

### 1. File Vault Encryptor

<p align="center">
  <img src="./assets/image_1.png" alt="A Basic File Encryptor File Vault Encryptor Interface" width="100%">
</p>

* **AES-256-GCM File & Folder Encryption:** Locks single files or entire directory trees locally using `VAULT256` v2 with authenticated headers (GCM AAD) and backward compatibility for legacy v1 vaults.
* **Non-Blocking Key Derivation & Keyfile 2FA:** Runs **PBKDF2-SHA512** (1M–2M iterations) inside a Web Worker with optional 512-byte CSPRNG `.key` file mixing.
* **Automatic Integrity Receipt:** Generates a **SHA-256** and **BLAKE3** checksum receipt right after encryption, with one-click `.vault.sha256` export and Zip Slip-safe decryption.

<br>

### 2. Universal Checksum Verifier

<p align="center">
  <img src="./assets/image_2.png" alt="A Basic File Encryptor Checksum Verifier Interface" width="100%">
</p>

* **18 Hash Algorithms:** Supports SHA-2, SHA-3/Keccak, BLAKE2b/2s/3, legacy MD5/SHA-1/RIPEMD-160, and fast checksums (CRC32, CRC32C, Adler-32, xxHash64, FNV-1a).
* **Multi-GB Streaming Engine:** Uses native WebCrypto for files up to 64 MB and streams larger ISOs/archives in 4 MB chunks inside a Web Worker to keep RAM usage flat (&lt;50 MB).
* **Smart Manifest Matcher:** Paste bare hex, Base64, SRI (`sha256-...`), Docker (`sha256:...`), BSD, GNU `sha256sum`, or full multi-line `SHA256SUMS` / `.sfv` files for instant verification.

---

## Get Started

There is nothing to install and no sign-up required. Everything runs inside your web browser using your own computer's memory.

1. **Download the file** using the button above (it's a single lightweight `.html` file).
2. **Double-click the file** in your **Downloads** folder. It opens straight into Chrome, Edge, Safari, or Firefox.
3. **Use it anywhere, anytime.** Bookmark it or keep it on a USB drive. You can even turn off your Wi-Fi and every feature still works.

---

## What You Can Do

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Encryption &amp; Privacy</h4>
      <ul>
        <li><strong>File &amp; Folder Vaults:</strong> Drag and drop individual files or nested folders; filenames and folder structure are encrypted inside the <code>.vault</code> container.</li>
        <li><strong>Passphrase &amp; Keyfile Generator:</strong> Built-in unbiased CSPRNG generator with both <strong>Random Characters</strong> and memorable <strong>Word Passphrase</strong> modes, plus 512-byte <code>.key</code> file creation.</li>
        <li><strong>Hard Offline Enforcement:</strong> Strict Content-Security-Policy (<code>connect-src 'none'</code>), zero cookies, zero <code>localStorage</code>, and one-click <strong>Wipe RAM</strong>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Verification &amp; Auditing</h4>
      <ul>
        <li><strong>OpenPGP / GPG Lab:</strong> Pure-JS RFC 4880/9580 packet &amp; CRC24 inspector, clearsigned message extractor, and WebCrypto RSA/ECDSA verification.</li>
        <li><strong>Archive, Git &amp; Media Audit:</strong> Verify internal CRC32 checksums inside ZIP/APK/JAR/DOCX archives, compute <code>git hash-object</code> blob IDs, and hash raw RGBA image pixels.</li>
        <li><strong>Batch, Compare &amp; Entropy:</strong> Generate/audit <code>SHA256SUMS</code> manifests, stream-compare two files bit-for-bit, compute HMAC-SHA256/512, and inspect Shannon entropy.</li>
      </ul>
    </td>
  </tr>
</table>

* **Lowercase / UPPERCASE Toggle:** Switch hex digest display and export formatting between GNU/Linux lowercase and uppercase in one click.
* **Static Ambient Interface:** Clean light and dark themes with zero background animations for low CPU/GPU overhead.

---

## Safe Limits &amp; Supported Formats

| Mode | Recommended Limit | What Happens If Exceeded |
| :--- | :--- | :--- |
| **File Vault Encryptor / Decryptor** | Up to **512 MB** per vault | Shows a clear warning with estimated peak browser RAM and lets you either **Change / Remove Files** or **Proceed Anyway**. |
| **Checksum Verifier** | **Multi-GB** supported | Files &le;64 MB use hardware-accelerated WebCrypto; larger files stream in **4 MB chunks** with flat RAM (&lt;50 MB). |
| **Archive Auditor (ZIP/APK/JAR/DOCX)** | Standard 32-bit ZIP (&le;4 GB) | Entries &gt;64 MB skip decompression; **ZIP64** archives are detected cleanly with a local CLI recommendation (`7z t` / `unzip -t`). |
| **OpenPGP Detached Verify** | Up to **128 MB** target file | Supports RSA &amp; ECDSA (P-256/P-384/P-521) in-browser; larger files or Ed25519 keys show the local `gpg --verify` command. |

---

## License

**Copyright &copy; 2026 Gokul K L. All Rights Reserved.**

A Basic File Encryptor is **free for personal, non-commercial, offline use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](./LICENSE) file for full details.

<div align="center">
  <br>
  <code>Your files never leave your device.</code>
</div>
