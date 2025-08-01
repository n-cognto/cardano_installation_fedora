# Fedora Setup Guide for Cardano Plutus Development

## 🐧 FEDORA USERS (Red Hat Based)

Fedora uses DNF package manager instead of APT, so here's the adapted installation process:

### Step 1: Install Required Development Tools

```bash
# Update your system first
sudo dnf update -y

# Install essential development tools and dependencies
sudo dnf groupinstall "Development Tools" "Development Libraries" -y

# Install specific required packages
sudo dnf install -y \
    curl \
    libffi-devel \
    gmp-devel \
    openssl-devel \
    ncurses-devel \
    systemd-devel \
    zlib-devel \
    git \
    wget \
    make \
    gcc \
    gcc-c++ \
    pkg-config
```

### Step 2: Install GHCup (Haskell Toolchain)

```bash
# Install GHCup which manages GHC, Cabal, and HLS
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | bash

# Follow the on-screen prompts
# When asked, choose to install:
# - GHC (Glasgow Haskell Compiler)
# - Cabal (Build tool)
# - HLS (Haskell Language Server) - optional but recommended for IDE support
```

**Important:** After installation, you'll need to reload your shell environment:

```bash
# Add GHCup to your PATH
source ~/.ghcup/env

# Or restart your terminal
```

### Step 3: Install Nix Package Manager

```bash
# Install Nix (multi-user installation recommended)
sh <(curl -L https://nixos.org/nix/install) --daemon

# After installation, restart your terminal or run:
. /nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh
```

**Note for Fedora:** If you encounter SELinux issues, you might need to temporarily set SELinux to permissive mode during Nix installation:

```bash
# Check SELinux status
sestatus

# If needed, temporarily set to permissive (optional)
sudo setenforce 0

# Install Nix, then restore SELinux
sudo setenforce 1
```

### Step 4: Configure Your Shell (Bash/Zsh)

Add these lines to your shell configuration file (`~/.bashrc` or `~/.zshrc`):

```bash
# Add to ~/.bashrc or ~/.zshrc
source ~/.ghcup/env
source /nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh
```

Then reload your shell:

```bash
source ~/.bashrc
# or
source ~/.zshrc
```

### Step 5: Verify Installation

Run these commands to verify everything is installed correctly:

```bash
# Check GHC (Haskell compiler)
ghc --version

# Check Cabal (build tool)
cabal --version

# Check Nix
nix --version

# Check if Nix daemon is running
systemctl status nix-daemon
```

**Expected Output:**
```
The Glorious Glasgow Haskell Compilation System, version 9.2.5
cabal-install version 3.6.2.0
nix (Nix) 2.13.3
● nix-daemon.service - Nix Daemon
   Loaded: loaded
   Active: active (running)
```

### Step 6: Test Your Environment

Create a test to ensure everything works:

```bash
# Create test directory
mkdir ~/plutus-test
cd ~/plutus-test

# Create a simple Haskell file
cat > Hello.hs << EOF
-- Hello.hs
main :: IO ()
main = putStrLn "Hello, Cardano Developer on Fedora!"
EOF

# Run the test
runhaskell Hello.hs
```

**Expected Output:**
```
Hello, Cardano Developer on Fedora!
```

## 🔧 Fedora-Specific Troubleshooting

### Issue 1: SELinux Conflicts
If you encounter SELinux issues with Nix:

```bash
# Check SELinux logs
sudo ausearch -m avc -ts recent

# Create SELinux policy (if needed)
sudo setsebool -P allow_execstack 1
```

### Issue 2: Firewall Issues
If you have firewall issues accessing Plutus Playground:

```bash
# Allow HTTP/HTTPS traffic
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### Issue 3: Missing Dependencies
If you get linking errors, install additional development packages:

```bash
sudo dnf install -y \
    libtool \
    autoconf \
    automake \
    pkgconfig \
    libstdc++-devel
```

## 🚀 Fedora-Optimized Development Setup

### Use DNF to Install Additional Tools

```bash
# Install useful development tools
sudo dnf install -y \
    code \              # VS Code
    git-all \           # Complete Git package
    htop \              # System monitor
    tree \              # Directory tree viewer
    jq                  # JSON processor
```

### Configure VS Code for Haskell (Optional)

If you installed VS Code:

```bash
# Install Haskell extension for VS Code
code --install-extension haskell.haskell
```

### Performance Optimization for Fedora

```bash
# Increase file watch limits for development
echo 'fs.inotify.max_user_watches=524288' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## 📝 Summary

You've now successfully installed on Fedora:

✅ **Development Tools** (DNF group install)  
✅ **GHC and Cabal** (via GHCup)  
✅ **Nix Package Manager** (with daemon)  
✅ **Environment Configuration**  
✅ **Verified Installation** with test script

### Next Steps:
1. Explore Plutus Playground at: https://playground.plutus.iohkdev.io/
2. Start learning Haskell syntax and Plutus-specific functions
3. Begin building your first smart contracts

### Quick Reference Commands:
```bash
# Update Haskell toolchain
ghcup upgrade
ghcup install ghc latest
ghcup set ghc latest

# Update Cabal package list
cabal update

# Check Nix daemon status
systemctl status nix-daemon
```

**Note:** Fedora's rolling release nature means you might need to update these tools more frequently than on other distributions. Always check the official Cardano documentation for the latest versions and requirements.
