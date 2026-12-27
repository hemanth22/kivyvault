# kivy vault
kivy vault


## Investigation steps in windows

```powershell
& "C:\Users\hemanth\Downloads\KivyVault-installer-py3.15\KivyVault.exe" 2>&1 | Tee-Object C:\Users\hemanth\Downloads\KivyVault-installer-py3.15\appx.log
```

## Install tk libraries in redhat linux

```bash
sudo dnf --enablerepo=crb install -y tk-devel tcl-devel
```

## Install python3.14-tkinter

```bash
sudo dnf --enablerepo=crb install -y python3.14-tkinter
```

## Install free threading tkinter

```bash
sudo dnf --enablerepo=crb install -y python3.14-freethreading-tkinter
```

## Command to verify installation

```bash
python -m tkinter
```

## create a .desktop

```
[Desktop Entry]
Type=Application
Name=KivyVault
Comment=Decrypt your stored passwords
Path=/home/hemanthbitra/kivyvault
Exec=/usr/bin/python3.14 /home/hemanthbitra/kivyvault/main.py
Icon=/home/hemanthbitra/.var/app/fr.arnaudmichel.launcherstudio/data/launcher_studio/icons/vault-c800080-sw2-s128.svg
Terminal=false
NoDisplay=false
StartupNotify=true
StartupWMClass=Tk
Categories=Utility;
```

## change permission

```
chmod -R 755 /home/hemanthbitra/kivyvault
```
