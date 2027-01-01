# Introduzione
In origine, l’architettura di Internet fu concepita per collegare un gruppo ristretto di ricercatori e utenti che si fidavano gli uni degli altri. Per questo motivo, molti protocolli di base non integravano meccanismi di protezione, come la verifica dell’identità del mittente. Con la diffusione globale della rete e la sua trasformazione in un’infrastruttura critica per le comunicazioni personali, le attività commerciali e i servizi pubblici, la sicurezza è diventata indispensabile per proteggere i sistemi e le comunicazioni da soggetti malintenzionati.

Per contrastare minacce di natura diversa, la sicurezza di rete combina più meccanismi di protezione secondo un principio noto come **difesa a strati**. Nello schema, i tre riquadri annidati rappresentano, dall’esterno verso l’interno, la protezione della rete (**Secure the Network**), del singolo nodo o sistema di elaborazione (**Secure the Host**) e dell’applicazione (**Secure the Application**).

> [!info] Schema della difesa a strati
> ![[Pasted image 20261230134621.png]]

Il livello più esterno protegge l’infrastruttura di comunicazione dagli accessi non autorizzati e dalle intrusioni esterne mediante il monitoraggio e il filtraggio del traffico in transito. Il livello intermedio riguarda la configurazione, l’aggiornamento e la protezione dell’host che ospita i servizi, anche contro le compromissioni locali. Nel riquadro più interno, dedicato all’applicazione, la logica di presentazione (**Presentation Logic**), la logica applicativa o di business (**Business Logic**) e la logica di accesso ai dati (**Data Access Logic**) sono rappresentate sullo stesso piano. Nel riquadro dell’host, sotto l’applicazione, compaiono dall’alto verso il basso i servizi e i componenti dell’ambiente di esecuzione (**Runtime Services and Components**), i servizi e i componenti della piattaforma (**Platform Services and Components**) e il sistema operativo (**Operating System**). La cooperazione tra questi elementi e la presenza di controlli distinti a ogni livello riducono il rischio che la violazione di uno strato esterno comprometta anche i dati e le funzionalità critiche.

Per descrivere i problemi legati alla protezione delle comunicazioni, consideriamo uno scenario tipico.

> [!example] Scenario tipico di un’intrusione nel canale di comunicazione
> **Alice** e **Bob** desiderano scambiarsi messaggi in modo sicuro attraverso una rete pubblica insicura, alla quale ha accesso anche un’intrusa di nome **Trudy**. Alice e Bob possono rappresentare due persone che si scambiano messaggi di posta elettronica o, più in generale, qualsiasi coppia di entità comunicanti, come un browser web e un server di commercio elettronico, un client e un server DNS oppure due router che si scambiano informazioni di instradamento.
> ![[Pasted image 20261230134910.png]]
> Trudy può limitarsi a intercettare e registrare i messaggi di controllo e i dati scambiati da Alice e Bob, leggendone le parti in chiaro senza alterare il flusso della comunicazione. In questo caso l’intercettazione è passiva (**eavesdropping**). Se interviene attivamente sul canale, Trudy può inserire messaggi contraffatti a nome di una delle due parti, modificare il contenuto dei messaggi in transito oppure eliminare o bloccare selettivamente i pacchetti per impedire la comunicazione. Quando si interpone fra i due, fingendosi Alice con Bob e Bob con Alice, Trudy realizza un attacco **man-in-the-middle** (**MITM**).

L’obiettivo della sicurezza di rete è fornire ad Alice e Bob strumenti e protocolli per prevenire o rilevare queste interferenze e limitarne gli effetti.

Le tre proprietà fondamentali della sicurezza dei sistemi e delle comunicazioni costituiscono la **triade CIA** (**CIA triad**). L’acronimo **CIA** deriva dalle iniziali dei tre termini inglesi.

1. **Riservatezza** (**Confidentiality**): richiede che soltanto il mittente e il destinatario legittimo siano in grado di comprendere il contenuto del messaggio trasmesso. Poiché su un canale insicuro un’intrusa come Trudy può intercettare i pacchetti in transito, il mittente cifra il messaggio prima dell’invio. In questo modo, anche se un soggetto non autorizzato riesce a catturare i dati durante la trasmissione, il contenuto resta illeggibile senza la chiave di decifratura appropriata.
2. **Integrità** (**Integrity**): richiede che il messaggio ricevuto abbia lo stesso contenuto del messaggio inviato. I meccanismi di verifica dell’integrità permettono al destinatario di rilevare le alterazioni intervenute durante la trasmissione, sia in caso di manipolazioni intenzionali sia in caso di errori accidentali. Il destinatario può così rifiutare un messaggio se rileva una sostituzione, un’aggiunta o una rimozione non autorizzata di dati.
3. **Disponibilità** (**Availability**): richiede che i servizi di rete, le risorse di calcolo e le informazioni siano accessibili e utilizzabili dagli utenti legittimi quando ne hanno bisogno. Questa proprietà assume particolare rilievo di fronte agli attacchi di negazione del servizio (**Denial of Service**), che possono rendere inutilizzabile un servizio sovraccaricando le risorse di calcolo o di rete oppure provocando il blocco del sistema, anche senza sottrarre o alterare dati.

A queste tre proprietà si affiancano l’autenticità e il non ripudio.

- **Autenticità**: riguarda la corrispondenza tra l’identità dichiarata da un interlocutore e la sua identità effettiva. In una rete distribuita, le parti si scambiano sequenze di bit e devono poter verificare l’identità dell’interlocutore attraverso i messaggi ricevuti. Il processo di verifica prende il nome di **autenticazione** e può avvenire in una sola direzione o in entrambe.
	- **Autenticazione semplice**: una sola parte verifica l’identità dell’altra. Nello scenario considerato, il destinatario verifica l’identità del mittente.
	- **Autenticazione mutua**: ciascuna delle due parti verifica l’identità dell’altra prima di scambiare informazioni riservate o di eseguire operazioni critiche.
- **Non ripudio**: consiste nella possibilità di fornire a terzi una prova verificabile di un’azione compiuta. Una firma digitale può dimostrare chi ha sottoscritto un documento, purché la chiave pubblica sia correttamente associata al firmatario e la chiave privata resti sotto il suo esclusivo controllo. Per dimostrare anche la ricezione del messaggio occorre una prova distinta, riferibile al destinatario. Il non ripudio è particolarmente importante in ambito legale, amministrativo e commerciale, per esempio nella sottoscrizione di contratti elettronici e nelle transazioni finanziarie. L’**integrità** e l’**autenticità** sono condizioni necessarie per il non ripudio, ma da sole non bastano a dimostrare a terzi chi abbia compiuto l’azione.
## Classificazione degli attacchi
Per classificare gli attacchi alla sicurezza di rete occorre distinguere tre concetti fondamentali, secondo la terminologia adottata a lezione con riferimento alla RFC 4949.

1. **Minaccia** (**threat**): una circostanza o un evento che può danneggiare un sistema informativo attraverso un accesso non autorizzato, la divulgazione, la modifica o la distruzione di informazioni oppure la negazione di un servizio. Indica quindi la possibilità di una violazione.
2. **Vulnerabilità** (**vulnerability**): un difetto o una debolezza che un attaccante può sfruttare per violare la sicurezza di un sistema, di un protocollo di rete o di un’applicazione. Può dipendere dalla progettazione, dall’implementazione, dalla gestione o dalla configurazione.
3. **Attacco** (**attack**): un’azione dannosa volta a raccogliere informazioni, interrompere o degradare un servizio, impedire l’accesso alle risorse del sistema oppure distruggere risorse o dati. Indica un tentativo di violare la sicurezza, indipendentemente dal suo esito.

