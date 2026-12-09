# Introduzione
Il ruolo principale del livello di rete è quello di trasferire pacchetti da un host a un altro. Per fare questo è possibile identificare due importanti funzioni:
- **Inoltro (forwarding)**: quando un router riceve un pacchetto, lo deve trasferire sull’appropriato collegamento di uscita. Questa funzione è implementata nel piano dati.
- **Instradamento (routing)**: il livello di rete deve determinare il percorso che i pacchetti devono seguire tramite algoritmi di instradamento (algoritmi di routing). Questa funzione è implementata nel piano di controllo di rete.

Con **inoltro** quindi faremo riferimento all'azione locale con cui il router trasferisce i pacchetti da un’interfaccia di ingresso a quella di uscita. Poiché l’inoltro avviene su scala temporale molto piccola, dell’ordine di pochi nanosecondi, è usualmente implementato in hardware. Con **instradamento** indicheremo, invece, il processo globale di rete che determina i percorsi dei pacchetti nel loro viaggio dalla sorgente alla destinazione.

Per inoltrare i pacchetti, i router estraggono da uno o più campi dell’intestazione (per esempio il campo Indirizzo di destinazione) i loro valori che utilizzano come indice nella **tabella di inoltro** (tabella di forwarding o forwarding table), un elemento chiave di qualsiasi router. Il risultato indica a quale interfaccia di uscita il pacchetto debba essere diretto.

Nel livello di rete, il piano di controllo stabilisce come vengono calcolate, aggiornate e installate le tabelle di inoltro impiegate dai router nel piano dei dati. 
Pur mantenendo invariato il compito locale di inoltro del piano dei dati, esistono due modelli architetturali opposti per realizzare il piano di controllo: 
1. **Approccio tradizionale per router**: nell'approccio tradizionale, il piano dei dati e il piano di controllo sono integrati in modo monolitico all'interno di ogni singolo router. Ciascun dispositivo esegue localmente un algoritmo di instradamento e dispone di una componente di controllo che comunica direttamente con quelle degli altri router tramite protocolli distribuiti, come OSPF e BGP, per calcolare e popolare autonomamente la propria tabella di inoltro. In questo modello l'inoltro si basa tradizionalmente sull'indirizzo IP di destinazione e modificare il comportamento complessivo della rete richiede di intervenire sul software o sulla configurazione di ogni singolo router
2. **Approccio Software-Defined Networking** (SDN): L'approccio SDN introduce una netta separazione tra il piano dei dati e il piano di controllo. Le funzioni di controllo vengono spostate all'esterno dei router, all'interno di un **controller remoto** logicamente centralizzato (di norma implementato in software su più server per garantire scalabilità e tolleranza ai guasti), che dispone di una visione globale della topologia e dello stato dei collegamenti, calcola le tabelle di inoltro e le distribuisce ai dispositivi. Gli switch e i router del piano dei dati non scambiano informazioni di routing tra loro per calcolare i percorsi, ma si limitano ad applicare le regole generalizzate **match-action** delle tabelle dei flussi e ospitano un semplice **agente di controllo (CA)** che dialoga con il controller mediante un protocollo standard.
### Modelli di servizio del livello di rete
Il livello di rete può offrire diversi servizi opzionali, tra cui:
- **Consegna garantita**: questo servizio assicura che il pacchetto giunga, prima o poi, alla propria destinazione. 
- **Consegna garantita con ritardo limitato**: questo servizio non solo garantisce la consegna del pacchetto, ma anche il rispetto di un limite di ritardo specificato (per esempio, 100 ms). 
- **Consegna ordinata**: questo servizio garantisce che i pacchetti giungano alla destinazione nell’ordine in cui sono stati inviati. 
- **Banda minima garantita**: questo servizio a livello di rete emula il comportamento di un collegamento trasmissivo con bit rate specificato (per esempio, 1 Mbps) tra host di invio e di destinazione, anche se l’effettivo percorso end-to-end può attraversare diversi collegamenti fisici. Finché l’host di invio trasmette bit (sotto forma di pacchetti) a una velocità inferiore al bit rate specificato, non si verifica perdita di pacchetti.
- **Servizi di sicurezza**: il livello di rete dell’host sorgente può cifrare tutti i datagrammi inviati; il livello di rete nell'host di destinazione ha il compito di decifrarli. Con questo tipo di servizio, la riservatezza viene fornita a tutti i segmenti del livello di trasporto. 

Il livello di rete di Internet mette a disposizione un solo servizio, noto come servizio **best-effort**, ossia “col massimo impegno possibile”. Con questo servizio, non c’è garanzia che i pacchetti vengano ricevuti nell'ordine in cui sono stati inviati, così come non è garantita la loro eventuale consegna. Non c’è garanzia sul ritardo end-to-end, così come non c’è garanzia su una larghezza di banda minima garantita.
# Il piano dei dati
## Funzionalità e topologia di un router
> [!info] Architettura di un router
> ![[Pasted image 20261202193622.png]]

