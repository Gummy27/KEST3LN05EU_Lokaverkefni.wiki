# Stilling á Ntp server
Það fyrsta sem á að gera er að fara í _/etc/ntp.conf_ og breyta NTP pool serverana í servera sem eru nálægt þér svo tíminn getur verið sem nákvæmastu. 

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NtpConf.PNG)

Eftir það á að endurræsa NTP með _sudo service ntp restart_ skipuninni og gáðu hvort allt virki með _sudo service ntp status_.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NtpStatus.PNG)

Og síðasta mál er að leyfa Ntp að stofna tengingar í gegnum firewall með _sudo ufw allow from any to any port 123 proto udp_ skipuninni.

***

# Stillingar á Ntp client.

Til þess að samstilla client og server þarftu að bæta við einni línu í _/etc/hosts/_. Línan er _ip_adddress  NTP-server-host_. Svo að klukkan er aðeins stjórnuð af NTP servernum þá einfaldlega skrifaru _sudo timedatectl set-ntp off_. Þessi skipun slekkur á klukkunni í clientinum svo NTP serverinn er sá eini sem segir hvað tíminn er. Þegar þú ert búinn að gera þetta geturu prófað tenginguna með _sudo ntpdate NTP-server-host_ skipuninni.

