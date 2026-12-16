### Setup for a new linux VM
**Setup script so I don't have to do it manually everytime**

DO NOT RUN IT AS ROOT USER
cd [user]
./install.sh
Restart for mount to work.

### After installation
```bash

# Change to whichever directory, and update the directory accordingly
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc

# cleanups
rm -rf ~/icons-in-terminal

# If icon not rendered properly
sudo apt update && sudo apt install -y fonts-noto-cjk
```
Additional manual actions to note.
1. Power manager > Screen Saver management > Idle: x minutes (How long before computer turns blank)
2. Clipman settings > Check checkbox sync mouse selecitons
