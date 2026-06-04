This activity has been created as part of the 42 curriculum by ajlidi

Born2beRoot:

📚 Sommaire
• Objectif du projet
• Environnement utilisé
• Machine virtuelle
• Partitionnement LVM
• Sécurisation du système
• Gestion des utilisateurs
• Politique des mots de passe
• Configuration sudo
• SSH et accès distant
• Firewall UFW
• AppArmor
• Script de monitoring
• Commandes utiles pour la soutenance
• Fichiers rendus

🎯 Objectif du projet

Born2beRoot m'a permis de configurer un serveur Debian sécurisé dans une machine virtuelle, sans interface graphique. J'ai mis en place :

• Un partitionnement chiffré avec LVM
• Une politique stricte de mots de passe
• Un accès SSH sécurisé sur le port 4242
• Un firewall UFW
• Un script de monitoring automatisé avec cron

🛠️ Environnement utilisé

| Élément | Configuration |
|---------|---------------|
| Hyperviseur | VirtualBox 7.x |
| OS | Debian 13 (Bookworm) |
| Interface graphique | Aucune (serveur minimal) |
| Firewall | UFW |
| Sécurité | AppArmor |
| Accès distant | SSH (port 4242) |
| Monitoring | Bash + cron + wall |

🖥️ Machine virtuelle

Configuration matérielle :

• RAM : 1024 Mo
• Disque : 20 Go (dynamique, chiffré)
• Réseau : NAT avec redirection de port (4242 → 4242)

L'installation s'est faite en mode expert pour maîtriser chaque étape, notamment le partitionnement.

💾 Partitionnement LVM

Structure des partitions sur /dev/sda :


sda
├── sda1         500M    /boot (ext4, non chiffré)
└── sda2         30.3G   partition chiffrée (LUKS)
    └── LVMGroup (groupe de volumes)
        ├── root     10G     /
        ├── swap     2.3G    [SWAP]
        ├── home     5G      /home
        ├── var      3G      /var
        ├── srv      3G      /srv
        ├── tmp      3G      /tmp
        └── var-log  4G      /var/log


Vérification :

lsblk

🔐 Sécurisation du système

Mesures appliquées :

• ✅ Chiffrement complet du disque (sauf /boot)
• ✅ Connexion root via SSH désactivée
• ✅ Utilisation de sudo obligatoire pour les tâches admin
• ✅ Logs sudo conservés dans /var/log/sudo/
• ✅ AppArmor actif au démarrage
• ✅ UFW activé avec règles minimales

👤 Gestion des utilisateurs

Mon utilisateur principal : <ajlidi>

Groupes d'appartenance :

groups <ajlidi>
Résultat : <ajlidi> sudo user42

Commandes utilisées :

Créer un utilisateur
sudo adduser nouveauuser

Créer le groupe user42
sudo groupadd user42

Ajouter un utilisateur à un groupe
sudo usermod -aG user42 <ajlidi>
sudo usermod -aG sudo <ajlidi>


🔑 Politique des mots de passe
Configuration dans /etc/login.defs


PASSMAXDAYS   30      # Expiration après 30 jours
PASSMINDAYS   2       # Changement interdit avant 2 jours
PASSWARNAGE   7       # Avertissement 7 jours avant expiration


Configuration dans /etc/pam.d/common-password


password requisite pampwquality.so retry=3 \
    minlen=10 \
    ucredit=-1 \
    dcredit=-1 \
    lcredit=-1 \
    maxrepeat=3 \
    rejectusername \
    difok=7 \
    enforceforroot


| Règle | Description |
|-------|-------------|
| minlen=10 | Minimum 10 caractères |
| ucredit=-1 | Au moins 1 majuscule |
| dcredit=-1 | Au moins 1 chiffre |
| lcredit=-1 | Au moins 1 minuscule |
| maxrepeat=3 | Max 3 caractères identiques consécutifs |
| rejectusername | Le login ne peut pas apparaître dans le mdp |
| difok=7 | 7 caractères différents de l'ancien mdp |

Vérification :

sudo chage -l <ajlidi>


⚙️ Configuration sudo

Fichier /etc/sudoers.d/sudoconfig :


Defaults    passwdtries=3
Defaults    badpassmessage="Mot de passe incorrect. Réessayez."
Defaults    logfile="/var/log/sudo/sudo.log"
Defaults    loginput, logoutput
Defaults    iologdir="/var/log/sudo"
Defaults    requiretty
Defaults    securepath="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"


| Option | Effet |
|--------|-------|
| passwdtries=3 | 3 tentatives max |
| requiretty | Sudo uniquement depuis un terminal |
| loginput, logoutput | Archive les entrées/sorties |

🌐 SSH et accès distant
Configuration /etc/ssh/sshdconfig


Port 4242
PermitRootLogin no
PasswordAuthentication yes


Connexion depuis l'hôte


ssh <ajlidi>@localhost -p 4242


Vérification du service


sudo systemctl status ssh


🧱 Firewall UFW


État actuel
sudo ufw status verbose

Règles configurées
Status: active

To                         Action      From
--                         ------      ----
4242                       ALLOW       Anywhere
4242 (v6)                  ALLOW       Anywhere (v6)


Commandes utiles :


sudo ufw allow 4242      # Autoriser un port
sudo ufw delete allow 80 # Supprimer une règle
sudo ufw enable          # Activer
sudo ufw disable         # Désactiver


🛡️ AppArmor

AppArmor est un module de sécurité Linux qui limite les actions des programmes.


Vérifier le statut
sudo aa-status

Résultat attendu : profils chargés en mode "enforce"


📜 Script de monitoring

Le script /usr/local/bin/monitoring.sh affiche toutes les 10 minutes :


#Architecture: Linux <hostname> 6.1.0-xx-amd64 ...
#CPU physical: 1
#vCPU: 1
#Memory Usage: 512/1024MB (50.00%)
#Disk Usage: 2.5/30Gb (8%)
#CPU load: 12.5%
#Last boot: 2024-XX-XX XX:XX
#LVM use: yes
#Connections TCP: 1 ESTABLISHED
#User log: 1
#Network: IP XX.XX.XX.XX (XX:XX:XX:XX:XX:XX)
#Sudo: 42 cmd


Automatisation avec cron


sudo crontab -e


Ligne ajoutée :


/10    * /usr/local/bin/monitoring.sh


Arrêter/relancer le monitoring


Stopper temporairement (sans supprimer la règle)
sudo systemctl stop cron

Relancer
sudo systemctl start cron


🧪 Commandes utiles pour la soutenance

| Vérification | Commande |
|--------------|----------|
| Partitions | lsblk |
| OS | cat /etc/os-release |
| Hostname | hostnamectl |
| Utilisateurs | cat /etc/passwd |
| Groupes | groups <user> |
| SSH | sudo systemctl status ssh |
| UFW | sudo ufw status |
| AppArmor | sudo aa-status |
| Politique mdp | sudo chage -l <user> |
| Logs sudo | ls /var/log/sudo/ |
| Cron | sudo crontab -l |

Modifier le hostname


sudo hostnamectl set-hostname nouveaunom
sudo reboot


📄 Fichiers rendus


born2beroot/
├── signature.txt    # SHA1 du fichier .vdi
└── README.md        # Ce fichier


Générer la signature :


sha1sum <ajlidi>.vdi > signature.txt


Projet réalisé dans le cadre du cursus 42.
