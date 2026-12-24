# Key host

Serves one public key at `/.well-known/appspecific/com.tesla.3p.public-key.pem`.

- Keep this repository public, and keep its name. The key must stay reachable at the same address.
- `.nojekyll` must stay, otherwise GitHub Pages ignores the `.well-known` folder.
- Only the **public** key belongs here (`BEGIN PUBLIC KEY`). Never commit a private key or a client secret.
