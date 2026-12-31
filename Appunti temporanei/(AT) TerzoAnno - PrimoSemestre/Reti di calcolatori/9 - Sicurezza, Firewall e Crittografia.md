# Introduzione
In origine, l’architettura di Internet fu concepita per collegare un gruppo ristretto di ricercatori e utenti che si fidavano gli uni degli altri. Per questo motivo, molti protocolli di base non integravano meccanismi di protezione, come la verifica dell’identità del mittente. Con la diffusione globale della rete e la sua trasformazione in un’infrastruttura critica per le comunicazioni personali, le attività commerciali e i servizi pubblici, la sicurezza è diventata indispensabile per proteggere i sistemi e le comunicazioni da soggetti malintenzionati.

Per contrastare minacce di natura diversa, la sicurezza di rete combina più meccanismi di protezione secondo un principio noto come **difesa a strati**. Nello schema concentrico, i tre anelli rappresentano, dall’esterno verso l’interno, la protezione della rete (**Secure the Network**), del singolo nodo o sistema di elaborazione (**Secure the Host**) e dell’applicazione (**Secure the Application**).

> [!info] Schema della difesa a strati
> ![[Pasted image 20261230134621.png]]

Il primo anello protegge l’infrastruttura di comunicazione dagli accessi non autorizzati e dalle intrusioni esterne mediante il monitoraggio e il filtraggio del traffico in transito. Il secondo riguarda la configurazione, l’aggiornamento e la protezione dell’host che ospita i servizi, anche contro le compromissioni locali. Nel nucleo più interno, dedicato all’applicazione, la logica di presentazione (**Presentation Logic**), la logica applicativa o di business (**Business Logic**) e la logica di accesso ai dati (**Data Access Logic**) sono rappresentate sullo stesso piano. Al di sotto delle tre componenti, lo schema mostra, dall’alto verso il basso, i servizi e i componenti dell’ambiente di esecuzione (**Runtime Services and Components**), i servizi e i componenti della piattaforma (**Platform Services and Components**) e il sistema operativo (**Operating System**). La cooperazione tra questi elementi e la presenza di controlli distinti a ogni livello riducono il rischio che la violazione di uno strato esterno comprometta anche i dati e le funzionalità critiche.

Per descrivere i problemi legati alla protezione delle comunicazioni, consideriamo uno scenario tipico.

> [!example] Scenario tipico di un’intrusione nel canale di comunicazione
> **Alice** e **Bob** desiderano scambiarsi messaggi in modo sicuro attraverso una rete pubblica insicura, alla quale ha accesso anche un’intrusa di nome **Trudy**. Alice e Bob possono rappresentare due persone che si scambiano messaggi di posta elettronica o, più in generale, qualsiasi coppia di entità comunicanti, come un browser web e un server di commercio elettronico, un client e un server DNS oppure due router che si scambiano informazioni di instradamento.
> ![[Pasted image 20261230134910.png]]
> Trudy può limitarsi a intercettare, leggere e registrare i messaggi di controllo e i dati scambiati da Alice e Bob, senza alterarne il flusso. In questo caso l’intercettazione è passiva (**eavesdropping**). Se interviene attivamente sul canale, Trudy può inserire messaggi contraffatti a nome di una delle due parti, modificare il contenuto dei messaggi in transito oppure eliminare o bloccare selettivamente i pacchetti per impedire la comunicazione. Quando si interpone fra i due, fingendosi Alice con Bob e Bob con Alice, Trudy realizza un attacco **man-in-the-middle**.

L’obiettivo della sicurezza di rete è fornire ad Alice e Bob strumenti e protocolli per prevenire o rilevare queste interferenze e limitarne gli effetti.

Le tre proprietà fondamentali della sicurezza dei sistemi e delle comunicazioni costituiscono la **triade CIA** (**CIA triad**). L’acronimo **CIA** deriva dalle iniziali dei termini inglesi **Confidentiality**, **Integrity** e **Availability**.
- La **riservatezza** richiede che soltanto il mittente e il destinatario legittimo siano in grado di comprendere il contenuto del messaggio trasmesso. Poiché su un canale insicuro un’intrusa come Trudy può intercettare i pacchetti in transito, il mittente cifra il messaggio prima dell’invio. In questo modo, anche se un soggetto non autorizzato riesce a catturare i dati durante la trasmissione, il contenuto resta illeggibile senza la chiave di decifratura appropriata.
- L’**integrità** richiede che il contenuto del messaggio ricevuto coincida con quello del messaggio inviato. I meccanismi di verifica dell’integrità permettono al destinatario di rilevare le alterazioni intervenute durante la trasmissione, sia in caso di manipolazioni intenzionali sia in caso di errori accidentali. Il destinatario può così rifiutare un messaggio se rileva una sostituzione, un’aggiunta o una rimozione non autorizzata di dati.
- La **disponibilità** richiede che i servizi di rete, le risorse di calcolo e le informazioni siano accessibili e utilizzabili dagli utenti legittimi quando ne hanno bisogno. Questa proprietà assume particolare rilievo di fronte agli attacchi di negazione del servizio (**Denial of Service**), che possono rendere inutilizzabile un servizio sovraccaricando le risorse di calcolo o di rete oppure provocando il blocco del sistema, anche senza sottrarre o alterare dati.

