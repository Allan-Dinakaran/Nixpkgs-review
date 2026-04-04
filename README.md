# Nixpkgs PR Reviews

This repository documents my work reviewing and testing pull requests in the Nixpkgs repository.

## 🔧 Tools Used
- `nix build`
- `nixpkgs-review`

---

## 📌 PR #502399 — gemini-cli-bin

### Build
- Built using `nix build` on x86_64-linux
- Build completed successfully

### Runtime
- CLI runs correctly
- Minor warning: missing `~/.gemini` directory (likely upstream behavior)

### Notes
- No major issues affecting functionality

---

## 📌 PR #503383 — maddy (0.8.2 → 0.9.0)

### Build
- Successfully built using `nix build`

### Runtime
- Binary runs correctly
- Encountered configuration and permission-related issues

### Notes
- Helped understand runtime behavior beyond build success