La **superficie di attacco** comprende i punti esposti attraverso i quali un attaccante può interagire con un sistema e sfruttarne eventuali vulnerabilità. Ne fanno parte le porte di rete aperte, i servizi in ascolto, i moduli web (**web forms**), il codice che elabora dati provenienti dall’esterno e le persone che operano sul sistema.

La superficie di attacco si articola in tre componenti fondamentali.

1. **Superficie di rete**: comprende i protocolli di comunicazione e i servizi di rete esposti, le cui vulnerabilità possono favorire intrusioni o attacchi volti a rendere indisponibili i servizi, come gli attacchi distribuiti di negazione del servizio (**DDoS**).
2. **Superficie software**: comprende il codice applicativo e il sistema operativo in esecuzione sugli host. Per esempio, un difetto di implementazione può riguardare il codice con cui un server web o un altro programma elabora dati provenienti da fonti non attendibili.
3. **Superficie umana**: riguarda i rischi legati alle azioni del personale e degli utenti del sistema, tra cui la suscettibilità alle tecniche di ingegneria sociale, gli errori operativi e le configurazioni errate.

Una superficie di attacco più piccola offre meno opportunità a un potenziale attaccante. La chiusura delle porte non indispensabili e la disattivazione dei servizi inutili limitano il numero di punti raggiungibili dall’esterno e restringono il perimetro da proteggere e monitorare.
## Attacchi passivi
Gli **attacchi passivi** mirano a raccogliere informazioni mediante l’intercettazione dei messaggi o l’osservazione del traffico di rete, senza alterare i dati in transito né compromettere il funzionamento dei sistemi o dei servizi.

> [!example] Esempio di attacco passivo
> Trudy compie un attacco passivo quando si limita a registrare i pacchetti che Alice e Bob si scambiano sul canale insicuro e a leggerne le parti in chiaro, senza interferire con la comunicazione.

Gli attacchi passivi mirano soprattutto a violare la **riservatezza**. L’osservazione del traffico può rivelare sia il contenuto delle comunicazioni in chiaro sia informazioni preliminari sull’architettura della rete e sui servizi esposti.
### Network mapping e port scanning
Il **network mapping** e il **port scanning** si completano a vicenda. La mappatura individua gli host attivi in una rete e la scansione delle porte fornisce indicazioni sui servizi offerti da ciascun host. Nella classificazione adottata a lezione, entrambe le attività rientrano tra gli attacchi passivi perché mirano a raccogliere informazioni senza alterare dati o servizi. Dal punto di vista del traffico, però, una scansione che invia richieste e ne osserva le risposte è una forma di **ricognizione attiva**.

Il **network mapping** consiste nell’individuare gli indirizzi IP in uso in una rete o in un determinato intervallo di indirizzi. Nel caso della sottorete di un’organizzazione, le risposte alle richieste indicano quali host risultano raggiungibili dal punto di osservazione. L’assenza di risposta, da sola, non dimostra che un host sia spento.

Una volta individuati gli host attivi, il **port scanning** permette di valutare lo stato delle porte di ciascun host in base alle risposte osservate. Nell’esempio della lezione le porte vengono esaminate in sequenza. A livello di trasporto, un processo server riceve le richieste dei client attraverso un socket associato a un numero di porta di 16 bit. Per identificare il socket di una connessione TCP stabilita si considerano gli indirizzi IP e i numeri di porta di entrambi gli estremi. Secondo la classificazione IANA, l’intervallo da 0 a 1023 è riservato alle porte di sistema (**well-known ports**). Tra gli esempi più comuni figurano la porta 21 per il canale di controllo di FTP, la 23 per Telnet, la 25 per SMTP e la 80 per HTTP. Altre applicazioni utilizzano per convenzione porte registrate nell’intervallo da 1024 a 49151. Una porta aperta suggerisce quale servizio potrebbe essere in esecuzione, ma il solo numero di porta non identifica con certezza l’applicazione.

La scansione può avvenire sia con segmenti **TCP** sia con datagrammi **UDP**, mediante programmi dedicati chiamati **port scanner**, tra cui **Nmap**, disponibile gratuitamente.
### Sniffing
Lo **sniffing** o **packet sniffing** consiste nella cattura e nell’analisi dei pacchetti osservabili da un punto della rete. Quando un intruso legge e registra passivamente pacchetti destinati ad altri nodi, senza interferire con la comunicazione, si parla di intercettazione (**eavesdropping** o **wiretapping**).

In questo caso l’obiettivo principale è compromettere la **riservatezza** delle comunicazioni. I dati personali e le credenziali di accesso, come le password, sono particolarmente esposti all’intercettazione quando viaggiano in chiaro.

L’intercettazione avviene mediante appositi programmi denominati **sniffer**, come **Wireshark**, utilizzati anche per scopi legittimi di analisi del traffico e diagnostica delle reti.
#### Sniffing all’interno di una rete
Nelle reti basate su **mezzi condivisi**, come le reti Ethernet con hub o le reti wireless che utilizzano un canale radio condiviso, i frame trasmessi possono essere ricevuti anche da dispositivi diversi dal destinatario.

Normalmente, una scheda di rete Ethernet filtra i frame ricevuti in base all’indirizzo MAC di destinazione. In **modalità promiscua**, la scheda può consegnare allo sniffer tutti i frame che riceve, compresi quelli destinati ad altri host.

> [!example] Esempio di sniffing all’interno di una rete
> Se l’host B invia un pacchetto all’host A, l’attaccante C, collegato allo stesso mezzo condiviso, può intercettarlo senza alterare la comunicazione.
> ![[Pasted image 20261230142408.png]]

Nelle **LAN commutate**, basate su switch, la modalità promiscua da sola non è sufficiente per osservare tutto il traffico. Lo switch utilizza una **tabella MAC** per inoltrare selettivamente i frame verso le porte appropriate.

In condizioni normali, su una porta dello switch a cui è collegato un solo host possono arrivare i seguenti tipi di frame.

- I frame **unicast** destinati all’host collegato a quella porta.
- I frame **broadcast** e i frame **multicast** pertinenti.
- I frame **unicast** inoltrati in **flooding** quando lo switch non conosce la porta associata all’indirizzo MAC di destinazione.

L’**ARP spoofing** e il **MAC flooding**, descritti più avanti, possono modificare il percorso o la distribuzione dei frame e rendere visibile a un host parte del traffico destinato ad altri host.
## Attacchi attivi
Gli **attacchi attivi** comportano un intervento diretto dell’attaccante sul flusso di comunicazione o sulle risorse dei sistemi bersaglio. Per interferire con il funzionamento dei protocolli, l’intruso può **modificare** i messaggi in transito, **inserire** messaggi nuovi o contraffatti, **cancellare** selettivamente pacchetti oppure **bloccare** i messaggi e interrompere così la comunicazione.
### Spoofing, replay e hijacking
Lo **spoofing** comprende gli attacchi attivi in cui l’intruso simula l’identità di un’altra persona o entità. L’obiettivo principale è ingannare un utente o un sistema per carpire informazioni riservate, superare i controlli di accesso o indurre la vittima a compiere azioni non autorizzate. Lo spoofing compromette in primo luogo l’**autenticità**, perché induce a identificare erroneamente uno degli interlocutori, e può compromettere anche la **riservatezza** dei dati scambiati.
#### User account spoofing
Nel caso di **user account spoofing**, l’attaccante assume l’identità elettronica di un altro utente utilizzandone le credenziali di autenticazione, di solito il nome utente e la password. In molti servizi di rete, come la posta elettronica, i portali web, FTP e i sistemi di accesso remoto, la password funge da segreto condiviso per la verifica dell’identità dichiarata dall’utente. Se per l’accesso bastano queste credenziali, chi ne entra in possesso può essere riconosciuto come il legittimo titolare dell’account e ottenerne i permessi.

Le credenziali di un utente possono essere compromesse anche senza ricorrere a tecniche informatiche complesse. Consideriamo tre esempi.

