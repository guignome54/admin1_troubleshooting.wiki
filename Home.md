# Outils utilisés

### Ifconfig
La commande `ifconfig` affiche les informations sur les interfaces réseau de votre système, y compris les adresses IP, les adresses MAC, et d'autres paramètres. Cela peut être utile pour vérifier si l'interface réseau de votre machine a l'adresse IP correcte et si elle est en état de fonctionnement.

### Ping
La commande `ping` est utilisée pour vérifier la connectivité entre l'hôte local et une adresse IP distante. Dans le contexte du dépannage DNS, `ping` peut être utilisé pour vérifier si une machine distante est accessible via son adresse IP ou si l'hôte a accès à internet. `Ping` utilise l'adresse IP directe, pas le nom de domaine.

### Dig
La commande `dig` permet d'interroger les serveurs DNS pour obtenir des informations sur les enregistrements DNS d'un domaine spécifique. Cela peut être très utile pour diagnostiquer des problèmes liés à la résolution de noms.

### Wireshark
Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. Mon utilisation : J'ai utilisé Wireshark pour analyser les informations que faisait passer le serveur DHCP au client1 et remarquer qu'il n'y a pas l'adresse IP du serveur DNS.

---

## Situation 1

### Collecte des symptômes
Après avoir lancé la simulation et activé les services DHCP et DNS, je procède à un test de connectivité Internet avec le client1. Pour cela, j'utilise la commande `ping` avec l'adresse IP `8.8.8.8`. Une fois cette étape réussie, j'entreprends un second test de connectivité en utilisant la commande `ping` avec une URL (`www.google.com`), ce qui oblige le client à passer par le serveur DNS pour vérifier son bon fonctionnement. Malheureusement, ce dernier test échoue, indiquant un problème lié au DNS.

```bash
ping 8.8.8.8
ping www.google.com
fin de déterminer à quel serveur DNS le client1 est connecté, j'examine le fichier /etc/resolv.conf. Une observation attentive révèle qu'aucun serveur DNS n'a été attribué, suggérant que le serveur DHCP n'a pas fourni cette information.

Description du problème
Dans le but d'analyser le problème relatif au DNS, une approche consiste à recourir à Wireshark afin de vérifier si le serveur DHCP transmet toutes les informations réseau nécessaires lorsqu'un client sollicite une adresse IP, notamment l'adresse IP du serveur DNS. Pour ce faire, il est impératif de lancer une capture du réseau à l'aide de Wireshark et de renouveler la demande d'adresse IP auprès du serveur DHCP en utilisant la commande dhclient -r ensuite dhclient. Suite à cette démarche, l'analyse des données capturées avec Wireshark révèle de manière manifeste que le serveur DHCP ne transmet aucune information relative au DNS.

Proposition de solution
Pour résoudre ce problème où le serveur DHCP ne transmet pas l'IP du serveur DNS du réseau, il suffit d'ajouter la ligne suivante : option domain-name-servers 192.168.0.1; dans le fichier /etc/dhcp/dhcpd.conf, au niveau des informations fournies par le serveur. Cette petite ligne de code permet de dire que l’IP du serveur DNS sur le réseau est 192.168.0.1. Après cela, nous avons redémarré la machine DHCP et effectué un nouveau ping depuis le client-1 vers www.google.com et celui-ci a abouti.

bash
ping www.google.com
Situation 2
Collecte des symptômes
Après le démarrage de la simulation et des services DHCP, DNS, et SOA, j'ai procédé à un test rapide avec le client1 pour confirmer sa connexion à Internet et vérifier le bon fonctionnement du serveur DNS en utilisant la commande ping avec l'adresse IP www.google.com. Par la suite, le client a signalé une difficulté d'accès au site intranet de l'entreprise. Afin de vérifier cette situation, j'ai effectué un ping vers le site www.formation.lab, et il semble qu'il y ait effectivement un problème de résolution pour cette URL spécifique.

Description du problème
Il est évident dans cette observation que le DNS ne fournit pas l'adresse IP correcte, donnant l'impression qu'il n'est pas configuré pour la zone formation.lab. En théorie, cette zone devrait aiguiller la requête vers le SOA, qui détermine quelle adresse IP doit être renvoyée en réponse. Cependant, le comportement actuel du DNS suggère qu'il peut y avoir une configuration incorrecte ou une absence de liaison adéquate entre le serveur DNS et la zone SOA pour la résolution de noms dans la zone formation.lab.

Proposition de solution
Afin de remédier à ce problème, il est nécessaire de modifier la configuration du serveur DNS pour inclure la zone formation.lab. Cela permettra de diriger les requêtes vers le serveur SOA, assurant ainsi un traitement adéquat de la demande et la fourniture de la bonne adresse IP sollicitée. La modification doit être apportée dans le fichier /etc/bind/named.conf, en ajoutant le code suivant qui spécifie que toute requête vers cette zone doit être redirigée vers le SOA, dont l'adresse est 192.168.0.2 :

bash
zone "formation.lab" {
    type master;
    file "/etc/bind/db.formation.lab";
};
Une fois cela fait, on peut relancer le serveur DNS avec la commande named -g, pour ensuite refaire un ping avec le client vers l’intranet. On remarque alors que la connexion se passe bien et on peut le vérifier aussi avec la commande nslookup qui nous renvoie bien avec l'adresse IP du serveur www.

bash
ping www.formation.lab
nslookup www.formation.lab
Situation 3
Collecte des symptômes
Suite au démarrage de la simulation et à l'activation des services DHCP et DNS, lors de la tentative de mise en route du serveur SOA, il est apparu que la zone formation.lab n'a pas pu s'initialiser correctement. Ce constat suggère un problème potentiel lié à la configuration ou au fonctionnement du serveur SOA dans le contexte de la zone formation.lab.

Description du problème
Suite à cela, j'ai examiné le fichier contenant la zone dans /etc/bind/formation.lab. Après analyse, j'ai remarqué quelques petites erreurs. La première était l'absence de point à la fin du domaine. Ce point est crucial pour indiquer à la zone que le domaine est terminé. La deuxième erreur était à la ligne @ IN MX 10 mail, il est important de préciser le nom complet du domaine donc, la ligne doit être modifiée par ceci: @ IN MX 10 mail.formation.lab..

Proposition de solution
Lorsque l'on modifie ces derniers points dans le fichier, on peut relancer le SOA grâce à la commande named -g et on peut s'apercevoir qu'il démarre correctement.

On peut aussi vérifier grâce à la commande nslookup effectuée sur le client et grâce à un ping pour vérifier la connectivité.

bash
nslookup www.formation.lab
ping www.formation.lab

N'oubliez pas d'ajouter les images correspondantes aux endroits indiqués par `image`. Vous pouvez les insérer en utilisant la syntaxe suivante pour les images en Markdown :

```markdown
![Description de l'image](chemin/vers/image.png)
Cela devrait vous donner une structure claire et bien organisée pour votre documentation sur GitHub. Si vous avez d'autres questions ou besoin d'aide supplémentaire, n'hésitez pas à demander !

