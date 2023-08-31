## Installa estensioni Gnome

AppIndicator

Caffeine

Proxy switcher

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

## Percorso firma digitale Genova

smb://FS2/firma__digitale/

## Install JSignPDF

Crea una toolbox ed entraci:
```
toolbox create jsignpdf
toolbox enter jsignpdf
```

Nel toolbox installa i pacchetti:
`sudo dnf install java-17-openjdk pcsc-tools`

Scarica jsignpdf dal [repo github](https://github.com/intoolswetrust/jsignpdf).

Estrai il file zip e copialo nella directory:
`/usr/share/jsignpdf-2.2.2`

Dentro la directory appena creata, nel file di configurazione `conf/conf.properties` scrivi:

```
pkcs11config.path=conf/pkcs11.cfg
```

nel file `conf/pkcs11.cfg` scrivi:

```
name=jsignpdf
library=/usr/lib/bit4id/libbit4xpki.so
```

Poi scarica il driver del lettore Bit4id `libbit4xpki` da:
https://ca.arubapec.it/downloads/MU_LINUX.zip

oppure da: 
https://postecert.poste.it/firma/download/libreria-linux-amd64-rpm.zip

Estrai ed installa il pacchetto rpm per Linux a 64 bit.

Crea i seguenti script bash chiamati rispettivamente `jsignpdf` e `crtmgr` bash in `/usr/bin`:

```
#!/usr/bin/env bash
/usr/share/jsignpdf-2.2.2/jsignpdf.sh "$@"
```

```
#!/usr/bin/env bash
/usr/share/bit4id/x/pinmanager/bin/crtmgr.sh "$@"
```

e rendili eseguibili.

Nel toolbox puoi lanciare i programmi installati con `jsignpdf` e `crtmgr`.

Poi esci dal toolbox e crea i seguenti file `.desktop`:

```
[Desktop Entry]
Version=1.0
Name=JSignPdf
Type=Application
Terminal=false
Exec=toolbox run --container jsignpdf jsignpdf
Name[en_US]=JSignPDF
Icon=text-x-script
```

```
[Desktop Entry]
Version=1.0
Name=JSignPdf
Type=Application
Terminal=false
Exec=toolbox run --container jsignpdf crtmgr
Name[en_US]=Bit4id PKI Manager
Icon=text-x-script
```

## Installa ArubaSign

Download da [Aruba](https://updatesfirma.aruba.it/downloads/ArubaSign-latest-LINUX.tar.bz2)

Estrai il file zip e muovi il risultato dentro `/home/egissi/.local/share/`

Crea un container toolbox con immagine Ubuntu:
`toolbox create --image quay.io/toolbx-images/ubuntu-toolbox:22.04 arubasign`

Entra dentro e installa Java, SWT ed il gestore delle carte:
```bash
toolbox enter arubasign
sudo apt update
sudo apt upgrade
sudo apt install default-jdk libswt* pcscd libpcsclite1 pcsc-tools libccid python3
```

Su Fedora installa:
`sudo dnf install pcsc-tools pcsc-lite java-openjdk`

In Fedora corrisponderebbe a:
`sudo dnf install java-latest-openjdk eclipse-swt pcsc-tools`

Poi lancia lo script installazione da dentro il toolbox:
`/home/egissi/.local/share/ArubaSign-latest-LINUX/ArubaSign-23.0.1/users/install.sh`

Cancella il file `ArubaSign.desktop` da `/home/egissi/Scrivania/`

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

ArubaSign ha bisogno di X11 per riconoscere il trascinamento dei files da firmare.

## FDS

Crea un toolbox chiamato `fds`

Scarica FDS da [link](https://github.com/firemodels/test_bundles/releases/tag/FDS_TEST)

Installa FDS in `/home/egissi/.local/share/FDS`

Crea in `/home/egissi/.bashrc.d/` il file `fds.bashrc`:

```
if [ -f /run/.toolboxenv ]; then
    source /run/.containerenv
    if [[ $name = "fds" ]]; then

        ulimit -s unlimited
        ulimit -v unlimited

        source /home/egissi/.local/share/FDS/bin/FDS6VARS.sh
        source /home/egissi/.local/share/FDS/bin/SMV6VARS.sh
        export OMP_NUM_THREADS=1

        #export I_MPI_SHM_LMT=shm
        #export FI_LOG_LEVEL=debug
        #export FI_PROVIDER=tcp

        #alias fds_git='/home/egissi/github/firemodels/fds/Build/mpi_gnu_linux_64/fds_mpi_gnu_linux_64'
        #alias fds_db_git='/home/egissi/github/firemodels/fds/Build/mpi_gnu_linux_64_db/fds_mpi_gnu_linux_64_db'

        alias clean_fds='rm *end *smv *q *csv *err *out *sz *s3d *bf *sf *prt5 *txt *sb *log *slog *sinfo *binfo *ge *ini *be *~'
        #alias clean_make='rm *o *mod *~'

    fi
fi
```

Entra nel toolbox `fds`: `toolbox enter fds`

Installa le librerie che servono per Smokeview:
`sudo dnf install libglvnd-glx mesa-libGLU`

Per trovare i pacchetti che contengono le librerie mancanti puoi usare:

```
ldd ~/.local/share/FDS/smvbin/smokeview
dnf whatprovides libGLU.so.1 libGL.so.1
```

A questo punto `fds` e `smokeview` dovrebbero funzionare nel toolbox.

## Flatpak aliases

```
qgis() {
    flatpak run org.qgis.qgis "$@"
}
export -f qgis

qgis_process() {
    flatpak run --command=qgis_process org.qgis.qgis "$@"
}
export -f qgis_process
```

### Installazione con `dnf`

gnome-tweaks: non esiste il flatpak?

gnome-boxes: altimenti non funziona la redirezione dell'usb