1. **Confidenze incaute**: l’utente comunica direttamente le proprie credenziali a colleghi, conoscenti o terze parti, perdendo il controllo su chi può operare con il suo account.
2. **Promemoria esposti**: per ricordare password complesse o numerose, gli utenti talvolta le annotano su foglietti attaccati al monitor, in agende lasciate sulla scrivania o in file non protetti, rendendole visibili a chi ha accesso fisico alla postazione.
3. **Tentativi di indovinare le credenziali**: una password breve, comune, predefinita o basata su dati personali facilmente reperibili è più facile da indovinare a mano o con strumenti automatici, specie se il sistema non limita i tentativi di accesso falliti.

Infine, le credenziali possono essere sottratte tramite **sniffing**. Se il protocollo di accesso al servizio trasmette i dati in chiaro, come avviene con Telnet, uno **sniffer** che osserva il traffico lungo il percorso di comunicazione può leggere il nome utente e la password.

Sebbene qualsiasi accesso non autorizzato a un account rappresenti una violazione della sicurezza, le conseguenze di un attacco di **user account spoofing** possono essere particolarmente gravi in due situazioni.

1. **Contesto commerciale**: l’attaccante può utilizzare le credenziali della vittima per effettuare acquisti, inviare ordini, disporre pagamenti o stipulare accordi a suo nome. Poiché il sistema attribuisce queste operazioni al titolare dell’account, la vittima può subire danni economici diretti e trovarsi a dover contestare gli obblighi che le vengono attribuiti.
2. **Furto dell’identità dell’amministratore di sistema**: un esempio è la compromissione dell’account `root` nei sistemi Unix e Linux. Un utente ordinario può accedere ai file e alle applicazioni per cui dispone dei permessi necessari. Un amministratore ha in genere privilegi più estesi sulla macchina o sulla rete che gestisce. A seconda dei privilegi ottenuti, l’attaccante può leggere o modificare dati, alterare le configurazioni, assumere il controllo di altri account, disattivare le difese e cancellare i registri di sistema per nascondere le tracce dell’intrusione.
#### Phishing
Il **phishing** è una tecnica di attacco basata sull’inganno. La vittima riceve, tramite email, SMS o applicazioni di messaggistica, un messaggio che sembra provenire da una fonte fidata, come un istituto bancario, un ente pubblico, un corriere o un collega di lavoro. L’obiettivo dell’attaccante è indurre la vittima a rivelare le proprie credenziali di autenticazione o altre informazioni riservate, oppure a compiere un’azione pericolosa, come aprire un allegato contenente malware.

I tre casi illustrati a lezione comprendono due forme di phishing e una frode in cui l’attaccante può servirsi di questa tecnica.

1. **Deceptive phishing**: nella forma di massa, l’attaccante invia messaggi privi di personalizzazione. Il testo crea spesso un senso di urgenza, per esempio segnalando un presunto blocco del conto o un problema nella consegna di un pacco, e include un collegamento a un sito contraffatto che imita il sito di una banca o di un corriere. Se l’utente inserisce le credenziali o i dati di pagamento nella pagina falsa, le informazioni finiscono nelle mani dell’attaccante.
2. **Spear phishing**: è un attacco mirato, costruito su misura per una persona o per un gruppo selezionato all’interno di un’organizzazione. La personalizzazione si basa su informazioni raccolte in precedenza, come il ruolo lavorativo, i contatti, le abitudini o i progetti in corso della vittima. La presenza di dettagli familiari può rendere l’inganno più credibile e difficile da riconoscere rispetto a un messaggio generico.
3. **BEC** (**Business Email Compromise**): in queste frodi ai danni di aziende e organizzazioni, l’attaccante si spaccia per una figura autorevole dell’organizzazione, per esempio un dirigente o un amministratore, oppure per un partner commerciale abituale. L’obiettivo è convincere un dipendente autorizzato a eseguire operazioni finanziarie fraudolente, come un bonifico verso un conto controllato dall’attaccante. La fiducia nel presunto mittente e l’autorità che gli viene riconosciuta possono indurre la vittima a ridurre i controlli.

Per rendere i messaggi persuasivi e nascondere la reale origine della comunicazione, gli autori degli attacchi di phishing impiegano alcune tecniche ricorrenti.

- **Domini simili**: il **typosquatting** consiste nel registrare un dominio che corrisponde a un possibile errore di digitazione di un nome legittimo. La sola somiglianza grafica tra due domini può trarre in inganno anche chi legge un indirizzo senza digitarlo. Per esempio, in `un1ba.it` la cifra «1» sostituisce la lettera «i» di `uniba.it`. La differenza può sfuggire all’utente sia nell’indirizzo del mittente sia nell’URL del sito contraffatto.
- **Testo visibile di un collegamento**: può differire dall’**indirizzo reale di destinazione**. Il messaggio può mostrare l’indirizzo di un sito affidabile, mentre il collegamento punta a un server controllato dall’attaccante. Chi segue il collegamento senza verificarne la destinazione può quindi raggiungere una pagina fraudolenta credendo di accedere al servizio originale.
- **Display name spoofing**: consiste nella falsificazione del nome visualizzato del mittente nell’intestazione di un’email. Il mittente può scegliere il nome da mostrare indipendentemente dall’indirizzo di posta. Molti client di posta, specialmente sui dispositivi mobili, mettono in evidenza il nome e lasciano poco visibile l’indirizzo effettivo. Il messaggio può quindi apparire a nome di un dirigente, di un collega o di un ente fidato anche se proviene da una casella esterna all’organizzazione.
#### DNS spoofing
Il **DNS spoofing** è un attacco attivo che falsifica il risultato della risoluzione di un nome di dominio. Se l’host della vittima accetta la risposta contraffatta, associa un nome legittimo a un indirizzo IP errato e può inviare le richieste a un server controllato dall’attaccante.

Consideriamo due casi di falsificazione delle risposte DNS.

1. **Intercettazione MITM**: l’aggressore intercetta le richieste di risoluzione dei nomi e risponde al posto del server DNS legittimo. In assenza di una verifica dell’autenticità dei dati DNS, l’host può accettare l’indirizzo IP contenuto nella risposta contraffatta e tentare di connettersi al server indicato dall’attaccante.
2. **DNS cache poisoning**: un resolver DNS accetta una risposta contraffatta e memorizza nella propria cache uno o più record falsi. Poiché il resolver riutilizza le associazioni già memorizzate per rispondere più rapidamente alle richieste successive, l’attacco può coinvolgere più host. Finché il record falso non scade o non viene rimosso, gli host che interrogano il resolver per il nome interessato possono ricevere l’indirizzo errato ed essere dirottati verso il server dell’attaccante.
#### IP spoofing
L’**IP spoofing** è un attacco attivo che opera a livello di rete (**layer 3**) e consiste nella falsificazione dell’indirizzo IP sorgente di un datagramma. L’indirizzo sorgente dichiarato può differire dall’indirizzo dell’host che ha generato il datagramma, mentre il mittente sceglie l’indirizzo di destinazione e il contenuto (**payload**). I router inoltrano normalmente i datagrammi in base all’indirizzo di destinazione. Poiché il protocollo IP non autentica di per sé la sorgente, un datagramma con indirizzo sorgente falso può raggiungere il destinatario se i controlli lungo il percorso non lo bloccano.

> [!example] Esempio di IP spoofing
> L’attaccante C si spaccia per l’host legittimo B. I pacchetti inviati da C ad A riportano l’indirizzo IP di B come sorgente e l’indirizzo IP di A come destinazione («src: B», «dest: A»).
> ![[Pasted image 20261230161117.png]]
> A riceve dati che sembrano provenire da B. Se A si fida del solo indirizzo sorgente, può accettare come autentico un messaggio contraffatto. Per esempio, un router che accetti senza ulteriori verifiche i comandi contenuti nel messaggio potrebbe modificare la propria tabella di inoltro. Un’eventuale risposta di A viene normalmente indirizzata a B, l’host indicato come sorgente.

