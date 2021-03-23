## Lo scenario
Alle volte accade che è necessario attivare u software (webserver) che ascolta sulle porte privilegiate (minori 1024). Un caso classico è quello del devloper che ha un tunnel via ssh con un server remoto e vuole mappare la porta 443 o 80 in localhost.
In questo caso essendo le porte privilegiate è necessario usare root user con il comando sudo. In alcuni casi però risulta scomodo, specie se si utilizzano dei software di connessione e mapping che sono lanciati a UI.

## La soluzione, il tool pf
Il tool pf è una utility classica del unix che gira in modalità root, pf sta per port-forwarding. 
In pratica si configura il pf di modo che mappi la porta es. 8081 == 443, a questo punto il tunnel ssh lo si mappa sulla 8081 invece che sulla 443, in questo modo non servono i privilegi di root. 

#### Procedura:

* sudo nano /etc/pf.conf
* aggiungere la linea seguente dopo l'ultimo rdr: **rdr pass inet proto tcp from any to any port 443 -> 127.0.0.1 port 8081**
* rilanciare pf: **sudo pfctl -F all -ef /etc/pf.conf**

A questo punto il localhost:443 mappa il 443 dopo aver attivato il tunnel ssh che mappa il remoto 443 al local 8081 