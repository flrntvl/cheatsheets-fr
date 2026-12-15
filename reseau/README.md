# Réseau

[← Retour au sommaire](../README.md)

> Remplacez `example.com` par le nom ou l'adresse à tester.
>
> - **Windows :** les commandes marchent dans l'invite de commandes comme dans PowerShell, sauf celles marquées *(PowerShell)*. Utilisez `curl.exe` plutôt que `curl` : dans Windows PowerShell, `curl` lance une autre commande.
> - **Linux :** selon la distribution, `dig`, `nslookup` et `lsof` demandent d'installer un paquet (sur Ubuntu : `bind9-dnsutils` et `lsof`).

## Adresses IP

| Action | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Adresses IP locales | `ifconfig` | `ipconfig` | `ip a` |
| Adresse IP publique | `curl ifconfig.me` | `curl.exe ifconfig.me` | `curl ifconfig.me` |

## Tester une connexion

| Action | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Voir si une machine répond (`Ctrl C` pour arrêter) | `ping example.com` | `ping -t example.com` | `ping example.com` |
| Voir les en-têtes HTTP d'un site | `curl -I https://example.com` | `curl.exe -I https://example.com` | `curl -I https://example.com` |

## DNS

| Action | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Trouver l'adresse IP d'un nom | `nslookup example.com` | `nslookup example.com` | `nslookup example.com` |
| Résolution détaillée (durée de cache, serveur interrogé…) | `dig example.com` | `Resolve-DnsName example.com` *(PowerShell)* | `dig example.com` |
| Interroger un serveur DNS précis | `dig @1.1.1.1 example.com` | `nslookup example.com 1.1.1.1` | `dig @1.1.1.1 example.com` |
| Vider le cache DNS | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` | `ipconfig /flushdns` | `sudo resolvectl flush-caches` |

## Ports

| Action | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Ports en écoute | `sudo lsof -iTCP -sTCP:LISTEN -n -P` | `netstat -ano \| findstr LISTENING` | `sudo lsof -iTCP -sTCP:LISTEN -n -P` |
| Qui utilise le port 8080 ? | `sudo lsof -i :8080` | `netstat -ano \| findstr :8080` | `sudo lsof -i :8080` |
