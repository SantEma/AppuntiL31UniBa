# Introduzione
Originariamente, l'architettura di Internet venne concepita per collegare un gruppo ristretto di ricercatori e utenti reciprocamente fidati. Per questo motivo, i protocolli di base non vennero progettati integrando nativamente meccanismi di protezione. Con la diffusione globale della rete e la sua trasformazione in un'infrastruttura critica per comunicazioni personali, attività commerciali e servizi pubblici, la sicurezza è diventata un requisito imprescindibile volto a garantire la difesa dei sistemi e delle comunicazioni dagli attori malintenzionati.

Per contrastare efficacemente minacce di natura eterogenea, la sicurezza di rete non può basarsi su un singolo meccanismo isolato, ma richiede un approccio architetturale noto come **difesa a strati**. Secondo questo principio, illustrato attraverso uno schema concentrico, la protezione viene organizzata su tre perimetri progressivi che vanno dall'esterno verso l'interno del sistema: la messa in sicurezza della rete (Secure the Network), la messa in sicurezza del singolo nodo o sistema elaborativo (Secure the Host) e la messa in sicurezza dell'applicazione (Secure the Application).

> [!info] Schema della difesa a strati
> ![[Pasted image 20261230134621.png]]

Il primo anello, relativo alla protezione della rete, ha il compito di sorvegliare e filtrare il traffico in transito, difendendo l'infrastruttura di comunicazione da accessi non autorizzati e intrusioni esterne. Il secondo livello concentra le misure difensive sull'host, garantendo che la macchina che ospita i servizi sia opportunamente configurata, aggiornata e protetta da compromissioni locali. Il nucleo più interno riguarda la sicurezza dell'applicazione ed è a sua volta strutturato in una gerarchia di livelli operativi e software che devono cooperare in modo sicuro. Muovendosi dallo strato più prossimo all'utente verso le risorse di base del sistema, tale articolazione comprende la logica di presentazione (Presentation Logic), la logica applicativa o di business (Business Logic), la logica di accesso ai dati (Data Access Logic), i servizi di esecuzione (Runtime Services), i servizi di piattaforma (Platform Services) e infine il sistema operativo (Operating System). Questa organizzazione concentrica assicura che l'eventuale violazione di uno strato esterno non comporti automaticamente la compromissione totale dei dati e delle funzionalità critiche, poiché ciascun livello mantiene controlli difensivi autonomi.

Per formalizzare i problemi legati alla protezione delle comunicazioni, introduciamo uno scenario tipico 

> [!example] Scenario tipico di un intrusione (man-in-the-middle)
> Esaminiamo uno scenario che coinvolge due parti legittime, convenzionalmente denominate **Alice** e **Bob**, e un intruso malintenzionato, denominato **Trudy**. Alice e Bob desiderano scambiarsi messaggi in modo sicuro attraverso una rete pubblica e non affidabile. Nel contesto reale, Alice e Bob non rappresentano necessariamente due persone che si inviano messaggi di posta elettronica, ma possono incarnare qualsiasi coppia di entità comunicanti, come un browser web e un server di commercio elettronico, un client e un server DNS oppure due router impegnati nello scambio di informazioni di instradamento.
> ![[Pasted image 20261230134910.png]]
> In questo scenario, l'attaccante Trudy si posiziona sul canale di comunicazione interponendosi tra le due parti legittime, realizzando il modello tipico noto come **man in the middle**. Avendo il controllo o l'accesso al mezzo trasmissivo insicuro, Trudy dispone di diverse capacità offensive nei confronti dei pacchetti in transito. In primo luogo può limitarsi a un'azione passiva di intercettazione (eavesdropping), leggendo e registrando i messaggi scambiati senza alterarne il flusso. In aggiunta, può condurre attacchi attivi di varia natura, ad esempio può inserire nuovi messaggi contraffatti nel canale fingendosi una delle parti legittime, può intercettare e modificare il contenuto dei messaggi prima che giungano a destinazione, oppure può eliminare e bloccare selettivamente i pacchetti per impedire che la comunicazione vada a buon fine.

 L'obiettivo della sicurezza di rete consiste precisamente nel dotare Alice e Bob di strumenti e protocolli capaci di neutralizzare o rilevare tali interferenze.
 
 
