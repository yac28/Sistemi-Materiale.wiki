# VPN

Una VPN (Virtual Private Network) è una rete privata instaurata tra host che utilizzano un protocollo di trasmissione.
Una VPN la si può vedere anche come una rete locale privata, magari aziendale, che collega tra loro varie sedi, dell'azienda stessa, dislocate su un territorio.
Ecco come creare una VPN con Cisco Packet Tracer

***
 
Premesso che vogliamo costruire una VPN con Tunneling, una connessione protetta, tra 2 host e per realizzarlo ci forniamo degli standard di Tunneling ISAKMP (Internet Security Association and Key Management Protocol) e IPsec
Costruita la rete (vedi immagine VPN0 nella cartella VPN) andiamo sul CLI del Router0.

***

Entriamo in modalità di configurazione e digitiamo **access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255** (indichiamo che tutto il traffico della rete 192.168.1.0 verso 192.168.2.0 è da proteggere e quindi criptarlo con il protocollo IPsec)

***

Fatto questo possiamo passare alla realizzazione della prima fase sul Router0:

- **crypto isakmp policy 10** (in questo modo scegliamo il metodo di distribuzione della chiave)
- **encryption aes** (digitiamo il tipo di algoritmo per criptografare)
- **authentication pre-share** (scegliamo il metodo di autenticazione)
- **group 2** (scegliamo il metodo di scambio della chiave)
- **exit** (usciamo dalla modalità config-isakmp)
- **crypto isakmp key prova address 10.0.0.1** (scegliamo una chiave)

***

Passiamo alla fase 2 della realizzazione della VPN su Router0(R0).
Digitiamo:

- **crypto ipsec transform-set VPN-SET esp-3des esp-sha-hmac** (creazione di un transform-set per usare esp-3des esp-sha-hmac)
- **crypto map VPN-MAP 10 ipsec-isakmp** (creazione della mappa VPN-MAP che lega tutti i parametri successivi)

dovrebbe risultare questo messaggio( NOTE: This new crypto map will remain disabled until a peer and a valid access list have been configured).

A questo punto digitiamo:

- **description VPN connection to R2** (diamo un nome host al peer)
- **set peer 10.0.0.2** (settiamo come peer l'indirizzo 10.0.0.2)
- **set transform-set VPN-SET** (settiamo come transform-set VPN-SET)
- **match address 110** (uso del numero di sequenza 10 e identificarlo come una corrispondenza ipsec-isakmp)
- **exit** (usciamo dalla configurazione)

***

Infine dirigiamoci sull'interfaccia collegata alla rete, nel mio caso FastEthernet0/0, con **interface FastEthernet0/0** e digitiamo **crypto map VPN-MAP** e diamo invio, subito avremo come risposta che l'ISAKMP è attivo quindi possiamo uscire con **exit**.

***

Questo procedimento bisogna attuarlo anche per R2 quindi entrati in modalità di configurazione nel Router2 o R2 scriviamo: **access-list 110 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255**

***

Fatto questo possiamo passare alla realizzazione della prima fase sul Router2:

- **crypto isakmp policy 10**
- **encryption aes**
- **authentication pre-share**
- **group 2**
- **exit**
- **crypto isakmp key prova address 10.0.0.2** (la chiave deve essere uguale sia su R0 che su R2!!)

***

Passiamo alla fase 2 su R2.
Digitiamo:

- **crypto ipsec transform-set VPN-SET esp-3des esp-sha-hmac**
- **crypto map VPN-MAP 10 ipsec-isakmp**
- **description VPN connection to R0**
- **set peer 10.0.0.1**
- **set transform-set VPN-SET**
- **match address 110**
- **exit**

***

Infine dirigiamoci sull'interfaccia collegata alla rete, nel mio caso FastEthernet0/0, con **interface FastEthernet0/0** e digitiamo **crypto map VPN-MAP** e diamo invio, subito avremo come risposta che l'ISAKMP è attivo quindi possiamo uscire con exit.

***

A questo punto possiamo testare la nostra VPN andando su R0 e digitando **show crypto ipsec sa** e verrà visualizzato il numero di pacchetti protetti mandati all'host di destinazione, all'inizio sarà 0. Una volta che verrà fatto un ping dalla rete 192.168.2.0 alla rete 192.168.1.0 il contatore aumenterà.

***

L'esercizio svolto in Packet Tracer questa volta è stato realizzato nelle nuova versione del software.
FINE
