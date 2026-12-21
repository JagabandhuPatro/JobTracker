# JobTracker

Web UI: **https://jagabandhupatro.github.io/JobTracker/**

The application data is stored only in encrypted form in `data/applications.enc.json`
(AES-256-GCM, key derived from a passphrase with PBKDF2-SHA256, 600 000 iterations).
The page decrypts it in the browser after you enter the passphrase; nothing is stored or sent in plaintext.
Editing additionally needs a fine-grained GitHub token (Contents: write on this repo), which the page
keeps on your device encrypted with the same passphrase.
