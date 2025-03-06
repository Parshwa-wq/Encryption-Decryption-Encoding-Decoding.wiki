<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welocme to Encryption, Decryption, Encoding &amp; Decoding Wiki</h1>
<p>Welcome to the <strong>Encryption, Decryption, Encoding &amp; Decoding</strong> wiki! This repository provides various methods of securing and transforming data.</p>
<hr>
<h2>Introduction</h2>
<p>This wiki covers the basics of encryption, decryption, encoding, and decoding, explaining their differences, use cases, and implementations.</p>
<ul>
<li><strong>Encryption &amp; Decryption</strong>: Secure communication by transforming readable data into an unreadable format using a key, which can be reversed with the correct key.</li>
<li><strong>Encoding &amp; Decoding</strong>: Convert data into another format for transport/storage without security intentions.</li>
</ul>
<hr>
<h2>Encryption &amp; Decryption Techniques</h2>
<h3>Caesar Cipher</h3>
<ul>
<li>A substitution cipher that shifts characters by a fixed number.</li>
<li><strong>Example</strong>: <code inline="">HELLO</code> with a shift of 3 → <code inline="">KHOOR</code></li>
</ul>
<h3>ROT13</h3>
<ul>
<li>A special case of the Caesar Cipher with a shift of 13.</li>
<li>Used in simple obfuscation.</li>
</ul>
<h3>Vigenère Cipher</h3>
<ul>
<li>A polyalphabetic substitution cipher using a keyword.</li>
<li><strong>Example</strong>: Key = <code inline="">KEY</code>, Plaintext = <code inline="">HELLO</code> → Encrypted Text = <code inline="">RIJVS</code></li>
</ul>
<h3>AES (Advanced Encryption Standard)</h3>
<ul>
<li>A widely used symmetric encryption algorithm.</li>
<li>Supports 128, 192, and 256-bit keys.</li>
</ul>
<h3>RSA Encryption</h3>
<ul>
<li>An asymmetric encryption method using public and private keys.</li>
<li>Used for secure key exchange.</li>
</ul>
<hr>
<h2>Encoding &amp; Decoding Techniques</h2>
<h3>Base64 Encoding</h3>
<ul>
<li>Converts binary data into ASCII text.</li>
<li>Used in data transmission (email, web).</li>
</ul>
<h3>Hexadecimal &amp; Binary Encoding</h3>
<ul>
<li>Converts text into hexadecimal or binary format.</li>
<li>Common in computer systems.</li>
</ul>
<h3>URL Encoding</h3>
<ul>
<li>Encodes special characters in URLs.</li>
<li>Example: <code inline="">Hello World!</code> → <code inline="">Hello%20World%21</code></li>
</ul>
<hr>
<h2>Difference Between Encoding/Decoding and Encryption/Decryption</h2>

Feature | Encoding/Decoding | Encryption/Decryption
-- | -- | --
Purpose | Convert data into a different format for storage or transmission | Secure data from unauthorized access
Reversibility | Easily reversible without a key | Requires a key for decryption
Security | Not meant for security; anyone can decode | Designed for security; only authorized users can decrypt
Examples | Base64, URL Encoding, Hex, ASCII | AES, RSA, Caesar Cipher, Vigenère Cipher
Key Usage | No key required | Requires a key (symmetric or asymmetric)
Use Cases | Data transmission, data storage, URL formatting | Secure communication, password protection, confidential data storage


<h3><strong>Simple Explanation</strong></h3>
<ul>
<li><strong>Encoding</strong> is like converting a text to <strong>MORSE CODE</strong>—it’s readable by anyone who knows the system.</li>
<li><strong>Encryption</strong> is like locking a message in a <strong>safe</strong>—only someone with the right key can open it.</li>
</ul>
<hr>

 ## How to Use

To use or contribute to the systems in this repository, follow these simple steps:

### 1. Clone the Repository

```vb
git clone https://github.com/Parshwa-wq/Encryption-Decryption-Encoding-Decoding.git
```
### 2. Choose the System Method(Encryption/Decryption/Encode/Dcecode)
- Select the system you want to work on from the available directories.

- For example, to work with the Shopping_list_Tracker:

```vb
cd Encode
cd Base64
```
<hr>
<h2>Security Considerations</h2>
<ul>
<li>Encoding is not encryption; do not use it for security purposes.</li>
<li>Weak encryption methods like Caesar Cipher are easy to break.</li>
<li>AES and RSA provide strong security for modern applications.</li>
</ul>
<hr>
<h2>Future Enhancements</h2>
<ul>
<li>Adding more encryption techniques (Blowfish, DES, etc.)</li>
<li>Implementing a GUI interface</li>
<li>Providing API support</li>
</ul>
<hr>
<p>Feel free to contribute and improve this project! 🚀</p></body></html><!--EndFragment-->
</body>
</html>