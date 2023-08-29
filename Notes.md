## Configura SMB1

Aggiungi in [global] del file di configurazione /etc/samba/smb.conf:
```
# Allow SMB1
client min protocol = NT1
server min protocol = NT1
ntlm auth = ntlmv1-permitted
```


Create a toolbox container:
`toolbox create arubasign`

Enter it:
`toolbox enter arubasign` 


`sudo dnf install eclipse-swt java-latest-openjdk`
 