L’**IP spoofing** può essere impiegato negli attacchi di negazione del servizio (**Denial of Service**, **DoS**), anche nella loro forma distribuita (**Distributed Denial of Service**, **DDoS**), trattati più avanti.
In questi casi, la falsificazione dell’indirizzo sorgente può mascherare l’origine del traffico, soprattutto quando l’attaccante non ha bisogno di ricevere le risposte.
#### MAC spoofing
Il **MAC spoofing** è un attacco attivo che opera a livello di collegamento (**layer 2**) e consiste nella falsificazione dell’indirizzo MAC usato da un’interfaccia di rete per assumere l’identità di un altro dispositivo della stessa rete locale (**LAN**). Sebbene il produttore assegni normalmente un indirizzo MAC all’adattatore, il sistema operativo e il driver possono consentire di modificare via software l’indirizzo utilizzato dall’interfaccia.

> [!example] Esempio di MAC spoofing
> Come nell’esempio di IP spoofing, l’attaccante C si spaccia per l’host legittimo B. In questo caso, però, i frame trasmessi da C sulla rete locale riportano l’indirizzo MAC dell’interfaccia di B come indirizzo sorgente. I dispositivi della LAN che si affidano al solo indirizzo sorgente dell’intestazione di livello 2 possono quindi attribuire a B il traffico generato da C.

Il MAC spoofing può eludere i controlli di accesso alla rete basati su un **elenco di indirizzi MAC autorizzati** (**MAC address whitelist**). Nelle reti locali cablate o wireless, gli amministratori possono configurare gli switch o gli **access point** in modo da bloccare il traffico proveniente da interfacce il cui indirizzo MAC non compare nell’elenco. L’indirizzo MAC è visibile nell’intestazione dei frame di livello 2 e non costituisce una prova dell’identità del dispositivo. Per esempio, un osservatore del traffico wireless può riconoscere l’indirizzo di un dispositivo B già ammesso in rete. Il filtro basato sul solo indirizzo MAC può quindi accettare anche i frame di C che riportano lo stesso indirizzo. L’accesso alla rete e ai singoli servizi dipende anche dagli altri controlli previsti.

L’IP spoofing può avere effetto anche tra reti distanti collegate attraverso Internet. Il MAC spoofing ha invece portata limitata al **dominio di broadcast locale**. C riceve le risposte destinate a B solo se i frame gli vengono inoltrati nello stesso dominio di livello 2. Quando un router inoltra un datagramma su un’altra rete, lo incapsula in un nuovo frame con gli indirizzi di collegamento appropriati per quel tratto.

Anche all’interno della stessa LAN, l’attacco ha un’**efficacia variabile**. Se l’host legittimo B e l’attaccante C trasmettono contemporaneamente da porte diverse di uno switch con lo stesso indirizzo MAC sorgente, lo switch può associare quell’indirizzo ora alla porta di B, ora alla porta di C. L’instabilità della tabella di inoltro può causare una ricezione discontinua delle risposte, perdite di pacchetti e segnalazioni di anomalia da parte dei sistemi di monitoraggio.
##### Intercettare il traffico su una LAN commutata
Nelle reti locali cablate moderne, gli switch di livello 2 inoltrano normalmente i frame unicast con destinazione nota soltanto verso la porta associata al destinatario. L’intercettazione può dipendere da un attacco che altera il percorso o la distribuzione dei frame oppure da una funzione di monitoraggio dello switch.

- **ARP spoofing** (o **ARP poisoning**): sfrutta l’assenza di autenticazione nel protocollo ARP, che nella rete locale associa gli indirizzi IPv4 ai corrispondenti indirizzi MAC. Una risposta ARP falsa può indurre un host ad associare all’indirizzo IP del router predefinito o di un altro interlocutore l’indirizzo MAC dell’attaccante. L’host invia all’attaccante i frame per i quali utilizza l’associazione ARP falsificata. Se l’attaccante li inoltra alla destinazione prevista, si interpone nella comunicazione.
- **MAC flooding**: detto anche **avvelenamento dello switch** (**switch poisoning**), sfrutta la capacità limitata della tabella MAC. Per effetto dell’autoapprendimento (**self-learning**), l’arrivo di migliaia di frame con indirizzi MAC sorgente fittizi e diversi tra loro può saturare la tabella e impedire la registrazione di nuovi indirizzi legittimi o il reinserimento delle voci scadute. Se una voce manca o è scaduta, lo switch può inoltrare i frame unicast diretti a quell’indirizzo su tutte le porte del dominio di broadcast, esclusa la porta di ingresso. Questo inoltro in **flooding** rende i frame visibili anche ad altri host.
- **Port mirroring**: è una funzione di amministrazione degli switch gestiti. Chi ha accesso alla configurazione dello switch può predisporre la copia del traffico delle porte selezionate su una porta dedicata. Gli amministratori possono così collegare un analizzatore di pacchetti per la diagnostica o un sistema di rilevamento delle intrusioni (**IDS**). La possibilità di osservare il traffico dipende in questo caso dalla configurazione dello switch e non implica una vulnerabilità dei protocolli di livello 2.
### Attacco di replay
Il **replay**, detto anche **attacco di replica** o **playback**, consiste nella registrazione passiva di dati legittimi e nella loro successiva ritrasmissione per produrre un effetto non autorizzato. L’attacco diventa attivo quando l’intruso reimmette in rete i messaggi registrati per impersonare un utente o ripetere un’operazione già autorizzata. Anche se il messaggio è autentico e integro, la sua validità non dimostra che il mittente originario stia partecipando allo scambio in corso.

> [!example] Esempio di attacco di replay
> ![[Pasted image 20261230163413.png]]
> Alice invia a Bob un messaggio contenente la dichiarazione della propria identità e la password. Bob verifica le credenziali e risponde con un messaggio di conferma. Durante lo scambio, Trudy intercetta e registra il messaggio di autenticazione di Alice. In un secondo momento, Trudy ne ritrasmette a Bob una copia identica. Le credenziali sono ancora valide e Bob non dispone di elementi per distinguere una nuova richiesta di Alice dalla replica della richiesta precedente. Bob conferma quindi l’autenticazione, scambiando Trudy per Alice.
### Connection (session) hijacking
Nel caso di **connection hijacking** (o **session hijacking**) descritto a lezione, l’intruso assume il controllo di una sessione **già stabilita e autenticata** tra due host. In questo attacco attivo, dopo la regolare autenticazione della vittima, l’intruso intercetta la comunicazione, interrompe lo scambio diretto tra gli interlocutori e subentra a uno dei due. Il traffico destinato all’interlocutore sostituito viene dirottato verso l’attaccante, che si presenta all’altro host come l’estremo legittimo della connessione e può esercitare i privilegi già accordati alla sessione.

Nel caso di una connessione TCP, la complessità del dirottamento dipende da **tre fattori tecnici**.

1. **Visibilità del traffico**: lo **sniffing** permette di ricostruire lo stato della connessione tra i due host. In un segmento dati di una connessione stabilita, il **numero di sequenza TCP** indica la posizione del primo byte di dati nel flusso. Il **numero di riscontro** indica il numero di sequenza del primo byte ancora atteso nel flusso opposto. Se i dati di un segmento ricadono interamente al di fuori della finestra di ricezione, il destinatario li scarta.
2. **Posizione dell’attaccante**: influisce sulla possibilità di osservare il traffico e di intervenire sullo scambio. Due esempi sono la presenza nella **stessa rete locale** di uno degli interlocutori e l’accesso a un **router compromesso** lungo il percorso. In una LAN commutata, la sola appartenenza alla rete non garantisce la visibilità dei segmenti scambiati dagli altri host.
3. **Tempistica** (**timing**): il momento in cui vengono immessi i segmenti è critico. Lo scambio di nuovi dati e riscontri tra gli host legittimi fa evolvere lo stato della connessione. La sovrapposizione di traffico legittimo e contraffatto può desincronizzare i due estremi, rendere incoerenti i numeri di sequenza e produrre anomalie rilevabili.
#### Man-in-the-Middle (MITM)
In un attacco **man-in-the-middle** (**MITM**), l’intruso si interpone tra due parti e si presenta a ciascuna come l’interlocutore legittimo. Può così intercettare, inoltrare ed eventualmente modificare i messaggi senza che le parti se ne accorgano. Nei due scenari considerati, il **connection hijacking** riguarda una sessione già autenticata, mentre nel caso MITM l’intruso interviene **fin dall’inizio della comunicazione**, durante l’autenticazione.