A queste tre proprietà si affiancano l’autenticità e il non ripudio.
- L’**autenticità** riguarda la corrispondenza tra l’identità dichiarata da un interlocutore e la sua identità effettiva. In una rete distribuita, le parti comunicano scambiandosi sequenze di bit e devono poter verificare, attraverso i messaggi ricevuti, con chi stanno comunicando. Il processo di verifica prende il nome di **autenticazione** e può avvenire in una sola direzione o in entrambe.
	- Nel caso di **autenticazione semplice**, una sola parte verifica l’identità dell’altra. Nello scenario considerato, il destinatario verifica l’identità del mittente.
	- Nel caso di **autenticazione mutua**, ciascuna delle due parti verifica l’identità dell’altra prima di scambiare informazioni riservate o di eseguire operazioni critiche.
- Il **non ripudio** consiste nella possibilità di fornire a terzi una prova verificabile di un’azione compiuta. Una firma digitale consente di dimostrare chi ha sottoscritto un documento, purché la chiave pubblica sia correttamente associata al firmatario e la chiave privata resti sotto il suo esclusivo controllo. Per dimostrare anche la ricezione del messaggio occorre una prova distinta, riferibile al destinatario. Il non ripudio è particolarmente importante in ambito legale, amministrativo e commerciale, per esempio nella sottoscrizione di contratti elettronici e nelle transazioni finanziarie. L’**integrità** e l’**autenticità** sono condizioni necessarie per il non ripudio, ma da sole non bastano a dimostrare a terzi chi abbia compiuto l’azione.
## Classificazione degli attacchi
Prima di procedere alla classificazione degli attacchi alla sicurezza di rete, è opportuno distinguere tre concetti fondamentali, secondo la terminologia adottata dalla RFC 4949.
- Una **minaccia** (**threat**) è una circostanza o un evento che può danneggiare un sistema informativo attraverso un accesso non autorizzato, la divulgazione, la modifica o la distruzione di informazioni oppure la negazione di un servizio. Indica quindi la possibilità di una violazione.
- Una **vulnerabilità** (**vulnerability**) è un difetto o una debolezza che un attaccante può sfruttare per violare la sicurezza di un sistema, di un protocollo di rete o di un’applicazione. Può dipendere dalla progettazione, dall’implementazione, dalla gestione o dalla configurazione.
- Un **attacco** (**attack**) è un’azione dannosa volta a raccogliere informazioni, interrompere o degradare un servizio, impedire l’accesso alle risorse del sistema oppure distruggere risorse o dati. Indica un tentativo di violare la sicurezza, indipendentemente dal suo esito.

Il concetto di **superficie di attacco** è strettamente legato a quello di vulnerabilità. La superficie di attacco comprende i punti esposti attraverso i quali un attaccante può interagire con un sistema e sfruttarne eventuali vulnerabilità. Ne fanno parte le porte di rete aperte, i servizi in ascolto, i moduli web (**web form**), il codice che elabora dati provenienti dall’esterno e le persone che operano sul sistema.

La superficie di attacco si articola in tre componenti fondamentali.
- La **superficie di rete** comprende i protocolli di comunicazione e i servizi di rete esposti, le cui vulnerabilità possono favorire intrusioni o attacchi volti a rendere indisponibili i servizi, come gli attacchi distribuiti di negazione del servizio (**DDoS**).
- La **superficie software** comprende il codice applicativo e il sistema operativo in esecuzione sugli host. Per esempio, un difetto di implementazione può riguardare il codice con cui un server web o un altro programma elabora dati provenienti da fonti non attendibili.
- La **superficie umana** riguarda i rischi legati alle azioni del personale e degli utenti del sistema, tra cui la suscettibilità alle tecniche di ingegneria sociale, gli errori operativi e le configurazioni errate.

Ridurre la superficie di attacco diminuisce le opportunità a disposizione di un potenziale attaccante. La chiusura delle porte non indispensabili e la disattivazione dei servizi inutili limitano il numero di punti raggiungibili dall’esterno e restringono il perimetro da proteggere e monitorare.
### Attacchi passivi
Gli **attacchi passivi** mirano a raccogliere informazioni mediante l’intercettazione dei messaggi o l’osservazione del traffico di rete, senza alterare i dati in transito né compromettere il funzionamento dei sistemi o dei servizi.

> [!example] Esempio di attacco passivo
> Trudy compie un attacco passivo quando si limita a leggere e registrare i pacchetti che Alice e Bob si scambiano sul canale insicuro, senza interferire con la comunicazione.
>

