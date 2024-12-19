Ladrière
Guillaume
19/12/2024
2TL1

# Outils Utilisés

### Ifconfig
La commande `ifconfig` affiche des informations sur les interfaces réseau de votre système, telles que les adresses IP, les adresses MAC, et d'autres paramètres. Cela peut être utile pour vérifier si l'interface réseau de votre machine a l'adresse IP correcte et si elle fonctionne correctement.
![image](https://github.com/user-attachments/assets/557c147f-cd92-4efe-9ba4-2bb35ed51093)


### Ping
La commande `ping` est utilisée pour vérifier la connectivité entre l'hôte local et une adresse IP distante. Dans le contexte du dépannage DNS, `ping` peut être utilisé pour vérifier si une machine distante est accessible via son adresse IP ou si l'hôte a accès à Internet. `Ping` utilise l'adresse IP directe, pas le nom de domaine.
![image](https://github.com/user-attachments/assets/a871caef-b1ac-4c0a-bfc7-8500ee40f94b)

### Dig
La commande `dig` permet d'interroger les serveurs DNS pour obtenir des informations sur les enregistrements DNS d'un domaine spécifique. Cela peut être très utile pour diagnostiquer des problèmes liés à la résolution de noms.

### Wireshark
Cette application permet d'analyser les paquets envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. J'ai utilisé Wireshark pour analyser les informations transmises par le serveur DHCP au client1 et remarquer qu'il n'y avait pas l'adresse IP du serveur DNS.
![image](https://github.com/user-attachments/assets/554aded3-5fa2-45a2-8de0-428a1e270134)

---

# DNS situation 1

## Identification du problème

ping 8.8.8 : OK
ping www.google.com : NO
ping 192.168.0.3 : OK
ping soa.woodytoys.lab : NO
NO : Temporary failure in name resolution

Au vu des résultats obtenus je pense que le problème est un problème soit au niveau du soa ou du resolver.

## Collecte des symptomes

dig www.woodytoys.lab sur un host, on ne recoit pas d'ip donc c'est un problème de dns.
![image](https://github.com/user-attachments/assets/07b48ac7-10bd-4cca-b64a-8afaaa55ce77)

Sur wireshark on constate que lorsqu'on performe le dig ci-dessus on reçcoit un refused. Ce qui veut dire que notre résolveur refuse et donc il faut voir dans la configuration de celui-ci.
![image](https://github.com/user-attachments/assets/79323c28-cfd1-44f7-af00-d778f628e73c)

log du resolveur : 
![image](https://github.com/user-attachments/assets/ccc5c6c3-b52c-4073-99a1-b05e3b7beca0)
On constate qu'on reçoit un denied (allow-quiery did not match). Il faut donc aller regarder notre allow-query/recursion dans le fichier de logs  de celui-ci.

## Erreur 

On peut constater que notre allow-recursion permet au réseau 192.168.1.0 d'accéder au réseau. Cependant, notre réseau est le réseau 192.168.0.0.
![image](https://github.com/user-attachments/assets/e84b05bb-2b00-423d-b75c-2a79dcc74a39)

## Solution

Il faut donc remplacer 192.168.1.0 par 192.168.0.0 pour avoir un resolver fonctionnel. Une fois cette étape faite, on peut constater que notre client peut accéder à notre site sans aucun problème.
![image](https://github.com/user-attachments/assets/4fc456a8-2a86-4e37-a83c-d9e61aac809d)

# DNS situation 2

## Identification du problème
ping 8.8.8.8 : OK
ping www.google.com : OK
ping 192.168.0.5 : OK
ping mail.woodytoys.lab : NO

On peut déduire que le problème vient surement du coté du réseau local woodytoys car tout fonctionne bien, on peut ping vers l'extérieur mais seulement le ping sur un nom de domaine interne ne fonctionne pas. Ou c'est peut être un problème au niveau du résolveur.

## Collecte des symptômes
dig mail.woodytoys.lab, on peut constater qu'il y a un problème au niveau du domaine name et on peut également voir que mail.woodytoys.lab n'a pas d'adresse ip ou de correspondance.
![image](https://github.com/user-attachments/assets/76ef9a1d-1f6a-43b4-882d-caa965be8460)
On peut également constater que le resolver nous indique des erreurs et qu'il n'arrive pas a résoudre le réseau mail.woodytoys.lab.
![image](https://github.com/user-attachments/assets/c9217ab0-9e69-47bc-820a-98cc721e7597)

## Erreur

On peut voir que dans le listen-on du soa il manque l'ip 192.168.0.3 ce qui veut dire que le soa ne peut pas prendre les requete envoyée par le résolveur.
![image](https://github.com/user-attachments/assets/1fe3002a-80bd-4a68-859e-f10209fd6c00)

## Solution 
Il faut ajouter 192.168.0.3 dans le listen-on pour permettre au soa d'écouter le resolver et donc de répondre au demande.
![image](https://github.com/user-attachments/assets/7d05075b-4b9d-4394-aea6-ab30a60bd161)

# Situation 3

## Identification du problème
ping 8.8.8.8 : OK
ping www.google.com : OK
ping mail.woodytoys.lab : NO
name or service not known
On peut remarquer qu'il n'y a aucun problème pour accéder à l'extérieur et les machines internes sont accessibles. Cependant, on ne peut pas y avoir accès via leur domaine. Ce qui veut dire que ca peut être à cause d'un problème DNS venant du resolver ou du soa.

## Collecte des symptômes
le dig depuis le host ne fonctionne pas : 
![image](https://github.com/user-attachments/assets/6480ece1-47a5-4b5e-961c-095c3d6b565d)

le dig depuis le resolver ne fonctionne pas :
![image](https://github.com/user-attachments/assets/0cffb86f-c745-451e-9200-3a60b804948c)

Le dig depuis le soa fonctionne : 
![image](https://github.com/user-attachments/assets/0993e463-53f7-47a5-83cb-ee76c5623a70)

Ce qui veut dire qu'on a un problème de connection entre le resolver et le soa mais pas de problème de résolutions.

## Erreur

On peut constater qu'il manque un forward du resolver vers le SOA ce qui empêche le réseau d'accéder au site. Le fichier named.conf du resolver ne contient pas la zone woodytoys.lab et donc on ne peut pas rediriger le traffic.
![image](https://github.com/user-attachments/assets/4406225c-fd7c-480b-9507-b96d41682b25)

## Solution

Compléter le fichier de configuration du resolver pour qu'il inclue la zone woodytoys.lab ainsi que sa zone inverse.
![image](https://github.com/user-attachments/assets/a47b3811-3436-4ee6-b240-57bf5d231e48)

On test la configuration en regardant si nous savons nous connecter à woodytoys.lab depuis un host.
![image](https://github.com/user-attachments/assets/35cd3252-b7ee-4554-9a05-c35c49a0b0dd)
