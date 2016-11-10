# VLAN

Le VLAN (Virtual LAN) consistono nel segmentare la struttura della rete in più reti locali aventi la stessa struttura fisica ma non possono comunicare logicamente tra loro.
Possono essere realizzate tramite switch che divideva logicamente le varie porte assegnandole a varie reti.
La realizzazione di una VLAN in Cisco Packet Tracer avviene:
***

Sia dato il caso di un'azienda che vuole segmentare la propria rete locale in 3 reti VLAN: una dedicata al piano Marketing, una alla Ricerca e Sviluppo ed infine una dedicata alla Produzione.

***

1. Realizzata la struttura della rete locale {immagine VLAN0 nella cartella VLAN} (configurando tutti gli host con un IP,Maschera e Gateway di default) accedere allo switch e dirigersi nel CLI.

***

2. A questo punto scrivere nella CLI questi comandi:

- Switch>**enable**
- Switch#**configure terminal**

Una volta entrati nella modalità di configurazione andiamo ad aggiungere le VLAN richieste dal problema

VLAN Produzione:

- Switch(config)#**vlan 2** (vlan + numero scelto ed assegnato per quella VLAN)
- Switch(config-vlan)#**name Produzione** (name + nome scelto per la VLAN)
- Switch(config-vlan)#**exit** (uscita dalla configurazione della VLAN)

VLAN Marketing:

- Switch(config)#**vlan 3** 
- Switch(config-vlan)#**name Marketing** 
- Switch(config-vlan)#**exit**

VLAN Ricerca e Sviluppo:

- Switch(config)#**vlan 4**
- Switch(config-vlan)#**name RicercaeSviluppo**
- Switch(config-vlan)#**exit**

Abbiamo concluso la creazione delle VLAN.

***

Ora bisogna assegnare per ognuna delle porte connessa dello switch ad una VLAN specifica

Dirigersi nella modalità di configurazione dello switch con **configure terminal** e indirizzarsi a questo punto sulla prima porta connessa, nel mio caso è la FastEthernet0/1, digitando **interface FastEthernet0/1** e digitare **switchport access vlan 2**.

Fatto ciò uscire con **exit** e ripetere questo passaggio per tutte le porte connesse utilizzate dallo switch.

***

Esercizio disponibile nella cartella VLAN

FINE