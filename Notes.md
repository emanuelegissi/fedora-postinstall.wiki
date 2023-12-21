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

## Fedora Silverblue overlay

NetworkManager-fortisslvpn-gnome: come fare altrimenti?

gnome-tweaks: non esiste il flatpak?

gnome-boxes: altimenti non funziona la redirezione dell'usb

chirp: da toolbox non accede al dev

# Connessione vpn dipvvf

Solo da riga di comando.

`$ sudo openfortivpn -c /etc/openfortivpn/config`

con il file di configurazione così:

```
host = vpnext.dipvvf.it
port = 443
username = emanuele.gissi@dipvvf.it
password = ...
```