In generale, possiamo vedere l'architettura di un router, che può essere contraddistinta in 4 particolari componenti:
- **Porte di ingresso** (input port): svolgono le funzioni a livello fisico di terminazione di un collegamento in ingresso al router. Svolgono anche funzioni a livello di collegamento (rappresentate dai riquadri centrali delle porte di ingresso e di uscita), necessarie per interoperare con le analoghe funzioni all’altro capo del collegamento di ingresso. Svolgono inoltre la cruciale funzione di ricerca (riquadri più a destra nella porta di ingresso), in modo che il pacchetto inoltrato nella struttura di commutazione del router esca sulla porta di uscita corretta. I pacchetti di controllo, per esempio quelli che trasportano informazioni sul protocollo di instradamento, sono inoltrati dalla porta di ingresso al processore di instradamento. Si noti che il termine “porta” qui si riferisce alle interfacce fisiche di input e output del router;
- **Struttura di commutazione (switching fabric):** la struttura di commutazione, che connette fisicamente le porte di ingresso a quelle di uscita, è interamente contenuta all’interno del router.
- **Porte di uscita** (output port). Memorizzano i pacchetti che provengono dalla struttura di commutazione e li trasmettono sul collegamento in uscita, operando le funzionalità necessarie del livello di collegamento e fisico. Nei collegamenti bidirezionali, che trasportano traffico in entrambe le direzioni, la porta di uscita verso un collegamento è solitamente accoppiata alla porta di ingresso di quel collegamento sulla stessa scheda di collegamento (detta anche line card).
- **Processore di instradamento** (routing processor): esegue le funzioni del piano di controllo. Nei router tradizionali, esegue i protocolli di instradamento, gestisce le tabelle di inoltro e le informazioni sui collegamenti attivi, ed elabora la tabella di inoltro per il router. Nei router SDN, il processore di instradamento è responsabile della comunicazione con il controller remoto, in modo da ricevere le occorrenze della tabella di inoltro e installarle alle porte di ingresso.

In un router le porte di ingresso, le porte di uscita e la struttura di comunicazione sono implementate in hardware specializzato per compito
### Elaborazione delle porte di ingresso e inoltro basato sull'indirizzo di destinazione
All'interno dell'architettura di un router, le porte di ingresso svolgono una sequenza di operazioni fondamentali che partono dalla terminazione di linea a livello fisico e proseguono con l'elaborazione a livello di collegamento, comprendente la gestione del protocollo e il decapsulamento del frame. Al termine di queste fasi preliminari si colloca l'operazione centrale dell'inoltro, durante la quale la porta di ingresso consulta la tabella di inoltro (forwarding table) per stabilire verso quale porta di uscita debba essere indirizzato il datagramma attraverso la struttura di commutazione (switching fabric). Per compiere tale decisione, il router si avvale esclusivamente di tre elementi: 
- L'indirizzo IP di destinazione contenuto nell'intestazione del pacchetto;
- Le voci memorizzate nella tabella di inoltro;
- La regola universale del Longest Prefix Match (LPM)

Dal punto di vista architetturale, la tabella di inoltro viene calcolata e aggiornata dal processore di instradamento (routing processor), che esegue i protocolli di routing nel piano di controllo, oppure può essere ricevuta da un controller SDN remoto. Per evitare che ogni pacchetto in arrivo debba interpellare il processore di instradamento centralizzato, creando un collo di bottiglia, una copia conforme della tabella viene normalmente trasferita e memorizzata in locale su ciascuna porta di ingresso (line card) attraverso un bus dedicato. Grazie a queste copie locali, le porte di ingresso sono in grado di prendere autonomamente e rapidamente le decisioni di inoltro per ogni singolo datagramma ricevuto.
#### Inoltro basato sull'indirizzo di destinazione e regola del Longest Prefix Match (LPM)
Nel modello più semplice e diffuso, l'inoltro si basa unicamente sull'indirizzo di destinazione del pacchetto. Nel caso di IPv4 (che vedremo successivamente), gli indirizzi di destinazione hanno una lunghezza di 32 bit, il che implica l'esistenza di oltre 4 miliardi di possibili indirizzi ($2^{32}$). Un'implementazione ingenua della tabella di inoltro, dotata di una riga distinta per ogni singolo indirizzo di destinazione, risulterebbe pertanto del tutto impraticabile. Per ovviare a questo problema, la tabella di inoltro viene strutturata mediante prefissi di rete, associando ciascun prefisso a una specifica interfaccia di collegamento in uscita.

Per comprendere il meccanismo di confronto, si consideri un router provvisto di quattro interfacce di collegamento, numerate da 0 a 3, configurato con la seguente tabella di inoltro basata su prefissi binari:

| Corrispondenza di prefisso | Interfaccia di collegamento |
| :------------------------- | :-------------------------- |
| 11001000 00010111 00010    | 0                           |
| 11001000 00010111 00011000 | 1                           |
| 11001000 00010111 00011    | 2                           |
| altrimenti                 | 3                           |