Gli attacchi passivi mirano soprattutto a violare la **riservatezza**. L’osservazione del traffico può rivelare sia il contenuto delle comunicazioni sia informazioni preliminari sull’architettura della rete e sui servizi esposti.
#### Network mapping e port scanning
Il **network mapping** e il **port scanning** si completano a vicenda. La mappatura individua gli host attivi in una rete e la scansione delle porte fornisce indicazioni sui servizi offerti da ciascun host. Nella classificazione adottata a lezione rientrano tra gli attacchi passivi perché mirano a raccogliere informazioni senza alterare dati o servizi. Dal punto di vista del traffico, però, una scansione che invia richieste e ne osserva le risposte è una forma di **ricognizione attiva**.

Il **network mapping** consiste nell’individuare gli indirizzi IP in uso in una rete o in un determinato intervallo di indirizzi. Nel caso della sottorete di un’organizzazione, le risposte alle richieste indicano quali host risultano raggiungibili dal punto di osservazione. L’assenza di risposta, da sola, non dimostra che un host sia spento.

Una volta individuati gli host attivi, il **port scanning** permette di esaminare in sequenza le porte di uno stesso host e di valutarne lo stato in base alle risposte osservate. A livello di trasporto, un processo server riceve le richieste dei client attraverso un socket associato a un numero di porta di 16 bit. Per identificare il socket di una connessione TCP stabilita si considerano gli indirizzi IP e i numeri di porta di entrambi gli estremi. Nella classificazione adottata da IANA, l’intervallo da 0 a 1023 è riservato alle porte di sistema (**well-known ports**). Tra gli esempi più comuni figurano la porta 21 per FTP, la 23 per Telnet, la 25 per SMTP e la 80 per HTTP. Altre applicazioni utilizzano per convenzione porte registrate nell’intervallo da 1024 a 49151. Una porta aperta suggerisce quale servizio potrebbe essere in esecuzione, ma il solo numero di porta non identifica con certezza l’applicazione.

La scansione può avvenire sia con segmenti **TCP** sia con datagrammi **UDP**, mediante programmi dedicati chiamati **port scanner**, tra cui **Nmap**, disponibile gratuitamente.
#### Sniffing
Lo **sniffing** o **packet sniffing** consiste nella cattura e nell’analisi dei pacchetti osservabili da un punto della rete. Quando un intruso legge e registra passivamente pacchetti destinati ad altri nodi, senza interferire con la comunicazione, si parla di intercettazione (**eavesdropping** o **wiretapping**).

In questo caso l’obiettivo principale è compromettere la **riservatezza** delle comunicazioni. I dati personali e le credenziali di accesso, come le password, sono particolarmente esposti all’intercettazione quando viaggiano in chiaro.

L’intercettazione avviene mediante appositi programmi denominati **sniffer**, come **Wireshark**, utilizzati anche per scopi legittimi di analisi del traffico e diagnostica delle reti.
##### Sniffing all’interno di una rete
Nelle reti basate su **mezzi condivisi**, come le reti Ethernet con hub o le reti wireless che utilizzano un canale radio condiviso, i frame trasmessi possono essere ricevuti anche da dispositivi diversi dal destinatario.

Normalmente, una scheda di rete Ethernet filtra i frame ricevuti in base all’indirizzo MAC di destinazione. In **modalità promiscua**, la scheda può consegnare allo sniffer tutti i frame che riceve, compresi quelli destinati ad altri host.

> [!example] Esempio di sniffing all’interno di una rete
> Ad esempio, se l’host B invia un pacchetto all’host A, un attaccante C collegato allo stesso mezzo condiviso può intercettarlo senza alterare la comunicazione.
> ![[Pasted image 20261230142408.png]]

Nelle **LAN commutate**, basate su switch, la modalità promiscua da sola non è sufficiente per osservare tutto il traffico. Lo switch utilizza una **tabella MAC** per inoltrare selettivamente i frame verso le porte appropriate.

In condizioni normali, su una porta dello switch a cui è collegato un solo host possono arrivare i seguenti tipi di frame.
- I frame **unicast** destinati all’host collegato a quella porta.
- I frame **broadcast** e il traffico **multicast** pertinente.
- I frame **unicast** inoltrati in **flooding** quando lo switch non conosce la porta associata all’indirizzo MAC di destinazione.

