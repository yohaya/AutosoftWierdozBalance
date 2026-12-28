# Encrypted report

`index.html` is a password-protected page. Its content is encrypted with AES-256-GCM
(key derived with PBKDF2-SHA256, 600,000 iterations) and is decrypted only in the browser.
