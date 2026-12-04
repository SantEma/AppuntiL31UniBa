# Il piano dei dati
## Introduzione
Il ruolo principale del livello di rete è quello di trasferire pacchetti da un host a un altro. Per fare questo è possibile identificare due importanti funzioni:
- **Inoltro (forwarding)**: quando un router riceve un pacchetto, lo deve trasferire sull’appropriato collegamento di uscita.
- **Instradamento (routing)**: il livello di rete deve determinare il percorso che i pacchetti devono seguire tramite algoritmi di instradamento (algoritmi di routing).

Con **inoltro** quindi faremo riferimento all'azione locale con cui il router trasferisce i pacchetti da un’interfaccia di ingresso a quella di uscita. Poiché l’inoltro avviene su scala temporale molto piccola, dell’ordine di pochi nanosecondi, è usualmente implementato in hardware. Con instradamento **indicheremo**, invece, il processo globale di rete che determina i percorsi dei pacchetti nel loro viaggio dalla sorgente alla destinazione.

Per inoltrare i pacchetti, i router estraggono da uno o più campi dell’intestazione (per esempio il campo Indirizzo di destinazione) i loro valori che utilizzano come indice nella **tabella di inoltro** (tabella di forwarding o forwarding table), un elemento chiave di qualsiasi router. Il risultato indica a quale interfaccia di uscita il pacchetto debba essere diretto.
### Modelli di servizio del livello di rete
Il livello di rete può offrire diversi servizi opzionali, tra cui:
- **Consegna garantita**: questo servizio assicura che il pacchetto giunga, prima o poi, alla propria destinazione. 
- **Consegna garantita con ritardo limitato**: questo servizio non solo garantisce la consegna del pacchetto, ma anche il rispetto di un limite di ritardo specificato (per esempio, 100 ms). 
- **Consegna ordinata**: questo servizio garantisce che i pacchetti giungano alla destinazione nell’ordine in cui sono stati inviati. 
- **Banda minima garantita**: questo servizio a livello di rete emula il comportamento di un collegamento trasmissivo con bit rate specificato (per esempio, 1 Mbps) tra host di invio e di destinazione, anche se l’effettivo percorso endto-end può attraversare diversi collegamenti fisici. Finché l’host di invio trasmette bit (sotto forma di pacchetti) a una velocità inferiore al bit rate specificato, non si verifica perdita di pacchetti.
- **Servizi di sicurezza**: il livello di rete dell’host sorgente può cifrare tutti i datagrammi inviati; il livello di rete nell’host di destinazione ha il compito di decifrarli. Con questo tipo di servizio, la riservatezza viene fornita a tutti i segmenti del livello di trasporto. 

Il livello di rete di Internet mette a disposizione un solo servizio, noto come servizio **best-effort**, ossia “col massimo impegno possibile”. Con questo servizio, non c’è garanzia che i pacchetti vengano ricevuti nell’ordine in cui sono stati inviati, così come non è garantita la loro eventuale consegna. Non c’è garanzia sul ritardo end-to-end, così come non c’è garanzia su una larghezza di banda minima garantita.

## Funzionalità e topologia di un router

> [!info] Architettura di un router
> ![[Pasted image 20261202193622.png]]

In generale, dall'immagine possiamo vedere l'architettura di un router, che può essere contraddistinta in 4 particolari componenti:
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
Nel modello più semplice e diffuso, l'inoltro si basa unicamente sull'indirizzo di destinazione del pacchetto. Nel caso di IPv4 (che vedremo successivamente), gli indirizzi di destinazione hanno una lunghezza di $32$ bit, il che implica l'esistenza di oltre $4$ miliardi di possibili indirizzi ($2^{32}$). Un'implementazione ingenua della tabella di inoltro, dotata di una riga distinta per ogni singolo indirizzo di destinazione, risulterebbe pertanto del tutto impraticabile. Per ovviare a questo problema, la tabella di inoltro viene strutturata mediante prefissi di rete, associando ciascun prefisso a una specifica interfaccia di collegamento in uscita.