> [!example] Esempio di attacco MITM nell’autenticazione a chiave pubblica
> ![[Pasted image 20261230163930.png]]
> Alice invia a Bob il messaggio «I am Alice». Trudy lo intercetta e ripete a Bob la dichiarazione, spacciandosi per Alice. Per verificare che la risposta si riferisca allo scambio in corso e prevenire un replay, Bob genera e invia un **nonce** $R$, un valore da usare una sola volta. Trudy intercetta il **nonce** $R$ e, nella notazione semplificata dello schema, lo firma con la propria chiave privata $K_T^-$, restituendo a Bob $K_T^-(R)$. Bob chiede la chiave pubblica di Alice $K_A^+$ per verificare la risposta. Trudy gli invia la propria chiave pubblica $K_T^+$, attribuendola ad Alice. Secondo lo schema, Bob applica $K_T^+$ a $K_T^-(R)$ e recupera il valore atteso $R$. Crede così di aver autenticato Alice, ma ha verificato la firma senza accertarsi che la chiave pubblica ricevuta appartenga ad Alice.
>
> A questo punto Trudy si presenta ad Alice come Bob e le trasmette lo stesso **nonce** $R$. Alice lo firma con la propria chiave privata $K_A^-$ e restituisce $K_A^-(R)$. Su richiesta di Trudy, Alice invia anche la propria chiave pubblica $K_A^+$. Alice ritiene di essersi autenticata presso Bob. In realtà, Trudy ha ottenuto la vera chiave pubblica di Alice $K_A^+$, mentre Bob attribuisce ad Alice la chiave pubblica di Trudy $K_T^+$.
>
> Quando Bob vuole inviare ad Alice un messaggio riservato $X$, lo cifra con la chiave che attribuisce ad Alice e trasmette $K_T^+(X)$. Trudy intercetta il messaggio e lo decifra con la propria chiave privata $K_T^-$, ottenendo il testo in chiaro mediante l’operazione $X = K_T^-(K_T^+(X))$. Nel caso illustrato, Trudy legge il contenuto di $X$ senza modificarlo, lo cifra con la vera chiave pubblica di Alice $K_A^+$ e le inoltra $K_A^+(X)$. Alice decifra il messaggio con la propria chiave privata $K_A^-$ e ottiene $X$ senza accorgersi dell’intercettazione. Trudy potrebbe anche modificare il contenuto prima di cifrarlo di nuovo. In assenza di una verifica indipendente dell’integrità e dell’origine del messaggio, Alice potrebbe accettare la versione alterata.
### Exploit
Un **exploit** è una sequenza di comandi, dati o azioni che sfrutta una specifica vulnerabilità di un software o di un sistema. Può consentire un accesso non autorizzato, l’esecuzione di codice arbitrario, l’acquisizione di privilegi superiori (**privilege escalation**) o la negazione di un servizio (**DoS**).

Le vulnerabilità sfruttabili da un exploit possono dipendere sia dallo sviluppo del codice sia dall’installazione e dalla gestione dei sistemi.

Una vulnerabilità può derivare da un errore di progettazione o di programmazione (**bug**) di un’applicazione o di un sistema operativo. In base alle informazioni disponibili sul difetto e alle possibilità di correggerlo, consideriamo due casi.

1. **Vulnerabilità note**: sono difetti già individuati e documentati. Per le vulnerabilità rese pubbliche, i produttori possono distribuire aggiornamenti correttivi (**patch**). Anche quando è disponibile una correzione, la vulnerabilità può essere sfruttata sui sistemi e sui dispositivi che rimangono a lungo senza aggiornamenti.
2. **Vulnerabilità zero-day**: nel caso considerato, il produttore non è ancora a conoscenza del difetto e non è disponibile una correzione. Se un attaccante sfrutta il difetto in questa fase, si verifica un **attacco zero-day**. L’espressione **zero-day** indica che gli sviluppatori hanno avuto «zero giorni» per preparare e distribuire una correzione prima dell’attacco. Un **exploit zero-day** può quindi colpire anche sistemi dotati di tutti gli aggiornamenti disponibili ma ancora privi di difese specifiche.

Anche gli **errori di configurazione o di installazione** possono introdurre vulnerabilità, indipendentemente dalla presenza di difetti nel codice sorgente.
#### CVE
Il catalogo pubblico **CVE** (**Common Vulnerabilities and Exposures**) raccoglie informazioni sulle vulnerabilità informatiche rese pubbliche. Ogni vulnerabilità registrata riceve un identificatore univoco nel formato **CVE-anno-numero**. Al prefisso **CVE** seguono un anno e un numero di sequenza. L’anno può riferirsi alla prenotazione dell’identificatore o alla divulgazione pubblica della vulnerabilità. Per esempio, **CVE-2021-44228** identifica **Log4Shell**, una grave vulnerabilità della libreria Java Apache Log4j 2, utilizzata per la registrazione degli eventi (**logging**).

Gli identificatori sono assegnati dalle **CVE Numbering Authorities** (**CNA**), organizzazioni autorizzate che comprendono produttori di software, enti di coordinamento e centri di ricerca sulla sicurezza. Ogni voce pubblicata descrive sinteticamente la vulnerabilità e riporta le informazioni disponibili sui prodotti e sulle versioni interessate.

Il **CVSS** (**Common Vulnerability Scoring System**) esprime la **gravità** di una vulnerabilità con un punteggio da 0 a 10. Un punteggio più alto può riflettere un impatto potenziale maggiore o una maggiore facilità di sfruttamento. Il punteggio aiuta gli amministratori a stabilire la priorità degli interventi, ma da solo non misura il **rischio** per uno specifico sistema.

Avvisi di sicurezza, bollettini tecnici, strumenti di scansione e aggiornamenti dei produttori usano lo stesso identificatore CVE. Sviluppatori, amministratori e analisti possono così riferirsi senza ambiguità alla stessa vulnerabilità quando la segnalano o la correggono.
### Malware
Il termine **malware**, contrazione di **malicious software**, indica un software progettato per produrre effetti dannosi o indesiderati che possono compromettere la sicurezza di un sistema informatico.

Una volta installato, un malware può cancellare o danneggiare i file dell’utente oppure installare componenti **spyware** che raccolgono di nascosto informazioni private. Le informazioni raccolte possono includere password, numeri di carte di credito, dati identificativi personali, l’elenco dei siti web visitati, i dati caricati in rete e le sequenze di tasti premuti (**keystrokes**). Lo spyware può trasmettere le informazioni raccolte agli attaccanti tramite Internet. Un host compromesso può anche entrare a far parte di una **botnet**, una rete che può comprendere migliaia di dispositivi infetti controllati a distanza per distribuire posta indesiderata (**spam**) o sferrare attacchi distribuiti di negazione del servizio (**Distributed Denial of Service**, **DDoS**) contro bersagli specifici.

Alcuni tipi di malware sono capaci di **autoreplicazione**. Dopo aver infettato un host, il malware può raggiungere altri sistemi attraverso la rete. Ciascun nuovo host infetto può a sua volta propagare l’infezione. Se il processo si ripete, la diffusione può essere **esponenziale** e coinvolgere molti dispositivi in tempi brevissimi.

