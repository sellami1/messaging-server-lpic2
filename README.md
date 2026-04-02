# Messagerie Server Lab

Lab de mise en place d’un serveur de messagerie sous Ubuntu Server avec **Postfix** pour le SMTP et **Dovecot** pour le POP3.

## Objectifs

- Installer et configurer un serveur SMTP avec Postfix
- Configurer un serveur POP3 avec Dovecot
- Comprendre le fonctionnement d’un système de messagerie
- Tester l’envoi et la réception d’e-mails en local
- Analyser les logs pour diagnostiquer les problèmes

## Architecture du lab

- OS : Ubuntu Server
- Serveur mail : Postfix
- Serveur POP3 : Dovecot
- Clients : utilisateurs locaux `user1` et `user2`

## Partie A: Configuration de Postfix

### 1. Installation

```bash
sudo apt update
sudo apt install postfix -y
```

Pendant l’installation:

- Type: Internet Site
- Nom de domaine: `trainux.org`

### 2. Création des utilisateurs

```bash
sudo adduser user1
sudo adduser user2
```

### 3. Configuration du firewall

```bash
sudo iptables -A INPUT -p tcp --dport 25 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 110 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 143 -j ACCEPT
sudo iptables -L
```

### 4. Configuration de Postfix

Modifier `/etc/postfix/main.cf` et ajouter ou ajuster:

```conf
myhostname = mail.trainux.org
mydomain = trainux.org
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8
inet_interfaces = all
inet_protocols = ipv4
home_mailbox = Maildir/
```

### 5. Redémarrage du service

```bash
sudo systemctl restart postfix
sudo systemctl status postfix
```

### 6. Test SMTP avec Telnet

```bash
telnet localhost 25
```

Exemple de test:

```text
HELO trainux.org
MAIL FROM: user1@trainux.org
RCPT TO: user2@trainux.org
DATA
Subject: Test mail

Bonjour, ceci est un test.
.
QUIT
```

### 7. Vérification des logs

```bash
sudo tail -f /var/log/mail.log
```

Vérifier:

- acceptation du message
- livraison réussie

## Partie B: Configuration de Dovecot

### 1. Installation

```bash
sudo apt install dovecot-pop3d mailutils -y
```

### 2. Configuration principale

Modifier `/etc/dovecot/dovecot.conf`:

```conf
protocols = pop3
```

### 3. Configuration Maildir

Modifier `/etc/dovecot/conf.d/10-mail.conf`:

```conf
mail_location = maildir:~/Maildir
```

### 4. Configuration de l’authentification

Modifier `/etc/dovecot/conf.d/10-auth.conf`:

```conf
disable_plaintext_auth = no
auth_mechanisms = plain login
```

### 5. Configuration du service auth

Modifier `/etc/dovecot/conf.d/10-master.conf`:

```conf
service auth {
	user = postfix
	group = postfix
}
```

### 6. Redémarrage de Dovecot

```bash
sudo systemctl restart dovecot
sudo systemctl status dovecot
```

## Tests pratiques

### Test 1: Vérifier les ports ouverts

```bash
netstat -tulnp | grep -E "25|110"
```

Résultat attendu:

- port 25 pour SMTP
- port 110 pour POP3

### Test 2: Vérifier la réception mail

```bash
ls /home/user2/Maildir/new
```

Si un mail est reçu, un fichier doit apparaître.

### Test 3: Connexion POP3 avec Telnet

```bash
telnet localhost 110
USER user2
PASS password
LIST
RETR 1
QUIT
```

### Test 4: Envoi via mailutils

```bash
echo "Test mail" | mail -s "Sujet" user2
```

### Test 5: Client de messagerie

Configurer Thunderbird ou un client équivalent avec:

- SMTP: localhost, port 25
- POP3: localhost, port 110
- utilisateur: `user1` ou `user2`

## Erreurs fréquentes

- Mail non reçu: vérifier que `Maildir` existe et que Postfix écrit bien dans ce répertoire
- Connexion refusée: vérifier le firewall et les règles `iptables`
- Authentification en échec: vérifier la configuration Dovecot
- Mail bloqué: vérifier la configuration de Postfix dans `main.cf`

## Questions de réflexion

1. Quelle est la différence entre SMTP et POP3?
2. Pourquoi utilise-t-on Maildir au lieu de mbox?
3. Quel est le rôle de Postfix?
4. Quel est le rôle de Dovecot?
5. Pourquoi l’analyse des logs est-elle essentielle?

## Référence

Le contenu de ce README est basé sur le document de lab `LPIC2_Lab_Serveur_de_messagerie.md`.