Quando giunge un pacchetto, il router confronta i bit iniziali dell'indirizzo di destinazione con i prefissi elencati nella tabella e lo invia all'interfaccia associata alla riga corrispondente. Ad esempio, un datagramma destinato all'indirizzo binario `11001000 00010111 00010110 10100001` trova corrispondenza nei suoi primi 21 bit con la prima riga della tabella e viene quindi inoltrato verso l'interfaccia 0. Qualora l'indirizzo di destinazione non trovi alcuna corrispondenza nelle prime tre righe, si applica la clausola residuale e il pacchetto viene instradato verso l'interfaccia 3.

La struttura a prefissi comporta tuttavia una situazione notevole: uno stesso indirizzo di destinazione può soddisfare contemporaneamente più righe della tabella. Si osservi il caso dell'indirizzo `11001000 00010111 00011000 10101010`, i cui primi 24 bit corrispondono alla seconda riga, mentre i primi 21 bit corrispondono anche alla terza riga. Per risolvere in modo univoco le corrispondenze multiple, il router applica la **regola di corrispondenza a prefisso più lungo** (**Longest Prefix Match**, LPM): tra tutte le voci della tabella che coincidono con l'indirizzo di destinazione, viene selezionata quella avente il prefisso di lunghezza maggiore, inoltrando il pacchetto verso l'interfaccia associata. Nell'esempio appena esaminato, prevale la corrispondenza a 24 bit della seconda riga rispetto a quella a 21 bit della terza, determinando l'inoltro verso l'interfaccia 1.

Sebbene il principio logico della ricerca del prefisso più lungo sia lineare e intuitivo, la sua esecuzione pratica impone vincoli temporali estremamente stringenti. Su collegamenti operanti a tassi di trasmissione nell'ordine dei Gigabit (come un collegamento a 10Gbps interessato da un flusso continuo di datagrammi IP da 64 byte), la consultazione della tabella deve concludersi in pochi nanosecondi. Di conseguenza, nei router reali la ricerca non può limitarsi a una scansione lineare in software su tabelle di grandi dimensioni, ma viene implementata direttamente in hardware mediante algoritmi di ricerca rapidi.

In una tabella di routing IPv4 reale, ogni riga $i$ (con $i$ compreso tra 1 e $n$, dove $n$ indica il numero totale di voci in tabella) memorizza l'indirizzo di rete di destinazione ($\text{Destination}[i]$), la relativa maschera di sottorete ($\text{Mask}[i]$) e il salto successivo ($\text{NextHop}[i]$), che può corrispondere all'indirizzo IP del router adiacente oppure a un'interfaccia locale nel caso di rete direttamente connessa. La necessità di valutare l'intera tabella per individuare il prefisso più lungo emerge chiaramente quando coesistono reti con prefissi annidati, come accade nella seguente tabella di esempio relativa a un router , nella quale figurano sia il prefisso `128.0.0.0/8` sia il prefisso più specifico `128.1.0.0/16`:

| Destination   | Mask            | Next Hop         |
| :------------ | :-------------- | :--------------- |
| 30.0.0.0      | 255.0.0.0       | 40.0.0.7         |
| 40.0.0.0      | 255.0.0.0       | IF1 (direct)     |
| **128.0.0.0** | **255.0.0.0**   | **40.0.0.7**     |
| **128.1.0.0** | **255.255.0.0** | **IF0 (direct)** |
| 192.4.10.0    | 255.255.255.0   | 128.1.0.9        |

La procedura di ricerca LPM eseguita dal router per ogni datagramma in ingresso avente indirizzo IP di destinazione $D$ può essere formalizzata mediante il seguente pseudocodice:
```C
lpm <- NULL
longestPrefixLength <- -1
for i = 1 to n:
    if ((Mask[i] & D) == Destination[i]) then
        if (PrefixLength(Mask[i]) > longestPrefixLength) then
            lpm <- i
            longestPrefixLength <- PrefixLength(Mask[i])
if (lpm != NULL) then
    forward to NextHop[lpm]
```

All'avvio della procedura, la variabile `lpm`, destinata a conservare l'indice della migliore riga trovata, viene inizializzata a `NULL`, mentre la variabile `longestPrefixLength`, che traccia la lunghezza massima del prefisso finora riscontrato, viene posta a -1. Successivamente l'algoritmo itera su tutte le $n$ voci della tabella. A ogni passo viene eseguita un'operazione logica di **AND bit a bit** (`&`) tra la maschera `Mask[i]` della riga esaminata e l'indirizzo di destinazione $D$ del datagramma: tale operazione azzera i bit relativi alla parte host, estraendo il prefisso di rete di $D$ rispetto alla maschera considerata. Se il risultato coincide con `Destination[i]`, significa che $D$ appartiene alla rete indicata dalla riga $i$. In tal caso si verifica se la lunghezza del prefisso associato alla maschera, denotata da `PrefixLength(Mask[i])`, risulti strettamente maggiore di `longestPrefixLength`: se la condizione è vera, l'algoritmo aggiorna sia `lpm` sia `longestPrefixLength` con i valori della riga corrente. Terminata la scansione, se `lpm` è diverso da `NULL`, il datagramma viene inoltrato verso `NextHop[lpm]`; in caso contrario, non essendo stata trovata alcuna corrispondenza, il datagramma viene scartato.

