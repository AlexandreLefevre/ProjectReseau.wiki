# Evolution du projet
## Mission 1 : 
- Nous avons créé notre github où nous feront un wiki et nous déposerons les configurations utilisées. 

- Nous avons sécurisés nos VPS grâce a Fail2Ban (La config se trouve sur notre github) ainsi qu’avec les clefs d’authentification. Vps refusent l'accès SSH(root).

- Nous avons créé un DNS :      
a) Un fichier name.conf : Reprenant les includes des configurations plus comme option, local et zone.   
b) Un fichier name.conf.option : Il contient l’accesList qui permet les requêtes envoyés par les adresses ip spécifiques (les nôtres).     
c) Un fichier name.conf.local : Il va spécifier si c’est un employé accède au services ou un client.     
d) Un fichier name.conf.zone : pour spécifier les différentes zones (Employe, Client ..).     
- Un docker hub à été mis en place et est en lien avec notre github.     
- Nous avons créé une db qui reprend le nom de domaine avec les adresses des différents services proposé tel que mail, Voip, Web. Il y aussi un fichier qui spécifie que c’est en intranet.     
- Un docker file qui permet de faire tourner le DNS.     
- B2B et le www ont été spécifier.(Ou les trouver par adresse ip)     

## Mission 2 : 
