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

![Error Screenshot](Images/1.png)


---

## 📌 PR #503383 — maddy (0.8.2 → 0.9.0)

### Build
- Successfully built using `nix build`

### Runtime
- Binary runs correctly
- Encountered configuration and permission-related issues

### Notes
- Helped understand runtime behavior beyond build success

![Error Screenshot 2](Images/2.png)
=======
# Nixpkgs-review
My learning about nixpkgs and contributions
>>>>>>> 6001b7a7eaa367050bf0a2e332efd018a5f346b9