In questo schema assume un ruolo cruciale la **rotta di default** (**default route**), espressa in notazione CIDR come `0.0.0.0/0` e caratterizzata da indirizzo di destinazione `0.0.0.0` e maschera `0.0.0.0`. Eseguendo l'operazione di AND bit a bit tra un qualsiasi indirizzo IP di destinazione $D$ e la maschera `0.0.0.0`, il risultato è sempre uguale a `0.0.0.0`, soddisfacendo pertanto la condizione $(\text{Mask}[i] \ \& \ D) = \text{Destination}[i]$ per ogni pacchetto. Poiché la lunghezza del prefisso di tale maschera è pari a 0, ed è quindi strettamente superiore al valore iniziale -1 assegnato a `longestPrefixLength`, la rotta di default viene sempre registrata come corrispondenza valida in assenza di alternative, impedendo lo scarto del pacchetto. Al contempo, avendo la lunghezza minima possibile (0 bit), essa viene automaticamente superata da qualunque altra riga più specifica (con lunghezza compresa tra 1 e 32 bit) che soddisfi il confronto, realizzando in maniera nativa la clausola "altrimenti" prevista dalla tabella di inoltro.
##### Esempi di inoltro LPM sui router R1 e R3
Consideriamo una topologia lineare composta da quattro reti IP collegate in serie attraverso tre router, denominati da sinistra a destra R2, R1 e R3.

> [!example] Struttura d'esempio sull'inoltro LPM
> ![[Pasted image 20261203171747.png]]

La prima rete, `30.0.0.0/8`, è connessa tramite il router R2 (avente indirizzi `30.0.0.7` e `40.0.0.7`) alla rete `40.0.0.0/8`. Il router centrale R1 collega la rete `40.0.0.0/8`, sulla quale si affaccia con l'interfaccia `IF1` (`40.0.0.8/8`), alla rete `128.1.0.0/16`, raggiunta tramite l'interfaccia `IF0` (`128.1.0.8/16`). Infine, il router R3 interconnette la rete `128.1.0.0/16`, tramite l'interfaccia `IF1` (`128.1.0.9/16`), con la rete di destinazione finale `192.4.10.0/24`, alla quale è direttamente attestato mediante l'interfaccia `IF0` (`192.4.10.9/24`). Si supponga ora che un datagramma $D$ con indirizzo IP di destinazione `192.4.10.3` attraversi R1 e successivamente R3.
###### Inoltro presso il router R1
Il router R1 riceve sull'interfaccia `IF1` (`40.0.0.8`) il datagramma $D$ destinato a `192.4.10.3` e consulta la propria tabella di routing, comprensiva della rotta di default verso R2 (`40.0.0.7`):

| Dest | Subnet mask | Next hop |
| :--- | :--- | :--- |
| 128.1.0.0/16 | 255.255.0.0 | IF0 (direct) |
| 40.0.0.0/8 | 255.0.0.0 | IF1 (direct) |
| 192.4.10.0/24 | 255.255.255.0 | 128.1.0.9 |
| ... | ... | ... |
| 0.0.0.0/0 | 0.0.0.0 | 40.0.0.7 |

Applicando l'algoritmo LPM, R1 calcola l'AND bit a bit tra l'indirizzo di destinazione `192.4.10.3` e la subnet mask di ciascuna voce per ricavare il prefisso di rete candidato e confrontarlo con la colonna `Dest`. Per la prima riga, caratterizzata dalla maschera `255.255.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0$, valore diverso da `128.1.0.0`, per cui non vi è corrispondenza. Per la seconda riga, avente maschera `255.0.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0$, risultato diverso da `40.0.0.0`, che produce nuovamente esito negativo. Esaminando la terza riga, dotata di maschera `255.255.255.0`, il calcolo fornisce $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che coincide esattamente con il prefisso `192.4.10.0`: poiché la lunghezza del prefisso è $24 > -1$, la riga viene memorizzata come migliore corrispondenza corrente. Anche l'ultima riga, relativa alla default route `0.0.0.0/0`, soddisfa formalmente il confronto poiché $\text{AND}(192.4.10.3,\ 0.0.0.0) = 0.0.0.0$, tuttavia la sua lunghezza di prefisso pari a 0 è inferiore a 24 e non sostituisce la scelta precedente. Al termine della ricerca, R1 seleziona la voce `192.4.10.0/24`, identifica il `Next hop` in `128.1.0.9` e inoltra il datagramma verso il router R3 attraverso l'interfaccia `IF0`.
###### Inoltro presso il router R3
Il router R3 riceve sulla propria interfaccia `IF1` (`128.1.0.9`) il datagramma $D$ diretto a `192.4.10.3` e procede alla consultazione della propria tabella di routing:

| Destination | Mask | Next Hop |
| :--- | :--- | :--- |
| 30.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 40.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 128.1.0.0 | 255.255.0.0 | IF1 (direct) |
| 192.4.10.0 | 255.255.255.0 | IF0 (direct) 

