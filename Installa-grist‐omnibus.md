Installa Debian netinst, con sudoer egissi
Installa podman:
sudo apt -y install podman

Edita podman registries:
sudo nano /etc/containers/registries.conf

inserisci:
unqualified-search-registries = ['docker.io', 'quay.io', 'registry.fedoraproject.org']

