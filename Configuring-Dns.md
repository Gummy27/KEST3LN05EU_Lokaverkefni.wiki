# Stillingar á bind9
Svo fyrir Dns serverinn notaði ég bind9. Það fyrsta sem ég gerði var að stilla skránna _/etc/default/bind9_. Þar sem netkerfið er aðeins local þá ætla ég aðeins að nota ipv4 svo ég bæti við -4 í skránna.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/ResolvConf.PNG)

Eftir þessar stillinar endurræsti ég bind9 með _sudo systemctl restart bind9_.

Næst fer ég í options skjalið til þess að skilgreina alla "trusted" ip tölurnar. Þessar ip tölur eru að sjálfsögðu að clientunum og servernum. Síðar fór ég aðeins neðar í skránna í stillingarnar þar sem ég sett recursion á og segi hvar Dns á að hlusta eftir virkni.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NamedOptions.PNG)

Næst er haldið í _/etc/bind/named.conf.local_ þar sem dns svæðin verða skilgreind. Þarna verður bæði skilgreint forward zone og reverse zone. 

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NamedLocal.PNG)

Síðar er farið í það að búa til "forward zone" skránna. Hún mun heita _/etc/bind/zones/db.ddp.is_. Í þeirri skrá eru ýmsar stillingar sem segja tölvuni hvað á að gera með domain sem hefur .ddp.is.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NamedForward.PNG)

Eftir það er farið í "reverse zone" skránna. Hún mun heita _/etc/bind/zones/db.10.10_. Í þeirri skrá eru ýmsar stillingar sem segja tölvunni hvað á að gera með ip addressur sem byrja 10.10.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/NamedReverse.PNG)

Eftir þetta er bind9 uppsetningu lokið. bind9 er endurræst og fær sérstakt leyfi fyrir firewall.

_sudo systemctl restart bind9_, _sudo ufw allow Bind9_

***

# Stillingar á netplan
Núna byrja stillingarnar á netplaninu svo hinar tölvurnar geta fundið dns serverinn og notað hann. Það sem fyrst er gert er að stilla skjalinu _/etc/netplan/00-private-nameserver.yaml_. Þar koma aðeins einfaldar stillingar s.s. hvaða ip tala hefur dns serverinn og hvað domain nafnið er.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/Netplan.PNG)

Síðan er gert _sudo netplan try_ til þess að gá hvort að það virki. Eftir það er það komið. Ekkert þarf að eiga við clientin þar sem dhcp sagði hvaða dns server þeir eiga að nota.

![alt text](https://github.com/Gummy27/KEST3LN05EU_Lokaverkefni/blob/master/PingTestDns.PNG)

