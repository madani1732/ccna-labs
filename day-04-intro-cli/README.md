\# Day 04 - Intro to the CLI



\## Goal

Learn the Cisco CLI modes, passwords, and how to save the config.



\## Topology

!\[Topology](topology.drawio.png)



\## Devices

\- R1 (router)

\- SW1 (switch)

\- PC1, PC2, PC3



\## What I did

\- Changed the hostnames of R1 and SW1

\- Set an enable password and an enable secret

\- Encrypted the passwords

\- Saved the configuration



\## What I learned

\- enable secret is more secure than enable password.

\- service password-encryption encrypts the current passwords and the future passwords.

\- service password-encryption does not change the enable secret.

\- If I turn it off with "no service password-encryption", the old passwords stay encrypted, but new passwords will not be encrypted.



\## Mistake

\- I thought "service password-encryption" could also change the enable secret.

\- It does not. The enable secret is already protected with a stronger hash (MD5, type 5).

\- Lesson: "service password-encryption" only encrypts the plain passwords, like "enable password".



\## Files

\- commands.txt: all commands I used

\- Day 04 Lab - Basic Device Security.pkt: the Packet Tracer file