A partire dallo scenario di comunicazione insicura, è possibile definire le tre proprietà cardine che caratterizzano un sistema e una comunicazione sicuri, raggruppate nell'acronimo inglese **CIA triad** (Confidentiality, Integrity, Availability):

- **Riservatezza**: impone che soltanto il mittente e il destinatario legittimo siano in grado di comprendere il contenuto del messaggio trasmesso. Poiché sul canale insicuro un intruso come Trudy può facilmente intercettare i pacchetti in transito, la garanzia della riservatezza richiede che il messaggio venga trasformato mediante tecniche di crittografia prima dell'invio. In tal modo, anche qualora un soggetto non autorizzato riuscisse a catturare i dati durante la trasmissione, il contenuto risulterebbe del tutto incomprensibile in assenza delle opportune chiavi di decifratura.
- **Integrità**: garantisce che il contenuto della comunicazione non venga alterato durante il trasferimento dal mittente al destinatario, né a causa di manipolazioni intenzionali perpetrate da un attaccante, né per effetto di errori accidentali lungo la trasmissione. Un sistema che tutela l'integrità deve fare in modo che qualunque modifica non autorizzata subita dal messaggio, sia essa una sostituzione, un'aggiunta o una rimozione di dati, possa essere individuata con certezza dal destinatario, impedendo così l'accettazione di informazioni corrotte o contraffatte.
- La **disponibilità** stabilisce che i servizi di rete, le risorse computazionali e le informazioni debbano rimanere regolarmente accessibili e utilizzabili dagli utenti legittimi ogni volta che ne fanno richiesta. Questa proprietà assume un rilievo cruciale di fronte agli attacchi di negazione del servizio (Denial of Service), i quali non mirano necessariamente a sottrarre o alterare i dati, bensì a rendere inutilizzabile un servizio sovraccaricandone le risorse di calcolo e di rete o inducendo il blocco operativo del sistema.

Insieme a queste, ci sono altre proprietà essenziali che la CIA triad non copre:
- **Autenticità**: riguarda la capacità di verificare con certezza l'identità delle entità coinvolte nella comunicazione. In una rete distribuita, in cui le parti non interagiscono fisicamente ma si scambiano unicamente sequenze di bit, è indispensabile accertare che l'interlocutore corrisponda effettivamente al soggetto dichiarato e non a un impostore. All'interno di questa proprietà si distingue tra due livelli di garanzia.
	-  Si parla di **autenticità semplice** quando viene verificata l'identità del solo mittente, consentendo così al destinatario di essere sicuro della provenienza legittima del messaggio ricevuto. 
	- Si parla di **autenticità mutua** quando il processo di verifica coinvolge in modo bidirezionale sia il mittente sia il destinatario, affinché ciascuna delle due parti abbia la certezza dell'identità dell'altra prima di procedere allo scambio di informazioni riservate o all'esecuzione di operazioni critiche.
- **Non ripudio**: è la proprietà formale che impedisce a un soggetto che ha preso parte a una comunicazione di negare successivamente di aver compiuto una determinata azione, in particolare garantendo che il mittente di un messaggio non possa disconoscere in modo credibile di averlo inviato (e, in una prospettiva simmetrica, assicurando che il destinatario non possa negare di averlo ricevuto). Tale proprietà riveste un'importanza decisiva in ambito legale, amministrativo e commerciale, come nel caso della sottoscrizione di contratti elettronici o dell'esecuzione di transazioni finanziarie. Dal punto di vista logico e tecnico, il non ripudio non è una proprietà indipendente, ma presuppone il soddisfacimento simultaneo di **integrità** e **autenticità** quali condizioni necessarie.
## Classificazione degli attacchi
Per classificare [da inserire il termine] in maniera standard, useremo la RFC 4949, che stabilisce una distinzione netta tra i concetti di minaccia, vulnerabilità e attacco.
- **Minaccia** (threat): circostanza o evento che può danneggiare un sistema informativo tramite accesso non autorizzato, divulgazione, modifica o distruzione di informazioni, oppure negazione di un servizio. Indica quindi la possibilità di una violazione
- **Vulnerabilità** (vulnerability): difetto o debolezza presente nella fase di progettazione, di implementazione oppure di gestione e configurazione di un sistema, di un protocollo di rete o di un'applicazione, sfruttabile per violarne la sicurezza;
- **Attacco** (attack): attività dannosa che tenta di raccogliere, interrompere, negare, degradare o distruggere le risorse del sistema o le informazioni che contiene. Indica un tentativo (riuscito o meno) di violare la sicurezza

