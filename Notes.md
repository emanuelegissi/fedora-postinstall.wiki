## VSCode

Extensions:
Python
Black Formatter

## Configura SMB1

Aggiungi in [global] del file di configurazione /etc/samba/smb.conf:
```
# Allow SMB1
client min protocol = NT1
server min protocol = NT1
ntlm auth = ntlmv1-permitted
```

##

smb://FS2/firma__digitale/

## Installa ArubaSign

Download da [Aruba](https://updatesfirma.aruba.it/downloads/ArubaSign-latest-LINUX.tar.bz2)

Estrai e muovi dentro `/home/egissi/.local/share/`

Crea un container toolbox con immagine Ubuntu:
`toolbox create --image quay.io/toolbx-images/ubuntu-toolbox:22.04 arubasign`

Entra dentro e installa Java, SWT ed il gestore delle carte:
```bash
toolbox enter arubasign
sudo apt update
sudo apt upgrade
sudo apt install default-jdk libswt* pcsc-tools
```

In Fedora corrisponderebbe a:
`sudo dnf install java-latest-openjdk eclipse-swt pcsc-tools`

Poi lancia lo script installazione 

Crea il file `ArubaSign.desktop` dentro `/home/egissi/.local/applications/` e inserisci:
```
[Desktop Entry]
Version=1.0
Name=ArubaSign
Comment=Aruba Firma Digitale
Exec=toolbox run -c arubasign /home/egissi/.local/share/ArubaSign-latest-LINUX/ArubaSign-23.0.1/users/apps/arubasign.bat
Icon=/home/egissi/.local/share/ArubaSign-latest-LINUX/ArubaSign-23.0.1/users/apps/ico.png
Terminal=false
Type=Application
Categories=Utility
```