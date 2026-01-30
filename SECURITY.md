# Secure Private Key Management

This project uses **macOS Keychain** to securely store your Ethereum private key instead of keeping it in plaintext. This is a **free, built-in macOS solution** that doesn't require any paid subscriptions.

## The Standard Convention (Reusable Across Projects)

In your project's `.env` (e.g. `prediction-market/.env`), store **only the Keychain item name**, not the private key. Use the variable name your tool expects:

```bash
CRE_ETH_PRIVATE_KEY=ETH_DEV_PRIVATE_KEY   # for CRE
PRIVATE_KEY=ETH_DEV_PRIVATE_KEY           # for Hardhat/Foundry
# or PKEY=..., ETH_SEPOLIA_KEY=..., etc.
```

The shim resolves each such value from Keychain and exports the **same** variable name with the secret.

**Option A — Preload (recommended):** Add this to your `~/.zshrc`:

```bash
source "$HOME/.local/bin/keychain-env-shim.sh"
```

Then in **any** project on this Mac that has `.env` with a Keychain reference (e.g. `CRE_ETH_PRIVATE_KEY=ETH_DEV_PRIVATE_KEY` or `PRIVATE_KEY=ETH_DEV_PRIVATE_KEY`), when you `cd` there (or open a terminal there), the shell automatically resolves those variables from Keychain and exports them. **Any** command you run in that shell — `cre`, Node scripts, etc. — sees the key, same as if it were written in `.env`. No wrapper needed.

```bash
cd cre-bootcamp
cre workflow simulate prediction-market/my-workflow --target staging-settings   # just works
```

**Option B — Explicit wrapper:** For one-off runs without relying on the shell hook:

```bash
with-keychain -- cre workflow simulate prediction-market/my-workflow --target staging-settings
```

## Quick Setup (One-time)

### 1) Store your key in macOS Keychain (generic name)

```bash
security add-generic-password -U -s "ETH_DEV_PRIVATE_KEY" -a "antonio" -w "YOUR_PRIVATE_KEY_HERE"
```

Replace `YOUR_PRIVATE_KEY_HERE` with your actual Ethereum private key (with or without the `0x` prefix).

### 2) Preload so `cre` just works (recommended)

Add this to your `~/.zshrc` (after PATH is set so `~/.local/bin` is available):

```bash
source "$HOME/.local/bin/keychain-env-shim.sh"
```

Then in any project that has `.env` with `CRE_ETH_PRIVATE_KEY=ETH_DEV_PRIVATE_KEY`, you can run `cre` with no prefix.

### 3) Verify it works

Open a new terminal, go to the repo root, and run:

```bash
cre workflow simulate prediction-market/my-workflow --target staging-settings
```

You should not see any "using default private key" warning.

## Extra Supported Conventions (Optional)

Inside any project `.env`, you can also use:

- `SOME_VAR=keychain:ITEM_NAME` — explicitly marks the value as a Keychain item name; the shim exports `SOME_VAR` with the secret.
- Any `KEY=VALUE` where `VALUE` is a single-word identifier (e.g. `ETH_DEV_PRIVATE_KEY`) is looked up in Keychain; if found, `KEY` is exported with the secret. So you can use any variable name your tool expects (Hardhat's `PRIVATE_KEY`, CRE's `CRE_ETH_PRIVATE_KEY`).

## Managing Your Private Key

### View the stored key:
```bash
security find-generic-password -s "ETH_DEV_PRIVATE_KEY" -w
```

### Update the stored key:
```bash
security add-generic-password -U -s "ETH_DEV_PRIVATE_KEY" -a "antonio" -w "YOUR_NEW_PRIVATE_KEY"
```

### Delete the stored key:
```bash
security delete-generic-password -s "ETH_DEV_PRIVATE_KEY"
```

## Security Benefits

✅ Private key never stored in plaintext files  
✅ Protected by macOS Keychain encryption  
✅ Requires your Mac password to access  
✅ Automatically synced across your Apple devices (if iCloud Keychain is enabled)  
✅ No third-party services or subscriptions needed  

## Alternative: Using 1Password

If you prefer 1Password, you can use `op://` references in your `.env` file and use `op run` to execute commands. See the CRE documentation for details.