Anche R3 ricava il prefisso di rete di $D$ eseguendo l'AND bit a bit con le maschere presenti in tabella. Per la prima riga (`30.0.0.0`, maschera `255.0.0.0`) risulta $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 30.0.0.0$, e analogamente per la seconda riga (`40.0.0.0`, maschera `255.0.0.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 40.0.0.0$. Per la terza riga (`128.1.0.0`, maschera `255.255.0.0`) il calcolo produce $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0 \neq 128.1.0.0$. Infine, per la quarta riga (`192.4.10.0`, maschera `255.255.255.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che corrisponde esattamente alla destinazione della voce con lunghezza di prefisso pari a 24. Il valore associato al campo `Next Hop` è `IF0 (direct)`, il che indica che la sottorete `192.4.10.0/24` è direttamente connessa all'interfaccia `IF0` (`192.4.10.9`) del router R3, il quale provvede dunque alla consegna diretta del datagramma all'host finale.
#### L'astrazione match-action
La sequenza operativa eseguita alle porte di ingresso di un router, consistente nel confrontare l'indirizzo IP di destinazione con le righe della tabella di inoltro (**match**) per poi trasferire il pacchetto verso la porta di uscita designata attraverso la struttura di commutazione (**action**), costituisce un caso particolare di un paradigma molto più ampio, noto come astrazione **match-action**. Tale modello non riguarda esclusivamente i router IP tradizionali, ma caratterizza numerosi dispositivi di rete moderni. Negli switch di livello 2, oltre all'inoltro del frame verso la porta di uscita, possono essere compiute ulteriori operazioni sulla base del confronto effettuato. Nei firewall, dispositivi dedicati al filtraggio del traffico, un pacchetto la cui intestazione rispetta determinati criteri (ad esempio specifiche combinazioni di indirizzi IP e numeri di porta di sorgente e destinazione) può essere scartato come azione conseguente al match. Nei dispositivi NAT (Network Address Translation, che vedremo nel dettaglio successivamente), un pacchetto in ingresso corrispondente a un dato numero di porta a livello di trasporto subisce invece come azione la riscrittura del numero di porta prima di essere inoltrato. L'astrazione match-action rappresenta dunque un principio unificante di grande potenza, posto alla base del concetto di inoltro generalizzato (generalized forwarding).
### Porte di uscita
Le **porte di uscita** costituiscono lo stadio conclusivo dell'attraversamento del piano dei dati di un router, poiché hanno il compito di prelevare i datagrammi provenienti dalla struttura di commutazione, memorizzarli temporaneamente nel proprio buffer locale e trasmetterli sul collegamento fisico uscente. Nei collegamenti bidirezionali, che trasportano traffico in entrambe le direzioni, la porta di uscita associata a un collegamento è normalmente accoppiata alla corrispondente porta di ingresso sulla medesima scheda di collegamento, detta **line card**. Come le porte di ingresso e la struttura di commutazione, anche le porte di uscita sono implementate quasi sempre in hardware specializzato per operare su scale temporali dell'ordine dei nanosecondi.
> [!info] Elaborazione alle porte di uscita
> ![[Pasted image 20261204174856.png]]

Come rappresentato nella figura, il trattamento di ciascun datagramma presso una porta di uscita si sviluppa in tre fasi sequenziali che svolgono esattamente le operazioni inverse rispetto a quelle eseguite in ingresso:
1. La prima fase è l'**accodamento e gestione del buffer**, in cui i datagrammi consegnati dalla struttura di commutazione vengono immagazzinati nella memoria della porta di uscita qualora giungano a una velocità superiore rispetto a quella con cui il collegamento uscente riesce a trasmetterli. Poiché nel buffer possono accumularsi più datagrammi in attesa, la porta di uscita si occupa anche di selezionare ed estrarre dalla coda il pacchetto successivo da trasmettere, affidando la scelta dell'ordine di trasmissione a uno **schedulatore di pacchetti** (packet scheduler);
2. Una volta estratto dal buffer di uscita, il datagramma attraversa il blocco di **elaborazione del collegamento dati**, che esegue le funzionalità previste dal protocollo di livello di collegamento relativo al link uscente e provvede all'**incapsulamento** del datagramma all'interno di un frame;
3. Infine, il frame passa al blocco di **terminazione di linea**, che implementa le funzionalità del livello fisico necessarie per trasmettere effettivamente i bit sul collegamento di uscita verso il nodo successivo.
#### Formazione delle code e condizione di dimensionamento della struttura di commutazione
All'interno di un router possono formarsi code di pacchetti sia presso le porte di ingresso sia presso le porte di uscita, in modo analogo a quanto avviene in una rotonda stradale dove i veicoli possono incolonnarsi tanto agli ingressi quanto alle uscite. La posizione in cui le code si accumulano e la loro lunghezza dipendono dalla quantità di traffico presente in rete e dal rapporto tra la velocità della struttura di commutazione e la velocità delle linee di collegamento. Quando una coda cresce fino a saturare la memoria disponibile nel router, i nuovi pacchetti in arrivo non possono più essere memorizzati e si verifica una **perdita di pacchetti** (packet loss): è precisamente presso queste code interne ai router che i datagrammi vengono materialmente scartati e persi nella rete.