I **virus**, i **worm** e i **cavalli di Troia** sono tre forme comuni di malware. Per distinguerle si considerano le modalità di ingresso e di diffusione, oltre alla funzione malevola nascosta nel caso dei cavalli di Troia.
#### Virus
Un **virus** è un programma malevolo **autoreplicante** che si lega a un file o a un codice ospite. Nel caso descritto a lezione, l’infezione ha origine da un oggetto ricevuto dall’esterno, come un programma eseguibile o un documento allegato. Il codice infetto può essere eseguito in seguito a un’**azione dell’utente**, come l’avvio del programma o l’apertura dell’allegato. Il virus crea quindi copie di sé con cui può infettare altri file locali. Può anche propagarsi ad altri sistemi, per esempio inviando copie di sé ai contatti dell’utente. Per infettare un nuovo host, il codice del virus deve essere eseguito anche su quel sistema.

Le due attività tipiche di un virus sono la **diffusione** e l’**attivazione**. La struttura del virus e le fasi del suo ciclo di vita spiegano come si svolgono queste attività.

Un virus presenta in genere tre **componenti**.

1. **Meccanismo di infezione**: è la parte di codice che replica il virus e ne inserisce copie in altri programmi o in aree di memoria.
2. **Condizione di attivazione** (**trigger**): è il criterio o l’evento che determina quando il virus avvia la propria azione principale.
3. **Carico utile** (**payload**): è il codice che esegue la funzione per cui il virus è stato progettato. I suoi effetti possono essere innocui o distruttivi.

Il **ciclo di vita** di un virus può essere descritto in quattro fasi.

1. **Fase dormiente**: il virus è già presente nel sistema, ma resta inattivo in attesa di un evento. Questa fase è facoltativa e può consentire al virus di passare inosservato per un certo periodo.
2. **Fase di propagazione**: corrisponde alla **diffusione**. Il meccanismo di infezione inserisce copie del virus in altri programmi o in aree del disco. L’infezione si estende così nel sistema e può raggiungere altri host.
3. **Fase di attivazione**: al verificarsi della condizione prevista dal **trigger**, il virus avvia il **payload**. L’evento può essere il raggiungimento di una certa data o di un determinato numero di copie del virus, oppure un’azione dell’utente.
4. **Fase di esecuzione**: il **payload** svolge la propria funzione sul sistema ospite. Gli effetti possono variare da comportamenti innocui a gravi danni ai file, al sistema operativo o alla riservatezza dei dati.

A lezione si adottano due criteri per classificare i virus.

1. **Per bersaglio** (il componente del sistema che il virus infetta).
	- **Virus del settore di avvio** (**boot sector viruses**): infettano il settore di avvio o il **Master Boot Record** (**MBR**) di un disco o di un supporto rimovibile. Se il computer si avvia dal settore infetto, il codice del virus viene caricato in memoria ed eseguito prima che il sistema operativo assuma il pieno controllo della macchina.
	- **Virus di file** (o virus parassiti): infettano i file eseguibili, compresi quelli dei programmi applicativi. Si legano al codice ospite e possono modificarne il punto di ingresso. Quando l’utente avvia l’applicazione infetta, viene eseguito anche il codice del virus, che può replicarsi in altri file eseguibili accessibili.
	- **Virus macro**: infettano documenti che contengono macro o script, come documenti di testo, fogli di calcolo e presentazioni. Rispetto ai virus di file tradizionali, dipendono soprattutto dall’applicazione che interpreta il documento e meno dal sistema operativo o dall’architettura hardware. Se le macro sono abilitate e il documento ne prevede l’esecuzione all’apertura, il virus può attivarsi automaticamente. Questi virus si diffondono anche attraverso i file condivisi e gli allegati di posta elettronica.
	- **Virus multipartiti**: combinano più modalità di infezione e possono colpire sia i file eseguibili sia il settore di avvio. Questa capacità facilita la propagazione e complica la bonifica. Se il virus rimane in uno dei due bersagli, può reinfettare l’altro.
2. **Per tecnica di occultamento**.
	- **Virus cifrati** (**encrypted viruses**): il corpo del virus è cifrato con una chiave che può cambiare a ogni copia. Nel file infetto è presente anche una breve routine di decifratura in chiaro, che ricostruisce il codice in memoria al momento dell’esecuzione. Una firma fissa del corpo cifrato può non riconoscere tutte le copie. Se la routine di decifratura resta invariata, può costituire un elemento identificativo.
	- **Virus stealth**: nascondono al sistema operativo e ai programmi di rilevamento le modifiche apportate ai file o ai settori infetti. Possono alterare le informazioni restituite dalle chiamate di sistema per la lettura dei file o del disco. Un utente o un antivirus che ispezioni un file infetto può quindi riceverne una copia apparentemente integra o non rilevarne l’aumento di dimensioni.
	- **Virus polimorfici**: mantengono la stessa funzione, ma la sequenza di byte può variare da una copia all’altra. Nei virus cifrati di questo tipo, un motore di mutazione modifica anche la routine di decifratura, oltre alla chiave. Una singola firma statica può quindi non riconoscere tutte le varianti.
	- **Virus metamorfici**: riscrivono il proprio codice a ogni replicazione, anche senza ricorrere alla cifratura. Le copie possono differire nella struttura e nelle istruzioni, per esempio per l’uso di istruzioni equivalenti, il diverso ordine dei blocchi, la scelta dei registri o la presenza di istruzioni prive di effetto. Queste trasformazioni possono preservare la funzione del virus. In alcune varianti può cambiare anche il comportamento. La variabilità del codice rende più complessi l’analisi statica e il rilevamento tramite firme.
#### Worm
Un **worm** è un malware **autoreplicante**. Quando un worm si diffonde attraverso i servizi di rete, l’host può riceverne il codice senza che l’utente lo richieda. Nel caso descritto a lezione, il worm può svolgere due operazioni.

1. **Autoreplicarsi** e propagarsi autonomamente ad altri host e utenti.
2. **Eseguirsi automaticamente** sul nuovo host.

I worm sono quindi **autosufficienti**. Possono eseguirsi e propagarsi su nuove macchine senza legarsi a un file ospite e senza richiedere l’intervento dell’utente.

Durante la propagazione, un worm cerca altri host vulnerabili. Si distinguono quattro **strategie di ricerca dei bersagli**.

1. **Ricerca casuale**: il worm esamina indirizzi IP scelti a caso nello spazio di indirizzamento di Internet. La strategia è semplice ma poco efficiente, perché molti indirizzi non corrispondono a host attivi o vulnerabili. Il traffico generato può congestionare la rete e rendere più evidente l’infezione.
2. **Ricerca basata su un elenco** (**hit list**): l’attaccante prepara l’elenco degli host vulnerabili prima di diffondere il worm. Quando un host viene infettato, la parte restante dell’elenco viene suddivisa tra la copia originaria e la nuova copia. La fase iniziale di propagazione può così durare meno.
3. **Ricerca topologica**: il worm usa le informazioni presenti sull’host infetto, come rubriche e tabelle degli host, per individuare altri sistemi senza esaminare indirizzi casuali. I sistemi individuati potrebbero non essere più attivi o raggiungibili.
4. **Ricerca nella sottorete locale**: il worm cerca altri host nella sottorete del sistema infetto. Per esempio, all’interno di una rete protetta da un firewall perimetrale, altri dispositivi della stessa sottorete possono essere direttamente raggiungibili e avere configurazioni simili.

