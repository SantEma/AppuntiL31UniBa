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

### Funzionalità e topologia di un router

> [!info] Architettura di un router
> ![[Pasted image 20261202193622.png]]

In generale, dall'immagine possiamo vedere l'architettura di un router, che può essere contraddistinta in 4 particolari componenti:
- **Porte di ingresso** (input port): svolgono le funzioni a livello fisico di terminazione di un collegamento in ingresso al router. Svolgono anche funzioni a livello di collegamento (rappresentate dai riquadri centrali delle porte di ingresso e di uscita), necessarie per interoperare con le analoghe funzioni all’altro capo del collegamento di ingresso. Svolgono inoltre la cruciale funzione di ricerca (riquadri più a destra nella porta di ingresso), in modo che il pacchetto inoltrato nella struttura di commutazione del router esca sulla porta di uscita corretta. I pacchetti di controllo, per esempio quelli che trasportano informazioni sul protocollo di instradamento, sono inoltrati dalla porta di ingresso al processore di instradamento. Si noti che il termine “porta” qui si riferisce alle interfacce fisiche di input e output del router;
- **Struttura di commutazione (switching fabric):** la struttura di commutazione, che connette fisicamente le porte di ingresso a quelle di uscita, è interamente contenuta all’interno del router.
- **Porte di uscita** (output port). Memorizzano i pacchetti che provengono dalla struttura di commutazione e li trasmettono sul collegamento in uscita, operando le funzionalità necessarie del livello di collegamento e fisico. Nei collegamenti bidirezionali, che trasportano traffico in entrambe le direzioni, la porta di uscita verso un collegamento è solitamente accoppiata alla porta di ingresso di quel collegamento sulla stessa scheda di collegamento (detta anche line card).
- **Processore di instradamento** (routing processor): esegue le funzioni del piano di controllo. Nei router tradizionali, esegue i protocolli di instradamento, gestisce le tabelle di inoltro e le informazioni sui collegamenti attivi, ed elabora la tabella di inoltro per il router. Nei router SDN, il processore di instradamento è responsabile della comunicazione con il controller remoto, in modo da ricevere le occorrenze della tabella di inoltro e installarle alle porte di ingresso.

# Il piano di controllo
[da finire]
# Riepilogo cose da saltare
- **Nel Capitolo 4:** **4.5** (middlebox) e, salvo presenza esplicita nelle slide di "Dentro il router", **4.2.5** (schedulazione dei pacchetti).
- **Nel Capitolo 5:** **5.4.6** (Retrospettiva), **5.5.4** (SDN passato e futuro), tutto il **5.7** (Gestione della rete, SNMP, NETCONF/YANG) e, salvo slide dedicate, il dettaglio del **5.6** (ICMP).