Per analizzare in quali condizioni si formino code in ingresso o in uscita, si introduce un modello semplificato in cui il router dispone di $N$ porte di ingresso e $N$ porte di uscita operanti tutte alla medesima velocità di linea pari a $R_{\text{line}}$ pacchetti al secondo. Si assume inoltre che tutti i pacchetti abbiano la stessa lunghezza e arrivino alle porte di ingresso in modo sincrono, ossia che il tempo necessario per trasmettere un pacchetto su un collegamento coincida con il tempo richiesto per riceverlo e che, in ciascuno di questi intervalli temporali, su una linea di ingresso possa giungere al più un pacchetto. Si definisce quindi il tasso di trasferimento della struttura di commutazione $R_{\text{switch}}$ come la velocità alla quale i pacchetti vengono spostati dalle porte di ingresso verso le porte di uscita.

La condizione critica di dimensionamento della struttura di commutazione è data dalla relazione:
$$R_{\text{switch}} = N \cdot R_{\text{line}}$$
Quando la struttura di commutazione è almeno $N$ volte più veloce dei singoli collegamenti in ingresso, l'accodamento alle porte di ingresso risulta trascurabile. Anche nello scenario peggiore, in cui arrivino contemporaneamente pacchetti su tutte le $N$ porte di ingresso e tutti siano destinati alla medesima porta di uscita, la struttura di commutazione riesce a elaborare e trasferire l'intero gruppo di $N$ pacchetti prima che giunga il gruppo successivo.
##### Accodamento in ingresso e blocco HOL
L'accodamento alle porte di ingresso si manifesta quando la struttura di commutazione è più lenta rispetto all'insieme complessivo delle porte di ingresso, oppure quando una contesa interna impedisce il trasferimento simultaneo dei pacchetti. In particolare, anche in una struttura di commutazione a matrice (crossbar), qualora due datagrammi presenti su porte di ingresso diverse debbano raggiungere la stessa porta di uscita, solo uno dei due può essere trasferito nello stesso intervallo temporale, mentre l'altro deve attendere nella propria coda di ingresso.

La presenza di code alle porte di ingresso introduce un fenomeno particolarmente penalizzante noto come **blocco in testa alla coda** (**HOL, Head-of-the-Line blocking**), che si verifica quando un datagramma situato in testa alla coda di una porta di ingresso, bloccato in attesa a causa di una contesa sulla propria porta di uscita, impedisce l'inoltro dei datagrammi accodati dietro di esso, anche qualora questi ultimi siano diretti verso porte di uscita completamente libere.

Il meccanismo possiamo vederlo tramite uno switch dotato di tre porte di ingresso e tre porte di uscita:

> [!info] Blocco in testa (HOL) alla coda di input di uno switch
> ![[Pasted image 20261207165901.png]]
> All'istante $t$, sia in testa alla porta di ingresso superiore sia in testa alla porta di ingresso inferiore è presente un datagramma destinato alla porta di uscita superiore.
> A causa della contesa sulla porta di uscita superiore, la struttura di commutazione può trasferire un solo datagramma, ad esempio quello della porta di ingresso superiore, bloccando l'altro nella coda inferiore. Un intervallo di tempo di pacchetto più tardi, il datagramma che si trova immediatamente dietro a quello bloccato nella coda inferiore (evidenziato in verde nelle slide e in grigio chiaro nel testo) subisce il blocco HOL: pur dovendo raggiungere la porta di uscita inferiore, che è libera e priva di contese, rimane fermo in coda in attesa che il pacchetto davanti a lui venga finalmente commutato. A causa di questo fenomeno, le prestazioni delle code di ingresso subiscono una forte degradazione, al punto che il throughput utilizzabile raggiunge soltanto il 58 percento della capacità complessiva. Per questa ragione, i router moderni sono progettati per evitare la formazione di code in ingresso, cosicché i fenomeni di accodamento e di perdita si concentrano prevalentemente alle porte di uscita.
##### Accodamento in uscita
A differenza di quanto accade in ingresso, le code alle porte di uscita si formano anche in presenza di una struttura di commutazione molto veloce che soddisfi pienamente la condizione $R_{\text{switch}} = N \cdot R_{\text{line}}$. Supponendo infatti che, nell'intervallo di tempo necessario a ricevere o trasmettere un singolo pacchetto, giungano $N$ datagrammi (uno da ciascuna delle $N$ porte di ingresso) tutti destinati alla stessa porta di uscita, la struttura di commutazione li recapita tutti rapidamente alla porta di destinazione. Tuttavia, il collegamento in uscita è in grado di trasmettere un solo pacchetto per intervallo di trasmissione; pertanto i datagrammi arrivano più velocemente di quanto il link uscente riesca a smaltirli e devono necessariamente disporsi in coda nel buffer di uscita. Nell'intervallo successivo, mentre uno soltanto degli $N$ pacchetti accodati viene trasmesso sul collegamento, possono sopraggiungere ulteriori $N$ pacchetti diretti alla stessa porta, provocando una crescita progressiva della coda che può condurre all'esaurimento dello spazio di memoria disponibile.