L’**ARP spoofing** e il **MAC flooding**, descritti più avanti, possono modificare il percorso o la distribuzione dei frame e rendere visibile a un host parte del traffico destinato ad altri.
### Attacchi attivi
Gli **attacchi attivi** comportano un intervento diretto dell’attaccante sul flusso di comunicazione o sulle risorse dei sistemi bersaglio. L’intruso può intervenire sul traffico e sul funzionamento dei protocolli mediante la **modifica** dei messaggi in transito, l’**inserimento** di messaggi nuovi o contraffatti, la **cancellazione** selettiva di pacchetti oppure il **blocco** dei messaggi, che interrompe il regolare flusso della comunicazione.
#### Spoofing, replay e hijacking
Lo **spoofing** comprende gli attacchi attivi in cui l’intruso simula l’identità di un’altra persona o entità. L’obiettivo principale è ingannare un utente o un sistema per carpire informazioni riservate, superare i controlli di accesso o indurre la vittima a compiere azioni non autorizzate. Lo spoofing compromette in primo luogo l’**autenticità**, perché induce a identificare erroneamente uno degli interlocutori, e può compromettere anche la **riservatezza** dei dati scambiati.
##### User account spoofing
Nello **user account spoofing**, l’attaccante assume l’identità elettronica di un altro utente utilizzandone le credenziali di autenticazione, di solito il nome utente e la password. In molti servizi di rete, come la posta elettronica, i portali web, FTP e i sistemi di accesso remoto, il modello di autenticazione con password si basa su un segreto condiviso che permette al server di verificare l’identità dichiarata dall’utente. Se per l’accesso bastano queste credenziali, chi ne entra in possesso può essere riconosciuto come il legittimo titolare dell’account e ottenerne i permessi.

Le credenziali di un utente possono essere compromesse anche senza ricorrere a tecniche informatiche complesse.

1. Un primo caso è quello delle **confidenze incaute**, che si verifica quando l’utente comunica direttamente le proprie credenziali a colleghi, conoscenti o terze parti, perdendo il controllo su chi può operare con il suo account.
2. Un secondo caso riguarda i **promemoria esposti**. Per ricordare password complesse o numerose, gli utenti talvolta le annotano su foglietti attaccati al monitor, in agende lasciate sulla scrivania o in file non protetti, rendendole visibili a chi ha accesso fisico alla postazione.
3. Un terzo caso riguarda i **tentativi di indovinare le credenziali**. Una password breve, comune, predefinita o basata su dati personali facilmente reperibili è più esposta a tentativi manuali o automatizzati, soprattutto se il sistema non limita il numero di tentativi di accesso falliti.

Infine, le credenziali possono essere sottratte tramite **sniffing**. Se il protocollo di accesso al servizio trasmette i dati in chiaro, come avviene con Telnet, uno **sniffer** che osserva il traffico lungo il percorso di comunicazione può leggere il nome utente e la password.

Sebbene qualsiasi accesso non autorizzato a un account rappresenti una violazione della sicurezza, le conseguenze dello **user account spoofing** possono essere particolarmente gravi in due situazioni.

1. Il primo scenario riguarda il **contesto commerciale**. In questo caso, l’attaccante può utilizzare le credenziali della vittima per effettuare acquisti, inviare ordini, disporre pagamenti o stipulare accordi a suo nome. Poiché il sistema attribuisce queste operazioni al titolare dell’account, la vittima può subire danni economici diretti e trovarsi a dover contestare gli obblighi che le vengono attribuiti.
2. Il secondo scenario riguarda il furto dell’identità dell’**amministratore di sistema**, per esempio attraverso la compromissione dell’account `root` nei sistemi Unix e Linux. Un utente ordinario può accedere ai file e alle applicazioni per cui dispone dei permessi necessari. Un amministratore ha in genere privilegi più estesi sulla macchina o sulla rete che gestisce. A seconda dei privilegi ottenuti, l’attaccante può leggere o modificare dati, alterare le configurazioni, assumere il controllo di altri account, disattivare le difese e cancellare i registri di sistema per nascondere le tracce dell’intrusione.
##### Phishing
Il **phishing** è una tecnica di attacco basata sull’inganno. La vittima riceve, tramite email, SMS o applicazioni di messaggistica, un messaggio che sembra provenire da una fonte fidata, come un istituto bancario, un ente pubblico, un corriere o un collega di lavoro. L’obiettivo dell’attaccante è indurre la vittima a rivelare le proprie credenziali di autenticazione o altre informazioni riservate, oppure a compiere un’azione pericolosa, come aprire un allegato contenente malware.

Tra le varianti del phishing si distinguono tre casi.
- Il **deceptive phishing** consiste nell’invio di messaggi di massa privi di personalizzazione. Il testo crea spesso un senso di urgenza, per esempio segnalando un presunto blocco del conto o un problema nella consegna di un pacco, e include un collegamento a un sito contraffatto che imita quello di una banca o di un corriere. Se l’utente inserisce le credenziali o i dati di pagamento nella pagina falsa, le informazioni finiscono nelle mani dell’attaccante.
- Lo **spear phishing** è un attacco mirato, costruito su misura per una persona o per un gruppo selezionato all’interno di un’organizzazione. La personalizzazione si basa su informazioni raccolte in precedenza, come il ruolo lavorativo, i contatti, le abitudini o i progetti in corso della vittima. La presenza di dettagli familiari può rendere l’inganno più credibile e difficile da riconoscere rispetto a un messaggio generico.
- Nelle frodi di tipo **BEC** (**Business Email Compromise**) ai danni di aziende e organizzazioni, l’attaccante si spaccia per una figura autorevole dell’organizzazione, per esempio un dirigente o un amministratore, oppure per un partner commerciale abituale. L’obiettivo è convincere un dipendente autorizzato a eseguire operazioni finanziarie fraudolente, come un bonifico verso un conto controllato dall’attaccante. La fiducia nel presunto mittente e l’autorità che gli viene riconosciuta possono indurre la vittima a ridurre i controlli.

