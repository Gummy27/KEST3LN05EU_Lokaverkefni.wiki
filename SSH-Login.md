# Setja upp ssh innskráningu á server
Enginn uppsetning þarf fyrir ssh aðeins að installa með _sudo apt install openssh-server_ og opna fyrir firewall með sudo ufw allow ssh.

***

# RSA Lyklar
Til þess að búa til lykla þarf aðeins að gera skipuninna _ssh-keygen_ og þá ertu kominn með rsa lykil. Næst skaltu gera skipuninna _ssh-copy-id username@remote_host_ og þá er serverinn kominn með lykilinn. Ef að þú vilt skrá inn á ssh aðeins með RSA lykli þá ferðu í _/etc/ssh/sshd_confi_ á server og finnur línu þar sem skrifað er _PasswordAuthentication_. Línan er yfirleitt commentuð út. Einfaldlega uncommentaðu hana og bættu við no.  

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/SSHTest.PNG)