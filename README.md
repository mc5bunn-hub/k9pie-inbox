# k9pie-inbox

Encrypted publish queue for **k9pie.com**, which currently has no reachable
REST API (StackProtect WAF), no working SSH exec (exit 254), and no inbound
HTTP from the build host.

How it works
------------
- `index.json` — manifest: id, timestamp, byte count, sha256 of the plaintext bundle.
- `inbox/<id>.enc` — AES-256-GCM bundle (`k9p1:` + base64 of nonce|tag|ciphertext),
  AAD `k9pie-inbox`. Plaintext never leaves the two trusted machines.

The site pulls with `k9pull.php` on a 15-minute cron, decrypts, sidles images into
the media library and inserts the post. Files here are ciphertext only; the repo can
be public without exposing drafts.

Do not hand-edit files in this repo — `k9pie_drop.py` maintains the manifest.