I worm possono trasferirsi tra host attraverso la posta elettronica, la condivisione di file e i servizi di esecuzione remota o di accesso remoto (**remote login**). Alcuni worm combinano **exploit zero-day** e **codice polimorfico**. Gli exploit possono favorire la diffusione, mentre il polimorfismo può complicare il rilevamento.
#### Cavallo di Troia (Trojan)
Un **cavallo di Troia** (**Trojan horse** o **trojan**) è un programma apparentemente utile o legittimo che nasconde una funzione malevola. Può anche essere un componente nascosto di un programma che l’utente sceglie di installare o eseguire. La sua caratteristica distintiva è l’inganno, mentre virus e worm si caratterizzano per l’autoreplicazione. I cavalli di Troia possono essere distribuiti tramite programmi eseguibili scaricati dalla rete o pagine web che contengono componenti eseguibili lato client. Durante la navigazione, questi componenti possono essere eseguiti nel browser o sul sistema dell’utente.

Durante l’esecuzione, il cavallo di Troia compie di nascosto operazioni inattese e in genere dannose, mentre l’eventuale programma ospite può sembrare perfettamente funzionante.

I trojan vengono impiegati soprattutto per tre scopi.

1. Mascherare la preparazione o l’esecuzione di altri attacchi di rete, come gli attacchi DDoS.
2. Raccogliere e sottrarre ulteriori informazioni riservate presenti sul sistema compromesso.
3. Creare un accesso nascosto e persistente (**backdoor**) che consenta all’attaccante di rientrare nell’host in un secondo momento.
#### Ransomware
Il **ransomware** è un malware usato a scopo di estorsione. Nella variante descritta a lezione, il ransomware cifra i file della vittima e li rende inaccessibili. L’attaccante chiede un riscatto in cambio della chiave di decifratura necessaria per recuperarli. L’attacco compromette la **disponibilità** dei dati e può bloccare le attività di singoli utenti, aziende o infrastrutture critiche.

Nella **doppia estorsione**, l’attaccante sottrae una copia dei dati riservati e la trasferisce sui propri server prima di cifrare i file locali. Minaccia poi di pubblicare o divulgare i dati se la vittima non paga il riscatto.

Se la cifratura impedisce di recuperare direttamente i file senza la chiave di decifratura, la principale difesa contro la perdita definitiva dei dati consiste nel disporre di **backup regolari conservati offline**.
#### Botnet
Una **botnet** è una rete di host compromessi, detti **bot** o **zombie**, che un attaccante controlla a distanza per eseguire operazioni coordinate. Può comprendere migliaia di dispositivi, tra cui personal computer, server e dispositivi **IoT** connessi a Internet, come stampanti, telecamere IP, gateway residenziali e baby monitor. Spesso il proprietario dell’host infetto non si accorge della compromissione, perché il software di controllo opera in background senza alterare in modo evidente le normali attività del dispositivo.

I termini **worm** e **bot** descrivono proprietà che possono coesistere. Il worm si propaga autonomamente secondo istruzioni predefinite e può attivarsi da solo sul nuovo host. Il bot è concepito per essere **comandato da remoto**.
##### Controllo di una botnet
Per coordinare i dispositivi infetti e impartire istruzioni ai singoli zombie, gli attaccanti usano un’infrastruttura di **comando e controllo** (**Command and Control**, **C&C**).

Le comunicazioni di comando e controllo possono avvenire attraverso **canali nascosti** che utilizzano protocolli comuni, come **HTTP**. Se le politiche di rete consentono il traffico web, le richieste e le risposte scambiate con il server C&C possono risultare difficili da distinguere dal traffico ordinario. La possibilità di intercettare queste comunicazioni dipende dal punto di osservazione e dai controlli presenti sulla rete.

L’infrastruttura di comando e controllo può ordinare ai bot di **scaricare ed eseguire nuovo codice**. Gli aggiornamenti remoti possono modificare il comportamento degli host compromessi, aggiungere moduli offensivi o correggere errori del malware installato. Una stessa botnet può quindi fungere da **piattaforma di attacco generica**, utilizzabile per scopi diversi, come l’invio di spam e gli attacchi DDoS.
#### Backdoor
Una **backdoor** è un accesso nascosto a un sistema che permette di aggirare le normali procedure di autenticazione e di controllo degli accessi. Può essere introdotta durante lo sfruttamento di una vulnerabilità oppure installata di nascosto da un cavallo di Troia o da un altro malware. Se rimane attiva, può consentire all’intruso di accedere nuovamente al sistema anche dopo la correzione della vulnerabilità iniziale.

Una possibile realizzazione di una backdoor è un **servizio di rete in ascolto su una porta non standard**, diversa dalla porta normalmente associata al protocollo usato. Il servizio può consentire una nuova sessione di controllo remoto. Una porta diversa da quelle usate dalle applicazioni legittime può evitare conflitti e sfuggire a controlli superficiali, ma la scelta della porta, da sola, non rende invisibile il servizio.
#### Rootkit
Un **rootkit** è un insieme di programmi e strumenti progettati per mantenere un accesso nascosto e duraturo a un sistema compromesso, spesso con **privilegi di amministratore**. Nei sistemi Unix e Linux l’account del superutente è `root`. La caratteristica distintiva del rootkit è l’occultamento della propria presenza e delle attività malevole. A questo scopo può alterare funzioni del sistema operativo o strumenti di amministrazione, nascondendo **file**, **processi** in esecuzione e **connessioni di rete** agli utenti, agli amministratori e ai programmi antivirus.

I rootkit si possono classificare in base alla persistenza e all’ambiente in cui operano. Le categorie possono sovrapporsi.

- **Persistenti**: conservano il codice su un supporto non volatile, come il disco fisso, da cui possono caricarsi automaticamente all’avvio. Possono così mantenere il controllo del sistema anche dopo un riavvio.
- **Residenti solo in memoria**: rimangono nella RAM e **non sopravvivono al riavvio** del sistema.
- **In modalità utente** (**user mode**): operano nello spazio utente con i permessi dei processi in cui vengono eseguiti. Possono modificare o sostituire librerie condivise e programmi di utilità, come gli strumenti che elencano i file o i processi attivi, affinché omettano dai risultati gli elementi riconducibili all’attaccante.
- **In modalità kernel** (**kernel mode**): operano nel nucleo del sistema operativo con i privilegi del kernel. Possono **intercettare le chiamate di sistema** (**system calls**) e alterare le informazioni restituite alle applicazioni o agli strumenti di sicurezza. Per questo motivo possono essere difficili da individuare e da rimuovere.
- **Esterni**: risiedono al di fuori del sistema operativo, per esempio nel **firmware** di una periferica o nel **BIOS** della scheda madre. In questi casi il codice è memorizzato in un componente hardware programmabile e può essere indipendente dal disco principale.
### Denial of Service
La **negazione del servizio** (**Denial of Service**, **DoS**) è un attacco attivo che mira a rendere indisponibile agli utenti legittimi una rete, un host o un altro componente dell’infrastruttura. Colpisce in primo luogo la **disponibilità** e può interrompere un servizio anche senza sottrarre o alterare dati. Tra i possibili bersagli figurano i server web, i server di posta elettronica, i server DNS e intere reti istituzionali.

La lezione distingue due meccanismi di negazione del servizio. Il primo consiste nel provocare il blocco del sistema (**crash**). Per ripristinare il funzionamento del sistema e l’erogazione dei servizi può essere necessario l’intervento manuale dell’amministratore. Il secondo consiste nel **saturare le risorse** della macchina o del collegamento di rete, al punto che le richieste legittime vengono rifiutate o scartate.

Gli attacchi DoS possono assumere diverse forme.

