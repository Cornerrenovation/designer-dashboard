# Corner dashboard

Password-protected page for the Corner team, generated from the private
`cornerrenovation-core` repo (`dashboard/designer_dashboard.py`).

The page is AES-256-GCM encrypted (PBKDF2-SHA256, 600k iterations) and
decrypted in the browser. This repo holds ciphertext only; the password is
shared separately, never committed. `noindex` + `robots.txt` keep it out of
search.