Per comprendere il meccanismo di confronto, si consideri un router provvisto di quattro interfacce di collegamento, numerate da $0$ a $3$, configurato con la seguente tabella di inoltro basata su prefissi binari:

| Corrispondenza di prefisso | Interfaccia di collegamento |
| :--- | :--- |
| 11001000 00010111 00010 | 0 |
| 11001000 00010111 00011000 | 1 |
| 11001000 00010111 00011 | 2 |
| altrimenti | 3 |

Quando giunge un pacchetto, il router confronta i bit iniziali dell'indirizzo di destinazione con i prefissi elencati nella tabella e lo invia all'interfaccia associata alla riga corrispondente. Ad esempio, un datagramma destinato all'indirizzo binario `11001000 00010111 00010110 10100001` trova corrispondenza nei suoi primi $21$ bit con la prima riga della tabella e viene quindi inoltrato verso l'interfaccia $0$. Qualora l'indirizzo di destinazione non trovi alcuna corrispondenza nelle prime tre righe, si applica la clausola residuale e il pacchetto viene instradato verso l'interfaccia $3$.

La struttura a prefissi comporta tuttavia una situazione notevole: uno stesso indirizzo di destinazione può soddisfare contemporaneamente più righe della tabella. Si osservi il caso dell'indirizzo `11001000 00010111 00011000 10101010`, i cui primi $24$ bit corrispondono alla seconda riga, mentre i primi $21$ bit corrispondono anche alla terza riga. Per risolvere in modo univoco le corrispondenze multiple, il router applica la **regola di corrispondenza a prefisso più lungo** (**Longest Prefix Match**, LPM): tra tutte le voci della tabella che coincidono con l'indirizzo di destinazione, viene selezionata quella avente il prefisso di lunghezza maggiore, inoltrando il pacchetto verso l'interfaccia associata. Nell'esempio appena esaminato, prevale la corrispondenza a $24$ bit della seconda riga rispetto a quella a $21$ bit della terza, determinando l'inoltro verso l'interfaccia $1$.

Sebbene il principio logico della ricerca del prefisso più lungo sia lineare e intuitivo, la sua esecuzione pratica impone vincoli temporali estremamente stringenti. Su collegamenti operanti a tassi di trasmissione nell'ordine dei Gigabit (come un collegamento a 10Gbps interessato da un flusso continuo di datagrammi IP da 64 byte), la consultazione della tabella deve concludersi in pochi nanosecondi. Di conseguenza, nei router reali la ricerca non può limitarsi a una scansione lineare in software su tabelle di grandi dimensioni, ma viene implementata direttamente in hardware mediante algoritmi di ricerca rapidi.

In una tabella di routing IPv4 reale, ogni riga $i$ (con $i$ compreso tra $1$ e $n$, dove $n$ indica il numero totale di voci in tabella) memorizza l'indirizzo di rete di destinazione ($\text{Destination}[i]$), la relativa maschera di sottorete ($\text{Mask}[i]$) e il salto successivo ($\text{NextHop}[i]$), che può corrispondere all'indirizzo IP del router adiacente oppure a un'interfaccia locale nel caso di rete direttamente connessa. La necessità di valutare l'intera tabella per individuare il prefisso più lungo emerge chiaramente quando coesistono reti con prefissi annidati, come accade nella seguente tabella di esempio relativa a un router , nella quale figurano sia il prefisso `128.0.0.0/8` sia il prefisso più specifico `128.1.0.0/16`:

| Destination | Mask | Next Hop |
| :--- | :--- | :--- |
| 30.0.0.0 | 255.0.0.0 | 40.0.0.7 |
| 40.0.0.0 | 255.0.0.0 | IF1 (direct) |
| **128.0.0.0** | **255.0.0.0** | **40.0.0.7** |
| **128.1.0.0** | **255.255.0.0** | **IF0 (direct)** |
| 192.4.10.0 | 255.255.255.0 | 128.1.0.9 |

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

