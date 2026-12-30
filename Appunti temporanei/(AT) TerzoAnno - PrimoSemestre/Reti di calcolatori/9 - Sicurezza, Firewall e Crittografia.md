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

Un attaccante può entrare in possesso delle credenziali di un utente attraverso diverse modalità, che non richiedono necessariamente tecniche informatiche complesse:
1. Un primo caso è quello delle **confidenze incaute**, che si verifica quando l'utente comunica direttamente le proprie credenziali a colleghi, conoscenti o terze parti, perdendo il controllo su chi può operare con il suo account. 
2. Un secondo caso riguarda i **promemoria esposti**: per ricordare password complesse o numerose, gli utenti le scrivono spesso su foglietti attaccati al monitor, su agende lasciate sulla scrivania o in file non protetti, rendendole visibili a chiunque abbia accesso fisico alla postazione.
3. Un terzo modo consiste nei **tentativi di indovinare le credenziali**. Se la password scelta è breve, comune, predefinita o basata su dati personali facilmente ricavabili, un attaccante può scoprirla provando varie combinazioni, manualmente o tramite programmi automatici, soprattutto quando il sistema non limita il numero di tentativi falliti. 

Infine, le credenziali possono essere rubate tramite **sniffing**: se l'accesso al servizio avviene con protocolli non cifrati che trasmettono i dati in chiaro sulla rete (come Telnet), un packet sniffer posizionato lungo il percorso di comunicazione può intercettare il traffico di login e leggere direttamente nome utente e password.

