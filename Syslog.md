# Stilla rsyslog á server

Fyrsta þrepið eru stillingar í _/etc/rsyslog.conf/_ skránni. Fyrsta sem á að gera er að uncommenta skipanirnar undir _#Provides UDP syslog reception_ og _#Provides TCP syslog reception_:

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/RsyslogConfUncomment.PNG)

Til þess að aðeins nokkrar vélar geta sent inn logs s.s. vélar innan subnetins er gott að bæta við restrictions neðst niður sem líta svona út:

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/RsyslogConfRestrictions.PNG)

Næst á að gera template sem segir rsyslog hvar á að geyma login og hvað þau eiga að heita:

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/RsyslogConfTemplates.PNG)

Næst er að endurræsa með _sudo systemctl restart rsyslog_ og breyta firewall með _sudo ufw allow 514/tcp_ og _sudo ufw allow 514/udp_.

*** 

# Stilla rsyslog á clients

Næst skaltu skrifa neðst í skránni allt þetta:

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/RsyslogConfClients.PNG)

# Útkoma

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/RsyslogTest.PNG)


