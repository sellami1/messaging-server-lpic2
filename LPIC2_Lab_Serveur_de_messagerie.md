# Master DevOps

# Module Optionnel : LPIC

# Lab : Mise en place d’un serveur de messagerie

# (Postfix + Dovecot)

**1. Objectifs du TP**
À la fin de ce lab, l’étudiant sera capable de :
- Installer et configurer un serveur SMTP avec Postfix
- Configurer un serveur POP3 avec Dovecot
- Comprendre le fonctionnement d’un système de messagerie
- Tester l’envoi et la réception d’emails en local
- Analyser les logs pour diagnostiquer les problèmes
**2. Architecture du Lab**
- OS : Ubuntu Server
- Serveur mail : Postfix
- Serveur POP3 : Dovecot
- Clients : utilisateurs locaux (user1, user2)
**Partie A : Configuration de Postfix (SMTP)
1. Installation de Postfix**
sudo apt update
sudo apt install postfix -y
Pendant l’installation :
- Type : **Internet Site**
- Nom de domaine : trainux.org
**2. Création des utilisateurs**
sudo adduser user
sudo adduser user
Ces utilisateurs vont envoyer et recevoir des emails.


**3. Configuration du firewall (iptables)**
sudo iptables -A INPUT -p tcp --dport 25 - j ACCEPT # SMTP
sudo iptables -A INPUT -p tcp --dport 110 - j ACCEPT # POP
sudo iptables -A INPUT -p tcp --dport 143 - j ACCEPT # IMAP
**Vérification :**
sudo iptables -L
**4. Configuration de Postfix**
Éditer :
sudo nano /etc/postfix/main.cf
**Ajouter/modifier :**
myhostname = mail.trainux.org
mydomain = trainux.org
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127 .0.0.0/
inet_interfaces = all
inet_protocols = ipv
home_mailbox = Maildir/
**5. Redémarrer le service**
sudo systemctl restart postfix
sudo systemctl status postfix
**6. Test SMTP avec Telnet**
telnet localhost 25
**Exemple de test :**
HELO trainux.org
MAIL FROM: user1@trainux.org
RCPT TO: user2@trainux.org
DATA
Subject: Test mail


Bonjour ceci est un test
.
QUIT

**6. Vérification des logs**
sudo tail -f /var/log/mail.log
**Vérifier :**
- acceptation du message
- livraison réussie
**Partie B : Configuration de Dovecot (POP3)
1. Installation**
sudo apt install dovecot-pop3d mailutils -y
**2. Configuration principale**
sudo nano /etc/dovecot/dovecot.conf
Modifier :
protocols = pop
**3. Configuration Maildir**
sudo nano /etc/dovecot/conf.d/10-mail.conf
Modifier :
mail_location = maildir:~/Maildir
**4. Configuration authentification**
sudo nano /etc/dovecot/conf.d/10-auth.conf
Modifier :
disable_plaintext_auth = no
auth_mechanisms = plain login
**5. Configuration du service auth**
sudo nano /etc/dovecot/conf.d/10-master.conf
Modifier :


service auth {
user = postfix
group = postfix
}

**6. Redémarrer Dovecot**
sudo systemctl restart dovecot
sudo systemctl status dovecot
**Tests pratiques
Test 1 : Vérifier les ports ouverts**
netstat -tulnp | grep - E "25|110"
**Résultat attendu :**
- port 25 (SMTP)
- port 110 (POP3)
**Test 2 : Vérifier réception mail (Maildir)**
ls /home/user2/Maildir/new
Si mail reçu → fichier présent
**Test 3 : Connexion POP3 avec Telnet**
telnet localhost 110
USER user
PASS password
LIST
RETR 1
QUIT
**Test 4 : Envoi via mailutils**
echo "Test mail" | mail -s "Sujet" user
**Test 5 : Client de messagerie (Thunderbird)
Configurer :**
- SMTP : localhost (port 25)
- POP3 : localhost (port 110)
- user : user1 / user


**Tester :**

- envoi
- réception
**Erreurs fréquentes
Problème Cause Solution**
Mail non reçu Maildir absent maildirmake ~/Maildir
Connexion refusée Firewall vérifier iptables
Auth échoue mauvaise config auth vérifier dovecot
Mail bloqué postfix mal configuré vérifier main.cf
**Questions de réflexion**
1. Quelle est la différence entre SMTP et POP3?
2. Pourquoi utilise-t-on Maildir au lieu de mbox?
3. Quel est le rôle de Postfix?
4. Quel est le rôle de Dovecot?
5. Pourquoi analyser les logs est essentiel?


