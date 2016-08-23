``# comment installer un serveur dns

installer Ubuntu 14.04 et ouvrir le port 53
>  sudo docker run -d -ti --name=dns  -p 53:53/udp -v /dns/conf:/etc/bind ubuntu 

entrer dans le container
> sudo docker attach dns

faites les mise a jour de Ubuntu et installer bind

> apt-get update
> apt-get install bind9
> apt-get install dnsutils

mettez les fichier de config du dns dans le dossier du vps /dns/conf

pour ma par  j'ai mis  named.conf, named.conf.local , db.wt14.ephec-ti.be
 
## named.conf

le fichier named.conf contient seulement un lien vers le fichier named.conf.local

> include "/etc/bind/named.conf.local";

## named.conf.local
<include "/etc/bind/zones.rfc1918";

zone "marquebreucq.ephec-ti.be"{
        type master;;// utiliser pour dire que le dns est un dns maitre
        file "/etc/bind/db.marquebreucq.ephec-ti.be";
};>

## db.marquebreucq.ephec-ti.be

le fichier db.marquebreucq.ephec-ti.be contient le fichier de zone du dns

`$TTL 604900
$ORIGIN marquebreucq.ephec-ti.be
@ IN SOA   ns1.marquebreucq.ephec-ti.be HE201175.students.ephec.be (
             3       ; Serial
             604800     ; Refresh
             86400     ; Retry
             2419200     ; Expire
             604800 )   ; Negative Cache TTL
;
; name servers - NS records
@   IN      NS      ns1.marquebreucq.ephec-ti.be.
@   IN  MX  10  marquebreucq.ephec-ti.be.

@   IN SRV voip.marquebreucq.ephec-ti.be
_sip._tcp.marquebreucq.ephec-ti.be. SRV 10 10 5060 voip.marquebreucq.ephec-ti.be.
_sip._udp.marquebreucq.ephec-ti.be. SRV 10 10 5060 voip.marquebreucq.ephec-ti.be.
voip  IN A 51.255.40.169

ns1     IN      A   51.255.40.169
mail    IN  A   51.255.40.169`


      