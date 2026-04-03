# Messaging Server Lab

Compact reference for the LPIC mail server lab using Postfix and Dovecot.

## Stack

- SMTP: Postfix
- POP3: Dovecot
- Mail accounts: local Linux users
- Test tools: Telnet, `mail`, Thunderbird

## Demo Flow

### 1. Thunderbird demo video

[![Watch the video](https://drive.google.com/file/d/16qLXH81ZklGPUhe0MGSmPaai-qPjQSIw/view?usp=sharing)](https://drive.google.com/file/d/16qLXH81ZklGPUhe0MGSmPaai-qPjQSIw/view?usp=sharing)

### 2. POP3 Telnet test

![POP3 Telnet test](demo/telnet_cmd_sending.gif)

### 3. Failed POP3 auth

![POP3 auth failure](demo/failing_pop3_auth.gif)

### 4. `service auth` fix

![Dovecot service status](demo/dovecot_service_status.jpeg)

See the note in [prompts/changed.md](prompts/changed.md).

### 5. Successful POP3 auth

![Successful POP3 auth](demo/success_pop3_auth.gif)

### 6. Mail command test

![Mail command sending](demo/mail_cmd_sending.gif)

### 7. Thunderbird config

![Thunderbird account config](demo/thunderbird_account_config.jpeg)


## Lab Notes

- Main domain: `trainux.org`
- Users: `user1`, `user2`
- Maildir is used for local delivery
- Config placeholders are mirrored under `etc/`

## Supporting Images

- [Maildir folder](demo/maildir_folder.jpeg)
- [Open ports](demo/ports.jpeg)

## Key Config Files

- [etc/postfix/main.cf](etc/postfix/main.cf)
- [etc/dovecot/dovecot.conf](etc/dovecot/dovecot.conf)
- [etc/dovecot/conf.d/10-mail.conf](etc/dovecot/conf.d/10-mail.conf)
- [etc/dovecot/conf.d/10-auth.conf](etc/dovecot/conf.d/10-auth.conf)
- [etc/dovecot/conf.d/10-master.conf](etc/dovecot/conf.d/10-master.conf)

## Questions and Short Answers

### 1. Difference between SMTP and POP3?

SMTP sends mail. POP3 retrieves mail.

### 2. Why Maildir instead of mbox?

Maildir stores one file per message and is safer for concurrent access.

### 3. Role of Postfix?

Postfix handles SMTP sending and local delivery.

### 4. Role of Dovecot?

Dovecot provides POP3 access and mailbox authentication.

### 5. Why analyze logs?

Logs reveal delivery, authentication, and permission problems quickly.

## Quick Validation

1. Check port 25 for Postfix.
2. Check port 110 for Dovecot.
3. Verify Maildir content.
4. Test POP3 with Telnet.
5. Send mail with `mail`.
6. Validate in Thunderbird.