Per rendere i messaggi persuasivi e nascondere la reale origine della comunicazione, gli autori degli attacchi di phishing impiegano alcune tecniche ricorrenti.
- Il **typosquatting** consiste nella registrazione di un nome di dominio che può essere confuso con quello legittimo a causa di un errore di digitazione. Anche la somiglianza grafica fra due domini può trarre in inganno. Per esempio, in `un1ba.it` la cifra «1» sostituisce la lettera «i» di `uniba.it`. La differenza può sfuggire all’utente sia nell’indirizzo del mittente sia nell’URL del sito contraffatto.
- Il **testo visibile di un collegamento** può differire dall’**indirizzo reale di destinazione**. Il messaggio può mostrare l’indirizzo di un sito affidabile, mentre il collegamento punta a un server controllato dall’attaccante. Chi segue il collegamento senza verificarne la destinazione può quindi raggiungere una pagina fraudolenta credendo di accedere al servizio originale.
- Il **display name spoofing** consiste nella falsificazione del nome visualizzato del mittente nell’intestazione di un’email. Il nome descrittivo associato all’indirizzo di posta può essere scelto indipendentemente dall’indirizzo stesso. Molti client di posta, specialmente sui dispositivi mobili, mettono in evidenza il nome e lasciano poco visibile l’indirizzo effettivo. Il messaggio può quindi apparire a nome di un dirigente, di un collega o di un ente fidato anche se proviene da una casella esterna all’organizzazione.
##### DNS spoofing
Il **DNS spoofing** è un attacco attivo che falsifica il risultato della risoluzione di un nome di dominio. Se l’host della vittima accetta la risposta contraffatta, associa un nome legittimo a un indirizzo IP errato e può inviare le richieste a un server controllato dall’attaccante.

Consideriamo due casi di falsificazione delle risposte DNS.
- Nell’**intercettazione MITM**, l’aggressore intercetta le richieste di risoluzione dei nomi e risponde al posto del server DNS legittimo. In assenza di una verifica dell’autenticità dei dati DNS, l’host può accettare l’indirizzo IP contenuto nella risposta contraffatta e tentare di connettersi al server indicato dall’attaccante.
- Nel **DNS cache poisoning**, un server DNS accetta una risposta contraffatta e memorizza nella propria cache uno o più record falsi. Poiché il server riutilizza le associazioni già memorizzate per rispondere più rapidamente alle richieste successive, l’attacco può coinvolgere più host. Finché il record falso non scade o non viene rimosso, gli host che interrogano quel server per il nome interessato possono ricevere l’indirizzo errato ed essere dirottati verso il server dell’attaccante.
##### IP spoofing
L’**IP spoofing** è un attacco attivo che opera a livello di rete (**layer 3**) e consiste nella falsificazione dell’indirizzo IP sorgente di un datagramma. L’indirizzo sorgente dichiarato può differire da quello dell’host che ha generato il datagramma, mentre l’indirizzo di destinazione e il contenuto (**payload**) sono quelli scelti dal mittente. I router inoltrano normalmente i datagrammi in base all’indirizzo di destinazione. Poiché il protocollo IP non autentica di per sé la sorgente, un datagramma con indirizzo sorgente falso può raggiungere il destinatario se i controlli lungo il percorso non lo bloccano.

> [!example] Esempio di IP spoofing
> L’attaccante C si spaccia per l’host legittimo B. I pacchetti inviati da C ad A riportano l’indirizzo IP di B come sorgente e quello di A come destinazione («src: B», «dest: A»).
> ![[Pasted image 20261230161117.png]]
> A riceve dati che sembrano provenire da B. Se A si fida del solo indirizzo sorgente, può accettare come autentico un messaggio contraffatto. Per esempio, un router che accetti senza ulteriori verifiche i comandi contenuti nel messaggio potrebbe modificare la propria tabella di inoltro. Un’eventuale risposta di A viene normalmente indirizzata a B, l’host indicato come sorgente.
>

L’**IP spoofing** può essere impiegato negli attacchi di negazione del servizio (**Denial of Service**, **DoS**), anche nella loro forma distribuita (**Distributed Denial of Service**, **DDoS**), trattati più avanti.
In questi casi, la falsificazione dell’indirizzo sorgente può mascherare l’origine del traffico, soprattutto quando l’attaccante non ha bisogno di ricevere le risposte.
##### MAC spoofing
Il **MAC spoofing** è un attacco attivo che opera a livello di collegamento (**layer 2**) e consiste nella falsificazione dell’indirizzo MAC usato da un’interfaccia di rete per assumere l’identità di un altro dispositivo della stessa rete locale (**LAN**). Sebbene il produttore assegni normalmente un indirizzo MAC all’adattatore, il sistema operativo e il driver possono consentire di modificare via software l’indirizzo utilizzato dall’interfaccia.

