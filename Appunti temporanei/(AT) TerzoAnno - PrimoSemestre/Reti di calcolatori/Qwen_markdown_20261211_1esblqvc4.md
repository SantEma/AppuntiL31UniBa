# Introduzione
Il ruolo principale del livello di rete è quello di trasferire pacchetti da un host a un altro. Per fare questo è possibile identificare due importanti funzioni:
- **Inoltro** (**forwarding**): quando un router riceve un pacchetto, lo deve trasferire sull’appropriato collegamento di uscita. Questa funzione è implementata nel **piano dei dati**.
- **Instradamento** (**routing**): il livello di rete deve determinare il percorso che i pacchetti devono seguire tramite algoritmi di instradamento (algoritmi di routing). Questa funzione è implementata nel **piano di controllo** del livello di rete.

Con inoltro quindi faremo riferimento all’azione locale con cui il router trasferisce i pacchetti da un’interfaccia di ingresso a quella di uscita. Poiché l’inoltro avviene su scala temporale molto piccola, dell’ordine di pochi nanosecondi, è usualmente implementato in hardware. Con instradamento indicheremo, invece, il processo globale di rete che determina i percorsi dei pacchetti nel loro viaggio dalla sorgente alla destinazione.

Per inoltrare i pacchetti, i router estraggono i valori di uno o più campi dell’intestazione (per esempio il campo Indirizzo di destinazione) e li utilizzano come indice nella tabella di inoltro (tabella di forwarding o forwarding table), un elemento chiave di qualsiasi router. Il risultato indica a quale interfaccia di uscita il pacchetto debba essere diretto.

Nel livello di rete, il piano di controllo stabilisce come vengono calcolate, aggiornate e installate le tabelle di inoltro impiegate dai router nel piano dei dati.

Pur mantenendo invariato il compito locale di inoltro del piano dei dati, esistono due modelli architetturali opposti per realizzare il piano di controllo:
- **Approccio tradizionale per router**: nell’approccio tradizionale, il piano dei dati e il piano di controllo sono integrati in modo monolitico all’interno di ogni singolo router. Ciascun dispositivo esegue localmente un algoritmo di instradamento e dispone di una componente di controllo che comunica direttamente con quelle degli altri router tramite protocolli distribuiti, come OSPF e BGP, per calcolare e popolare autonomamente la propria tabella di inoltro. In questo modello l’inoltro si basa tradizionalmente sull’indirizzo IP di destinazione e modificare il comportamento complessivo della rete richiede di intervenire sul software o sulla configurazione di ogni singolo router.
- **Approccio Software-Defined Networking (SDN)**: l’approccio SDN introduce una netta separazione tra il piano dei dati e il piano di controllo. Le funzioni di controllo vengono spostate all’esterno dei router, all’interno di un controller remoto logicamente centralizzato (di norma implementato in software su più server per garantire scalabilità e tolleranza ai guasti), che dispone di una visione globale della topologia e dello stato dei collegamenti, calcola le tabelle di inoltro e le distribuisce ai dispositivi. Gli switch e i router del piano dei dati non scambiano informazioni di routing tra loro per calcolare i percorsi, ma si limitano ad applicare le regole generalizzate match-action delle tabelle dei flussi e ospitano un semplice agente di controllo (CA) che dialoga con il controller mediante un protocollo standard.

## Modelli di servizio del livello di rete
Il livello di rete può offrire diversi servizi opzionali, tra cui:
- **Consegna garantita**: questo servizio assicura che il pacchetto giunga, prima o poi, alla propria destinazione.
- **Consegna garantita con ritardo limitato**: questo servizio non solo garantisce la consegna del pacchetto, ma anche il rispetto di un limite di ritardo specificato (per esempio, 100 ms).
- **Consegna ordinata**: questo servizio garantisce che i pacchetti giungano alla destinazione nell’ordine in cui sono stati inviati.
- **Banda minima garantita**: questo servizio a livello di rete emula il comportamento di un collegamento trasmissivo con bit rate specificato (per esempio, 1 Mbps) tra host di invio e di destinazione, anche se l’effettivo percorso end-to-end può attraversare diversi collegamenti fisici. Finché l’host di invio trasmette bit (sotto forma di pacchetti) a una velocità inferiore al bit rate specificato, non si verifica perdita di pacchetti.
- **Servizi di sicurezza**: il livello di rete dell’host sorgente può cifrare tutti i datagrammi inviati; il livello di rete nell’host di destinazione ha il compito di decifrarli. Con questo tipo di servizio, la riservatezza viene fornita a tutti i segmenti del livello di trasporto.

Il livello di rete di Internet mette a disposizione un solo servizio, noto come servizio **best-effort**, ossia “col massimo impegno possibile”. Con questo servizio, non c’è garanzia che i pacchetti vengano ricevuti nell’ordine in cui sono stati inviati, così come non è garantita la loro eventuale consegna. Non c’è garanzia sul ritardo end-to-end né sulla larghezza di banda minima.
# Il piano dei dati
## Funzionalità e topologia di un router
> [!info] Architettura di un router
> ![[Pasted image 20261202193622.png]]

In generale, possiamo osservare l’architettura di un router, contraddistinta da quattro componenti principali:
- **Porte di ingresso** (**input port**): svolgono le funzioni a livello fisico di terminazione di un collegamento in ingresso al router. Svolgono anche funzioni a livello di collegamento (rappresentate dai riquadri centrali delle porte di ingresso e di uscita), necessarie per interoperare con le analoghe funzioni all’altro capo del collegamento di ingresso. Svolgono inoltre la cruciale funzione di ricerca (riquadri più a destra nella porta di ingresso), in modo che il pacchetto inoltrato nella struttura di commutazione del router esca sulla porta di uscita corretta. I pacchetti di controllo, per esempio quelli che trasportano informazioni sul protocollo di instradamento, sono inoltrati dalla porta di ingresso al processore di instradamento. Si noti che il termine “porta” qui si riferisce alle interfacce fisiche di input e output del router.
- **Struttura di commutazione** (**switching fabric**): la struttura di commutazione, che connette fisicamente le porte di ingresso a quelle di uscita, è interamente contenuta all’interno del router.
- **Porte di uscita** (**output port**): memorizzano i pacchetti che provengono dalla struttura di commutazione e li trasmettono sul collegamento in uscita, operando le funzionalità necessarie del livello di collegamento e fisico. Nei collegamenti bidirezionali, che trasportano traffico in entrambe le direzioni, la porta di uscita verso un collegamento è solitamente accoppiata alla porta di ingresso di quel collegamento sulla stessa scheda di collegamento (detta anche **line card**).
- **Processore di instradamento** (**routing processor**): esegue le funzioni del piano di controllo. Nei router tradizionali, esegue i protocolli di instradamento, gestisce le tabelle di routing e le informazioni sullo stato dei collegamenti e calcola la tabella di inoltro del router. Nei router SDN, il processore di instradamento è responsabile della comunicazione con il controller remoto, in modo da ricevere le voci della tabella di inoltro e installarle alle porte di ingresso.

In un router le porte di ingresso, le porte di uscita e la struttura di commutazione sono implementate quasi sempre in hardware specializzato.

## Elaborazione alle porte di ingresso e inoltro basato sull’indirizzo di destinazione

All’interno dell’architettura di un router, le porte di ingresso svolgono una sequenza di operazioni fondamentali che partono dalla terminazione di linea a livello fisico e proseguono con l’elaborazione a livello di collegamento, comprendente la gestione del protocollo e il decapsulamento del frame. Al termine di queste fasi preliminari si colloca l’operazione centrale dell’inoltro, durante la quale la porta di ingresso consulta la tabella di inoltro (forwarding table) per stabilire verso quale porta di uscita debba essere indirizzato il datagramma attraverso la struttura di commutazione (switching fabric). Per compiere tale decisione, il router si avvale esclusivamente di tre elementi:

- L’indirizzo IP di destinazione contenuto nell’intestazione del pacchetto.
- Le voci memorizzate nella tabella di inoltro.
- La regola universale del **Longest Prefix Match** (**LPM**).

Dal punto di vista architetturale, la tabella di inoltro viene calcolata e aggiornata dal processore di instradamento (routing processor), che esegue i protocolli di routing nel piano di controllo, oppure può essere ricevuta da un controller SDN remoto. Per evitare che ogni pacchetto in arrivo debba interpellare il processore di instradamento centralizzato, creando un collo di bottiglia, una copia della tabella viene normalmente trasferita e memorizzata in locale su ciascuna porta di ingresso (line card) attraverso un bus dedicato. Grazie a queste copie locali, le porte di ingresso sono in grado di prendere autonomamente e rapidamente le decisioni di inoltro per ogni singolo datagramma ricevuto.

### Inoltro basato sull’indirizzo di destinazione e regola del Longest Prefix Match (LPM)

Nel modello più semplice e diffuso, l’inoltro si basa unicamente sull’indirizzo di destinazione del pacchetto. Nel caso di IPv4 (che vedremo successivamente), gli indirizzi di destinazione hanno una lunghezza di 32 bit, il che implica l’esistenza di oltre 4 miliardi di possibili indirizzi ($2^{32}$). Un’implementazione ingenua della tabella di inoltro, dotata di una riga distinta per ogni singolo indirizzo di destinazione, risulterebbe pertanto del tutto impraticabile. Per ovviare a questo problema, la tabella di inoltro viene strutturata mediante prefissi di rete, associando ciascun prefisso a una specifica interfaccia di collegamento in uscita.

Per comprendere il meccanismo di confronto, si consideri un router provvisto di quattro interfacce di collegamento, numerate da 0 a 3, configurato con la seguente tabella di inoltro basata su prefissi binari:

| Corrispondenza di prefisso | Interfaccia di collegamento |
| --- | --- |
| 11001000 00010111 00010 | 0 |
| 11001000 00010111 00011000 | 1 |
| 11001000 00010111 00011 | 2 |
| altrimenti | 3 |

Quando giunge un pacchetto, il router confronta i bit iniziali dell’indirizzo di destinazione con i prefissi elencati nella tabella e lo invia all’interfaccia associata alla riga corrispondente. Ad esempio, un datagramma destinato all’indirizzo binario `11001000 00010111 00010110 10100001` trova corrispondenza nei suoi primi 21 bit con la prima riga della tabella e viene quindi inoltrato verso l’interfaccia 0. Qualora l’indirizzo di destinazione non trovi alcuna corrispondenza nelle prime tre righe, si applica la clausola residuale e il pacchetto viene inoltrato verso l’interfaccia 3.

La struttura a prefissi comporta tuttavia una situazione particolare: uno stesso indirizzo di destinazione può soddisfare contemporaneamente più righe della tabella. Si osservi il caso dell’indirizzo `11001000 00010111 00011000 10101010`, i cui primi 24 bit corrispondono alla seconda riga, mentre i primi 21 bit corrispondono anche alla terza riga. Per risolvere in modo univoco le corrispondenze multiple, il router applica la regola di corrispondenza a prefisso più lungo (**Longest Prefix Match**, **LPM**): tra tutte le voci della tabella che coincidono con l’indirizzo di destinazione, viene selezionata quella avente il prefisso di lunghezza maggiore, inoltrando il pacchetto verso l’interfaccia associata. Nell’esempio appena esaminato, prevale la corrispondenza a 24 bit della seconda riga rispetto a quella a 21 bit della terza, determinando l’inoltro verso l’interfaccia 1.

Sebbene il principio logico della ricerca del prefisso più lungo sia lineare e intuitivo, la sua esecuzione pratica impone vincoli temporali estremamente stringenti. Su collegamenti operanti a tassi di trasmissione nell’ordine dei gigabit al secondo (come un collegamento a 10 Gbps interessato da un flusso continuo di datagrammi IP da 64 byte), la consultazione della tabella deve concludersi in tempi dell’ordine dei nanosecondi. Di conseguenza, nei router reali la ricerca non può limitarsi a una scansione lineare in software su tabelle di grandi dimensioni, ma viene implementata direttamente in hardware mediante algoritmi di ricerca rapidi.

In una tabella di routing IPv4 reale, ogni riga $i$ (con $i$ compreso tra 1 e $n$, dove $n$ indica il numero totale di voci in tabella) memorizza l’indirizzo di rete di destinazione ($\text{Destination}[i]$), la relativa maschera di sottorete ($\text{Mask}[i]$) e il salto successivo ($\text{NextHop}[i]$), che può corrispondere all’indirizzo IP del router adiacente oppure a un’interfaccia locale nel caso di rete direttamente connessa. La necessità di valutare l’intera tabella per individuare il prefisso più lungo emerge chiaramente quando coesistono reti con prefissi annidati, come accade nella seguente tabella di esempio relativa a un router, nella quale figurano sia il prefisso `128.0.0.0/8` sia il prefisso più specifico `128.1.0.0/16`:

| Destination | Mask | Next Hop |
| --- | --- | --- |
| 30.0.0.0 | 255.0.0.0 | 40.0.0.7 |
| 40.0.0.0 | 255.0.0.0 | IF1 (direct) |
| 128.0.0.0 | 255.0.0.0 | 40.0.0.7 |
| 128.1.0.0 | 255.255.0.0 | IF0 (direct) |
| 192.4.10.0 | 255.255.255.0 | 128.1.0.9 |

La procedura di ricerca LPM eseguita dal router per ogni datagramma in ingresso avente indirizzo IP di destinazione $D$ può essere formalizzata mediante il seguente pseudocodice:

```text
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

All’avvio della procedura, la variabile `lpm`, destinata a conservare l’indice della migliore riga trovata, viene inizializzata a `NULL`, mentre la variabile `longestPrefixLength`, che traccia la lunghezza massima del prefisso finora riscontrato, viene posta a -1. Successivamente l’algoritmo itera su tutte le $n$ voci della tabella. A ogni passo viene eseguita un’operazione logica di AND bit a bit (`&`) tra la maschera `Mask[i]` della riga esaminata e l’indirizzo di destinazione $D$ del datagramma: tale operazione azzera i bit relativi alla parte host, estraendo il prefisso di rete di $D$ rispetto alla maschera considerata. Se il risultato coincide con `Destination[i]`, significa che $D$ appartiene alla rete indicata dalla riga $i$. In tal caso si verifica se la lunghezza del prefisso associato alla maschera, denotata da `PrefixLength(Mask[i])`, risulti strettamente maggiore di `longestPrefixLength`: se la condizione è vera, l’algoritmo aggiorna sia `lpm` sia `longestPrefixLength` con i valori della riga corrente. Terminata la scansione, se `lpm` è diverso da `NULL`, il datagramma viene inoltrato verso `NextHop[lpm]`; in caso contrario, non essendo stata trovata alcuna corrispondenza, il datagramma viene scartato.

In questo schema assume un ruolo cruciale la **rotta di default** (**default route**), espressa in notazione CIDR come `0.0.0.0/0` e caratterizzata da indirizzo di destinazione `0.0.0.0` e maschera `0.0.0.0`. Eseguendo l’operazione di AND bit a bit tra un qualsiasi indirizzo IP di destinazione $D$ e la maschera `0.0.0.0`, il risultato è sempre uguale a `0.0.0.0`, soddisfacendo pertanto la condizione $(\text{Mask}[i]\ \&\ D) = \text{Destination}[i]$ per ogni pacchetto. Poiché la lunghezza del prefisso di tale maschera è pari a 0, ed è quindi strettamente superiore al valore iniziale -1 assegnato a `longestPrefixLength`, la rotta di default viene sempre registrata come corrispondenza valida in assenza di alternative, impedendo lo scarto del pacchetto. Al contempo, avendo la lunghezza minima possibile (0 bit), la rotta di default viene automaticamente superata da qualunque altra riga più specifica (con lunghezza compresa tra 1 e 32 bit) che soddisfi il confronto, realizzando in maniera nativa la clausola “altrimenti” prevista dalla tabella di inoltro.

### Esempi di inoltro LPM sui router R1 e R3

Consideriamo una topologia lineare composta da quattro reti IP collegate in serie attraverso tre router, denominati da sinistra a destra R2, R1 e R3.

> [!example] Struttura d’esempio sull’inoltro LPM
> ![[Pasted image 20261203171747.png]]

La prima rete, `30.0.0.0/8`, è connessa tramite il router R2 (avente indirizzi `30.0.0.7` e `40.0.0.7`) alla rete `40.0.0.0/8`. Il router centrale R1 collega la rete `40.0.0.0/8`, sulla quale si affaccia con l’interfaccia `IF1` (`40.0.0.8/8`), alla rete `128.1.0.0/16`, raggiunta tramite l’interfaccia `IF0` (`128.1.0.8/16`). Infine, il router R3 interconnette la rete `128.1.0.0/16`, tramite l’interfaccia `IF1` (`128.1.0.9/16`), con la rete di destinazione finale `192.4.10.0/24`, alla quale è direttamente attestato mediante l’interfaccia `IF0` (`192.4.10.9/24`). Si supponga ora che un datagramma $D$ con indirizzo IP di destinazione `192.4.10.3` attraversi R1 e successivamente R3.

#### Inoltro presso il router R1

Il router R1 riceve sull’interfaccia `IF1` (`40.0.0.8`) il datagramma $D$ destinato a `192.4.10.3` e consulta la propria tabella di routing, comprensiva della rotta di default verso R2 (`40.0.0.7`):

| Dest | Subnet mask | Next hop |
| --- | --- | --- |
| 128.1.0.0/16 | 255.255.0.0 | IF0 (direct) |
| 40.0.0.0/8 | 255.0.0.0 | IF1 (direct) |
| 192.4.10.0/24 | 255.255.255.0 | 128.1.0.9 |
| ... | ... | ... |
| 0.0.0.0/0 | 0.0.0.0 | 40.0.0.7 |

Applicando l’algoritmo LPM, R1 calcola l’AND bit a bit tra l’indirizzo di destinazione `192.4.10.3` e la subnet mask di ciascuna voce per ricavare il prefisso di rete candidato e confrontarlo con la colonna `Dest`. Per la prima riga, caratterizzata dalla maschera `255.255.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0$, valore diverso da `128.1.0.0`, per cui non vi è corrispondenza. Per la seconda riga, avente maschera `255.0.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0$, risultato diverso da `40.0.0.0`, che produce nuovamente esito negativo. Esaminando la terza riga, dotata di maschera `255.255.255.0`, il calcolo fornisce $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che coincide esattamente con il prefisso `192.4.10.0`: poiché la lunghezza del prefisso è $24 > -1$, la riga viene memorizzata come migliore corrispondenza corrente. Anche l’ultima riga, relativa alla default route `0.0.0.0/0`, soddisfa formalmente il confronto poiché $\text{AND}(192.4.10.3,\ 0.0.0.0) = 0.0.0.0$, tuttavia la sua lunghezza di prefisso pari a 0 è inferiore a 24 e non sostituisce la scelta precedente. Al termine della ricerca, R1 seleziona la voce `192.4.10.0/24`, identifica il `Next hop` in `128.1.0.9` e inoltra il datagramma verso il router R3 attraverso l’interfaccia `IF0`.

#### Inoltro presso il router R3

Il router R3 riceve sulla propria interfaccia `IF1` (`128.1.0.9`) il datagramma $D$ diretto a `192.4.10.3` e procede alla consultazione della propria tabella di routing:

| Destination | Mask | Next Hop |
| --- | --- | --- |
| 30.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 40.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 128.1.0.0 | 255.255.0.0 | IF1 (direct) |
| 192.4.10.0 | 255.255.255.0 | IF0 (direct) |

Anche R3 ricava il prefisso di rete di $D$ eseguendo l’AND bit a bit con le maschere presenti in tabella. Per la prima riga (`30.0.0.0`, maschera `255.0.0.0`) risulta $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 30.0.0.0$, e analogamente per la seconda riga (`40.0.0.0`, maschera `255.0.0.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 40.0.0.0$. Per la terza riga (`128.1.0.0`, maschera `255.255.0.0`) il calcolo produce $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0 \neq 128.1.0.0$. Infine, per la quarta riga (`192.4.10.0`, maschera `255.255.255.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che corrisponde esattamente alla destinazione della voce con lunghezza di prefisso pari a 24. Il valore associato al campo `Next Hop` è `IF0 (direct)`, il che indica che la sottorete `192.4.10.0/24` è direttamente connessa all’interfaccia `IF0` (`192.4.10.9`) del router R3, il quale provvede dunque alla consegna diretta del datagramma all’host finale.

### L’astrazione match-action

La sequenza operativa eseguita alle porte di ingresso di un router, consistente nel confrontare l’indirizzo IP di destinazione con le righe della tabella di inoltro (**match**) per poi trasferire il pacchetto verso la porta di uscita designata attraverso la struttura di commutazione (**action**), costituisce un caso particolare di un paradigma molto più ampio, noto come astrazione **match-action**. Tale modello non riguarda esclusivamente i router IP tradizionali, ma caratterizza numerosi dispositivi di rete moderni. Negli switch di livello 2, oltre all’inoltro del frame verso la porta di uscita, possono essere compiute ulteriori operazioni sulla base del confronto effettuato. Nei firewall, dispositivi dedicati al filtraggio del traffico, un pacchetto la cui intestazione rispetta determinati criteri (ad esempio specifiche combinazioni di indirizzi IP e numeri di porta di sorgente e destinazione) può essere scartato come azione conseguente al match. Nei dispositivi NAT (**Network Address Translation**, che vedremo nel dettaglio successivamente), un pacchetto in ingresso corrispondente a determinati valori di indirizzo IP e numero di porta a livello di trasporto subisce invece come azione la riscrittura dell’indirizzo IP e del numero di porta prima di essere inoltrato. L’astrazione match-action rappresenta dunque un principio unificante di grande portata, posto alla base del concetto di **inoltro generalizzato** (**generalized forwarding**).

## Porte di uscita

Le porte di uscita costituiscono lo stadio conclusivo dell’attraversamento del piano dei dati di un router, poiché hanno il compito di prelevare i datagrammi provenienti dalla struttura di commutazione, memorizzarli temporaneamente nel proprio buffer locale e trasmetterli sul collegamento fisico uscente. Nei collegamenti bidirezionali, che trasportano traffico in entrambe le direzioni, la porta di uscita associata a un collegamento è normalmente accoppiata alla corrispondente porta di ingresso sulla medesima scheda di collegamento, detta line card. Come le porte di ingresso e la struttura di commutazione, anche le porte di uscita sono implementate quasi sempre in hardware specializzato per operare su scale temporali dell’ordine dei nanosecondi.

> [!info] Elaborazione alle porte di uscita
> ![[Pasted image 20261204174856.png]]

Come rappresentato nella figura, il trattamento di ciascun datagramma presso una porta di uscita si sviluppa in tre fasi sequenziali che svolgono esattamente le operazioni inverse rispetto a quelle eseguite in ingresso:

- La prima fase è l’accodamento e gestione del buffer, in cui i datagrammi consegnati dalla struttura di commutazione vengono immagazzinati nella memoria della porta di uscita qualora giungano a una velocità superiore rispetto a quella con cui il collegamento uscente riesce a trasmetterli. Poiché nel buffer possono accumularsi più datagrammi in attesa, la porta di uscita si occupa anche di selezionare ed estrarre dalla coda il pacchetto successivo da trasmettere, affidando la scelta dell’ordine di trasmissione a uno schedulatore di pacchetti (**packet scheduler**).
- Una volta estratto dal buffer di uscita, il datagramma attraversa il blocco di elaborazione del collegamento dati, che esegue le funzionalità previste dal protocollo di livello di collegamento relativo al link uscente e provvede all’incapsulamento del datagramma all’interno di un frame.
- Infine, il frame passa al blocco di terminazione di linea, che implementa le funzionalità del livello fisico necessarie per trasmettere effettivamente i bit sul collegamento di uscita verso il nodo successivo.

## Formazione delle code e condizione di dimensionamento della struttura di commutazione

All’interno di un router possono formarsi code di pacchetti sia presso le porte di ingresso sia presso le porte di uscita, in modo analogo a quanto avviene in una rotonda stradale dove i veicoli possono incolonnarsi tanto agli ingressi quanto alle uscite. La posizione in cui le code si accumulano e la loro lunghezza dipendono dalla quantità di traffico presente in rete e dal rapporto tra la velocità della struttura di commutazione e la velocità delle linee di collegamento. Quando una coda cresce fino a saturare la memoria disponibile nel router, i nuovi pacchetti in arrivo non possono più essere memorizzati e si verifica una perdita di pacchetti (**packet loss**): è precisamente presso queste code interne ai router che i datagrammi vengono materialmente scartati e persi nella rete.

Per analizzare in quali condizioni si formino code in ingresso o in uscita, si introduce un modello semplificato in cui il router dispone di $N$ porte di ingresso e $N$ porte di uscita operanti tutte alla medesima velocità di linea pari a $R_{\text{line}}$ pacchetti al secondo. Si assume inoltre che tutti i pacchetti abbiano la stessa lunghezza e arrivino alle porte di ingresso in modo sincrono, ossia che il tempo necessario per trasmettere un pacchetto su un collegamento coincida con il tempo richiesto per riceverlo e che, in ciascuno di questi intervalli temporali, su una linea di ingresso possa giungere al più un pacchetto. Si definisce quindi il tasso di trasferimento della struttura di commutazione $R_{\text{switch}}$ come la velocità alla quale i pacchetti vengono spostati dalle porte di ingresso verso le porte di uscita.

La condizione critica di dimensionamento della struttura di commutazione è data dalla relazione:

$$R_{\text{switch}} = N \times R_{\text{line}}$$

Quando la struttura di commutazione è almeno $N$ volte più veloce dei singoli collegamenti in ingresso, l’accodamento alle porte di ingresso risulta trascurabile. Anche nello scenario peggiore, in cui arrivino contemporaneamente pacchetti su tutte le $N$ porte di ingresso e tutti siano destinati alla medesima porta di uscita, la struttura di commutazione riesce a elaborare e trasferire l’intero gruppo di $N$ pacchetti prima che giunga il gruppo successivo.

### Accodamento in ingresso e blocco HOL

L’accodamento alle porte di ingresso si manifesta quando la struttura di commutazione è più lenta rispetto all’insieme complessivo delle porte di ingresso, oppure quando una contesa interna impedisce il trasferimento simultaneo dei pacchetti. In particolare, anche in una struttura di commutazione a matrice (crossbar), qualora due datagrammi presenti su porte di ingresso diverse debbano raggiungere la stessa porta di uscita, solo uno dei due può essere trasferito nello stesso intervallo temporale, mentre l’altro deve attendere nella propria coda di ingresso.

La presenza di code alle porte di ingresso introduce un fenomeno particolarmente penalizzante noto come blocco in testa alla coda (**HOL**, **Head-of-the-Line blocking**), che si verifica quando un datagramma situato in testa alla coda di una porta di ingresso, bloccato in attesa a causa di una contesa sulla propria porta di uscita, impedisce l’inoltro dei datagrammi accodati dietro di sé, anche qualora questi ultimi siano diretti verso porte di uscita completamente libere.

Il meccanismo può essere osservato tramite uno switch dotato di tre porte di ingresso e tre porte di uscita:

> [!info] Blocco in testa (HOL) alla coda di input di uno switch
> ![[Pasted image 20261207165901.png]]

All’istante $t$, sia in testa alla porta di ingresso superiore sia in testa alla porta di ingresso inferiore è presente un datagramma destinato alla porta di uscita superiore.

A causa della contesa sulla porta di uscita superiore, la struttura di commutazione può trasferire un solo datagramma, ad esempio quello della porta di ingresso superiore, bloccando l’altro nella coda inferiore. Un intervallo di tempo di pacchetto più tardi, il datagramma che si trova immediatamente dietro a quello bloccato nella coda inferiore (evidenziato in verde nelle slide, dove è diretto alla porta di uscita inferiore, e in grigio chiaro nel testo di riferimento, dove è diretto alla porta di uscita centrale) subisce il blocco HOL: pur dovendo raggiungere una porta di uscita libera e priva di contese, rimane fermo in coda in attesa che il pacchetto davanti a sé venga finalmente commutato. A causa di questo fenomeno, le prestazioni delle code di ingresso subiscono una forte degradazione, al punto che il throughput utilizzabile raggiunge soltanto circa il 58% della capacità complessiva. Per questa ragione, i router moderni sono progettati per evitare la formazione di code in ingresso, cosicché i fenomeni di accodamento e di perdita si concentrano prevalentemente alle porte di uscita.

### Accodamento in uscita

A differenza di quanto accade in ingresso, le code alle porte di uscita si formano anche in presenza di una struttura di commutazione molto veloce che soddisfi pienamente la condizione $R_{\text{switch}} = N \times R_{\text{line}}$. Supponendo infatti che, nell’intervallo di tempo necessario a ricevere o trasmettere un singolo pacchetto, giungano $N$ datagrammi (uno da ciascuna delle $N$ porte di ingresso) tutti destinati alla stessa porta di uscita, la struttura di commutazione li recapita tutti rapidamente alla porta di destinazione. Tuttavia, il collegamento in uscita è in grado di trasmettere un solo pacchetto per intervallo di trasmissione; pertanto i datagrammi arrivano più velocemente di quanto il link uscente riesca a smaltirli e devono necessariamente disporsi in coda nel buffer di uscita. Nell’intervallo successivo, mentre uno soltanto degli $N$ pacchetti accodati viene trasmesso sul collegamento, possono sopraggiungere ulteriori $N$ pacchetti diretti alla stessa porta, provocando una crescita progressiva della coda che può condurre all’esaurimento dello spazio di memoria disponibile.

> [!info] Accodamento alle porte di uscita
> ![[Pasted image 20261207165717.png]]

All’istante $t$, su ciascuna delle tre porte di ingresso arriva un pacchetto destinato alla porta di uscita superiore. Trascorsa un’unità di tempo, corrispondente al tempo richiesto per inviare o ricevere un pacchetto, tutti e tre i pacchetti originali risultano trasferiti alla porta di uscita superiore e accodati nel relativo buffer in attesa di trasmissione. Nell’unità di tempo successiva viene trasmesso uno di questi tre pacchetti, mentre al commutatore arrivano due nuovi pacchetti, uno dei quali è nuovamente diretto alla porta di uscita superiore, alimentando la coda. In tutte le situazioni in cui più datagrammi attendono nel buffer di uscita, il router si affida allo schedulatore di pacchetti per determinare l’ordine con cui prelevarli dalla coda e trasmetterli sul collegamento.

### Politiche di scarto dei pacchetti: drop-tail e AQM/ECN

Quando il buffer di una porta, in ingresso o in uscita, raggiunge la capacità massima e non dispone più di memoria sufficiente per accogliere un nuovo datagramma in arrivo, il router è costretto a scartare dei pacchetti. Dal punto di vista del livello di trasporto, il protocollo TCP reagisce a tali eventi interpretando la perdita dei datagrammi come un sintomo di congestione lungo il percorso di rete.

Per gestire la saturazione del buffer esistono diverse politiche di eliminazione e marcatura dei pacchetti. La politica più semplice e immediata è denominata **drop-tail** (eliminazione in coda), secondo la quale, non appena il buffer risulta pieno, viene scartato l’ultimo datagramma arrivato finché non si libera spazio in coda. Un’alternativa prevista in caso di memoria esaurita consiste nel rimuovere uno o più pacchetti già memorizzati nel buffer per fare posto al nuovo arrivato.

In molti contesti risulta tuttavia più vantaggioso intervenire in modo preventivo, prima che il buffer si riempia completamente, al fine di fornire ai mittenti un segnale anticipato di congestione. Le tecniche che implementano politiche di eliminazione o marcatura preventiva dei pacchetti sono note collettivamente come algoritmi di **AQM** (**Active Queue Management**, gestione attiva della coda). Secondo questo approccio, il router scarta casualmente qualche datagramma oppure ne marca opportunamente l’intestazione prima della saturazione totale della coda. In particolare, la marcatura preventiva può essere realizzata attraverso i bit di Notifica Esplicita di Congestione (**ECN**, **Explicit Congestion Notification**), consentendo ai mittenti TCP di rilevare la congestione incipiente e ridurre in anticipo la propria finestra di congestione prima che si verifichino perdite estese. Tra i principali algoritmi AQM studiati e implementati nella pratica rientrano **RED** (**Random Early Detection**), che costituisce una delle soluzioni più diffuse, insieme a politiche più recenti quali **PIE** (**Proportional Integral controller Enhanced**) e **CoDel**.

## Schedulazione dei pacchetti

Quando più datagrammi risultano contemporaneamente in attesa nel buffer di una porta di uscita, il router deve stabilire l’ordine con cui prelevarli e trasmetterli sul collegamento uscente. Questo compito è svolto dallo schedulatore di pacchetti (packet scheduler) della porta di uscita, il quale implementa una specifica disciplina di schedulazione del collegamento (link-scheduling discipline). Mentre il criterio più elementare gestisce tutti i pacchetti all’interno di un’unica coda secondo l’ordine di arrivo, le discipline più avanzate classificano i datagrammi in ingresso in diverse classi di traffico (ad esempio VoIP, traffico web e traffico residuo) in base ai campi dell’intestazione e assegnano a ciascuna classe una coda dedicata.

### First-In-First-Out (FIFO)

La disciplina di schedulazione più semplice è denominata **First-In-First-Out** (**FIFO**), nota anche come **FCFS** (**First-Come-First-Served**), ovvero “primo arrivato, primo servito”.

> [!info] Modello di coda FIFO generale
> ![[Pasted image 20261207170902.png]]

Secondo questo modello, tutti i pacchetti che giungono al buffer di uscita confluiscono in un’unica area di attesa e vengono trasmessi sul collegamento esattamente nell’ordine in cui sono arrivati. Se al momento dell’arrivo di un datagramma il collegamento è già impegnato nella trasmissione di un altro pacchetto, il nuovo arrivato rimane in coda in attesa del proprio turno. Qualora lo spazio disponibile nel buffer sia esaurito, interviene la politica di scarto dei pacchetti (packet-discarding policy) per decidere se eliminare il datagramma appena arrivato oppure rimuovere uno o più pacchetti già in coda per fargli posto.

> [!example] Modello coda FIFO
> ![[Pasted image 20261207170943.png]]

Le frecce numerate in alto indicano l’ordine di arrivo dei pacchetti; quelle in basso mostrano la sequenza con cui i pacchetti sono trasmessi. L’intervallo durante il quale un pacchetto viene trasmesso (riceve il servizio) è contrassegnato dal rettangolo ombreggiato fra le due linee orizzontali. Dato che la schedulazione segue la strategia FIFO, cioè i pacchetti vengono inviati nello stesso ordine in cui sono arrivati, dopo la partenza del quarto pacchetto il collegamento resta inattivo fino all’arrivo del quinto.

### Code con priorità

Nella schedulazione basata su code con priorità, i pacchetti in arrivo alla porta di uscita vengono suddivisi in classi di traffico differenti in base ai campi dell’intestazione e ciascuna classe viene associata a una propria coda e a un determinato livello di priorità.

> [!info] Modello di coda con priorità generale
> ![[Pasted image 20261207171100.png]]

Lo schedulatore seleziona sempre il prossimo pacchetto da trasmettere prelevandolo dalla coda appartenente alla classe più prioritaria tra quelle non vuote. Di conseguenza, i datagrammi appartenenti a una classe a priorità inferiore (come il traffico web HTTP) vengono trasmessi sul collegamento soltanto dopo che le code delle classi a priorità superiore (come il traffico audio o VoIP, più sensibile al ritardo) si sono completamente svuotate.

> [!example] Operazioni di coda con priorità
> ![[Pasted image 20261207171139.png]]

La figura mostra una coda con due classi di priorità; alla più alta appartengono i pacchetti 1, 3 e 4, mentre 2 e 5 appartengono alla classe con bassa priorità. Quando giunge il pacchetto 1, il collegamento è libero e il pacchetto 1 inizia subito a essere trasmesso. Nel frattempo, pervengono i pacchetti 2 e 3 che sono posti nelle rispettive code. Dopo il primo invio viene selezionato il pacchetto 3 che, nonostante sia arrivato dopo, ha una classe di priorità più alta di 2. Una volta terminata la trasmissione del pacchetto 3 il pacchetto 2 inizia a essere trasmesso e durante la trasmissione sopraggiunge il pacchetto 4 ad alta priorità. Nella modalità senza prelazione (**non-preemptive priority queuing**), la trasmissione del pacchetto 2 non viene interrotta e il pacchetto 4 viene trasmesso subito dopo la sua conclusione.

### Round Robin e Weighted Fair Queuing (WFQ)

Anche nella disciplina **Round Robin** (**RR**) i datagrammi vengono classificati e inseriti in code distinte per classe di traffico, ma senza imporre una rigida priorità assoluta di servizio. Lo schedulatore adotta invece un’alternanza ciclica a rotazione, trasmettendo a turno un datagramma da ciascuna coda: nella forma più semplice con due classi, viene inviato prima un pacchetto della classe 1, poi uno della classe 2, quindi nuovamente uno della classe 1 e così via. Nella sua versione più diffusa, detta modalità conservativa (**work-conserving round robin**), il collegamento non rimane mai inattivo fintanto che vi sono pacchetti in attesa di una qualsiasi classe, per cui, se al proprio turno la coda di una classe risulta vuota, lo schedulatore controlla e serve immediatamente quella successiva.

> [!example] Operazioni di una coda round robin con due classi
> ![[Pasted image 20261209161754.png]]

Nello schema i pacchetti 1, 2 e 4 sono assegnati alla prima classe e gli altri alla seconda. Il pacchetto 1 inizia a essere trasmesso subito dopo il suo ingresso nel buffer. Nel frattempo sopraggiungono i pacchetti 2 e 3 che vengono posti nelle rispettive code. Terminato il primo invio, lo schedulatore cerca un pacchetto del secondo gruppo e quindi trasmette quello contrassegnato con il numero 3; poi estrae il pacchetto 2 dalla coda della prima classe e lo invia. Terminata la trasmissione e non essendoci altri pacchetti del secondo gruppo viene immediatamente inviato il pacchetto 4.

Una generalizzazione del Round Robin ampiamente impiegata nei router reali è l’accodamento equo ponderato (**WFQ**, **Weighted Fair Queuing**).

> [!info] Accodamento equo ponderato (WFQ)
> ![[Pasted image 20261207171249.png]]

Come nel Round Robin, i pacchetti in arrivo vengono classificati, inseriti nella coda della rispettiva classe e serviti in modo ciclico e conservativo, spostandosi immediatamente alla classe successiva quando una coda risulta vuota. La differenza sostanziale consiste nell’assegnazione di un peso $w_i$ a ciascuna classe $i$; in questo modo le diverse classi non ricevono necessariamente la medesima quota di servizio, ma ottengono una frazione della banda del collegamento proporzionale al proprio peso. In particolare, a ogni classe $i$ viene garantita una porzione della larghezza di banda almeno pari a:

$$R \times \frac{w_i}{\sum_j w_j}$$

dove $R$ rappresenta il tasso trasmissivo del collegamento e la somma al denominatore raccoglie i pesi delle classi attive che hanno pacchetti da trasmettere (ovvero di tutte le classi nel caso peggiore). Grazie a questo meccanismo, WFQ consente di ripartire in modo flessibile e controllato la banda tra le classi di traffico, isolandole l’una dall’altra, e si riconduce esattamente al comportamento del Round Robin nel caso particolare in cui tutte le classi possiedano lo stesso peso.

# Protocollo IP

Trattiamo più a fondo il protocollo Internet (IP, Internet Protocol).

Esistono attualmente due versioni di IP:

- **IPv4**: versione ampiamente adottata (versione 4).
- **IPv6**: versione successiva (versione 6), progettata in sostituzione di IPv4.

## IPv4

Il protocollo Internet (**IP**, **Internet Protocol**) fornisce un servizio di consegna di tipo **best-effort** per trasportare i datagrammi dalla sorgente alla destinazione, indipendentemente dalla presenza e dalla tipologia delle reti intermedie attraversate lungo il percorso. IP è un protocollo **non orientato alla connessione**, in quanto ogni datagramma contiene al proprio interno gli indirizzi di sorgente e di destinazione e può seguire un percorso diverso dagli altri, ed è **non affidabile**, poiché non garantisce che i datagrammi arrivino a destinazione né che giungano nell’ordine in cui sono stati trasmessi. La versione storicamente più diffusa è **IPv4**, basata su indirizzi a 32 bit, affiancata dalla versione più recente **IPv6**, che adotta indirizzi a 128 bit.

### Formato dei datagrammi IPv4

> [!info] Formato dei datagrammi IPv4
> ![[Pasted image 20261209172816.png]]

I campi che compongono un datagramma IPv4 sono i seguenti:

- **Numero di versione** (**version number**): questi 4 bit specificano la versione del protocollo IP del datagramma (valore 4 per IPv4) e consentono al router di interpretarne correttamente il formato.
- **Lunghezza dell’intestazione** (**header length**): poiché un datagramma IPv4 può contenere un numero variabile di opzioni incluse nell’intestazione, questi 4 bit indicano la dimensione dell’intestazione stessa (espressa in parole da 32 bit) e permettono di stabilire dove iniziano effettivamente i dati. La maggior parte dei datagrammi IPv4 non include opzioni, pertanto l’intestazione tipica misura 20 byte (mentre con le opzioni può raggiungere un massimo di 60 byte).
- **Tipo di servizio** (**TOS**, **type of service**): questi bit sono stati introdotti nell’intestazione IPv4 per distinguere differenti tipologie di datagrammi, ad esempio quelli che richiedono basso ritardo, elevato throughput o maggiore affidabilità, consentendo di separare il traffico in tempo reale (come la telefonia) da altro traffico (come FTP). Lo specifico livello di servizio è gestito dall’amministratore del router; inoltre, due bit di questo campo sono impiegati per la notifica esplicita di congestione (ECN).
- **Lunghezza del datagramma** (**datagram length**): indica la lunghezza complessiva del datagramma IP, comprensiva di intestazione e dati, espressa in byte. Essendo un campo da 16 bit, la dimensione massima teorica di un datagramma IPv4 è pari a 65.535 byte, anche se nella pratica raramente supera i 1500 byte, così da rientrare nella dimensione massima del campo dati dei frame Ethernet.
- **Identificatore, flag e offset di frammentazione** (**identifier, flags, fragmentation offset**): questi tre campi gestiscono la frammentazione IPv4, attraverso la quale un datagramma IP troppo grande viene suddiviso in datagrammi più piccoli inoltrati in modo indipendente verso la destinazione finale, dove vengono riassemblati prima che il payload sia consegnato al livello di trasporto (meccanismo approfondito nella sezione seguente).
- **Tempo di vita** (**TTL**, **time-to-live**): garantisce che i datagrammi non circolino all’infinito nella rete, ad esempio in presenza di cicli di instradamento. Il campo viene decrementato di un’unità a ogni router che elabora il datagramma; quando raggiunge il valore 0, il datagramma viene scartato e il router invia un messaggio di errore ICMP verso la sorgente.
- **Protocollo** (**protocol**): utilizzato quando il datagramma giunge all’host di destinazione finale, indica il protocollo di livello superiore al quale devono essere consegnati i dati contenuti nel payload. Ad esempio, il valore 1 identifica ICMP, il valore 6 indica TCP e il valore 17 designa UDP. Il numero di protocollo nel datagramma IP svolge quindi un ruolo analogo al numero di porta nel segmento di trasporto: il primo collega il livello di rete al livello di trasporto, mentre il secondo collega il livello di trasporto al livello di applicazione.
- **Checksum dell’intestazione** (**header checksum**): consente ai router di rilevare errori sui bit nell’intestazione dei datagrammi ricevuti. Viene calcolato considerando ogni coppia di byte dell’intestazione come numeri a 16 bit sommati in complemento a 1; come visto nel capitolo [[5 - Livello di trasporto]], il complemento a 1 di tale somma, noto come checksum Internet, viene memorizzato nel campo checksum dell’intestazione IP. Ogni router ricalcola questo valore per ciascun datagramma ricevuto e, in caso di mancata corrispondenza, rileva un errore e scarta normalmente il datagramma. Poiché il campo TTL (e gli eventuali campi opzione) varia a ogni salto, il checksum deve essere ricalcolato e aggiornato presso ogni router. La verifica degli errori avviene sia a livello di rete sia a livello di trasporto per due ragioni principali: in primo luogo, il checksum IP controlla esclusivamente l’intestazione del datagramma, mentre il checksum TCP o UDP copre l’intero segmento; in secondo luogo, TCP/UDP e IP non appartengono necessariamente alla medesima pila protocollare, poiché TCP può poggiare su protocolli di rete diversi da IP e IP può trasportare dati non destinati a TCP o UDP.
- **Indirizzi IP sorgente e destinazione** (**source and destination IP addresses**): campi da 32 bit ciascuno nei quali l’host mittente inserisce rispettivamente il proprio indirizzo IP e quello della destinazione, spesso ricavato tramite una risoluzione DNS.
- **Opzioni** (**options**): consentono di estendere l’intestazione IPv4 per esigenze sporadiche, evitando di appesantire l’intestazione di tutti i datagrammi. Tuttavia, la loro lunghezza variabile impedisce di conoscere a priori l’inizio del campo dati e rende non uniforme il tempo di elaborazione sui router ad alte prestazioni; per questi motivi le opzioni sono state rimosse dall’intestazione fissa di IPv6.
- **Dati** (**payload**): contengono generalmente il segmento di livello di trasporto (TCP o UDP) da recapitare alla destinazione, ma possono trasportare anche altri messaggi di controllo, come i pacchetti ICMP.

Il protocollo ICMP verrà approfondito più avanti; per ora ci basta sapere che si occupa di trasmettere segnalazioni di malfunzionamento, informazioni di controllo e messaggi tra i vari componenti di una rete di calcolatori.

In assenza di opzioni, i datagrammi IPv4 hanno dunque un’intestazione di 20 byte. Di conseguenza, i datagrammi non frammentati che incapsulano un segmento TCP standard presentano un’intestazione complessiva di 40 byte, data dalla somma dei 20 byte dell’intestazione IPv4 e dei 20 byte dell’intestazione TCP, seguiti dal messaggio di livello applicativo.

### Frammentazione IPv4

Ogni tecnologia di livello di collegamento impone un limite superiore alla quantità di dati che un singolo frame può trasportare, definito **MTU** (**Maximum Transmission Unit**). Poiché un datagramma IPv4 può attraversare lungo il proprio percorso reti caratterizzate da tecnologie differenti, ciascuna con una propria MTU, può accadere che un router riceva un datagramma di dimensioni superiori all’MTU del collegamento su cui deve inoltrarlo. In IPv4 tale incompatibilità viene risolta mediante la frammentazione: il datagramma originale viene suddiviso in due o più datagrammi IPv4 più piccoli, detti frammenti, ciascuno dotato di una propria intestazione IPv4 e di una porzione del carico utile originario. Ogni frammento viene poi instradato in modo indipendente attraverso la rete fino all’host di destinazione, che rappresenta l’unico nodo incaricato del riassemblaggio finale prima di consegnare i dati ricostruiti al livello di trasporto. Mantenere il riassemblaggio esclusivamente presso i sistemi periferici evita di sovraccaricare i router intermedi, i quali inoltre potrebbero non vedere transitare tutti i frammenti qualora questi seguissero cammini diversi; si ricorda invece che IPv6 ha eliminato del tutto la frammentazione presso i router intermedi.

#### Campi di controllo della frammentazione: Identificatore, Flag (RS, DF, MF) e Offset

Per consentire all’host destinatario di riconoscere e ricomporre correttamente i frammenti appartenenti allo stesso datagramma, l’intestazione IPv4 impiega tre campi dedicati:

- **Identificatore** (16 bit): è un numero assegnato dall’host sorgente al datagramma originale e copiato identico nell’intestazione di tutti i suoi frammenti. Combinato con gli indirizzi IP di sorgente e destinazione e con il campo protocollo, permette al destinatario di raggruppare i frammenti relativi al medesimo datagramma.
- **Flag** (3 bit): sono tre bit di controllo denominati RS, DF e MF, ciascuno con un ruolo preciso nella gestione della frammentazione:
    - **RS** (**Reserved**): primo bit riservato per utilizzi futuri, che deve essere sempre impostato a 0.
    - **DF** (**Don’t Fragment**): secondo bit, che indica se la frammentazione del datagramma è vietata. Se vale 0, i router sono autorizzati a frammentare il datagramma qualora superi l’MTU del collegamento uscente; se vale 1, la frammentazione è proibita e un router che incontri un collegamento con MTU insufficiente è costretto a scartare il pacchetto, notificando l’errore alla sorgente tramite ICMP.
    - **MF** (**More Fragments**): terzo bit, che segnala la presenza di ulteriori frammenti successivi. Viene impostato a 1 in tutti i frammenti a eccezione dell’ultimo, nel quale assume valore 0 per indicare al ricevente la conclusione del datagramma originale (anche un datagramma mai frammentato presenta `MF = 0`).
- **Offset di frammentazione** (13 bit): indica la posizione esatta del payload trasportato dal frammento rispetto all’inizio del campo dati del datagramma originale. Poiché la lunghezza massima di un datagramma può raggiungere 65.535 byte ma l’offset dispone di 13 bit (capaci di rappresentare $2^{13} = 8192$ valori), tale campo è espresso in unità da 8 byte. Di conseguenza, la posizione effettiva in byte si ottiene moltiplicando l’offset per 8 e la lunghezza del payload di ogni frammento, tranne eventualmente l’ultimo, deve essere un multiplo di 8 byte. Il primo frammento (così come un datagramma non frammentato) presenta sempre un offset pari a 0.

#### Confronto tra Ethernet MTU, IP MTU e TCP MSS

Per prevenire la frammentazione e comprendere come i dati applicativi vengano dimensionati lungo la pila protocollare, occorre distinguere con chiarezza tre grandezze riferite a livelli differenti, analizzate tipicamente nel caso standard di una rete Ethernet:

| Grandezza | Livello | Definizione | Valore tipico (Ethernet / IPv4) |
| --- | --- | --- | --- |
| Ethernet MTU | Collegamento (L2) | Dimensione massima del campo dati (payload) trasportabile all’interno di un frame Ethernet, escluse l’intestazione Ethernet e il campo CRC | 1500 byte |
| IP MTU | Rete (L3) | Dimensione massima dell’intero datagramma IP (intestazione IP + payload IP) trasmissibile sul link sottostante senza frammentazione | 1500 byte (20 byte header IPv4 + 1480 byte payload IP) |
| TCP MSS | Trasporto (L4) | Dimensione massima dei soli dati applicativi (payload) contenuti in un singolo segmento TCP, escluse le intestazioni TCP e IP | 1460 byte |

Sul collegamento Ethernet standard, la MTU Ethernet pari a 1500 byte delimita il campo dati del frame di livello 2 e determina quindi direttamente la MTU IP, ossia la dimensione massima del datagramma IPv4 incapsulabile senza frammentazione. Poiché un’intestazione IPv4 priva di opzioni occupa 20 byte, lo spazio residuo disponibile per il carico utile di livello di rete è pari a 1480 byte. Scendendo al contenuto applicativo trasportato da TCP, occorre sottrarre anche i 20 byte dell’intestazione TCP standard; la relazione fondamentale tra i tre livelli è quindi espressa da:

$$\text{IP MTU} = \text{TCP MSS} + \text{header TCP} + \text{header IP}$$

Da tale relazione si ricava il valore standard del TCP MSS (Maximum Segment Size) su rete Ethernet con IPv4:

$$\text{TCP MSS} = 1500 - 20 - 20 = 1460\text{ byte}$$

Negoziare opportunamente il valore di MSS durante l’instaurazione della connessione TCP permette agli host di generare segmenti che producono datagrammi IP già compatibili con l’MTU della rete locale, evitando la frammentazione sul primo collegamento.

#### Path MTU Discovery (PMTUD)

Nonostante IPv4 supporti la frammentazione nei router intermedi, nella pratica moderna si cerca di evitarla il più possibile. La frammentazione introduce infatti un carico computazionale aggiuntivo sia sui router (costretti a suddividere il pacchetto, creare nuove intestazioni e ricalcolare i checksum) sia sugli host di destinazione (chiamati a bufferizzare e riassemblare i frammenti), amplifica l’effetto delle perdite di rete, poiché lo smarrimento di un singolo frammento rende inutilizzabile l’intero datagramma originale e impone la ritrasmissione dell’intero segmento a livello di trasporto, ed espone a problematiche di gestione e filtraggio del traffico.

Per prevenire la frammentazione lungo l’intero cammino tra sorgente e destinazione, anche in presenza di collegamenti intermedi con MTU inferiore a quella della rete locale, gli host ricorrono al meccanismo di **Path MTU Discovery** (**PMTUD**). L’obiettivo del PMTUD è scoprire dinamicamente la Path MTU, definita come il valore minimo tra le MTU di tutti i collegamenti attraversati lungo il percorso dalla sorgente alla destinazione.

Il funzionamento del PMTUD si basa sull’uso combinato del flag **DF** dell’intestazione IPv4 e dei messaggi di errore **ICMP di tipo 3, codice 4**. All’avvio della comunicazione, l’host sorgente assume come stima iniziale della Path MTU l’MTU della propria interfaccia di uscita (ad esempio 1500 byte su Ethernet) e trasmette tutti i datagrammi IPv4 impostando il bit `DF = 1`, vietando esplicitamente ai router di frammentarli. Se un router intermedio si trova a dover inoltrare uno di questi datagrammi su un collegamento dotato di un’MTU inferiore alla dimensione del pacchetto, non potendolo frammentare lo scarta e restituisce all’host sorgente un messaggio di errore **ICMP Tipo 3, Codice 4** (**Destination Unreachable: Fragmentation Needed and DF Set**, ovvero destinazione irraggiungibile perché la frammentazione è necessaria ma il flag DF è impostato). Come tutti i messaggi di errore ICMP, il pacchetto di risposta riporta il tipo, il codice, l’intestazione IP e almeno i primi 8 byte di dati del datagramma scartato, includendo inoltre il campo **Next-Hop MTU**, che comunica alla sorgente l’esatta MTU del collegamento che ha impedito l’inoltro.

Alla ricezione del messaggio ICMP Tipo 3, Codice 4, l’host sorgente riduce la propria stima della Path MTU al valore segnalato dal router, adegua di conseguenza la dimensione massima dei datagrammi trasmessi (e quindi il TCP MSS effettivo) e ritrasmette i dati in pacchetti più piccoli, continuando a mantenere `DF = 1`. Qualora lungo la parte restante del percorso sia presente un ulteriore collegamento con MTU ancora minore, il meccanismo si ripete fino a convergere alla minima MTU dell’intero cammino, consentendo la consegna dei datagrammi senza alcuna frammentazione. Poiché i percorsi di rete possono variare dinamicamente nel tempo, la sorgente può inoltre tentare periodicamente di inviare pacchetti più grandi per verificare se la Path MTU del percorso corrente sia aumentata.

### Indirizzamento IPv4

Un host dispone tipicamente di un solo collegamento verso la rete (o più di uno, come nel caso di un portatile dotato sia di connessione Ethernet cablata sia di connessione Wi-Fi), mentre un router ha il compito di ricevere datagrammi su un collegamento e di inoltrarli su un altro, disponendo quindi necessariamente di due o più collegamenti verso la rete. Il confine fisico e logico tra un host (oppure un router) e uno dei suoi collegamenti è definito interfaccia. Poiché ogni host e ogni router devono poter inviare e ricevere datagrammi IP attraverso ciascun collegamento a cui sono connessi, il protocollo IP richiede che ogni interfaccia possieda il proprio indirizzo IP. Dal punto di vista rigoroso, pertanto, un indirizzo IP è tecnicamente associato a una singola interfaccia e non all’host o al router che la contiene. Di conseguenza, un host dotato di due interfacce possiede due indirizzi IP distinti, e un router dispone sempre di un indirizzo IP diverso per ciascuna delle proprie interfacce di collegamento.

Ogni indirizzo IPv4 ha una lunghezza fissa di 32 bit (equivalenti a 4 byte), il che mette a disposizione uno spazio teorico complessivo di $2^{32}$ indirizzi differenti (pari a 4.294.967.296, ovvero circa 4,3 miliardi di indirizzi). Per rendere più agevole la lettura e la configurazione da parte degli esseri umani, gli indirizzi IPv4 vengono abitualmente rappresentati mediante la **notazione decimale puntata** (**dotted-decimal notation**): i 32 bit dell’indirizzo sono suddivisi in quattro gruppi da 8 bit ciascuno (detti byte o ottetti), ogni ottetto viene convertito nel corrispondente numero decimale compreso tra 0 e 255, e i quattro numeri così ottenuti vengono separati da un punto. A titolo di esempio, l’indirizzo IPv4 `193.32.216.9` corrisponde alla sequenza binaria a 32 bit `11000001 00100000 11011000 00001001`, poiché 193 equivale in binario a `11000001`, 32 a `00100000`, 216 a `11011000` e 9 a `00001001`.

Gli indirizzi IPv4 non vengono assegnati in modo piatto e casuale, ma seguono una struttura gerarchica, dove ogni indirizzo è idealmente suddiviso in due porzioni contigue:

- La porzione più significativa (a sinistra) prende il nome di **identificatore di rete** (**netid** o prefisso di rete) e individua la specifica rete o sottorete alla quale l’interfaccia è collegata.
- La porzione meno significativa (a destra) prende il nome di **identificatore di host** (**hostid**) e identifica univocamente la singola interfaccia all’interno di quella rete.

Questa organizzazione gerarchica risulta essenziale per la scalabilità di Internet, poiché consente ai router di inoltrare i datagrammi esaminando soltanto la parte di rete dell’indirizzo di destinazione e mantenendo nelle tabelle di inoltro una singola voce per intere reti, anziché una voce per ogni singolo host connesso al mondo.

> [!example] Indirizzi delle interfacce e sottoreti
> ![[Pasted image 20261210164345.png]]

Poiché gli indirizzi IPv4 sono strutturati in modo gerarchico, tutte le interfacce appartenenti alla medesima porzione locale di rete condividono la stessa parte iniziale di bit. Nel linguaggio del protocollo IP, una **sottorete** (**subnet**) è definita come l’insieme di interfacce di dispositivi (host e router) che possiedono la medesima parte di rete nell’indirizzo IP e che sono in grado di raggiungersi fisicamente tra loro senza dover attraversare alcun router intermedio.

> [!example] Esempio di sottoreti
> ![[Pasted image 20261209184000.png]]

Considerando ad esempio un router dotato di tre interfacce che interconnette tre diverse reti locali, ciascuna delle tre reti locali costituisce una sottorete distinta (come `223.1.1.0/24`, `223.1.2.0/24` e `223.1.3.0/24`), e ognuna delle tre interfacce del router assume un indirizzo appartenente alla sottorete a cui è attestata (rispettivamente un indirizzo che inizia con `223.1.1`, uno che inizia con `223.1.2` e uno che inizia con `223.1.3`).

Per identificare in modo sistematico tutte le sottoreti presenti in una qualsiasi topologia di rete, anche complessa, si applica una semplice regola pratica: si scollegano concettualmente tutte le interfacce dai rispettivi host e router, lasciando intatti i collegamenti fisici e gli eventuali switch di livello 2 che le uniscono; ciascuna “isola” che si viene a formare corrisponde esattamente a una sottorete IP.

> [!example] Esempio di sottoreti con indirizzi delle interfacce per host
> ![[Pasted image 20261210164203.png]]

Applicando questo criterio alla topologia mostrata in figura, composta da tre reti di host collegate tra loro tramite tre router interconnessi a triangolo mediante collegamenti punto-punto, emergono complessivamente sei sottoreti: le tre sottoreti che raggruppano gli host (ciascuna con la relativa interfaccia del router di accesso) e altre tre sottoreti costituite dai singoli collegamenti punto-punto che uniscono a coppie le interfacce dei router. Anche un collegamento diretto tra due soli router costituisce dunque a tutti gli effetti una sottorete IP.

Per consentire a host e router di separare in modo univoco la parte di rete dalla parte di host all’interno di un indirizzo IPv4 a 32 bit, si affianca all’indirizzo una **maschera di sottorete** (**subnet mask**). La maschera di sottorete è anch’essa una sequenza di 32 bit, espressa in notazione decimale puntata, formata da un blocco contiguo di bit impostati a 1 in corrispondenza del prefisso di rete e da un blocco contiguo di bit impostati a 0 in corrispondenza della parte host. Per esempio, una sottorete con prefisso di 24 bit (indicata brevemente con `/24`) utilizza la maschera `255.255.255.0`, che in binario corrisponde a ventiquattro bit a 1 seguiti da otto bit a 0. Eseguendo l’operazione logica di AND bit a bit tra l’indirizzo IP di una qualunque interfaccia e la relativa maschera di sottorete, i bit della parte host vengono azzerati e si ottiene esattamente l’indirizzo identificativo della sottorete (per esempio, l’AND bit a bit tra `223.1.1.2` e `255.255.255.0` restituisce `223.1.1.0`).

#### Indirizzamento classful (metodo legacy)

Prima dell’adozione dello schema moderno senza classi, l’indirizzamento IPv4 si basava sul modello **classful** (indirizzamento a classi), nel quale lo spazio complessivo degli indirizzi era suddiviso in modo rigido in cinque classi denominate A, B, C, D ed E. In questo schema non era necessario trasmettere o memorizzare esplicitamente la lunghezza del prefisso di rete, poiché la classe di appartenenza di un indirizzo (e quindi la sua maschera di default) veniva determinata univocamente ispezionando i primi bit più significativi dell’indirizzo stesso, ovvero verificando il valore del primo ottetto in notazione decimale puntata.

Le prime tre classi (A, B e C) erano dedicate all’indirizzamento **unicast**, cioè all’identificazione di singole reti e interfacce, e imponevano una separazione fissa tra netid e hostid esclusivamente in corrispondenza dei confini di byte (8, 16 oppure 24 bit). Gli indirizzi di **Classe A** iniziano con il bit `0` (primo ottetto compreso tra 0 e 127), riservano 8 bit al netid (di cui 7 bit variabili, poiché il primo è fisso) e 24 bit all’hostid, adottando come maschera di default `255.0.0.0` (`/8`). Escludendo le reti riservate `0.0.0.0/8` e `127.0.0.0/8`, la classe A consente soltanto 126 reti distinte, ma ciascuna capace di ospitare fino a $2^{24} - 2 = 16.777.214$ host; era perciò pensata per pochissime organizzazioni di dimensioni colossali. Gli indirizzi di **Classe B** iniziano con la sequenza binaria `10` (primo ottetto compreso tra 128 e 191), destinano 16 bit al netid (14 bit variabili, pari a $2^{14} = 16.384$ reti) e 16 bit all’hostid ($2^{16} - 2 = 65.534$ host per rete), con maschera di default `255.255.0.0` (`/16`), risultando rivolti a organizzazioni medio-grandi. Gli indirizzi di **Classe C** iniziano con i bit `110` (primo ottetto compreso tra 192 e 223), assegnano 24 bit al netid (21 bit variabili, pari a $2^{21} = 2.097.152$ reti) e 8 bit all’hostid ($2^8 - 2 = 254$ host per rete), con maschera di default `255.255.255.0` (`/24`), adattandosi a piccole reti locali.

Le ultime due classi non prevedono invece una suddivisione tra identificatore di rete e identificatore di host e non dispongono di una maschera di default per il routing unicast. Gli indirizzi di Classe D iniziano con i quattro bit `1110` (primo ottetto compreso tra 224 e 239) e sono riservati all’indirizzamento **multicast**, utilizzato per recapitare uno stesso datagramma a un gruppo specifico di host sottoscrittori. Gli indirizzi di Classe E iniziano con i quattro bit `1111` (primo ottetto compreso tra 240 e 255) e sono stati riservati per usi sperimentali e impieghi futuri (fatta eccezione per il valore estremo `255.255.255.255`, dedicato al broadcast limitato).

![[Pasted image 20261210184552.png]]

Con la rapida espansione di Internet, i limiti del modello classful divennero ben presto insostenibili. Il difetto strutturale principale risiedeva nella rigidità della suddivisione a tre sole taglie fisse (`/8`, `/16` e `/24`), del tutto inadeguata a rispecchiare le dimensioni reali delle reti aziendali e universitarie. Una sottorete di classe C, potendo indirizzare al massimo 254 host, risultava infatti insufficiente per la maggior parte delle organizzazioni di medie dimensioni; d’altra parte, assegnare una rete di classe B a un’organizzazione che necessitava, per esempio, di soli 2.000 indirizzi comportava lo spreco di oltre 63.000 indirizzi IPv4 inutilizzati e non riassegnabili ad altri. Qualora, per evitare tale spreco, si tentasse di assegnare alla stessa organizzazione più blocchi separati di classe C (nell’esempio, otto reti di classe C), si generava un secondo problema altrettanto grave: la proliferazione incontrollata delle voci nelle tabelle di instradamento dei router di dorsale di Internet. L’inefficienza allocativa del modello classful rischiava quindi di provocare contemporaneamente il rapido esaurimento dello spazio di indirizzamento IPv4 (in particolare delle reti di classe B) e la saturazione della memoria dei router globali.

#### Indirizzamento CIDR

Per superare le limitazioni dell’indirizzamento a classi, la strategia di assegnazione degli indirizzi di Internet è stata ridefinita introducendo il **CIDR** (**Classless Interdomain Routing**, instradamento interdominio senza classi). CIDR generalizza il concetto di indirizzamento di sottorete abbandonando i confini rigidi a 8, 16 e 24 bit e consentendo alla parte di rete di avere una lunghezza arbitraria, compresa tra 0 e 32 bit. Nella **notazione CIDR** (spesso chiamata **slash notation**), un indirizzo o un blocco di indirizzi viene rappresentato nella forma `a.b.c.d/x`, dove `a.b.c.d` è l’indirizzo IPv4 in notazione decimale puntata e il numero $x$ indica quanti bit più significativi definiscono la parte di rete, denominata **prefisso** (o prefisso di rete). I rimanenti $32 - x$ bit identificano le singole interfacce all’interno del blocco. Poiché l’indirizzo con tutti i bit host a 0 identifica la rete stessa e quello con tutti i bit host a 1 rappresenta l’indirizzo di broadcast diretto, un blocco CIDR di prefisso `/x` mette a disposizione $2^{32-x}$ indirizzi totali, dei quali $2^{32-x} - 2$ risultano effettivamente assegnabili agli host.

All’interno di un’organizzazione a cui sia stato assegnato un determinato prefisso CIDR, l’amministratore di rete può applicare il subnetting per suddividere lo spazio ricevuto in più sottoreti interne: ciò avviene prendendo in prestito $k$ bit dalla porzione host e spostandoli nella parte di rete, allungando così il prefisso da $x$ a $x + k$ e ottenendo fino a $2^k$ sottoreti distinte. Grazie a CIDR è inoltre possibile ricorrere alle maschere di sottorete a lunghezza variabile (**VLSM**, **Variable Length Subnet Mask**), che permettono di partizionare lo stesso blocco iniziale in sottoreti di dimensioni differenti in base al reale numero di host richiesti da ciascun reparto o collegamento punto-punto. Soltanto i router interni all’organizzazione devono conoscere la suddivisione dettagliata in sottoreti; i router esterni si limitano a esaminare il solo prefisso di lunghezza $x$ associato all’intera organizzazione.

#### Aggregazione di indirizzi (supernetting)

Uno dei benefici strutturali più rilevanti introdotti da CIDR consiste nella possibilità di realizzare l’aggregazione di indirizzi (nota anche come route aggregation, route summarization o **supernetting**), ossia l’operazione duale rispetto al subnetting mediante la quale più blocchi di indirizzi contigui vengono raggruppati e annunciati al resto di Internet attraverso un unico prefisso di rete più corto. Questo meccanismo permette di contenere drasticamente la dimensione delle tabelle di instradamento dei router di dorsale, riducendo sia il consumo di memoria sia il carico dei protocolli di routing interdominio.

> [!example] Esempio di supernetting
> ![[Pasted image 20261210172422.png]]

Prendiamo uno scenario ipotetico, in cui un provider (denominato Scappo-Con-La-Cassa-ISP) dispone del blocco **aggregato** `200.23.16.0/20` e lo suddivide equamente tra otto organizzazioni clienti, assegnando a ciascuna un blocco contiguo `/23` (dalla prima organizzazione fino all’ottava, come `200.23.18.0/23` per l’Organizzazione 1, `200.23.20.0/23` per l’Organizzazione 2 e così via fino a `200.23.30.0/23` per l’Organizzazione 7). Poiché tutti gli otto blocchi `/23` condividono i medesimi 20 bit iniziali, Scappo-Con-La-Cassa-ISP non ha bisogno di annunciare otto rotte distinte verso Internet: gli è sufficiente pubblicare un’unica voce aggregata corrispondente a `200.23.16.0/20`, comunicando ai router esterni di inviargli qualsiasi datagramma il cui indirizzo di destinazione inizi con quei 20 bit. Saranno poi i router interni all’ISP a esaminare i bit successivi per smistare ciascun pacchetto verso la specifica organizzazione destinataria.

L’aggregazione dei prefissi convive in modo del tutto coerente con i cambiamenti di provider grazie alla regola del **Longest Prefix Match** (**LPM**) applicata durante l’inoltro. Supponiamo infatti che l’Organizzazione 1 (titolare del blocco `200.23.18.0/23`) decida di rescindere il contratto con Scappo-Con-La-Cassa-ISP per connettersi a un diverso fornitore, ISP-Siamo-Noi, il quale gestisce il blocco `199.31.0.0/16`. Rinumerare tutti i router e gli host dell’Organizzazione 1 per portarli all’interno dello spazio `199.31.0.0/16` rappresenterebbe un’operazione complessa e onerosa; nella pratica, l’organizzazione conserva il proprio blocco `200.23.18.0/23`. Di conseguenza, Scappo-Con-La-Cassa-ISP continua ad annunciare verso Internet il blocco aggregato `200.23.16.0/20`, mentre ISP-Siamo-Noi annuncia sia il proprio blocco `199.31.0.0/16` sia il prefisso specifico `200.23.18.0/23`. Quando un router esterno deve inoltrare un datagramma diretto a un host dell’Organizzazione 1, riscontra una corrispondenza con entrambe le voci (`200.23.16.0/20` e `200.23.18.0/23`), ma applicando la regola del prefisso più lungo seleziona univocamente la rotta `/23` verso ISP-Siamo-Noi, garantendo il corretto recapito senza compromettere l’aggregazione delle altre sette organizzazioni.

Dal punto di vista formale, tuttavia, non è possibile aggregare arbitrariamente un qualsiasi insieme di reti in un singolo prefisso CIDR. Affinché il supernetting risulti valido ed esatto (ossia capace di rappresentare esattamente l’unione dei blocchi originari senza includere indirizzi estranei né lasciare lacune), devono essere soddisfatti precisi requisiti formali:

- I blocchi di indirizzi da aggregare devono essere contigui nello spazio di indirizzamento IPv4, senza interruzioni tra la fine di un blocco e l’inizio del successivo.
- Nel caso di blocchi di uguale dimensione, il numero di blocchi da aggregare deve essere una potenza di 2 (ovvero $2^k$ blocchi, come 2, 4 o 8 sottoreti; aggregando $2^k$ blocchi di prefisso `/x` si ottiene un unico supernet di prefisso `/(x - k)`).
- L’insieme dei blocchi deve essere correttamente allineato rispetto ai confini binari della nuova maschera: il primo indirizzo del blocco aggregato deve essere divisibile per la dimensione complessiva del supernet, il che equivale a richiedere che tutti i bit della nuova porzione host siano pari a 0.

Il calcolo del prefisso aggregato a partire dagli indirizzi di rete dei blocchi da unificare si esegue in modo sistematico passando alla rappresentazione binaria. Si scrivono in formato binario a 32 bit gli indirizzi di rete dei blocchi interessati (concentrandosi in particolare sull’ottetto in cui i valori differiscono) e li si confronta bit per bit procedendo da sinistra verso destra, allo scopo di individuare la sequenza più lunga di bit iniziali identici condivisi da tutti i blocchi. Il numero $p$ di bit comuni consecutivi partendo dal bit più significativo fornisce direttamente la lunghezza del nuovo prefisso CIDR (`/p`). L’indirizzo di rete del blocco aggregato si ottiene mantenendo inalterati i $p$ bit comuni e imponendo a 0 tutti i rimanenti $32 - p$ bit a destra, mentre la corrispondente maschera di sottorete è formata da $p$ bit a 1 seguiti da $32 - p$ bit a 0. Affinché l’aggregazione sia esatta e priva di sovrapposizioni indesiderate, gli indirizzi originari devono coprire tutte le combinazioni possibili generate dai bit variabili immediatamente successivi al prefisso comune.

#### Esercizi sul subnetting e supernetting

Guardare il file [[7.1 - Esercizi sul livello di rete]].

#### Indirizzi IPv4 speciali e di broadcast

Non tutti i $2^{32}$ indirizzi definiti dallo spazio IPv4 possono essere liberamente assegnati a interfacce di host o router per il normale traffico unicast. Alcune combinazioni specifiche di bit nella porzione netid o nella porzione hostid rivestono infatti significati riservati, essenziali per il funzionamento del protocollo IP, per l’inizializzazione degli host e per la consegna collettiva dei messaggi.

Un ruolo di particolare rilievo spetta agli indirizzi di broadcast, impiegati per inviare un datagramma a tutti gli host appartenenti a una rete anziché a un singolo destinatario. In IPv4 si distinguono due forme di broadcast:

- Il **broadcast limitato** (**limited broadcast**): è rappresentato dall’indirizzo `255.255.255.255` (tutti i 32 bit impostati a 1) e quando un host trasmette un datagramma con questa destinazione, il messaggio viene recapitato a tutti gli host connessi alla medesima sottorete locale. Di norma i router non inoltrano un datagramma destinato a `255.255.255.255` al di fuori della sottorete di origine (sebbene possano essere configurati diversamente in casi particolari); questo indirizzo è fondamentale, ad esempio, nella fase iniziale di configurazione tramite DHCP, quando un host appena connesso non conosce ancora né il proprio indirizzo IP né il prefisso della rete locale.
- Il **broadcast diretto** (**directed broadcast**): presenta uno specifico netid nella parte di rete e tutti i bit impostati a 1 nella parte host (ad esempio `192.168.1.255` per la sottorete `192.168.1.0/24` oppure `128.1.255.255` per la rete `128.1.0.0/16`). Il broadcast diretto indirizza tutti gli host di una determinata rete di destinazione, anche remota. In linea teorica un datagramma di broadcast diretto viene instradato fino al router attestato sulla rete specificata e quindi consegnato in broadcast a tutti i suoi host; nella pratica moderna, tuttavia, i router disabilitano l’inoltro dei directed broadcast provenienti dall’esterno per prevenire abusi e attacchi di amplificazione.

Altri indirizzi speciali sono:

- `0.0.0.0` (tutti i 32 bit a 0): identifica “questo host sulla rete corrente” e viene utilizzato come indirizzo sorgente da un host privo di indirizzo IP durante il bootstrap (oltre a rappresentare, nella forma `0.0.0.0/0`, la rotta di default nelle tabelle di instradamento).
- **Indirizzo di loopback** `127.0.0.0/8` (`127.x.x.x`, con `127.0.0.1` come valore convenzionale più diffuso): qualunque datagramma inviato verso un indirizzo di loopback non viene mai immesso sul mezzo fisico esterno, ma viene reindirizzato internamente dal software di rete allo stesso host mittente, risultando indispensabile per collaudare lo stack TCP/IP locale e far comunicare processi residenti sulla medesima macchina.

#### Ottenimento di un indirizzo IPv4

Quando un’organizzazione (come un’azienda o un’università) necessita di un blocco di indirizzi IP da distribuire sulle proprie sottoreti interne, si rivolge in primo luogo al proprio ISP (Internet Service Provider), il quale le assegna una porzione contigua ricavata dal blocco più ampio di cui dispone.

> [!example] Esempio di assegnazione di porzione
> Prendiamo un ISP a cui sia stato assegnato il blocco `200.23.16.0/20`: l’ISP può suddividerlo in otto blocchi `/23` contigui e allocarne uno a ciascuna delle organizzazioni clienti, mantenendo così la coerenza gerarchica necessaria al supernetting.

A monte degli ISP, la gestione e il coordinamento globale dello spazio di indirizzamento IP fanno capo a ICANN (Internet Corporation for Assigned Names and Numbers), un’organizzazione internazionale senza scopo di lucro incaricata non solo dell’allocazione degli indirizzi IP, ma anche della gestione dei server root del DNS, dell’assegnazione dei nomi di dominio e della risoluzione delle relative controversie. Sotto il coordinamento di ICANN opera IANA (Internet Assigned Numbers Authority), l’autorità che amministra materialmente il pool globale degli indirizzi IP (oltre ai numeri di Autonomous System e ai parametri standard dei protocolli Internet).

IANA non distribuisce direttamente i blocchi di indirizzi ai singoli ISP o alle organizzazioni finali, bensì delega grandi porzioni dello spazio di indirizzamento a cinque registri regionali denominati RIR (Regional Internet Registries), ciascuno competente per una specifica macro-area geografica. I RIR gestiscono le politiche di assegnazione nella propria regione e distribuiscono i blocchi di indirizzi agli ISP e ai registri locali (LIR, Local Internet Registries), i quali provvedono infine ad allocarli ai clienti finali.

| RIR | Nome esteso | Area geografica di competenza |
| --- | --- | --- |
| RIPE NCC | Réseaux IP Européens Network Coordination Centre | Europa, Medio Oriente e parte dell’Asia centrale |
| ARIN | American Registry for Internet Numbers | Nord America e parte dei Caraibi |
| APNIC | Asia-Pacific Network Information Centre | Asia e regione del Pacifico |
| LACNIC | Latin America and Caribbean Network Information Centre | America Latina e Caraibi |
| AFRINIC | African Network Information Centre | Continente africano |

#### Assegnazione automatica degli indirizzi ai client (DHCP)

Mentre gli indirizzi dei router vengono solitamente configurati in modo manuale dall’amministratore di rete, la configurazione degli host avviene quasi sempre in maniera automatica tramite il DHCP (Dynamic Host Configuration Protocol). DHCP consente a un dispositivo appena collegato a una rete di ricevere senza intervento manuale tutte le informazioni necessarie per operare, meritandosi la definizione di protocollo plug-and-play o zero-conf.

Dal punto di vista architetturale, DHCP segue il **modello client-server** e si appoggia al protocollo di trasporto **UDP**, utilizzando la **porta UDP 67** sul lato server e la **porta UDP 68** sul lato client. In una rete aziendale o domestica, ciascuna sottorete dispone idealmente di un proprio server DHCP, ma qualora nella sottorete non sia presente un server dedicato, un router funge da **agente di inoltro DHCP** (**DHCP relay agent**) raccogliendo le richieste locali e inoltrandole verso un server DHCP centralizzato di cui conosce l’indirizzo.

Oltre all’assegnazione dell’indirizzo IP dell’host, DHCP consente di configurare automaticamente ulteriori **parametri di rete** fondamentali:

- La maschera di sottorete (subnet mask).
- L’indirizzo IP del router di primo salto (noto come gateway di default, indispensabile per raggiungere destinazioni esterne alla sottorete locale).
- L’indirizzo IP del server DNS locale.

Il server DHCP può gestire l’assegnazione degli indirizzi secondo due modalità di lease (concessione):

- **Modalità dinamica**: il server assegna all’host un indirizzo temporaneo prelevato da un pool di indirizzi disponibili per un periodo di tempo limitato (detto appunto lease time). Se il dispositivo si disconnette o lascia scadere il periodo senza rinnovarlo, l’indirizzo ritorna nel pool e può essere riassegnato a un altro utente. Questa modalità risulta particolarmente vantaggiosa nelle reti con un elevato ricambio di dispositivi mobili (come le reti Wi-Fi universitarie o pubbliche), dove il numero di utenti potenziali supera il numero di indirizzi IP simultaneamente disponibili.
- **Modalità statica basata su indirizzo MAC** (MAC-based, o prenotazione DHCP): l’amministratore configura sul server un’associazione permanente tra l’indirizzo MAC univoco di una determinata scheda di rete e uno specifico indirizzo IP. In questo modo il dispositivo ottiene sempre il medesimo indirizzo IP a ogni connessione (caratteristica essenziale per server, stampanti o apparati di rete), mantenendo al contempo i vantaggi della gestione centralizzata.

Quando un nuovo host si connette per la prima volta a una sottorete, il protocollo DHCP realizza la configurazione mediante uno scambio a quattro messaggi tra client e server (noto sinteticamente anche con l’acronimo DORA, dalle iniziali dei quattro messaggi Discover, Offer, Request, ACK):

> [!info] Interazione client-server DHCP
> ![[Pasted image 20261210181226.png]]

- **DHCP Discover** (individuazione del server): il client appena connesso non conosce ancora l’indirizzo IP del server DHCP né dispone di un proprio indirizzo IP. Per individuare un server disponibile, il client crea un messaggio `DHCP discover` contenente un identificatore di transazione (transaction ID) e il proprio indirizzo MAC, lo inserisce in un segmento UDP con porta sorgente 68 e porta destinazione 67 e lo incapsula in un datagramma IP avente come indirizzo sorgente `0.0.0.0` (“questo host”) e come indirizzo di destinazione il broadcast limitato `255.255.255.255`. Il datagramma viene quindi incapsulato in un frame di livello di collegamento broadcast e trasmesso a tutti i nodi della sottorete locale.
- **DHCP Offer** (offerta di configurazione): ogni server DHCP della sottorete che riceve il messaggio `DHCP discover` risponde con un messaggio `DHCP offer`, inviato tramite UDP dalla porta 67 alla porta 68 e tipicamente indirizzato anch’esso in broadcast a `255.255.255.255` (poiché il client non possiede ancora un indirizzo IP configurato). Il messaggio `DHCP offer` riporta l’identificatore di transazione del messaggio originale, l’indirizzo IP proposto al client nel campo `yiaddr` (**your Internet address**), la maschera di sottorete, l’indirizzo del gateway di default, l’indirizzo del server DNS e la durata della concessione (**IP address lease time**). Poiché nella stessa rete possono coesistere più server DHCP, il client può ricevere più offerte e selezionarne una.
- **DHCP Request** (richiesta di assegnazione): il client sceglie una delle offerte ricevute e risponde inviando un messaggio `DHCP request` (dalla porta UDP 68 alla porta 67, ancora con indirizzo sorgente `0.0.0.0` e destinazione broadcast `255.255.255.255`), nel quale ribadisce i parametri di configurazione accettati e specifica l’identificativo del server prescelto. L’invio in broadcast di questa richiesta ha una doppia funzione: comunica al server scelto l’intenzione di utilizzare l’indirizzo proposto e informa implicitamente gli altri server DHCP che le loro offerte non sono state selezionate, consentendo loro di rilasciare gli indirizzi riservati.
- **DHCP ACK** (conferma finale): il server DHCP selezionato convalida l’assegnazione rispondendo con un messaggio `DHCP ACK` (acknowledgment, dalla porta UDP 67 alla porta 68), che conferma definitivamente i parametri richiesti e attiva il lease. Alla ricezione del messaggio `DHCP ACK`, il client memorizza il proprio indirizzo IP, la maschera di sottorete, il server DNS e installa il gateway di default nella propria tabella di inoltro locale, potendo così iniziare a trasmettere e ricevere traffico IP per tutta la durata del lease.

Prima che il tempo di lease scada, il client può contattare direttamente il server DHCP per estendere la validità dell’indirizzo già in uso; in tali circostanze (così come in caso di rapida riconnessione di un dispositivo che ricordi la propria configurazione precedente), non è necessario ripetere la fase di individuazione e offerta, ma risultano sufficienti soltanto gli ultimi due passi dello scambio (`DHCP request` e `DHCP ACK`). Qualora invece l’indirizzo richiesto non fosse più disponibile, il server rifiuta l’assegnazione tramite un messaggio `DHCP NAK`, inducendo il client a riavviare la procedura completa a partire dal messaggio `DHCP discover`.

### NAT

La diffusione capillare delle reti domestiche e dei piccoli uffici, note come reti SOHO (Small Office, Home Office), insieme alla crescita esponenziale di dispositivi connessi quali smartphone, tablet, console di gioco, smart TV, stampanti e sensori, ha reso rapidamente evidente un problema strutturale dello spazio di indirizzamento IPv4. Se ogni dispositivo presente in ciascuna rete locale richiedesse un indirizzo IPv4 globalmente univoco, gli ISP sarebbero costretti ad allocare un blocco dedicato di indirizzi pubblici a ogni abitazione o piccolo ufficio, dovendo inoltre espandere tale blocco ogniqualvolta il numero di apparati nella LAN crescesse. Oltre alla difficoltà pratica di reperire blocchi contigui già disponibili e alla complessità gestionale per gli utenti finali, un simile modello accelererebbe drasticamente l’esaurimento degli indirizzi IPv4.

Per aggirare tale limite è stato introdotto il **NAT** (**Network Address Translation**), una tecnica che consente a un’intera rete locale di utilizzare internamente indirizzi privati e di presentarsi all’esterno, verso l’Internet pubblica, mediante un unico indirizzo IPv4 pubblico (oppure un insieme molto ristretto di indirizzi pubblici) assegnato all’interfaccia WAN del router di confine. Affinché gli indirizzi impiegati all’interno delle reti locali non entrino in conflitto con gli indirizzi globalmente univoci presenti su Internet, la RFC 1918 ha definito tre blocchi specifici di indirizzi riservati allo spazio di indirizzamento privato (detto anche dominio con indirizzi privati).

| Blocco CIDR (RFC 1918) | Intervallo di indirizzi | Numero totale di indirizzi | Equivalente nel modello classful |
| --- | --- | --- | --- |
| 10.0.0.0/8 | 10.0.0.0 - 10.255.255.255 | $2^{24}$ (16.777.216) | 1 rete di classe A |
| 172.16.0.0/12 | 172.16.0.0 - 172.31.255.255 | $2^{20}$ (1.048.576) | 16 reti di classe B contigue |
| 192.168.0.0/16 | 192.168.0.0 - 192.168.255.255 | $2^{16}$ (65.536) | 256 reti di classe C contigue |

Gli indirizzi appartenenti ai tre blocchi della RFC 1918 possiedono validità esclusivamente all’interno della rete locale in cui sono configurati e non sono instradabili sull’Internet pubblica: i router di dorsale scartano infatti qualsiasi datagramma che presenti uno di questi indirizzi come destinazione pubblica. Poiché la loro portata è strettamente locale, milioni di reti domestiche e aziendali in tutto il mondo possono riutilizzare contemporaneamente i medesimi prefissi privati (come `10.0.0.0/24` oppure `192.168.1.0/24`) senza generare alcuna ambiguità globale. Nelle reti domestiche, il router abilitato al NAT svolge abitualmente anche il ruolo di server DHCP interno per distribuire automaticamente gli indirizzi privati agli host della LAN, mentre ottiene dal server DHCP dell’ISP l’unico indirizzo IP pubblico da associare alla propria interfaccia esterna.

Nel funzionamento ordinario di una rete domestica o aziendale, il router NAT opera nella modalità definita **SNAT** (**Source NAT**), nota più precisamente anche come **NAPT** (**Network Address and Port Translation**) o **PAT** (**Port Address Translation**), poiché traduce sia gli indirizzi IP sia i numeri di porta del livello di trasporto. Agli occhi del mondo esterno, il router NAT non si comporta come un normale router trasparente che espone le sottoreti interne, ma maschera l’intera architettura della LAN apparendo come un singolo host provvisto di un solo indirizzo IP pubblico.

Per riuscire a smistare correttamente il traffico di ritorno verso lo specifico host della LAN che ha avviato ciascuna comunicazione, il router mantiene in memoria una tabella di traduzione NAT (**NAT translation table**), aggiornata dinamicamente a ogni nuova connessione in uscita. Ogni riga della tabella memorizza la corrispondenza biunivoca tra la coppia formata dall’indirizzo IP pubblico e dal numero di porta sul lato WAN e la coppia costituita dall’indirizzo IP privato e dal numero di porta sul lato LAN.

> [!example] Esempio di NAT
> ![[Pasted image 20261210182739.png]]

Si consideri una rete locale `10.0.0.0/24` in cui l’host `10.0.0.1` intenda richiedere una pagina web al server pubblico `128.119.40.186` sulla porta TCP `80`, attraverso un router NAT dotato di indirizzo interno `10.0.0.4` e indirizzo pubblico WAN `138.76.29.7`. L’host `10.0.0.1` assegna arbitrariamente una porta sorgente effimera (ad esempio `3345`) e invia sulla LAN un datagramma con sorgente `10.0.0.1:3345` e destinazione `128.119.40.186:80`. Quando il router NAT riceve tale datagramma, sceglie un nuovo numero di porta sorgente libero tra quelli non ancora occupati nella propria tabella di traduzione (per esempio `5001`), sostituisce nell’intestazione IP l’indirizzo sorgente `10.0.0.1` con il proprio indirizzo WAN `138.76.29.7` e riscrive nell’intestazione di trasporto la porta sorgente `3345` con `5001`. Contestualmente il router registra l’associazione nella tabella di traduzione NAT, ricalcola sia il checksum dell’intestazione IP sia il checksum del segmento TCP o UDP (poiché i campi protetti sono stati modificati) e inoltra il pacchetto verso Internet.

Il server web `128.119.40.186` riceve la richiesta senza avere alcuna percezione dell’esistenza della rete privata `10.0.0.0/24` né del fatto che la porta `5001` sia stata riscritta dal router. Il server web risponde quindi generando un datagramma con sorgente `128.119.40.186:80` e destinazione `138.76.29.7:5001`. Quando questo datagramma giunge all’interfaccia WAN del router NAT, il dispositivo consulta la tabella di traduzione utilizzando la coppia `(138.76.29.7, 5001)` come chiave di ricerca e individua immediatamente la destinazione interna originaria `(10.0.0.1, 3345)`. Il router riscrive quindi l’indirizzo IP di destinazione in `10.0.0.1` e la porta di destinazione in `3345`, aggiorna i checksum di livello di rete e di trasporto e consegna il datagramma all’host `10.0.0.1` sulla rete locale. Allo stesso modo, qualora un secondo host della LAN (`10.0.0.2`) avviasse contemporaneamente una comunicazione scegliendo per coincidenza la stessa porta sorgente locale `3345`, il router gli assegnerebbe una porta WAN distinta (ad esempio `5002`), evitando qualsiasi collisione. Dal momento che il campo relativo al numero di porta dispone di 16 bit, un singolo indirizzo IPv4 pubblico può sostenere contemporaneamente oltre 60.000 connessioni attive verso l’esterno.

Nonostante il NAT rappresenti oggi una componente pressoché universale nelle reti IPv4, la sua adozione è stata a lungo oggetto di dibattito nella comunità di progettazione di Internet. Sul piano pratico il NAT offre indubbi benefici:

- Consente di collegare numerosi dispositivi utilizzando un solo indirizzo pubblico.
- Garantisce piena autonomia nella gestione degli indirizzi interni (permettendo di riorganizzare la LAN o di cambiare ISP senza dover riconfigurare gli host locali).
- Introduce una forma implicita di isolamento, poiché gli host privati risultano invisibili e non direttamente indirizzabili dall’esterno.

D’altro canto, i progettisti hanno evidenziato diverse criticità architetturali:

- Il NAT viola il principio di separazione tra i livelli della pila protocollare: un router dovrebbe operare esclusivamente fino al livello di rete (livello 3), mentre un router NAT ispeziona e modifica attivamente i numeri di porta appartenenti al livello di trasporto (livello 4), pensati in origine per indirizzare i processi applicativi e non per identificare gli host.
- Infrange il principio architetturale end-to-end, secondo cui i sistemi periferici dovrebbero comunicare direttamente senza che nodi intermedi alterino indirizzi IP e porte.
- Ostacola le applicazioni in cui una connessione deve essere avviata dall’esterno verso un host privato (come i server ospitati in LAN, i sistemi peer-to-peer e la telefonia VoIP), rendendo necessarie tecniche aggiuntive di attraversamento del NAT (NAT traversal) o configurazioni manuali. Il NAT è inoltre considerato una soluzione temporanea a un problema di scarsità, che trova la propria risposta strutturale nella transizione verso IPv6.

#### DNAT

Lo SNAT dinamico descritto in precedenza funziona in modo trasparente soltanto quando la comunicazione nasce dall’interno della rete privata verso l’esterno, poiché è proprio il primo pacchetto in uscita a creare la riga corrispondente nella tabella di traduzione. Qualora invece un utente residente su Internet desideri connettersi spontaneamente a un servizio ospitato all’interno della LAN privata (come un server web locale, un server SSH, un sistema di videosorveglianza o un server di gioco), il datagramma in ingresso raggiunge l’interfaccia WAN del router senza trovare alcuna corrispondenza preesistente nella tabella di traduzione e viene pertanto scartato.

Per rendere raggiungibili dall’esterno specifici servizi interni si impiega il **DNAT** (**Destination NAT**), comunemente noto nella configurazione dei router domestici e aziendali come **port forwarding** (inoltro delle porte). A differenza dello SNAT, che crea mappature temporanee e dinamiche modificando l’indirizzo sorgente del traffico in uscita, il DNAT si basa su una regola statica configurata manualmente dall’amministratore nella tabella del router NAT, la quale associa in modo permanente una specifica porta esterna (per un determinato protocollo di trasporto, TCP o UDP) sull’indirizzo IP pubblico del router alla coppia formata dall’indirizzo IP privato e dalla porta interna del server presente nella LAN.

Quando un client esterno invia una richiesta verso l’indirizzo pubblico del router su quella specifica porta (per esempio verso `138.76.29.7:8080`, oppure direttamente sulla porta standard `80`), il router riconosce la corrispondenza con la regola di port forwarding attiva e applica la traduzione sull’indirizzo di destinazione, sostituendo l’indirizzo IP pubblico di destinazione con l’indirizzo IP privato del server locale (ad esempio `10.0.0.10`), trasla se necessario la porta di destinazione nella porta su cui il servizio è realmente in ascolto (ad esempio `80`), ricalcola i checksum IP e di trasporto e inoltra il pacchetto al server sulla LAN. Quando il server locale risponde al client esterno, il router esegue automaticamente l’operazione inversa sui campi sorgente, riscrivendo l’indirizzo privato e la porta interna con l’indirizzo pubblico e la porta esterna configurati nella regola, cosicché il client remoto percepisca una normale comunicazione diretta con il router pubblico. La possibilità di mappare porte esterne arbitrarie su porte interne differenti permette inoltre di esporre dietro un singolo indirizzo IP pubblico più server distinti che offrono internamente lo stesso tipo di servizio (ad esempio mappando la porta esterna `8080` sulla porta `80` di un primo server e la porta esterna `8081` sulla porta `80` di un secondo server).

#### Carrier-Grade NAT

Con il progressivo esaurimento delle riserve di indirizzi IPv4 pubblici presso i registri regionali (RIR), molti Internet Service Provider non riescono più ad assegnare nemmeno un singolo indirizzo IPv4 pubblico dedicato a ciascun abbonato. Per superare questo vincolo gli operatori adottano il **CGNAT** (**Carrier-Grade NAT**), denominato anche **LSN** (**Large-Scale NAT**), che sposta il meccanismo di traduzione degli indirizzi all’interno della rete dell’ISP su larga scala.

L’architettura CGNAT introduce una doppia traduzione di indirizzi e porte, spesso indicata come schema **NAT444** (poiché coinvolge tre distinti domini IPv4: lo spazio privato domestico, lo spazio di transito dell’ISP e lo spazio pubblico di Internet). Il primo livello di traduzione avviene sul tradizionale router domestico del cliente (CPE), che traduce gli indirizzi privati RFC 1918 dei dispositivi della LAN (per esempio `192.168.1.10`) nell’indirizzo IP assegnato dall’ISP all’interfaccia WAN del router stesso. A differenza dello scenario classico, tuttavia, tale interfaccia WAN non riceve un indirizzo pubblico raggiungibile da Internet, ma un indirizzo interno gestito dall’operatore. Il traffico proveniente da centinaia o migliaia di router domestici converge quindi verso un apparato NAT ad alte prestazioni gestito dall’ISP (il gateway CGNAT), il quale esegue una seconda traduzione SNAT mappando gli indirizzi dei vari clienti su un pool condiviso di pochi indirizzi IPv4 pubblici verso Internet. I pacchetti di risposta percorrono la catena a ritroso subendo dapprima la traduzione inversa sul CGNAT dell’ISP e successivamente quella sul router domestico fino a raggiungere l’host originario.

Un aspetto tecnico fondamentale del CGNAT riguarda la scelta degli indirizzi assegnati alle interfacce WAN dei clienti tra il router domestico e il gateway dell’ISP. Se il provider utilizzasse indirizzi tratti dai normali blocchi privati RFC 1918 (come `10.0.0.0/8` o `192.168.0.0/16`), si verificherebbero frequenti sovrapposizioni con gli indirizzi già configurati autonomamente dagli utenti nelle proprie reti domestiche, impedendo al router del cliente di distinguere correttamente la rete locale dal lato WAN e compromettendo l’instradamento. Per prevenire tali conflitti, la **RFC 6598** ha riservato un apposito spazio di indirizzamento dedicato esclusivamente alle reti CGNAT, denominato **Shared Address Space**, corrispondente al blocco CIDR `100.64.0.0/10` (intervallo da `100.64.0.0` a `100.127.255.255`, comprendente $2^{22} = 4.194.304$ indirizzi). Come i blocchi RFC 1918, anche il prefisso `100.64.0.0/10` non è instradabile sull’Internet pubblica, ma funge da strato intermedio privo di ambiguità tra le reti private dei clienti e la dorsale dell’ISP.

Pur permettendo agli operatori di prolungare la sopravvivenza di IPv4, il CGNAT comporta diverse limitazioni operative rilevanti rispetto a un normale NAT singolo:

- Impedisce all’utente finale di utilizzare efficacemente il DNAT (port forwarding). Anche configurando una regola di apertura delle porte sul proprio router domestico, nessun client su Internet può raggiungere direttamente l’indirizzo `100.64.x.x` dell’interfaccia WAN, poiché il traffico in ingresso si arresta sul gateway CGNAT controllato esclusivamente dall’ISP.
- La condivisione dello stesso indirizzo IPv4 pubblico tra numerosi abbonati complica la tracciabilità a fini di sicurezza e di legge. L’ISP non può più identificare un utente solo mediante l’IP pubblico e la marca temporale, ma deve registrare o allocare in modo deterministico anche i blocchi di porte sorgente associati a ciascun cliente.
- La ripartizione delle porte disponibili riduce il numero massimo di connessioni simultanee apribili dal singolo utente, introduce possibili incompatibilità con protocolli VPN, applicazioni peer-to-peer e giochi online sensibili al doppio NAT, e comporta il rischio che eventuali blocchi o limitazioni imposti da servizi esterni a un indirizzo IP pubblico (a causa di abusi commessi da un singolo abbonato) colpiscano indistintamente tutti gli altri utenti che condividono il medesimo indirizzo pubblico dietro lo stesso CGNAT.

## IPv6

IPv6 nasce come risposta all’esaurimento dello spazio di indirizzamento di IPv4. Con la grande diffusione di Internet, era inevitabile che i $2^{32}$ indirizzi di cui IPv4 disponeva prima o poi finissero.

Per rispondere in modo definitivo al problema della scarsità, IPv6 estende la lunghezza degli indirizzi da 32 a 128 bit, portando lo spazio di indirizzamento complessivo a $2^{128}$ combinazioni distinte (circa $3{,}4 \times 10^{38}$ indirizzi). Tale dimensione rende lo spazio virtualmente inesauribile, consentendo di assegnare un indirizzo globalmente univoco a ogni dispositivo senza dover ricorrere necessariamente a meccanismi di traduzione come il NAT. Oltre ad ampliare la capacità di indirizzamento, i progettisti colsero l’occasione per snellire il formato dell’intestazione sulla base dell’esperienza accumulata con IPv4, al fine di velocizzare l’elaborazione hardware presso i router.

### Formato dei datagrammi IPv6

> [!info] Formato dei datagrammi IPv6
> ![[Pasted image 20261210185235.png]]

I campi che compongono un datagramma IPv6 sono i seguenti:

- **Versione**: campo a 4 bit che identifica la versione del protocollo IP (valore binario `0110`, pari a 6 per IPv6).
- **Classe di traffico**: campo a 8 bit, simile al campo TOS di IPv4. Può essere utilizzato per attribuire priorità a determinati datagrammi all’interno di un flusso o provenienti da specifiche applicazioni (per esempio, voice-over-IP) rispetto a quelli di altri servizi (per esempio SMTP).
- **Etichetta di flusso**: campo a 20 bit utilizzato per identificare un flusso di datagrammi.
- **Lunghezza del payload**: questo valore a 16 bit è trattato come un intero senza segno e indica il numero di byte nel datagramma IPv6 che seguono l’intestazione a lunghezza fissa di 40 byte.
- **Intestazione successiva**: campo che identifica il protocollo a cui verranno consegnati i contenuti (campo dati) del datagramma, per esempio TCP o UDP. Utilizza gli stessi valori del campo protocollo nell’intestazione IPv4.
- **Limite di hop**: il contenuto di questo campo è decrementato di 1 da ciascun router che inoltra il datagramma. Quando il suo valore raggiunge 0, il datagramma viene eliminato.
- **Indirizzi sorgente e destinazione**: campi da 128 bit ciascuno che identificano l’host mittente e l’host destinatario del datagramma.
- **Dati**: payload che viene passato al protocollo specificato nel campo di intestazione successiva quando il datagramma IPv6 raggiunge la sua destinazione.

Confrontando la struttura del datagramma IPv6 con quella di IPv4 emergono tre differenze progettuali profonde, introdotte per eliminare i principali colli di bottiglia dell’inoltro sui router:

- **Assenza di frammentazione nei router intermedi**: IPv6 non consente ai router intermedi di eseguire la frammentazione dei datagrammi in transito, riservando frammentazione e riassemblaggio esclusivamente agli host terminali (sorgente e destinazione). Qualora un router riceva un datagramma IPv6 di dimensioni superiori all’MTU del collegamento uscente, il router scarta il pacchetto e restituisce alla sorgente un messaggio di errore ICMPv6 Packet Too Big, segnalando la dimensione massima consentita così che il mittente possa ridurre la dimensione dei pacchetti successivi (Path MTU Discovery). La delega della frammentazione ai soli sistemi periferici rimuove una delle operazioni più onerose sul piano dei dati dei router e permette di eliminare dall’intestazione base i campi Identificatore, Flag e Offset di frammentazione.
- **Rimozione del checksum dell’intestazione**: in IPv4 ogni router è costretto a ricalcolare e aggiornare il checksum dell’intestazione IP per ciascun datagramma inoltrato, poiché il decremento del campo TTL modifica il contenuto dell’header a ogni salto. Poiché l’integrità dei dati è già verificata dai protocolli di livello di collegamento (mediante il CRC dei frame Ethernet o Wi-Fi) e dai protocolli di livello di trasporto (mediante il checksum di TCP e di UDP, reso obbligatorio in IPv6 anche per UDP), i progettisti hanno ritenuto ridondante mantenere un checksum a livello di rete e lo hanno eliminato dall’intestazione IPv6 per accelerare l’inoltro.
- **Spostamento delle opzioni negli extension header**: in IPv4 la presenza di un campo opzioni a lunghezza variabile all’interno dell’intestazione principale impediva di conoscere a priori dove iniziasse il payload e rendeva imprevedibili i tempi di elaborazione sui router. In IPv6 il campo opzioni viene rimosso dall’intestazione principale, garantendone la lunghezza fissa di 40 byte. Le funzionalità opzionali (come la frammentazione eseguita dalla sorgente, le direttive di instradamento o le intestazioni di sicurezza IPsec) vengono invece collocate in intestazioni di estensione (**extension header**) inserite opzionalmente tra l’intestazione base e il payload e collegate a catena tramite il campo Next Header. La maggior parte degli extension header viene esaminata unicamente dall’host destinatario finale e ignorata dai router intermedi.

In parallelo alla revisione dell’intestazione IP, anche il protocollo di controllo ICMP è stato aggiornato alla versione ICMPv6. Oltre a introdurre i nuovi messaggi di errore necessari al funzionamento di IPv6, ICMPv6 assorbe funzioni in precedenza affidate a protocolli separati, quali la gestione dei gruppi multicast (svolta da IGMP in IPv4) e la scoperta dei nodi vicini sulla rete locale (Neighbor Discovery Protocol, che sostituisce ARP e rende possibile l’autoconfigurazione).

### Indirizzamento IPv6

Poiché un indirizzo IPv6 è lungo 128 bit, la notazione decimale puntata tipica di IPv4 risulterebbe scomoda e poco leggibile. Si adotta pertanto una notazione esadecimale in cui i 128 bit sono suddivisi in otto gruppi da 16 bit ciascuno; dal momento che ogni cifra esadecimale codifica 4 bit, ciascun gruppo è espresso da quattro cifre esadecimali e i gruppi sono separati dal simbolo dei due punti (`:`); un esempio è l’indirizzo `2001:0db8:0000:0000:0000:0000:0000:0001`.

Per rendere più compatta la scrittura degli indirizzi IPv6 si applicano due regole di abbreviazione standardizzate:

- È consentito **omettere gli zeri iniziali** (**leading zeros**) presenti all’interno di ciascun gruppo di quattro cifre esadecimali. Ad esempio, il gruppo `0db8` si abbrevia in `db8`, il gruppo `0001` in `1` e il gruppo `0000` in un singolo `0`; non è invece mai consentito sopprimere gli zeri finali di un gruppo, poiché ciò ne altererebbe il valore numerico (così `0db0` si riduce a `db0`, ma non a `db`).
- È permesso comprimere una sequenza contigua di uno o più gruppi costituiti interamente da zeri sostituendola con il simbolo del doppio due punti (`::`). Questa compressione può essere applicata una sola volta all’interno di un medesimo indirizzo, scegliendo la sequenza di zeri più lunga (e, a parità di lunghezza, quella più a sinistra): se comparisse due volte sarebbe infatti impossibile ricostruire in modo univoco quanti gruppi azzerati siano stati omessi in ciascuna posizione. Applicando entrambe le regole all’indirizzo di esempio riportato sopra, si ottiene la forma compatta `2001:db8::1`.

Alcuni indirizzi IPv6 rivestono ruoli speciali analoghi a quelli di IPv4:

- L’indirizzo di loopback corrisponde a `0:0:0:0:0:0:0:1`, compresso in `::1`, che svolge la stessa funzione di `127.0.0.1` in IPv4 senza però sprecare un intero blocco `/8`.
- L’indirizzo composto da tutti i 128 bit a zero si scrive semplicemente `::` e rappresenta l’indirizzo non specificato (equivalente a `0.0.0.0` in IPv4), mentre il prefisso `::/0` identifica la rotta di default.
- Un ruolo essenziale nella comunicazione locale spetta poi agli indirizzi **link-local**, contraddistinti dal prefisso `fe80::/10` (utilizzato operativamente come `fe80::/64`), che possiedono validità esclusivamente all’interno del singolo collegamento locale e non vengono mai inoltrati dai router al di fuori della sottorete.

Sul piano delle modalità di consegna, oltre agli indirizzi unicast e multicast (prefisso `ff00::/8`), IPv6 introduce nativamente gli indirizzi **anycast**, che consentono di recapitare un datagramma a un solo nodo (tipicamente quello più vicino secondo le metriche di instradamento) tra un gruppo di dispositivi che condividono lo stesso indirizzo; al contrario, il broadcast classico è stato eliminato e le sue funzioni sono integralmente svolte dal multicast.

Dal punto di vista gerarchico, gli indirizzi unicast globali IPv6 adottano una struttura standard a 64 + 64 bit:

- I primi 64 bit formano il **subnet prefix** (prefisso di sottorete), che identifica univocamente la rete e la specifica sottorete di appartenenza (articolandosi a sua volta in un prefisso di routing globale allocato gerarchicamente da IANA, RIR e ISP e in un identificatore di sottorete interno all’organizzazione).
- I restanti 64 bit costituiscono l’**host ID** (denominato anche identificatore di interfaccia), che distingue la singola interfaccia all’interno della sottorete e viene generato localmente (spesso in modo casuale o pseudo-casuale per ragioni di privacy) a supporto dei meccanismi di autoconfigurazione.

### SLAAC

A differenza di IPv4, in cui la configurazione automatica degli host dipende quasi sempre da un server DHCP, IPv6 integra nativamente un meccanismo denominato **SLAAC** (**Stateless Address Autoconfiguration**). SLAAC consente a un host appena connesso a una sottorete di configurare in completa autonomia il proprio indirizzo IPv6 globale, il gateway di default e il server DNS senza bisogno di un server centrale che mantenga lo stato delle assegnazioni (da cui la qualifica di protocollo stateless, fermo restando che DHCPv6 rimane disponibile negli ambienti che richiedono una gestione centralizzata). Il meccanismo si appoggia interamente allo scambio di messaggi ICMPv6 del protocollo Neighbor Discovery (NDP) e si articola in cinque fasi sequenziali:

- **Generazione dell’indirizzo link-local e verifica DAD**: al momento della connessione al collegamento locale, l’host genera autonomamente un indirizzo **link-local** combinando il prefisso fisso `fe80::/64` con un identificatore di interfaccia casuale da 64 bit (per esempio `fe80::a1b2:c3d4:e5f6`). Prima di poter utilizzare tale indirizzo, l’host esegue la procedura **DAD** (**Duplicate Address Detection**) trasmettendo sul collegamento locale un messaggio **Neighbor Solicitation** (**ICMPv6 tipo 135**) per accertarsi che nessun altro dispositivo abbia già generato il medesimo indirizzo; se non giunge alcuna risposta entro un breve intervallo, l’indirizzo viene considerato univoco e attivato.
- **Invio di Router Solicitation (RS)**: utilizzando l’indirizzo link-local appena convalidato, l’host trasmette in multicast verso i router della sottorete un messaggio Router Solicitation (ICMPv6 tipo 133), chiedendo esplicitamente i parametri di configurazione della rete locale senza dover attendere gli annunci periodici.
- **Ricezione di Router Advertisement (RA)**: il router attestato sulla sottorete risponde con un messaggio Router Advertisement (ICMPv6 tipo 134), nel quale comunica all’host il prefisso di sottorete globale da utilizzare (nell’esempio delle slide `2001:db8:cafe::/64`), il proprio indirizzo link-local come gateway di default (`fe80::1`) e l’indirizzo del server DNS (`2001:db8::53`).
- **Generazione dell’indirizzo unicast globale**: l’host combina il prefisso di 64 bit appreso dal Router Advertisement con il proprio host ID casuale di 64 bit, costruendo così il proprio indirizzo IPv6 globalmente instradabile (nell’esempio `2001:db8:cafe::a1b2:c3d4:e5f6`).
- **Verifica DAD sull’indirizzo globale**: prima di rendere operativo il nuovo indirizzo globale, l’host esegue nuovamente la procedura DAD inviando un messaggio Neighbor Solicitation (ICMPv6 tipo 135) relativo all’indirizzo globale generato. In assenza di segnalazioni di conflitto, la configurazione è completata e l’host è pronto a scambiare traffico su Internet tramite IPv6.

### Meccanismi di transizione da IPv4 a IPv6

Mentre i dispositivi IPv6 di nuova progettazione possono essere dotati di retrocompatibilità, l’immensa infrastruttura di host e router IPv4 già installata su scala globale non è in grado di interpretare né di inoltrare datagrammi IPv6. Risulta quindi del tutto impraticabile migrare completamente tutto Internet su IPv6 in un unico giorno. La migrazione è pertanto un processo progressivo che richiede la coesistenza prolungata dei due protocolli mediante tre tecniche principali:

- **Dual Stack**: gli host e i router implementano contemporaneamente sia lo stack IPv4 sia lo stack IPv6, disponendo di entrambe le tipologie di indirizzi e di tabelle di inoltro separate. Un nodo dual stack è quindi capace di inviare e ricevere nativamente pacchetti IPv6 quando dialoga con altri nodi IPv6 e pacchetti IPv4 quando comunica con nodi esclusivamente IPv4. La scelta del protocollo da utilizzare per raggiungere una determinata destinazione si basa sul DNS: i server DNS associano ai nomi di dominio sia i tradizionali record di tipo A (contenenti gli indirizzi IPv4 a 32 bit) sia i record di tipo AAAA (contenenti gli indirizzi IPv6 a 128 bit). Quando un client dual stack deve contattare un server remoto, interroga il DNS e, qualora ottenga un record AAAA e disponga di connettività IPv6, avvia la comunicazione in IPv6; se la destinazione possiede invece soltanto un record A, ripiega in modo trasparente su IPv4. Il principale vantaggio del Dual Stack risiede nella continuità operativa e nella possibilità di migrare gradualmente reti e servizi senza interrompere la raggiungibilità; di contro, questo approccio comporta il raddoppio della complessità gestionale (configurazione, instradamento e sicurezza da mantenere su due protocolli paralleli) e non elimina nell’immediato la necessità di allocare indirizzi IPv4.
- **Translation**: quando un nodo esclusivamente IPv6 deve comunicare con un nodo esclusivamente IPv4, senza che alcuno dei due supporti la doppia pila, diventa necessario ricorrere a meccanismi di **translation** (traduzione). In questa architettura un gateway traduttore collocato al confine tra il dominio IPv6 e il dominio IPv4 intercetta i datagrammi e ne converte dinamicamente le intestazioni da un protocollo all’altro. L’algoritmo standard per la traduzione stateless delle intestazioni IP e ICMP tra le due versioni è specificato dalla RFC 7915 (SIIT, Stateless IP/ICMP Translation), impiegato frequentemente nella pratica in combinazione con soluzioni stateful come NAT64 e DNS64 per consentire a client IPv6-only di raggiungere server IPv4-only. Durante la traduzione il gateway mappa i campi equivalenti dei due formati (convertendo, ad esempio, Hop Limit in TTL, Traffic Class in TOS e Next Header in Protocol), trasla gli indirizzi IPv4 all’interno di appositi prefissi IPv6, ricalcola il checksum IPv4 nella direzione da IPv6 a IPv4 e adatta i messaggi ICMP e ICMPv6. Sebbene sia indispensabile per collegare isole solo IPv6 all’Internet IPv4 residua, la traduzione introduce uno strato intermedio che viola la semantica end-to-end e può generare problemi di compatibilità con protocolli applicativi che incorporano indirizzi IP letterali nel proprio payload.
- **Tunneling**: quando due porzioni di rete IPv6 devono comunicare attraverso una dorsale intermedia composta esclusivamente da dispositivi IPv4, si utilizza la tecnica del tunneling. La rete IPv4 agisce concettualmente come un unico collegamento virtuale (tunnel) tra i due estremi IPv6. Operativamente, il nodo di ingresso (dotato di funzionalità dual stack) incapsula l’intero datagramma IPv6 originale all’interno di un nuovo datagramma IPv4, impostando il campo Protocol dell’intestazione esterna a 41 (valore riservato per segnalare un payload IPv6). I dispositivi IPv4 intermedi inoltrano il pacchetto basandosi solo su questa intestazione esterna, ignari del suo contenuto reale. Giunto al nodo di uscita, quest’ultimo legge il protocollo 41, rimuove l’intestazione IPv4 (decapsulamento) per estrarre il datagramma IPv6 originale intatto e lo inoltra verso la destinazione finale. Il principale vantaggio del tunneling è consentire la connettività IPv6 su infrastrutture IPv4 preesistenti senza richiedere aggiornamenti ai nodi intermedi; di contro, introduce un leggero overhead dovuto all’incapsulamento e richiede che i nodi alle estremità del tunnel supportino il dual stack.

# Inoltro generalizzato e SDN

Nell’architettura di rete tradizionale, i router eseguono un inoltro basato esclusivamente sulla destinazione, limitandosi a confrontare l’indirizzo IP di destinazione con la propria tabella di inoltro e a inviare il datagramma verso la porta di uscita corrispondente. Accanto ai router, le reti moderne impiegano però numerosi dispositivi specializzati (come switch di livello 2, firewall, dispositivi NAT e bilanciatori di carico), ciascuno progettato con hardware e software dedicati per ispezionare campi diversi delle intestazioni ed eseguire operazioni specifiche.

L’**inoltro generalizzato** (**generalized forwarding**), che costituisce il fondamento del piano dei dati nelle reti **SDN** (**Software-Defined Networking**), supera questa frammentazione estendendo il paradigma **match-action** a un dispositivo generico e programmabile, denominato **packet switch** (commutatore di pacchetti). In un packet switch SDN, le decisioni locali di trattamento dei pacchetti sono governate da una **tabella dei flussi** (**flow table**), calcolata, installata e aggiornata da un **controller remoto** attraverso un protocollo standardizzato come **OpenFlow**. Ogni voce (riga) della flow table di OpenFlow è strutturata in tre componenti fondamentali:

- **Match** (regola di corrispondenza): un insieme di valori di campi delle intestazioni (e della porta di ingresso) rispetto ai quali viene confrontato ciascun pacchetto in arrivo.
- **Contatori** (**counters**): un insieme di statistiche aggiornate automaticamente ogni volta che un pacchetto soddisfa la regola, come il numero di pacchetti e il numero di byte corrispondenti o il tempo trascorso dall’ultimo utilizzo.
- **Action** (azioni): un elenco di operazioni da eseguire sul pacchetto che ha prodotto una corrispondenza con la voce selezionata.

## Match

A differenza dei router IP classici, il meccanismo di match definito nello standard OpenFlow 1.0 permette al packet switch di confrontare simultaneamente la porta fisica di ingresso e undici campi di intestazione appartenenti ai livelli 2, 3 e 4 della pila protocollare. In questo modo il dispositivo non è più vincolato al solo livello di rete, ma può classificare i flussi in base a informazioni di collegamento, di rete e di trasporto combinate tra loro.

| Livello | Campi confrontabili in OpenFlow 1.0 |
| --- | --- |
| Interfaccia switch | Porta di ingresso (Ingress Port) |
| Livello 2 (Collegamento) | Indirizzo MAC sorgente, Indirizzo MAC destinazione, Tipo Ethernet (Eth type), Identificatore VLAN (VLAN ID), Priorità VLAN (VLAN pri) |
| Livello 3 (Rete) | Indirizzo IP sorgente, Indirizzo IP destinazione, Protocollo IP (IP proto), Tipo di servizio IP (IP ToS) |
| Livello 4 (Trasporto) | Porta sorgente TCP/UDP, Porta destinazione TCP/UDP |

Alcuni campi dell’intestazione IP, come il TTL o la lunghezza del datagramma, non sono invece previsti come criteri di match nella specifica OpenFlow 1.0. Le voci della flow table supportano l’uso di caratteri jolly (**wildcard**, indicati con il simbolo `*`), che consentono di ignorare interi campi o di esprimere corrispondenze parziali per prefisso (ad esempio `128.119.*.*`). Poiché un singolo pacchetto in ingresso può soddisfare più regole contemporaneamente, a ciascuna voce della flow table è associata una priorità: in caso di corrispondenze multiple, lo switch seleziona ed esegue esclusivamente la voce avente la priorità più elevata.

## Action e ruolo unificato del dispositivo

Una volta individuata la voce della flow table corrispondente al pacchetto ricevuto, il packet switch ne esegue le azioni associate. Le quattro azioni base previste dal modello OpenFlow consentono di coprire l’intero spettro delle operazioni necessarie sul piano dei dati:

- **Inoltra** (**forward**): invia il pacchetto verso una determinata porta fisica di uscita oppure verso più porte contemporaneamente (realizzando il broadcast o il multicast).
- **Scarta** (**drop**): elimina il pacchetto senza inoltrarlo (nella pratica di OpenFlow, questa operazione corrisponde a una voce di tabella priva di azioni specificate).
- **Modifica campi** (**modify-field**): riscrive i valori di uno o più campi delle intestazioni di livello 2, 3 o 4 (come indirizzi MAC, indirizzi IP o numeri di porta TCP/UDP, a eccezione del campo protocollo IP) prima di procedere all’inoltro del pacchetto.
- **Invia al controller** (**send to controller**): incapsula il pacchetto e lo trasmette al controller SDN remoto affinché quest’ultimo decida come trattarlo ed eventualmente installi nuove regole dinamiche nella flow table (operazione impiegata tipicamente quando un pacchetto non corrisponde ad alcuna voce già presente).

La combinazione tra la flessibilità del match multilivello e queste quattro azioni elementari permette a un unico apparato hardware programmabile di svolgere il ruolo unificato di dispositivi che nelle reti tradizionali richiedevano apparati fisicamente distinti, semplicemente caricando nella flow table l’insieme opportuno di regole dal controller.

| Ruolo emulato | Campi utilizzati nella fase di Match | Azione applicata |
| --- | --- | --- |
| Router IP | Indirizzo IP di destinazione (prefisso più lungo) | Inoltra verso la porta di uscita corrispondente (eventualmente modificando gli indirizzi MAC per il salto successivo) |
| Switch di livello 2 | Indirizzo MAC di destinazione | Inoltra alla porta associata (o a tutte le altre porte in flooding) |
| Firewall | Combinazioni di indirizzi IP sorgente/destinazione, protocollo IP e porte TCP/UDP | Inoltra il traffico autorizzato oppure scarta (drop) i pacchetti non consentiti |
| Dispositivo NAT | Indirizzo IP e numero di porta TCP/UDP (sorgente o destinazione) | Modifica i campi indirizzo IP e porta di livello 4, quindi inoltra il pacchetto tradotto |

# Il piano di controllo

[da finire]