Sebbene qualsiasi accesso non autorizzato a un account rappresenti una violazione della sicurezza, esistono due situazioni in cui le conseguenze dello user account spoofing diventano particolarmente gravi:
1. Il primo scenario si verifica quando l'abuso avviene in un **contesto commerciale** e dà origine a obblighi per la persona che lo subisce. Usando le credenziali della vittima, l'attaccante può infatti effettuare acquisti, inviare ordini, disporre pagamenti o stipulare accordi vincolanti. Poiché per i sistemi coinvolti l'operazione risulta eseguita dal titolare legittimo, la vittima si trova esposta a danni economici diretti e a situazioni difficili da contestare sul piano legale.
2. Il secondo scenario riguarda il furto dell'identità dell'**amministratore di sistema** (come l'account di root nei sistemi Unix e Linux). Mentre un utente ordinario può operare solo sui propri file e su un insieme ristretto di applicazioni, un amministratore dispone di privilegi completi sull'intera macchina o sulla rete. Compromettere questo account permette quindi all'attaccante di leggere o modificare qualsiasi dato, alterare le configurazioni del sistema, prendere il controllo di tutti gli altri account, disattivare le difese attive e cancellare i registri di log per nascondere l'intrusione.
##### Phishing
Il **phishing** è una tecnica di attacco basata sull'inganno che consiste nell'invio di un messaggio (tramite email, SMS o applicazioni di chat) che finge di provenire da una fonte fidata, come un istituto bancario, un ente pubblico, un corriere o un collega di lavoro. L'obiettivo dell'attaccante è indurre la vittima a rivelare le proprie credenziali di autenticazione o altre informazioni riservate, oppure a compiere un'azione pericolosa come aprire un allegato malevolo contenente malware.

Il phishing si presenta in diverse varianti principali:
- **Deceptive phishing**: è la forma più diffusa e generica dell'attacco. Consiste nell'invio di messaggi di massa a un numero molto elevato di destinatari, senza alcuna personalizzazione specifica. Il testo del messaggio crea spesso un senso di urgenza (ad esempio segnalando un presunto blocco del conto o un problema nella consegna di un pacco) e include un collegamento verso un sito web contraffatto che imita l'aspetto di un servizio noto, come quello di una finta banca o di un finto corriere. Quando l'utente inserisce le proprie credenziali o i dati di pagamento nella pagina falsa, queste informazioni vengono raccolte direttamente dall'attaccante
- **Spear phishing**: è un attacco mirato, costruito su misura per una vittima specifica, che può essere un singolo individuo oppure un gruppo selezionato di persone all'interno di una determinata organizzazione. Prima di inviare il messaggio, l'attaccante raccoglie informazioni sul bersaglio (ruolo lavorativo, contatti, abitudini o progetti in corso) per redigere una comunicazione credibile e contestualizzata. Grazie a questo livello di personalizzazione, lo spear phishing risulta molto più difficile da riconoscere rispetto ai messaggi generici di massa e presenta un tasso di successo sensibilmente più elevato.
- **BEC (Business Email Compromise)**: è una variante mirata che colpisce specificamente aziende e organizzazioni con finalità economiche dirette. In questo scenario l'attaccante impersona una figura autorevole interna, tipicamente un dirigente o un amministratore, oppure un partner commerciale abituale, per convincere un dipendente autorizzato a eseguire operazioni finanziarie fraudolente, come l'invio di bonifici bancari verso conti controllati dall'attaccante. L'efficacia del BEC si basa sulla credibilità del mittente simulato e sull'autorità gerarchica sfruttata per ridurre i controlli da parte della vittima.

Per rendere i messaggi persuasivi e nascondere la reale origine della comunicazione, gli attacchi di phishing impiegano alcune tecniche ricorrenti.
- **Typosquatting**: l'attaccante registra un nome di dominio che differisce da quello ufficiale solo per piccoli dettagli grafici difficili da notare a una lettura rapida, come la sostituzione di una lettera con un numero visivamente simile. Un esempio tipico è l'uso del dominio un1ba.it al posto del dominio legittimo uniba.it, dove la cifra 1 rimpiazza la lettera i per trarre in inganno l'utente sia nell'indirizzo del mittente sia nell'URL del sito contraffatto.
- **Testo visibile del link** diverso dall'**indirizzo reale** di destinazione: Un messaggio può  mostrare un collegamento testuale che riproduce fedelmente l'indirizzo di un sito affidabile, ma che in realtà punta a un server controllato dall'attaccante. Se la vittima clicca sul collegamento senza ispezionare preventivamente la destinazione effettiva, viene reindirizzata sulla pagina malevola pur essendo convinta di accedere al servizio originale.
- **Display name spoofing**: in breve, la falsificazione del nome visualizzato del mittente nell'intestazione del messaggio di posta elettronica. Il protocollo email consente infatti di impostare liberamente il nome descrittivo associato all'indirizzo di invio. Poiché molti client di posta, specialmente sui dispositivi mobili, mettono in evidenza il nome visualizzato lasciando nascosto o poco visibile l'indirizzo email effettivo, l'attaccante può far comparire il nome di un dirigente, di un collega o di un ente fidato anche se il messaggio parte da una casella esterna e non autorizzata.
##### DNS spoofing
Il **DNS spoofing** è un attacco attivo che colpisce il meccanismo di traduzione del DNS, consistendo nella falsificazione della corrispondenza tra nome di dominio e indirizzo IP restituita dal DNS. Alterando l'esito della risoluzione dei nomi, l'attaccante induce l'host della vittima ad associare un nome di dominio legittimo a un indirizzo IP errato e posto sotto il proprio controllo.

La falsificazione delle risposte DNS può essere realizzata principalmente attraverso due modalità operative:
- **Intercettazione MITM**: in questo scenario l'aggressore intercetta direttamente le richieste di risoluzione DNS inviate dagli host della rete e risponde al posto del server legittimo, restituendo risposte ingannevoli contenenti un indirizzo IP falsificato. L'host vittima, non disponendo nel protocollo DNS standard di strumenti per verificare l'autenticità della risposta ricevuta, accetta il risultato e apre la connessione verso il server scelto dall'attaccante.
- **DNS Cache poisoning**: Invece di intercettare le singole interrogazioni di un singolo utente, l'attaccante invia risposte DNS contraffatte direttamente a un server DNS, ingannandolo affinché accetti e memorizzi record falsi all'interno della propria cache. Poiché i server DNS conservano temporaneamente in cache le associazioni risolte per rispondere più rapidamente alle richieste successive, l'inserimento di record avvelenati estende l'impatto dell'attacco a tutti gli host che si rivolgono a quel server DNS. Ogni volta che un utente richiede la risoluzione del nome di dominio compromesso, il server restituisce l'indirizzo IP malevolo presente in cache, dirottando sistematicamente le connessioni verso il server dell'attaccante finché il record falso non viene rimosso o scade.
##### IP Spoofing
L'**IP spoofing** è un attacco attivo che opera al livello di rete (layer 3) e consiste nella falsificazione dell'indirizzo IP sorgente all'interno dei pacchetti immessi in rete. Attraverso questa tecnica un host malintenzionato è in grado di costruire manualmente un datagramma IP inserendovi un indirizzo sorgente arbitrario, un indirizzo di destinazione scelto a piacere e un determinato contenuto (payload), trasmettendolo poi in Internet. Poiché l'infrastruttura di rete instrada i pacchetti basandosi sull'indirizzo di destinazione senza verificare in modo nativo l'autenticità dell'indirizzo sorgente, i router inoltrano regolarmente il datagramma falsificato fino al destinatario.

> [!example] Esempio di scenario di IP spoofing
> Considerando uno scenario composto da tre nodi, l'attaccante C si spaccia per l'host legittimo B costruendo pacchetti che riportano l'indirizzo di B come mittente e l'indirizzo di A come destinatario (src: B, dest: A). 
> ![[Pasted image 20261230161117.png]]
> Quando tali pacchetti raggiungono A, il destinatario riceve dati che appaiono formalmente provenienti da un host fidato o comunque diverso dalla reale sorgente. Se il nodo ricevente, ad esempio un router di rete, accetta senza ulteriori verifiche l'indirizzo sorgente falso come veritiero, può essere indotto a fidarsi del messaggio e a eseguire eventuali comandi contenuti nel payload, arrivando persino a compiere operazioni critiche come la modifica della propria tabella di inoltro.
> 

L'applicazione più tipica riguarda gli attacchi di tipo **Denial of Service (DoS)** e **Distributed Denial of Service (DDoS)**, che andremo a vedere successivamente. 
Per ora ci basti sapere che viene usata per mascherare l'host da cui partono questi tipi di attacchi.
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