> [!example] Esempio di MAC spoofing
> Come nell’esempio di IP spoofing, l’attaccante C si spaccia per l’host legittimo B. In questo caso, però, i frame trasmessi da C sulla rete locale riportano come indirizzo MAC sorgente quello dell’interfaccia di B. I dispositivi della LAN che si affidano al solo indirizzo sorgente dell’intestazione di livello 2 possono quindi attribuire a B il traffico generato da C.

Il MAC spoofing può eludere i controlli di accesso alla rete basati su un **elenco di indirizzi MAC autorizzati** (**whitelist MAC**). Nelle reti locali cablate o wireless, gli amministratori possono configurare gli switch o gli **access point** in modo da bloccare il traffico proveniente da interfacce il cui indirizzo MAC non compare nell’elenco. L’indirizzo MAC è visibile nell’intestazione dei frame di livello 2 e non costituisce una prova dell’identità del dispositivo. Per esempio, un osservatore del traffico wireless può riconoscere l’indirizzo di un dispositivo B già ammesso in rete. Il filtro basato sul solo indirizzo MAC può quindi accettare anche i frame di C che riportano lo stesso indirizzo. L’accesso alla rete e ai singoli servizi dipende dagli eventuali ulteriori controlli.

L’IP spoofing può avere effetto anche tra reti distanti collegate attraverso Internet. Il MAC spoofing ha invece portata limitata al **dominio di broadcast locale**. L’attaccante C può ricevere frame di risposta destinati a B solo se i frame gli vengono inoltrati nello stesso dominio di livello 2. Quando un router inoltra un datagramma su un’altra rete, lo incapsula in un nuovo frame con gli indirizzi di collegamento appropriati per quel tratto.

Anche all’interno della stessa LAN, l’attacco ha un’**efficacia variabile**. Se l’host legittimo B e l’attaccante C trasmettono contemporaneamente da porte diverse di uno switch con lo stesso indirizzo MAC sorgente, lo switch può associare quell’indirizzo ora alla porta di B, ora a quella di C. L’instabilità della tabella di inoltro può causare una ricezione discontinua delle risposte, perdite di pacchetti e segnalazioni di anomalia da parte dei sistemi di monitoraggio.
###### Intercettare il traffico su una LAN commutata
Nelle reti locali cablate moderne, gli switch di livello 2 inoltrano normalmente i frame unicast con destinazione nota soltanto verso la porta associata al destinatario. L’intercettazione può dipendere da un attacco che altera il percorso o la distribuzione dei frame oppure da una funzione di monitoraggio dello switch.
- L’**ARP spoofing** (o **ARP poisoning**) sfrutta l’assenza di autenticazione nel protocollo ARP, che nella rete locale associa gli indirizzi IPv4 ai corrispondenti indirizzi MAC. Una risposta ARP falsa può indurre un host ad associare all’indirizzo IP del router predefinito o di un altro interlocutore l’indirizzo MAC dell’attaccante. L’host invia allora i frame all’attaccante. Se l’attaccante li inoltra alla destinazione prevista, si interpone nella comunicazione.
- Il **MAC flooding**, detto anche **avvelenamento dello switch** (**switch poisoning**), sfrutta la capacità limitata della tabella MAC. Per effetto dell’autoapprendimento (**self-learning**), l’arrivo di migliaia di frame con indirizzi MAC sorgente fittizi e diversi tra loro può saturare la tabella e impedire la registrazione di nuovi indirizzi legittimi o il reinserimento delle voci scadute. Se una voce manca o è scaduta, lo switch può inoltrare i frame unicast diretti a quell’indirizzo su tutte le porte del dominio di broadcast, esclusa quella di ingresso. Questo inoltro in **flooding** rende i frame visibili anche ad altri host.
- Il **port mirroring** è una funzione di amministrazione degli switch gestiti. Chi ha accesso alla configurazione dello switch può predisporre la copia del traffico delle porte selezionate su una porta dedicata. Gli amministratori possono così collegare un analizzatore di pacchetti per la diagnostica o un sistema di rilevamento delle intrusioni (**IDS**). La possibilità di osservare il traffico dipende in questo caso dalla configurazione dello switch e non implica una vulnerabilità dei protocolli di livello 2.
#### Attacco di replay
Il **replay**, detto anche **attacco di replica** o **playback**, consiste nella registrazione passiva di dati legittimi e nella loro successiva ritrasmissione per produrre un effetto non autorizzato. L’attacco diventa attivo quando l’intruso reimmette in rete i messaggi registrati per impersonare un utente o ripetere un’operazione già autorizzata. Anche se il messaggio è autentico e integro, la sua validità non dimostra che il mittente originario stia partecipando allo scambio in corso.