> [!info] Accodamento alle porte di uscita
> ![[Pasted image 20261207165717.png]]
> All'istante $t$, su ciascuna delle tre porte di ingresso arriva un pacchetto destinato alla porta di uscita superiore. Trascorsa un'unità di tempo, corrispondente al tempo richiesto per inviare o ricevere un pacchetto, tutti e tre i pacchetti originali risultano trasferiti alla porta di uscita superiore e accodati nel relativo buffer in attesa di trasmissione. Nell'unità di tempo successiva viene trasmesso uno di questi tre pacchetti, mentre al commutatore arrivano due nuovi pacchetti, uno dei quali è nuovamente diretto alla porta di uscita superiore, alimentando la coda. In tutte le situazioni in cui più datagrammi attendono nel buffer di uscita, il router si affida allo **schedulatore di pacchetti** per determinare l'ordine con cui prelevarli dalla coda e trasmetterli sul collegamento.
##### Politiche di scarto dei pacchetti: drop-tail e AQM/ECN
Quando il buffer di una porta, in ingresso o in uscita, raggiunge la capacità massima e non dispone più di memoria sufficiente per accogliere un nuovo datagramma in arrivo, il router è costretto a scartare dei pacchetti. Dal punto di vista del livello di trasporto, il protocollo TCP reagisce a tali eventi interpretando la perdita dei datagrammi come un sintomo di congestione lungo il percorso di rete.

Per gestire la saturazione del buffer esistono diverse politiche di eliminazione e marcatura dei pacchetti. La politica più semplice e immediata è denominata **drop-tail** (eliminazione in coda), secondo la quale, non appena il buffer risulta pieno, viene scartato l'ultimo datagramma arrivato finché non si libera spazio in coda. Un'alternativa prevista in caso di memoria esaurita consiste nel rimuovere uno o più pacchetti già memorizzati nel buffer per fare posto al nuovo arrivato.

In molti contesti risulta tuttavia più vantaggioso intervenire in modo preventivo, prima che il buffer si riempia completamente, al fine di fornire ai mittenti un segnale anticipato di congestione. Le tecniche che implementano politiche di eliminazione o marcatura preventiva dei pacchetti sono note collettivamente come algoritmi di **AQM (Active Queue Management, gestione attiva della coda)**. Secondo questo approccio, il router scarta casualmente qualche datagramma oppure ne marca opportunamente l'intestazione prima della saturazione totale della coda. In particolare, la marcatura preventiva può essere realizzata attraverso i bit di **Notifica Esplicita di Congestione (ECN, Explicit Congestion Notification)**, consentendo ai mittenti TCP di rilevare la congestione incipiente e ridurre in anticipo la propria finestra di congestione prima che si verifichino perdite estese. Tra i principali algoritmi AQM studiati e implementati nella pratica rientrano **RED (Random Early Detection)**, che costituisce una delle soluzioni più diffuse, insieme a politiche più recenti quali **PIE (Proportional Integral controller Enhanced)** e **CoDel**.
##### Scheduazione dei pacchetti
Quando più datagrammi risultano contemporaneamente in attesa nel buffer di una porta di uscita, il router deve stabilire l'ordine con cui prelevarli e trasmetterli sul collegamento uscente. Questo compito è svolto dallo **schedulatore di pacchetti** (packet scheduler) della porta di uscita, il quale implementa una specifica disciplina di schedulazione del collegamento (link-scheduling discipline). Mentre il criterio più elementare gestisce tutti i pacchetti all'interno di un'unica coda secondo l'ordine di arrivo, le discipline più avanzate classificano i datagrammi in ingresso in diverse classi di traffico (ad esempio VoIP, traffico web e traffico residuo) in base ai campi dell'intestazione e assegnano a ciascuna classe una coda dedicata.
###### First-In-First-Out (FIFO)
La disciplina di schedulazione più semplice è denominata **First-In-First-Out (FIFO)**, nota anche come **FCFS (First-Come-First-Served)**, ovvero "primo arrivato, primo servito". 

> [!info] Modello di coda FIFO generale
> ![[Pasted image 20261207170902.png]]

Secondo questo modello, tutti i pacchetti che giungono al buffer di uscita confluiscono in un'unica area di attesa e vengono trasmessi sul collegamento esattamente nell'ordine in cui sono arrivati. Se al momento dell'arrivo di un datagramma il collegamento è già impegnato nella trasmissione di un altro pacchetto, il nuovo arrivato rimane in coda in attesa del proprio turno. Qualora lo spazio disponibile nel buffer sia esaurito, interviene la politica di scarto dei pacchetti (packet-discarding policy) per decidere se eliminare il datagramma appena arrivato oppure rimuovere uno o più pacchetti già in coda per fargli posto.

> [!example] Modello coda FIFO 
> ![[Pasted image 20261207170943.png]]
> Le frecce numerate in alto indicano l’ordine di arrivo dei pacchetti, con il numero che indica l’ordine con cui il pacchetto è arrivato, quelle in basso mostrano la sequenza con cui i pacchetti sono trasmessi. L’intervallo durante il quale un pacchetto viene trasmesso (riceve il servizio) è contrassegnato dal rettangolo ombreggiato fra le due linee orizzontali. Dato che lo scheduling segue la strategia FIFO, cioè i pacchetti vengono inviati nello stesso ordine in cui sono arrivati, dopo la partenza del quarto pacchetto il collegamento resta inattivo fino all’arrivo del quinto.
###### Code con priorità
Nello scheduling basato su **code con priorità**, i pacchetti in arrivo alla porta di uscita vengono suddivisi in classi di traffico differenti in base ai campi dell'intestazione e ciascuna classe viene associata a una propria coda e a un determinato livello di priorità. 

