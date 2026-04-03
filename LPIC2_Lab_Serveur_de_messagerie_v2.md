# Master DevOps

## Module optionnel: LPIC

## Lab: Mise en place d'un serveur de messagerie

### Postfix + Dovecot

## 1. Objectifs du TP

A la fin de ce lab, l'etudiant sera capable de:

- Installer et configurer un serveur SMTP avec Postfix
- Configurer un serveur POP3 avec Dovecot
- Comprendre le fonctionnement d'un systeme de messagerie
- Tester l'envoi et la reception d'emails en local
- Analyser les logs pour diagnostiquer les problemes

## 2. Architecture du lab

- OS: Ubuntu Server
- Serveur mail: Postfix
- Serveur POP3: Dovecot
- Clients: utilisateurs locaux (`user1`, `user2`)

## Partie A - Configuration de Postfix (SMTP)

### 1. Installation de Postfix

```bash
sudo apt update
sudo apt install postfix -y
```

Pendant l'installation:

- Type: `Internet Site`
- Nom de domaine: `trainux.org`

### 2. Creation des utilisateurs

```bash
sudo adduser user1
sudo adduser user2
```

Ces utilisateurs vont envoyer et recevoir des emails.

### 3. Configuration du firewall (iptables)

```bash
sudo iptables -A INPUT -p tcp --dport 25 -j ACCEPT   # SMTP
sudo iptables -A INPUT -p tcp --dport 110 -j ACCEPT  # POP3
sudo iptables -A INPUT -p tcp --dport 143 -j ACCEPT  # IMAP
```

Verification:

```bash
sudo iptables -L
```

### 4. Configuration de Postfix

Editer:

```bash
sudo nano /etc/postfix/main.cf
```

Ajouter/modifier:

```ini
myhostname = mail.trainux.org
mydomain = trainux.org
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8
inet_interfaces = all
inet_protocols = ipv4
home_mailbox = Maildir/
```

### 5. Redemarrer le service

```bash
sudo systemctl restart postfix
sudo systemctl status postfix
```

### 6. Test SMTP avec Telnet

```bash
telnet localhost 25
```

Exemple de test:

```txt
HELO kadhemtrainux.org
MAIL FROM:<user1@kadhemtrainux.org>
RCPT TO:<user2@kadhemtrainux.org>
DATA
Subject: Test mail

Bonjour, ceci est un test.
.
QUIT
```

### 7. Verification des logs

```bash
sudo tail -f /var/log/mail.log
```

Verifier:

- Acceptation du message
- Livraison reussie

## Partie B - Configuration de Dovecot (POP3)

### 1. Installation

```bash
sudo apt install dovecot-pop3d mailutils -y
```

### 2. Configuration principale

Editer:

```bash
sudo nano /etc/dovecot/dovecot.conf
```

Modifier:

```ini
protocols = pop3
```

### 3. Configuration Maildir

Editer:

```bash
sudo nano /etc/dovecot/conf.d/10-mail.conf
```

Modifier:

```ini
mail_location = maildir:~/Maildir
```

### 4. Configuration de l'authentification

Editer:

```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

Modifier:

```ini
disable_plaintext_auth = no
auth_mechanisms = plain login
```

### 5. Configuration du service auth

Editer:

```bash
sudo nano /etc/dovecot/conf.d/10-master.conf
```

Verifier ou adapter le bloc:

```ini
service auth {
	user = postfix
	group = postfix
}
```

### 6. Redemarrer Dovecot

```bash
sudo systemctl restart dovecot
sudo systemctl status dovecot
```

## Tests pratiques

### Test 1 - Verifier les ports ouverts

```bash
netstat -tulnp | grep -E "25|110"
```

Resultat attendu:

- Port 25 (SMTP)
- Port 110 (POP3)

### Test 2 - Verifier la reception des mails (Maildir)

```bash
ls /home/user2/Maildir/new
```

Si un mail est recu, un fichier doit etre present.

### Test 3 - Connexion POP3 avec Telnet

```bash
telnet localhost 110
USER user2
PASS <mot_de_passe>
LIST
RETR 1
QUIT
```

### Test 4 - Envoi via mailutils

```bash
echo "Test mail" | mail -s "Sujet" user2
```

### Test 5 - Client de messagerie (Thunderbird)

Configurer:

- SMTP: localhost (port 25)
- POP3: localhost (port 110)
- Utilisateur: `user1` / `user2`

Tester:

- Envoi
- Reception

## Erreurs frequentes

| Probleme | Cause probable | Solution |
| --- | --- | --- |
| Mail non recu | Maildir absent | `maildirmake ~/Maildir` |
| Connexion refusee | Firewall bloque | Verifier `iptables` |
| Authentification echoue | Mauvaise config auth | Verifier la configuration Dovecot |
| Mail bloque | Postfix mal configure | Verifier `main.cf` |

## Questions de reflexion

1. Quelle est la difference entre SMTP et POP3?
2. Pourquoi utilise-t-on Maildir au lieu de mbox?
3. Quel est le role de Postfix?
4. Quel est le role de Dovecot?
5. Pourquoi analyser les logs est-il essentiel?