All'avvio della procedura, la variabile `lpm`, destinata a conservare l'indice della migliore riga trovata, viene inizializzata a `NULL`, mentre la variabile `longestPrefixLength`, che traccia la lunghezza massima del prefisso finora riscontrato, viene posta a $-1$. Successivamente l'algoritmo itera su tutte le $n$ voci della tabella. A ogni passo viene eseguita un'operazione logica di **AND bit a bit** (`&`) tra la maschera `Mask[i]` della riga esaminata e l'indirizzo di destinazione $D$ del datagramma: tale operazione azzera i bit relativi alla parte host, estraendo il prefisso di rete di $D$ rispetto alla maschera considerata. Se il risultato coincide con `Destination[i]`, significa che $D$ appartiene alla rete indicata dalla riga $i$. In tal caso si verifica se la lunghezza del prefisso associato alla maschera, denotata da `PrefixLength(Mask[i])`, risulti strettamente maggiore di `longestPrefixLength`: se la condizione è vera, l'algoritmo aggiorna sia `lpm` sia `longestPrefixLength` con i valori della riga corrente. Terminata la scansione, se `lpm` è diverso da `NULL`, il datagramma viene inoltrato verso `NextHop[lpm]`; in caso contrario, non essendo stata trovata alcuna corrispondenza, il datagramma viene scartato.

In questo schema assume un ruolo cruciale la **rotta di default** (**default route**), espressa in notazione CIDR come `0.0.0.0/0` e caratterizzata da indirizzo di destinazione `0.0.0.0` e maschera `0.0.0.0`. Eseguendo l'operazione di AND bit a bit tra un qualsiasi indirizzo IP di destinazione $D$ e la maschera `0.0.0.0`, il risultato è sempre uguale a `0.0.0.0`, soddisfacendo pertanto la condizione $(\text{Mask}[i] \ \& \ D) = \text{Destination}[i]$ per ogni pacchetto. Poiché la lunghezza del prefisso di tale maschera è pari a $0$, ed è quindi strettamente superiore al valore iniziale $-1$ assegnato a `longestPrefixLength`, la rotta di default viene sempre registrata come corrispondenza valida in assenza di alternative, impedendo lo scarto del pacchetto. Al contempo, avendo la lunghezza minima possibile ($0$ bit), essa viene automaticamente superata da qualunque altra riga più specifica (con lunghezza compresa tra $1$ e $32$ bit) che soddisfi il confronto, realizzando in maniera nativa la clausola "altrimenti" prevista dalla tabella di inoltro.
##### Esempi di inoltro LPM sui router R1 e R3
Consideriamo una topologia lineare composta da quattro reti IP collegate in serie attraverso tre router, denominati da sinistra a destra R2, R1 e R3.
![[Pasted image 20261203171747.png]]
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

Applicando l'algoritmo LPM, R1 calcola l'AND bit a bit tra l'indirizzo di destinazione `192.4.10.3` e la subnet mask di ciascuna voce per ricavare il prefisso di rete candidato e confrontarlo con la colonna `Dest`. Per la prima riga, caratterizzata dalla maschera `255.255.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0$, valore diverso da `128.1.0.0`, per cui non vi è corrispondenza. Per la seconda riga, avente maschera `255.0.0.0`, si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0$, risultato diverso da `40.0.0.0`, che produce nuovamente esito negativo. Esaminando la terza riga, dotata di maschera `255.255.255.0`, il calcolo fornisce $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che coincide esattamente con il prefisso `192.4.10.0`: poiché la lunghezza del prefisso è $24 > -1$, la riga viene memorizzata come migliore corrispondenza corrente. Anche l'ultima riga, relativa alla default route `0.0.0.0/0`, soddisfa formalmente il confronto poiché $\text{AND}(192.4.10.3,\ 0.0.0.0) = 0.0.0.0$, tuttavia la sua lunghezza di prefisso pari a $0$ è inferiore a $24$ e non sostituisce la scelta precedente. Al termine della ricerca, R1 seleziona la voce `192.4.10.0/24`, identifica il `Next hop` in `128.1.0.9` e inoltra il datagramma verso il router R3 attraverso l'interfaccia `IF0`.
###### Inoltro presso il router R3
Il router R3 riceve sulla propria interfaccia `IF1` (`128.1.0.9`) il datagramma $D$ diretto a `192.4.10.3` e procede alla consultazione della propria tabella di routing:

| Destination | Mask | Next Hop |
| :--- | :--- | :--- |
| 30.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 40.0.0.0 | 255.0.0.0 | 128.1.0.8 |
| 128.1.0.0 | 255.255.0.0 | IF1 (direct) |
| 192.4.10.0 | 255.255.255.0 | IF0 (direct) 

Anche R3 ricava il prefisso di rete di $D$ eseguendo l'AND bit a bit con le maschere presenti in tabella. Per la prima riga (`30.0.0.0`, maschera `255.0.0.0`) risulta $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 30.0.0.0$, e analogamente per la seconda riga (`40.0.0.0`, maschera `255.0.0.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.0.0.0) = 192.0.0.0 \neq 40.0.0.0$. Per la terza riga (`128.1.0.0`, maschera `255.255.0.0`) il calcolo produce $\text{AND}(192.4.10.3,\ 255.255.0.0) = 192.4.0.0 \neq 128.1.0.0$. Infine, per la quarta riga (`192.4.10.0`, maschera `255.255.255.0`) si ottiene $\text{AND}(192.4.10.3,\ 255.255.255.0) = 192.4.10.0$, che corrisponde esattamente alla destinazione della voce con lunghezza di prefisso pari a $24$. Il valore associato al campo `Next Hop` è `IF0 (direct)`, il che indica che la sottorete `192.4.10.0/24` è direttamente connessa all'interfaccia `IF0` (`192.4.10.9`) del router R3, il quale provvede dunque alla consegna diretta del datagramma all'host finale.
#### L'astrazione match-action
La sequenza operativa eseguita alle porte di ingresso di un router, consistente nel confrontare l'indirizzo IP di destinazione con le righe della tabella di inoltro (**match**) per poi trasferire il pacchetto verso la porta di uscita designata attraverso la struttura di commutazione (**action**), costituisce un caso particolare di un paradigma molto più ampio, noto come astrazione **match-action**. Tale modello non riguarda esclusivamente i router IP tradizionali, ma caratterizza numerosi dispositivi di rete moderni. Negli switch di livello 2, oltre all'inoltro del frame verso la porta di uscita, possono essere compiute ulteriori operazioni sulla base del confronto effettuato. Nei firewall, dispositivi dedicati al filtraggio del traffico, un pacchetto la cui intestazione rispetta determinati criteri (ad esempio specifiche combinazioni di indirizzi IP e numeri di porta di sorgente e destinazione) può essere scartato come azione conseguente al match. Nei dispositivi NAT (Network Address Translation, che vedremo nel dettaglio successivamente), un pacchetto in ingresso corrispondente a un dato numero di porta a livello di trasporto subisce invece come azione la riscrittura del numero di porta prima di essere inoltrato. L'astrazione match-action rappresenta dunque un principio unificante di grande potenza, posto alla base del concetto di inoltro generalizzato (generalized forwarding).
### Porte di uscita
Nel piano dei dati di un router, le **porte di uscita** rappresentano lo stadio finale del processo di inoltro locale: esse ricevono i datagrammi provenienti dalla struttura di commutazione, li memorizzano temporaneamente nella propria memoria locale e provvedono a trasmetterli sul collegamento fisico uscente. Dal punto di vista realizzativo, nei collegamenti bidirezionali, capaci di trasportare traffico in entrambe le direzioni, la porta di uscita relativa a un determinato collegamento è solitamente accoppiata alla corrispondente porta di ingresso sullo stesso modulo hardware, denominato **scheda di collegamento** (line card). Poiché il piano dei dati deve operare a velocità molto elevate, con tempi di elaborazione dell'ordine dei nanosecondi, le funzionalità delle porte di uscita sono implementate quasi sempre in hardware specializzato.

> [!info] Elaborazione alle porte di uscita
> ![[Pasted image 20261204174856.png]]