- **SYN flooding**: sfrutta il modo in cui il server gestisce l’**handshake** a tre vie di TCP. Al server arrivano numerosi segmenti SYN, spesso con indirizzi IP sorgente falsificati, a cui non segue il riscontro finale necessario per completare l’handshake. Se il server riserva risorse per ogni connessione **semiaperta**, la memoria disponibile per queste connessioni può esaurirsi o la coda delle richieste pendenti può riempirsi. Il server può quindi non riuscire ad accettare nuove connessioni legittime.
- **ICMP flooding**: un host, per esempio un server, riceve un volume di messaggi ICMP tale da saturare la banda del collegamento o la capacità di elaborazione disponibile. Si tratta spesso di richieste di eco (**Echo Request**), come quelle inviate dal comando `ping`.
- **Mail bombing**: consiste nell’invio massiccio e continuativo di messaggi di posta elettronica a una singola casella o a un server di posta. I messaggi possono essere molto numerosi o di grandi dimensioni.
#### DDoS
La saturazione della banda (**bandwidth flooding**) mette in evidenza i limiti di un attacco DoS condotto da una sola macchina. Se il collegamento di accesso del server ha una capacità di $R$ bit al secondo e il traffico preesistente è trascurabile, per saturarlo occorre un flusso di circa $R$ bps. Quando $R$ è elevato, una sola sorgente può non disporre di banda sufficiente. Inoltre, se tutto il traffico malevolo proviene da un unico indirizzo IP, un router a monte può riconoscere l’anomalia e bloccare i pacchetti con quell’indirizzo sorgente prima che raggiungano il server.

Un **attacco distribuito di negazione del servizio** (**Distributed Denial of Service**, **DDoS**) coinvolge più sorgenti e può superare entrambi i limiti. Nello scenario descritto a lezione, l’attaccante ottiene un accesso non autorizzato a numerosi host distribuiti in rete, spesso organizzati in una botnet che può comprendere migliaia di dispositivi. Su ciascun host compromesso viene installato un programma **slave**. Un programma **master** coordina gli **slave**, che inviano contemporaneamente traffico verso lo stesso host bersaglio. La velocità complessiva dei flussi in arrivo può raggiungere o superare la capacità $R$ del collegamento della vittima. La distribuzione geografica delle sorgenti e l’elevato numero di indirizzi IP possono complicare sia il rilevamento sia il filtraggio dell’attacco.

Negli attacchi DDoS basati sul **flooding** si distinguono l’invio diretto del traffico e la riflessione. Alla riflessione può accompagnarsi un’amplificazione del traffico diretto alla vittima.

- **Attacco DDoS diretto**: i flussi di traffico provenienti dagli host compromessi convergono direttamente sulla vittima. Nel modello gerarchico illustrato a lezione, l’attaccante controlla alcuni nodi intermedi, gli **zombie master** (**master zombies**), che a loro volta impartiscono comandi agli **zombie slave** (**slave zombies**). Gli zombie slave inviano i pacchetti alla vittima.
- **Attacco a riflessione** (**reflection**): gli **zombie slave** inviano richieste a numerosi server legittimi e non compromessi, detti **riflettori** (**reflectors**). L’indirizzo IP sorgente delle richieste è falsificato mediante **IP spoofing** e coincide con l’indirizzo della vittima. I riflettori elaborano le richieste secondo il normale funzionamento del protocollo e inviano le risposte all’indirizzo indicato. La vittima riceve così un grande volume di risposte da molte sorgenti legittime.
- **Attacco ad amplificazione** (**amplification**): nello scenario di riflessione, il protocollo e il tipo di richiesta possono indurre il riflettore a generare una risposta molto più grande della richiesta stessa. Il volume di traffico diretto alla vittima aumenta di conseguenza.

Per contrastare un DDoS ad alto volume di traffico, un solo dispositivo presso la vittima può essere insufficiente. La difesa si articola in **tre fasi** complementari.

1. **Prevenzione**: prima dell’attacco si cerca di ridurne la probabilità di successo e il possibile impatto. Le **politiche di gestione delle risorse** fissano limiti per ciascuna richiesta o connessione. Per le connessioni TCP si possono usare i **SYN cookie**. La prevenzione comprende anche il filtraggio dei pacchetti con indirizzi sorgente falsificati. Si può inoltre predisporre una **capacità di riserva**, dimensionando la banda di rete e la potenza di calcolo dei server per assorbire picchi anomali di traffico senza degradare il servizio.
2. **Rilevamento e risposta**: durante l’attacco, il **rilevamento** deve distinguere tempestivamente il traffico malevolo da un picco di richieste legittime. La **risposta** dipende dal punto in cui si verifica la saturazione. Se un attacco volumetrico ha già saturato il collegamento di accesso a Internet, il filtraggio sul server o sul firewall della vittima non libera la banda occupata dai pacchetti che hanno già attraversato il collegamento. Occorre quindi intervenire **a monte**, per esempio con l’aiuto del fornitore di servizi Internet (**ISP**). Le reti di distribuzione dei contenuti (**CDN**) possono ripartire il traffico tra numerosi nodi geograficamente distribuiti. Un’altra possibilità è deviare temporaneamente il traffico in ingresso verso centri di pulizia ad alta capacità (**scrubbing centers**), che analizzano il flusso, scartano i pacchetti identificati come malevoli e inoltrano alla vittima il traffico ritenuto legittimo.
3. **Tracciamento della sorgente**: durante e dopo l’attacco, l’analisi dei flussi e dei percorsi di rete può aiutare a risalire agli host che generano il traffico malevolo e, se possibile, ai nodi di comando e controllo della botnet o ai responsabili. Il tracciamento può favorire il blocco del traffico vicino all’origine, le indagini, la bonifica degli host compromessi e la prevenzione di attacchi futuri. Raramente, però, fornisce risultati in tempo per fermare l’attacco in corso.
## Contromisure agli attacchi
In generale, nessun metodo elimina tutti i rischi. La progettazione sicura si basa su alcuni principi condivisi.

- **Economia dei meccanismi**: i meccanismi di sicurezza devono essere semplici, compatti ed essenziali, così da facilitarne la verifica.
- **Fail-safe defaults**: l’accesso a una risorsa è **negato per impostazione predefinita**. Viene concesso solo in presenza di un’autorizzazione esplicita, dopo aver verificato le condizioni previste. La semplice assenza di un divieto non basta.
- **Mediazione completa**: il meccanismo di controllo deve verificare ogni accesso a qualsiasi risorsa o oggetto del sistema.
- **Progetto aperto**: la sicurezza di un sistema o di un meccanismo non deve dipendere dalla segretezza del progetto, degli algoritmi o dell’implementazione.
- **Separazione dei privilegi**: l’accesso a risorse critiche o l’esecuzione di operazioni sensibili richiedono **più condizioni indipendenti**. Una sola chiave o un solo controllo non bastano. Un esempio è l’autenticazione a due fattori.
- **Privilegio minimo**: ogni utente, processo o programma deve disporre soltanto dei privilegi necessari al proprio compito e solo per il tempo indispensabile a svolgerlo.
- **Accettabilità psicologica**: i meccanismi di sicurezza devono essere semplici, intuitivi e compatibili con le abitudini operative degli utenti, senza ostacolarne inutilmente il lavoro.
- **Minima sorpresa**: un sistema e le sue interfacce di sicurezza devono presentare un comportamento chiaro, coerente e prevedibile rispetto alle aspettative dell’utente.
- **Isolamento**: le risorse critiche e i processi sensibili vanno separati dai componenti più esposti, in modo che la compromissione di un elemento non si propaghi automaticamente al resto dell’infrastruttura.
- **Incapsulamento**: è una forma di isolamento che consente l’accesso a una risorsa o a un insieme di dati soltanto attraverso **interfacce prestabilite** e controllate.
- **Modularità**: i sistemi e le architetture di sicurezza vanno organizzati in componenti indipendenti, ben delimitati e facilmente **sostituibili**.
- **Difesa a strati**: la protezione del sistema combina **più linee di difesa** sovrapposte e indipendenti. Se una linea di difesa viene superata, le altre possono ancora proteggere il sistema.
# Crittografia
[da finire]
# Firewall
[da finire]
