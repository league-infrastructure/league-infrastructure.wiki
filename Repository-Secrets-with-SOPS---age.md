# Secrets Management with SOPS + age

This guide covers managing secrets using [SOPS](https://github.com/getsops/sops) (Secrets OPerationS) and [age](https://github.com/FiloSottile/age) for encryption. This replaces older approaches like git-crypt and avoids GPG complexity.

**Why this approach:**

- Secrets are safe to store in git (encrypted)
- Secrets are never committed in plaintext
- Developers can decrypt locally
- CI and production can decrypt securely
- Adding/removing developers is straightforward and auditable

---

## 0. Prerequisites and Installation

### Install the tools

You need two tools installed on every machine that will encrypt or decrypt secrets:

| Tool | Purpose | Install |
|------|---------|---------|
| `age` | Modern file encryption | `brew install age` or [releases](https://github.com/FiloSottile/age/releases) |
| `sops` | Encrypts/decrypts structured files | `brew install sops` or [releases](https://github.com/getsops/sops/releases) |

### Generate your personal age key

Each developer generates their own keypair once:

```bash
mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt
```

This creates a file containing:

- A **public key** (`age1...`) — safe to share, goes in `.sops.yaml`
- A **private key** (`AGE-SECRET-KEY-1...`) — never share this

View your public key anytime:

```bash
grep "public key" ~/.config/sops/age/keys.txt
```

SOPS automatically looks for keys in `~/.config/sops/age/keys.txt`, so no additional configuration is needed.

---

## 1. Repository Setup

This section is for whoever sets up SOPS in a new repository.

### Create the secrets directory structure

```
secrets/
  dev.env.example    # plaintext template (committed)
  prod.env.example   # plaintext template (committed)
  dev.env            # encrypted (committed)
  prod.env           # encrypted (committed)
.sops.yaml           # encryption policy (committed)
.env                 # local decrypted secrets (gitignored)
```

### Generate a CI/deploy key

Create a separate keypair for CI and production systems:

```bash
age-keygen -o ci.agekey
```

Store the private key in your CI secret store (e.g., GitHub Actions secrets). Keep the public key for the next step.

### Create `.sops.yaml`

At the repository root, create `.sops.yaml`:

```yaml
creation_rules:
  - path_regex: secrets/.*\.env$
    age: >-
      age1abc123yourpublickey,
      age1def456cipublickey
```

List all public keys that should be able to decrypt: all developers plus CI. Separate keys with commas.

### Update `.gitignore`

```
.env
*.agekey
```

### Commit the configuration

```bash
git add .sops.yaml .gitignore
git commit -m "Add SOPS configuration"
```

---

## 2. Adding and Editing Secrets

### Create a new secret file

Start with a plaintext file:

```bash
cat > secrets/dev.env << 'EOF'
DATABASE_URL=postgres://user:pass@localhost:5432/myapp
API_KEY=sk-dev-12345
REDIS_URL=redis://localhost:6379
EOF
```

Encrypt it in place:

```bash
sops -e -i secrets/dev.env
```

The file is now encrypted. Commit it:

```bash
git add secrets/dev.env
git commit -m "Add encrypted dev secrets"
```

### Edit existing secrets

Open the encrypted file directly in your editor:

```bash
sops secrets/dev.env
```

SOPS decrypts to a temp buffer, opens your `$EDITOR`, and re-encrypts automatically when you save and quit. The plaintext never touches disk.

### Create example templates

Maintain unencrypted templates so new developers know what variables exist:

```bash
cat > secrets/dev.env.example << 'EOF'
DATABASE_URL=postgres://user:pass@localhost:5432/myapp
API_KEY=your-api-key-here
REDIS_URL=redis://localhost:6379
EOF
```

Commit these templates—they contain no real secrets.

---

## 3. Using Secrets

### Local development

Decrypt to a `.env` file:

```bash
sops -d secrets/dev.env > .env
```

Then run your app however you normally would:

```bash
docker compose up
# or
uvicorn main:app --reload
```

The `.env` file is gitignored and stays local.

### Production: Decrypt on the host

On the deploy host, decrypt at runtime:

```bash
sops -d secrets/prod.env > /run/myapp/prod.env
chmod 600 /run/myapp/prod.env
docker compose --env-file /run/myapp/prod.env up -d
```

The age private key must be available on the host (typically at `~/.config/sops/age/keys.txt` for the deploy user).

### Production: Decrypt in CI

Alternatively, decrypt in CI and deploy the plaintext secrets:

```bash
# In CI, set SOPS_AGE_KEY from your CI secrets
export SOPS_AGE_KEY="$CI_AGE_PRIVATE_KEY"

sops -d secrets/prod.env > prod.env
scp prod.env prod-host:/run/myapp/prod.env
ssh prod-host "docker compose --env-file /run/myapp/prod.env up -d"
rm prod.env
```

This keeps the production host simpler at the cost of trusting CI with the decryption key.

### Things to avoid

- Never commit `.env`
- Never bake secrets into Docker images
- Never pass secrets via `docker build --build-arg`
- Never log environment variables

---

## 4. Onboarding a New Developer

### For the new developer

1. Install `age` and `sops` (see Section 0)

2. Generate your keypair:

   ```bash
   mkdir -p ~/.config/sops/age
   age-keygen -o ~/.config/sops/age/keys.txt
   ```

3. Send your **public key** (`age1...`) to a maintainer. Never send the private key.

4. Wait for a maintainer to add you and push the updated secrets.

5. Pull and decrypt:

   ```bash
   git pull
   sops -d secrets/dev.env > .env
   ```

### For the maintainer

1. Add the new developer's public key to `.sops.yaml`:

   ```yaml
   creation_rules:
     - path_regex: secrets/.*\.env$
       age: >-
         age1existingdev,
         age1cipublickey,
         age1newdevpublickey
   ```

2. Re-encrypt all secret files so they can be decrypted with the new key:

   ```bash
   sops updatekeys secrets/dev.env
   sops updatekeys secrets/prod.env
   ```

   Confirm each prompt with `y`.

3. Commit and push:

   ```bash
   git add .sops.yaml secrets/*.env
   git commit -m "Add [name] to secrets access"
   git push
   ```

---

## 5. Revoking Access

When someone leaves the team:

1. Remove their public key from `.sops.yaml`

2. Re-encrypt all secrets:

   ```bash
   sops updatekeys secrets/dev.env
   sops updatekeys secrets/prod.env
   ```

3. Commit:

   ```bash
   git add .sops.yaml secrets/*.env
   git commit -m "Revoke [name] secrets access"
   ```

4. **Rotate any secrets they had access to.** They can still decrypt old git history.

---

## Quick Reference

| Task | Command |
|------|---------|
| Generate keypair | `age-keygen -o ~/.config/sops/age/keys.txt` |
| Show your public key | `grep "public key" ~/.config/sops/age/keys.txt` |
| Encrypt a new file | `sops -e -i secrets/file.env` |
| Decrypt to stdout | `sops -d secrets/file.env` |
| Decrypt to file | `sops -d secrets/file.env > .env` |
| Edit encrypted file | `sops secrets/file.env` |
| Add/remove keys | `sops updatekeys secrets/file.env` |
