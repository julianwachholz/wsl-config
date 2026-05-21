# WSL2 Development Setup and Configuration

This repo will setup a Python and JS development environment.

## Windows Setup

1. Install Ubuntu from Windows Store
4. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
5. Install [Fira Code](https://github.com/tonsky/FiraCode/)
6. Install [Visual Studio Code](https://code.visualstudio.com/)

## Ubuntu Setup

1. Start Ubuntu and setup user account
2. Install minimal requirements
   ```bash
   sudo apt update && sudo apt install make
   ```
2. ```bash
   ssh-keygen -t ed25519
   cat .ssh/id_ed25519.pub  # add to GitHub account
   ```

3. Import GPG Key (optional)
   ```bash
   gpg --allow-secret-key-import --import /tmp/privkey
   gpg --list-secret-keys --keyid-format LONG  # copy to $KEY_ID
   gpg --edit-key $KEY_ID trust
   ```

4. Setup everything:
   ```
   git clone git@github.com:julianwachholz/wsl-config.git
   cd wsl-config && make install
   ```