Strettamente connesso al concetto di vulnerabilità è quello di **superficie di attacco**, che indica l'insieme complessivo delle vulnerabilità raggiungibili e concretamente sfruttabili all'interno di un sistema. Essa racchiude tutti i punti di esposizione attraverso i quali un attaccante può tentare di interagire con l'infrastruttura o comprometterla, comprendendo elementi di natura eterogenea quali le porte di rete aperte, i servizi in ascolto, i moduli web (web form), il codice incaricato di elaborare dati provenienti dall'esterno e perfino le persone che operano sul sistema.

La superficie di attacco si contraddistingue in tre componenti fondamentali:
- **Superficie di rete**: raccoglie le vulnerabilità riconducibili ai protocolli di comunicazione e ai servizi di rete esposti, che possono essere sfruttate per condurre intrusioni o attacchi volti a paralizzare i servizi come i DDoS.
- **Superficie software**: comprende le debolezze presenti nel codice applicativo e nel sistema operativo in esecuzione sugli host, come i difetti implementativi che affliggono un web server o altri programmi esposti a dati in ingresso non fidati.
- **Superficie umana**: riguarda l'insieme dei rischi introdotti dal personale e dagli utenti del sistema, includendo la suscettibilità alle tecniche di ingegneria sociale, gli errori operativi e le configurazioni errate.

Quindi, ridurre la superficie di attacco consente di diminuire direttamente le opportunità a disposizione di un potenziale attaccante. Interventi operativi mirati, come la chiusura delle porte non indispensabili e la disattivazione dei servizi inutili, limitano il numero di punti raggiungibili dall'esterno e restringono il perimetro che deve essere protetto e monitorato
### Attacchi passivi
Gli **attacchi passivi** mirano a raccogliere informazioni attraverso l'intercettazione, l'ascolto o l'osservazione silenziosa dei messaggi e della rete, senza alterare i dati in transito né modificare o interrompere le risorse del sistema. 

> [!example] Esempio di scenario di attacco passivo
> Nello scenario di riferimento tra Alice, Bob e Trudy, essi corrispondono al comportamento dell'intruso che si limita a leggere e registrare i pacchetti scambiati sul canale insicuro, ricalcando il modello dell'intercettazione.
> 

L'obiettivo primario degli attacchi passivi è la violazione della **riservatezza**, sia tramite l'acquisizione diretta del contenuto delle comunicazioni, sia mediante la raccolta di informazioni preliminari sull'architettura della rete e sui servizi esposti.
#### Network mapping e port scanning
Il **network mapping** e il **port scanning** operano in modo complementare con l'obiettivo congiunto di determinare quali siano gli host effettivamente attivi all'interno di una rete e quali servizi risultino offerti da ciascuno di essi.

Il **network mapping** consiste nella ricostruzione degli indirizzi IP attivi appartenenti a una medesima rete o a un determinato intervallo di indirizzi. Conoscendo il blocco di indirizzi IP assegnato a un'organizzazione, un attaccante può sondare sistematicamente l'intera sottorete per identificare quali host siano accesi e raggiungibili.

Una volta individuati gli host attivi, il **port scanning** permette di determinare quali servizi applicativi siano esposti su una specifica macchina mediante il contatto sequenziale dei numeri di porta di quello stesso host, osservando attentamente il comportamento generato in risposta. Tale tecnica si fonda sul meccanismo di indirizzamento dei processi a livello di trasporto: ogni processo server attende le richieste dei client su una determinata socket identificata da un numero di porta a 16 bit. Poiché le porte comprese tra 0 e 1023 (dette porte di sistema o **well-known ports**) sono riservate dalla IANA a protocolli standard ben noti, quali FTP sulla porta 21, Telnet sulla porta 23, SMTP sulla porta 25 e HTTP sulla porta 80, e poiché numerose altre applicazioni diffuse utilizzano per convenzione specifiche porte registrate nell'intervallo da 1024 a 49151, scoprire che una porta è aperta consente quasi sempre di risalire con precisione all'applicazione in esecuzione sull'host bersaglio.

