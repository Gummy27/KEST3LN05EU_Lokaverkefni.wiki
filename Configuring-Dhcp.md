# Setja upp dhcp á Ubuntu server
Til þess að sitja upp dhcp þá installaði ég isc-dhcp-server. Eftir að sá package var installaður fór ég í skránna _/etc/dhcp/dhcpd.conf_ til þess að stilla dhcp. Fyrsta sem ég gerði var að uncommenta _authoritative_ svo að dhcp viti að hann sé sá eini á servernum. Síðan fer ég aðeins neðar og stilli subnettið.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/dhcpd_conf.PNG)

Þarna skrifa ég að addressurnar sem dhcp á að gefa út er fer frá 10.10.0.1 til 10.10.0.13. Síðar skrifa ég _sudo systemctl restart isc-dhcp-server.service_ til þess að endurræsa dhcp og þá ætti það að vera komið. Clientin ættu núna að fá ip addressur frá servernum.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/DhcpLeaseList.PNG)