> [!example] Esempio di attacco di replay
> ![[Pasted image 20261230163413.png]]
> Alice invia a Bob un messaggio contenente la dichiarazione della propria identità e la password. Bob verifica le credenziali e risponde con un messaggio di conferma. Durante lo scambio, Trudy intercetta e registra il messaggio di autenticazione di Alice. In un secondo momento, Trudy ne ritrasmette a Bob una copia identica. Le credenziali sono ancora valide e Bob non dispone di elementi per distinguere una nuova richiesta di Alice dalla replica di quella precedente. Bob conferma quindi l’autenticazione, scambiando Trudy per Alice.
#### Connection (session) hijacking
Il **connection hijacking** (o **session hijacking**) è un attacco attivo in cui un intruso assume il controllo di una sessione **già stabilita e autenticata** tra due host. Nel caso considerato, la vittima completa regolarmente l’autenticazione. L’attaccante intercetta la comunicazione, interrompe lo scambio diretto tra gli interlocutori e subentra a uno dei due. Il traffico destinato all’interlocutore sostituito viene dirottato verso l’attaccante, che si presenta all’altro host come l’estremo legittimo della connessione e può esercitare i privilegi già accordati alla sessione.

Nello scenario di dirottamento di una connessione TCP descritto a lezione, la complessità dell’attacco dipende da **tre fattori tecnici**:
1. La **visibilità del traffico** mediante **sniffing** permette di ricostruire lo stato della connessione tra i due host. I **numeri di sequenza TCP** e i **numeri di riscontro** indicano rispettivamente la posizione dei dati nel flusso di byte e il prossimo byte atteso nella direzione opposta. Se i dati di un segmento ricadono interamente al di fuori della finestra di ricezione, il destinatario li scarta.
2. La **posizione dell’attaccante** influisce sulla possibilità di osservare il traffico e di intervenire sullo scambio. Due esempi sono la presenza nella **stessa rete locale** di uno degli interlocutori e l’accesso a un **router compromesso** lungo il percorso. In una LAN commutata, la sola appartenenza alla rete non garantisce la visibilità dei segmenti scambiati dagli altri host.
3. La **tempistica** (**timing**) dell’iniezione di segmenti è critica. Lo scambio di nuovi dati e riscontri tra gli host legittimi fa evolvere lo stato della connessione. La sovrapposizione di traffico legittimo e contraffatto può desincronizzare i due estremi, rendere incoerenti i numeri di sequenza e produrre anomalie rilevabili.
##### Man-in-the-Middle (MITM)
In un attacco **man-in-the-middle** (**MITM**), l’intruso si interpone tra due parti e si presenta a ciascuna come l’interlocutore legittimo. Può così intercettare, inoltrare ed eventualmente modificare i messaggi senza che le parti se ne accorgano. Nei due scenari considerati, il **connection hijacking** riguarda una sessione già autenticata, mentre nel caso MITM l’intruso interviene **fin dall’inizio della comunicazione**, durante l’autenticazione.

> [!example] Esempio di attacco MITM nell’autenticazione a chiave pubblica
> ![[Pasted image 20261230163930.png]]
> Alice invia a Bob il messaggio «I am Alice». Trudy lo intercetta e ripete a Bob la stessa dichiarazione, «I am Alice», presentandosi come Alice. Per verificare che la risposta si riferisca allo scambio in corso e prevenire un replay, Bob genera e invia un **nonce** $R$, un valore da usare una sola volta. Trudy intercetta il **nonce** $R$ e, nella notazione semplificata dello schema, lo firma con la propria chiave privata $K_T^-$, restituendo a Bob $K_T^-(R)$. Bob chiede la chiave pubblica di Alice $K_A^+$ per verificare la risposta. Trudy gli invia la propria chiave pubblica $K_T^+$, presentandola come quella di Alice. Applicando $K_T^+$ a $K_T^-(R)$, Bob recupera il valore atteso $R$. Bob crede quindi di avere autenticato Alice. In realtà, ha verificato la firma con la chiave ricevuta senza accertarsi che appartenga ad Alice.
>
> A questo punto Trudy si presenta ad Alice come Bob e le trasmette lo stesso **nonce** $R$. Alice lo firma con la propria chiave privata $K_A^-$ e restituisce $K_A^-(R)$. Su richiesta di Trudy, Alice invia anche la propria chiave pubblica $K_A^+$. Alice ritiene di essersi autenticata presso Bob. In realtà, Trudy ha ottenuto la vera chiave pubblica di Alice $K_A^+$, mentre Bob crede che ad Alice appartenga la chiave pubblica di Trudy $K_T^+$.
>
> Quando Bob vuole inviare ad Alice un messaggio riservato $X$, lo cifra con la chiave che crede appartenga ad Alice e trasmette $K_T^+(X)$. Trudy intercetta il messaggio e lo decifra con la propria chiave privata $K_T^-$, ottenendo il testo in chiaro mediante l’operazione $X = K_T^-(K_T^+(X))$. Nel caso illustrato, Trudy legge il contenuto di $X$ senza modificarlo, lo cifra con la vera chiave pubblica di Alice $K_A^+$ e le inoltra $K_A^+(X)$. Alice decifra il messaggio con la propria chiave privata $K_A^-$ e ottiene $X$ senza accorgersi dell’intercettazione. Trudy potrebbe anche modificare il contenuto prima di cifrarlo di nuovo. In assenza di una verifica indipendente dell’integrità e dell’origine del messaggio, Alice potrebbe accettare la versione alterata.
#### Exploit
Un **exploit** è una sequenza di comandi, dati o azioni appositamente progettata per sfruttare una vulnerabilità specifica presente in un software o in un sistema per ottenere un accesso non autorizzato, eseguire codice arbitrario, ottenere privilege escalation, o causare un DoS.