La scansione può essere eseguita sia mediante segmenti **TCP** sia mediante datagrammi **UDP**, sfruttando programmi dedicati di pubblico dominio chiamati **port scanner** (come nmap).

#### Sniffing
Lo **sniffing**, detto anche **packet sniffing**, **eavesdropping** o **wire tapping**, è un attacco passivo che consiste nella lettura e nella cattura dei pacchetti destinati ad altri nodi della rete, senza interferire con la comunicazione.

L’obiettivo principale è compromettere la **riservatezza** delle comunicazioni, acquisendo informazioni sensibili, come credenziali di accesso, password e dati personali, soprattutto quando queste viaggiano in chiaro.

L’intercettazione avviene mediante appositi programmi denominati **sniffer**, come **Wireshark**, utilizzati anche per scopi legittimi di analisi del traffico e diagnostica delle reti.
##### Sniffing all'interno di una rete
Nelle reti basate su **mezzi condivisi**, come le reti Ethernet con hub o i canali radio wireless, i frame trasmessi possono essere ricevuti anche da dispositivi diversi dal destinatario.

Normalmente, una scheda di rete filtra i frame ricevuti in base all’indirizzo MAC di destinazione. Configurandola in **modalità promiscua**, tale filtro viene disabilitato, consentendo allo sniffer di acquisire tutti i frame ricevuti dall’interfaccia, compresi quelli destinati ad altri host.

> [!example] Esempio di sniffing all'interno di una rete
> Ad esempio, se l’host B invia un pacchetto all’host A, un attaccante C collegato allo stesso mezzo condiviso può intercettarlo senza alterare la comunicazione.
> ![[Pasted image 20261230142408.png]]

Nelle **LAN commutate**, basate su switch, la modalità promiscua da sola non è sufficiente. Lo switch utilizza una **tabella MAC** per inoltrare selettivamente i frame verso le porte appropriate.

In condizioni normali, ciascuna porta riceve soltanto:
- I frame **unicast** destinati all’host collegato.
- I frame **broadcast** e il traffico **multicast** pertinente.
- I frame inoltrati in **flooding**, quando lo switch non conosce la porta associata all’indirizzo MAC di destinazione.

Per intercettare il traffico, esistono altri metodi, in particolare l'ARP spoofing e il MAC Spoofing (che vedremo successivamente)
### Attacchi attivi
Gli **attacchi attivi** comportano un intervento diretto e invasivo dell'attaccante sul flusso di comunicazione o sulle risorse dei sistemi bersaglio. In questo caso l'intruso non si limita ad ascoltare il canale, ma manipola deliberatamente il traffico e i protocolli mediante diverse azioni offensive di base, come la **modifica** del contenuto dei messaggi in transito prima che giungano a destinazione, l'**inserimento** nel canale di messaggi nuovi o contraffatti creati ad arte dall'attaccante, la **cancellazione** selettiva di pacchetti diretti al destinatario oppure il **blocco** dei messaggi e l'interruzione del regolare flusso comunicativo.
#### Spoofing, replay e hijacking
Lo **spoofing** è una categoria di attacchi attivi in cui l'attaccante finge di essere qualcosa o qualcuno che in realtà non è. L'obiettivo principale è ingannare un utente o un sistema per carpire informazioni riservate, superare controlli di accesso o indurre la vittima a compiere azioni non autorizzate. Dal punto di vista delle proprietà della sicurezza di rete, questo attacco colpisce prima di tutto l'**autenticità**, cioè la capacità di identificare in modo certo il mittente e il destinatario di una comunicazione, ma compromette spesso anche la **riservatezza** dei dati scambiati.
##### User account spoofing
Nello **user account spoofing** l'attaccante abusa dell'identità elettronica di un altro utente utilizzando le sue credenziali di autenticazione, di solito la coppia nome utente e password. In moltissimi servizi di rete, come la posta elettronica, i portali web, FTP o i sistemi di accesso remoto, la password è un segreto condiviso tra l'utente e il server che serve a verificare chi sta effettuando l'accesso. Se un soggetto estraneo riesce a ottenere queste credenziali, il sistema lo riconosce come il legittimo titolare dell'account e gli concede tutti i relativi permessi.



#### Exploit e malware
[da finire]
#### Denial of Service
[da finire]
## Contromisure
[da finire]
# Crittografia
[da finire]
# Firewall
[da finire]