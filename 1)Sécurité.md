# 1.1) SSH

1)Création de l’utilisateur sur le serveur OVH 
   -adduser  « name »   alexandre             
   -Passwd « password » ******                   

2)Création du compte prof                  
   -adduser   vvandens                  
   -Passwd   *********                        
   -Editer fichier ‘/etc/sudoers’ en ajoutant la ligne :                   
   ‘vvandens ALL=(ALL) ALL’ après la même ligne root                      
   -Se connecter au compte vvandens et ajouter dans ‘/home/vvandens/.ssh’                       
    la clé publique fournit par la prof dans moodle                     

3)Génération de la clé chiffrer pour l’accès à notre compte                   
   -Tapez la commande ‘ssh-keygen –t rsa –b 4096’                         
   -Tapez  la commande ‘ssh-copy-id –i  ~/.ssh/id_rsa.pub ‘                              
   -Editer le fichier ‘/etc/ssh/sshd_config’ modifier ‘PasswordAuthentification yes’ en ‘PasswordAuthentification no’ et
   ‘permitRootLogin yes’ en ‘permitRootLogin no’                                 
   -Pour les deux dossiers ‘.ssh’ (prof et vous) changer les permissions en tapant ‘chmod 0600 ~/.ssh/*’ sur chaque compte             
   -Redemarrer service SSH tapez ‘sudo service sshd restart’           

# 1.2) Fail2Ban

Fail2Ban, en deux mots, c’est un petit utilitaire qui permet de configurer le parefeu iptables de Linux à la volée. Vous lui donnez une liste de règles, lesquelles lui permettent de détecter si quelqu’un tente de bruteforcer votre SSH, de vous faire un DoS sur Apache etc, et à la volée, Fail2Ban prend les mesures qui s’imposent pour vous prémunir de ces attaques.

## Notre configuration:

![](https://github.com/AlexandreLefevre/ProjectReseau/blob/master/IMG/3.PNG)

![](https://github.com/AlexandreLefevre/ProjectReseau/blob/master/IMG/2.PNG)

![](https://github.com/AlexandreLefevre/ProjectReseau/blob/master/IMG/1.PNG)