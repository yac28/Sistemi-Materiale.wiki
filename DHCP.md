# DHCP

Il DHCP (Dynamic Host Configuration Protocol)è un protocollo di rete di livello applicativo e consente di assegnare, sotto richiesta di un host, l'indirizzo IP, la maschera, il default Gateway e il DNS.
L'utilizzo di questo indirizzo IP è limitato a seconda di un Lease di tempo predefinito ma può essere ridefinito su richiesta da parte dell'host per modificare il tempo di Lease.

In questo esempio vedremo un esercizio in Cisco Packet Tracer nel quale configureremo un Router con funzione di DHCP

***

Costruita la rete (immagine DHCP0 nella cartella DHCP), andiamo a dirigerci nella CLI del Router0 e digitiamo **enable** e subito dopo aver premuto invio digitiamo **configure terminal** e premiamo invio.

***

1. Non appena sarà entrato in modalità di configurazione digitiamo i seguenti comandi:

- Router(config)#**ip dhcp pool Prova** (creiamo una pool di indirizzi IP di nome Prova)
- Router(dhcp-config)#**network 192.168.1.0 255.255.255.0** (diamo l'indirizzo di rete e la maschera degli indirizzi IP della pool)
- Router(dhcp-config)#**default-router 192.168.1.254** (diamo il default Gateway per ogni indirizzo della pool)
- Router(dhcp-config)#**exit** (usciamo dalla configurazione del DHCP)

Con questo abbiamo appena creato una pool sul Router0 che risponderà ad ogni richiesta di un IP da parte degli Host con il pacchetto che abbiamo citato prima (potrà assegnarefino all'esaurimento degli indirizzi nella pool).

***

Ora bisogna dire al Router0 che su una certa sua interfaccia usciranno ed entreranno dati dalla rete creata grazie al DHCP. Per farlo andiamo in modalità di configurazione del Router0, se non ci siamo già, con **configure terminal** e digitiamo **interface FastEthernet0/0** (nel mio caso la rete che voglio costruire con il DHCP si trova sulla interfaccia Fast Ethernet 0/0 ) e premiamo invio.
Subito dopo digitiamo **ip address 192.168.1.254 255.255.255.0** (nel mio caso il default Gateway è 192.168.1.**254** ma poteva anche essere **.1** e poi la maschera della rete) e premiamo invio.
Infine digitiamo **no shut** per accendere la porta e usciamo con **exit**.

***

Per concludere andiamo su un PC e apriamo il terminale (prompt dei comandi) e digitiamo **ipconfig /renew** (per richiedere un indirizzo IP) e poco dopo avremo la risposta (immagine DHCP2 nella cartella DHCP). Se lo si vuole fare graficamente basta andare nella sezione IPConfiguration e settare la scelta su DHCP (immagine DHCP1 nella cartella DHCP).

***

Esercizio disponibile nella cartella DHCP.

FINE