> [!info] Modello di coda con priorità generale
> ![[Pasted image 20261207171100.png]]

Lo schedulatore seleziona sempre il prossimo pacchetto da trasmettere prelevandolo dalla coda appartenente alla classe più prioritaria tra quelle non vuote. Di conseguenza, i datagrammi appartenenti a una classe a priorità inferiore (come il traffico web HTTP) vengono trasmessi sul collegamento soltanto dopo che le code delle classi a priorità superiore (come il traffico audio o VoIP, più sensibile al ritardo) si sono completamente svuotate.

> [!example] Operazioni di coda con priorità
> ![[Pasted image 20261207171139.png]]
> La figura mostra una coda con due classi di priorità; alla più alta appartengono i pacchetti 1, 3 e 4, mentre 2 e 5 appartengono alla classe con bassa priorità. Quando giunge il pacchetto 1, il collegamento è libero e questo inizia subito a essere trasmesso. Nel frattempo, pervengono i pacchetti 2 e 3 che sono posti nelle rispettive code. Dopo il primo invio viene selezionato il pacchetto 3 che, nonostante sia arrivato dopo, ha una classe di priorità più alta di 2. Una volta terminata la trasmissione del pacchetto 3 il pacchetto 2 inizia a essere trasmesso e durante la trasmissione sopraggiunge il pacchetto 4 ad alta priorità.
###### Round Robin e Weighted Fair Queuing (WFQ)
Anche nella disciplina **Round Robin (RR)** i datagrammi vengono classificati e inseriti in code distinte per classe di traffico, ma senza imporre una rigida priorità assoluta di servizio. Lo schedulatore adotta invece un'alternanza ciclica a rotazione, trasmettendo a turno un datagramma da ciascuna coda: nella forma più semplice con due classi, viene inviato prima un pacchetto della classe 1, poi uno della classe 2, quindi nuovamente uno della classe 1 e così via. Nella sua versione più diffusa, detta **modalità conservativa** (work-conserving round robin), il collegamento non rimane mai inattivo fintanto che vi sono pacchetti in attesa di una qualsiasi classe, per cui, se al proprio turno la coda di una classe risulta vuota, lo schedulatore controlla e serve immediatamente quella successiva.

> [!example] Operazioni di una coda round robin con due classi
> ![[Pasted image 20261209161754.png]]
> Nello schema i pacchetti 1, 2 e 4 sono assegnati alla prima classe e gli altri alla seconda. Il pacchetto 1 inizia a essere trasmesso subito dopo il suo ingresso nel buffer. Nel frattempo sopraggiungono i pacchetti 2 e 3 che vengono posti nelle rispettive code. Terminato il primo invio, lo scheduling cerca un pacchetto del secondo gruppo e quindi trasmette quello contrassegnato con il numero 3; poi estrae il pacchetto 2 dalla coda della prima classe e lo invia. Terminata la trasmissione e non essendoci altri pacchetti del secondo gruppo viene immediatamente inviato il pacchetto 4.

Una generalizzazione del Round Robin ampiamente impiegata nei router reali è l'**accodamento equo ponderato** (**WFQ, Weighted Fair Queuing**).
> [!info] Accodamento equo ponderato (WFQ)
> ![[Pasted image 20261207171249.png]]

Come nel Round Robin, i pacchetti in arrivo vengono classificati, inseriti nella coda della rispettiva classe e serviti in modo ciclico e conservativo, spostandosi immediatamente alla classe successiva quando una coda risulta vuota. La differenza sostanziale consiste nell'assegnazione di un **peso** $w_i$ a ciascuna classe $i$, in questo modo le diverse classi non ricevono necessariamente la medesima quota di servizio, ma ottengono una frazione della banda del collegamento proporzionale al proprio peso. In particolare, a ogni classe $i$ viene garantita una porzione della larghezza di banda almeno pari a:

$$R \cdot \frac{w_i}{\sum_j w_j}$$

dove $R$ rappresenta il tasso trasmissivo del collegamento e la somma al denominatore raccoglie i pesi delle classi considerate. Grazie a questo meccanismo, WFQ consente di ripartire in modo flessibile e controllato la banda tra le classi di traffico favorendone l'isolamento, e si riconduce esattamente al comportamento del Round Robin nel caso particolare in cui tutte le classi possiedano lo stesso peso.
## Protocollo IP
Trattiamo più in fondo il protocollo di Internet (IP, Internet Protocol).
Esistono attualmente due versioni di IP, 
1. IPv4: prima versione di IP
2. IPv6, seconda versione di IP, intesa per sostituire la prima
### IPv4
#### Formato dei datagrammi IPv4
# Il piano di controllo
[da finire]