Le vulnerabilità sfruttabili da un exploit possono avere origini differenti, legate tanto allo sviluppo del codice quanto alle modalità con cui i sistemi vengono installati e gestiti.
Nella maggior parte dei casi una vulnerabilità nasce da un difetto di progettazione o di programmazione (bug) presente nel codice di un'applicazione o di un sistema operativo. In base al grado di conoscenza pubblica e alla disponibilità di contromisure, si opera una distinzione essenziale tra vulnerabilità note e vulnerabilità zero-day.
- Le **vulnerabilità note** sono difetti già scoperti, analizzati e resi pubblici, per i quali i produttori del software rilasciano normalmente aggiornamenti correttivi (patch) volti a eliminare la falla. Nonostante l'esistenza di una soluzione, queste vulnerabilità continuano a essere ampiamente sfruttate negli attacchi reali, poiché molti sistemi e dispositivi connessi in rete rimangono a lungo privi di aggiornamenti.
- Le **vulnerabilità zero-day** sono invece difetti del software non ancora noti al produttore né alla comunità della sicurezza. La denominazione indica che, al momento della loro scoperta o del loro primo utilizzo offensivo, gli sviluppatori hanno avuto zero giorni a disposizione per preparare e distribuire una correzione. Gli exploit basati su vulnerabilità zero-day rappresentano una minaccia particolarmente grave, poiché consentono di colpire sistemi perfettamente aggiornati e privi di difese specifiche immediate.

Una vulnerabilità non deriva necessariamente da un errore nel codice sorgente di un programma, ma può essere introdotta anche da **errori di configurazione o di installazione**.
##### CVE
Per gestire in modo ordinato e condiviso il grande numero di falle scoperte nei sistemi informatici, le vulnerabilità note vengono catalogate all'interno del database pubblico **CVE (Common Vulnerabilities and Exposures)**. Ogni vulnerabilità registrata nel catalogo riceve un identificatore univoco nel formato standard **CVE-anno-numero**, composto dal prefisso fisso CVE, dall'anno in cui l'identificatore è stato assegnato o reso pubblico e da un numero progressivo. Un esempio emblematico è **CVE-2021-44228**, nota comunemente come **Log4Shell**, una gravissima vulnerabilità individuata nella diffusa libreria di logging Java Log4j.

Gli identificatori CVE non vengono attribuiti in modo informale, ma sono assegnati da organizzazioni autorizzate chiamate **CVE Numbering Authority (CNA)**, tra le quali rientrano spesso gli stessi produttori di software, oltre a enti di coordinamento e centri di ricerca sulla sicurezza. Ogni voce presente nel catalogo fornisce una descrizione sintetica della vulnerabilità e indica con precisione i prodotti e le specifiche versioni software colpiti dal difetto.

Per permettere una valutazione oggettiva e confrontabile del rischio associato a ciascuna falla, la gravità di una vulnerabilità viene espressa mediante un punteggio numerico compreso tra 0 e 10, calcolato attraverso il **CVSS (Common Vulnerability Scoring System)**. Un punteggio più elevato segnala un impatto potenziale maggiore o una maggiore facilità di sfruttamento, aiutando gli amministratori di sistema a stabilire l'urgenza degli interventi di messa in sicurezza.

Il valore pratico principale del sistema CVE risiede nella standardizzazione della comunicazione tra tutti gli attori coinvolti nella sicurezza informatica. Gli avvisi di sicurezza, i bollettini tecnici, gli strumenti di scansione delle vulnerabilità e gli aggiornamenti rilasciati dai produttori citano infatti lo stesso identificatore CVE, così sviluppatori, amministratori e analisti hanno la certezza di riferirsi esattamente alla medesima vulnerabilità. e
#### Malware


#### Denial of Service
[da finire]
### Contromisure agli attacchi
[da finire]
# Crittografia
[da finire]
# Firewall
[da finire]