Come illustrato, il percorso interno seguito da ciascun datagramma dopo l'uscita dalla struttura di commutazione si articola in tre blocchi sequenziali: l'**accodamento** (gestione del buffer), l'**elaborazione del collegamento dati** e la **terminazione di linea**. Tale sequenza compie esattamente le operazioni inverse rispetto a quelle svolte in ingresso, trasformando il datagramma IP instradato internamente in un flusso di bit pronto per essere immesso sul collegamento uscente.

La prima operazione svolta dalla porta di uscita consiste nel raccogliere i pacchetti consegnati dalla struttura di commutazione e nell'immagazzinarli all'interno di una memoria dedicata, detta **buffer di uscita** (o coda di uscita). La necessità di questo meccanismo di accodamento deriva dal fatto che i datagrammi possono giungere alla porta di uscita a una velocità superiore rispetto alla capacità di trasmissione del collegamento in uscita.

Questo fenomeno si manifesta anche in presenza di una struttura di commutazione estremamente veloce. Si consideri, a titolo esplicativo, un router dotato di $N$ porte di ingresso e $N$ porte di uscita operanti tutte alla medesima velocità di linea $R_{\text{line}}$, e provvisto di una struttura di commutazione avente tasso di trasferimento $R_{\text{switch}}$ pari a $N$ volte $R_{\text{line}}$. Qualora, nell'intervallo di tempo necessario a ricevere o trasmettere un singolo pacchetto, giungano $N$ datagrammi (uno da ciascuna porta di ingresso) tutti destinati alla stessa porta di uscita, la struttura di commutazione riesce a trasferirli tutti senza ritardo verso la porta di destinazione. Tuttavia, poiché la porta di uscita può trasmettere sul collegamento un solo pacchetto per intervallo di trasmissione, i datagrammi in arrivo devono necessariamente disporsi in coda nel buffer di uscita in attesa del proprio turno. Se nell'intervallo successivo sopraggiungono ulteriori pacchetti diretti alla stessa interfaccia mentre ne viene trasmesso uno soltanto, la lunghezza della coda continua a crescere.

Poiché la memoria del buffer di uscita possiede una dimensione finita, un accumulo prolungato di pacchetti può portare al completo esaurimento dello spazio disponibile. In tale circostanza si verifica una **perdita di pacchetti** (packet loss), in quanto la gestione del buffer impone di scartare il datagramma appena arrivato oppure di eliminare uno o più pacchetti già presenti in coda per fare spazio al nuovo arrivato. Quando nel buffer di uscita sono presenti più pacchetti in attesa, l'elaborazione della porta comprende inoltre l'operazione di **selezione e rimozione dalla coda** (estrazione) del pacchetto da avviare alla trasmissione. La decisione sull'ordine con cui i datagrammi accodati vengono prelevati dal buffer e consegnati al collegamento è affidata a un apposito componente noto come **schedulatore di pacchetti** (packet scheduler).

Una volta che un datagramma è stato selezionato e prelevato dalla memoria del buffer di uscita, la porta di uscita deve predisporlo per il trasferimento verso il nodo adiacente lungo il percorso di rete. A tal fine intervengono in successione le due restanti componenti dell'elaborazione in uscita, corrispondenti rispettivamente alle funzionalità del **livello di collegamento** e del **livello fisico**.

Nel blocco dedicato all'**elaborazione del collegamento dati**, la porta esegue le operazioni previste dal protocollo di collegamento specifico del link uscente e procede all'**incapsulamento** del datagramma IP all'interno di un frame di livello di collegamento. Tale operazione, speculare al decapsulamento effettuato alle porte di ingresso, prevede l'aggiunta dei campi di intestazione e delle eventuali code richiesti dalla tecnologia di collegamento adottata sul tratto successivo (ad esempio inserendo gli opportuni indirizzi di livello di collegamento per il salto verso il nodo adiacente).

Al termine dell'incapsulamento, il frame viene passato al blocco di **terminazione di linea**, che implementa le funzionalità del livello fisico necessarie per convertire il frame in segnali e trasmetterne materialmente i bit sul collegamento in uscita. Attraverso questa fase conclusiva, il datagramma completa l'attraversamento del router e viene immesso sul link diretto al router successivo oppure all'host di destinazione finale.

# Il piano di controllo
[da finire]
