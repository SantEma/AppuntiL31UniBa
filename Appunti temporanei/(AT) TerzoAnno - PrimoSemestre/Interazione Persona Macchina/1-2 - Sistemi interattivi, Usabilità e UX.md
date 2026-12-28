# Sistemi interattivi

L'uomo si è sempre dotato di strumenti che permettessero di svolgere compiti che, senza questi, non riuscirebbe a portare a termine.

L'informatica ha permesso di dotare dei sistemi non solo di autonomia, ma anche di **intelligenza**, attraverso una componente software che, negli anni, è divenuta sempre più evoluta e pervasiva.
Essa permette a questi sistemi di eseguire procedure complesse e prendere decisioni in modo autonomo, sulla base delle diverse condizioni che si verificano durante il loro funzionamento.

L'utilizzo di questi sistemi non richiede più l'acquisizione di abilità manuali specifiche, ma avviene attraverso la mediazione di **interfacce d'uso** appositamente progettate, che permettono un'interazione anche molto stretta con il loro utilizzatore.

> [!info] Citazioni fondamentali sul ruolo della progettazione
> - **Donald A. Norman** (*"Designing the Future"*, Scientific American, 1995): *"…alle persone è richiesto di adattarsi alla tecnologia. È ora di cambiare questo, cioè di far sì che la tecnologia si adatti alle persone."*
> - **Jef Raskin** (*"The Humane Interface"*, ACM Press, 2000): *"Creare un'interfaccia è come costruire una casa. Se non metti bene le fondamenta nessuna decorazione potrà correggerne la struttura."*

## Sistema interattivo
> [!info] Definizione di sistema interattivo
> Per **sistema interattivo** intendiamo, in modo del tutto generale, qualsiasi *"combinazione di componenti hardware e software che ricevono input da un utente umano, e gli forniscono un output, allo scopo di supportare l'effettuazione di un compito"*.
> Si tratta di una definizione molto ampia: esclude solamente quei sistemi che interagiscono esclusivamente con altri sistemi, senza alcun intervento umano.

Questa definizione, insieme alle successive che vedremo, proviene dallo **standard ISO** (nello specifico l'**ISO DIS 9241**, *Ergonomics requirements for office work with VDTs - Part 11: Guidance on usability*).

> [!info] Definizione di ISO
> L'ISO è un set di norme tecniche da seguire, raccolte in dei documenti molto ampi e sempre in evoluzione.

## Interfaccia d'uso
> [!info] Definizione di interfaccia d'uso
> Per **interfaccia d'uso** (o interfaccia utente, *user interface*) intendiamo l'insieme di *"tutti i componenti di un sistema interattivo (software o hardware) che forniscono all'utente informazioni e comandi per permettergli di effettuare specifici compiti attraverso il sistema."*
> ![[Pasted image 20261004152707.png]]

Un'interfaccia d'uso quindi è il mezzo di comunicazione tra l'utente e il computer, su cui ricercatori e progettisti si focalizzano dagli anni '70, periodo dell'esplosione tecnologica:
- **Moran (1981)** definisce questo termine come *"gli aspetti del sistema con cui gli utenti sono in contatto"* (ad esempio, **la maniglia è l'interfaccia della porta**).
- **Joann T. Hackos e Janice C. Redish** definiscono l'interfaccia come un **ponte** tra il mondo del prodotto/sistema e il mondo dell'utente: è il mezzo attraverso cui gli utenti interagiscono col prodotto per raggiungere i propri obiettivi e attraverso cui il sistema si rivela agli utenti e si comporta in relazione ai loro bisogni.

> [!info] L'interfaccia come luogo di incontro
> L'interfaccia non è un semplice strato grafico, ma il luogo di incontro attivo in cui gli scopi dell'utente e la logica del calcolatore si incontrano:
> - **Mondo Utente (Human):** obiettivi, modelli mentali ed emozioni.
> - **Mondo Computer:** dati, algoritmi e vincoli architetturali.
> - **Interfaccia (Intersezione attiva):** traduzione continua dei comandi in risultati.

## Compito
> [!info] Definizione formale di compito
> Con il termine **compito** (in inglese, *task*), si intende qualsiasi *"insieme di attività richieste per raggiungere un risultato"* (es. ritrovare la lista degli esami di un paziente). In fase di analisi occorre definire tutti i compiti che l'utente deve portare a termine con l'utilizzo del sistema per raggiungere un obiettivo.

### Dialogo utente-sistema
L'ISO 9241 preferisce usare il termine **dialogo**, al posto del più generico – ma equivalente – termine interazione, definendolo come *"l'interazione fra un utente e un sistema interattivo, intesa come una sequenza di azioni compiute dall'utente (input) e di risposte del sistema (output), allo scopo di raggiungere un certo obiettivo"*.

> [!example] Esempio di interazione utente-sistema
> ![[Pasted image 20261004153218.png]]

Il dialogo fra un utente e un sistema interattivo può essere realizzato attraverso svariati dispositivi d'interazione:

> [!example] Esempi di interazione tra utente e sistema
> ![[Pasted image 20261004153619.png]]
> Da un lato, il sistema può utilizzare una varietà di dispositivi di output, i cui messaggi sono raccolti dai sensi dell'utente (vista, udito, tatto). Dall'altro, l'utente può governare il sistema utilizzando vari dispositivi di input: digitando i dati su tastiere o utilizzando dispositivi di manipolazione di vario tipo, la sua voce o, più raramente, lo sguardo o la postura del suo corpo.

## Le dimensioni di complessità
I sistemi interattivi oggi possono essere molto complessi, con diversi aspetti di complessità specifica. Generalmente possiamo scomporre le dimensioni della complessità in 3 grandi tipi:
- **Complessità interna o strutturale**: il sistema è composto da molti componenti che interagiscono fra loro in modo complicato;
- **Complessità esterna o funzionale**: il sistema è destinato a supportare numerose attività;
- **Complessità d'uso**: il sistema risulta più o meno facile da usare.

Questi 3 tipi di complessità sono largamente indipendenti tra loro.

> [!example] Esempio dei vari tipi di complessità
> ![[Pasted image 20261004154637.png]]
> ![[Pasted image 20261004154708.png]]
> Per esempio, un **coltello da lancio** è molto semplice, sia dal punto di vista interno che da quello funzionale: è composto soltanto da una lama e da un manico, e serve a un solo scopo, quello di colpire un bersaglio lontano (ma presenta un'alta complessità d'uso).
> Una **sega elettrica da boscaiolo** è più complessa dal punto di vista interno, perché costituita da numerosi componenti fra loro interagenti: un motore, un meccanismo di trasmissione del movimento, due lame mobili, un interruttore. Mantiene tuttavia una relativa semplicità funzionale: il suo scopo è pur sempre quello di tagliare, anche se, data la complessità interna, deve permettere di compiere alcune semplici funzioni collaterali, quali per esempio l'avvio e l'arresto del motore.
> Infine, uno **smartphone (iPhone)**, col suo ricco corredo di funzionalità realizzate attraverso tecnologie sofisticate, è molto complesso sia funzionalmente sia strutturalmente, ma presenta una bassa complessità d'uso.
> Queste due dimensioni della complessità dei sistemi non sono necessariamente fra loro correlate: esistono sistemi internamente semplici ma funzionalmente complessi (per esempio, un **coltellino svizzero** multi-uso, con il suo corredo di lame e di arnesi estraibili), ed esistono sistemi internamente complessi ma funzionalmente semplici (per esempio, un **orologio da parete**: dentro è molto complicato, ma ha l'unico scopo di indicare l'ora).
> D'altro canto, la complessità interna genera spesso una certa complessità funzionale. Infatti, se un oggetto è internamente complesso, potrebbero verificarsi molti possibili malfunzionamenti di diverso tipo. Questi malfunzionamenti si renderanno, in ultima analisi, visibili all'utente, che dovrà intraprendere le opportune azioni correttive.

### Velocità del cambiamento
L'uso dei prodotti tecnologici richiede competenze che diventano rapidamente obsolete, costringendo gli utenti a modificare di continuo le proprie abitudini per imparare a usare le nuove generazioni di strumenti. Questa forte accelerazione è spesso subita in modo drammatico, specialmente dalle persone più anziane.

Questa evoluzione frenetica è alimentata da una serie complessa di cicli di feedback e fattori concomitanti:
- **Bisogni e nuove tecnologie:** i bisogni degli utenti fanno nascere nuovi prodotti che, a loro volta, inducono ulteriori bisogni. Allo stesso tempo, la tecnologia offre continuamente nuove possibilità che stimolano l'innovazione dei prodotti.
- **Evoluzione dell'hardware e obsolescenza programmata:** grazie alla Legge di Moore, la crescita esponenziale delle prestazioni dei processori e la diminuzione dei costi hanno portato a un'obsolescenza rapidissima degli apparecchi.
- **Competizione di mercato:** la forte concorrenza obbliga i produttori a rilasciare versioni sempre più sofisticate per superare i rivali e per alimentare il mercato di sostituzione, mantenendo così i propri ricavi.
- **L'ecosistema tecnologico:** i prodotti informatici vivono in un ecosistema in cui hardware, software e standard si condizionano a vicenda e sono costretti a una continua e rapida co-evoluzione per mantenere la compatibilità.
- **Evoluzione combinatoria:** la tecnologia crea se stessa, poiché le nuove tecnologie diventano i *"building block"* (blocchi di costruzione) per elaborare tecnologie e soluzioni ancora più complesse in un processo che si autoalimenta costantemente.

### Ruolo dell'interfaccia utente e Cultura della semplicità
> [!info] Ruolo di un'interfaccia utente rispetto alla complessità ("filtro semplificatore")
> ![[Pasted image 20261004172502.png]]
> L'interfaccia utente ha un ruolo molto importante nella **filtrazione della complessità**.
> Una buona interfaccia deve presentare all'utente un'immagine semplificata del prodotto e congruente con i compiti che deve svolgere.
> Una buona interfaccia non solo nasconde la complessità interna del sistema, ma ne riduce la complessità funzionale, mettendo a disposizione dell'utente funzioni di più alto livello, in grado di effettuare compiti complessi con un grado di automatismo maggiore. Ciò viene realizzato integrando numerose funzionalità semplici in funzionalità più potenti, con il risultato di semplificare il dialogo fra l'utente e il sistema.

Di fronte alla complessità crescente e alla pervasività della tecnologia nel mondo di oggi, chi non la sa o non la può usare rischia di venire "tagliato fuori" (**digital divide**). Per questo motivo si afferma la **cultura della semplicità**:
- La **facilità d'uso** diventa un prerequisito indispensabile;
- La disciplina della progettazione, tradizionalmente centrata sulla risoluzione dei problemi tecnologici, deve trasformarsi e considerare come punto di partenza e di arrivo le **necessità degli utenti**;
- Si passa così a un nuovo paradigma dell'ingegneria: da una progettazione **system-based** a una progettazione **user-based**.

#### Human-Computer Interaction (HCI)
Questo nuovo ruolo dell'interfaccia, che da strumento di controllo diviene strumento di semplificazione, assume importanza rilevante con la diffusione dei prodotti tecnologici sui mercati di massa, e in particolare dei personal computer, a partire dalla metà degli anni '80 del secolo scorso.

Proprio in quegli anni nasce allora una disciplina nuova, denominata **Human-Computer Interaction** (indicata con la sigla **HCI**), il cui nome evidenzia che l'interesse va oltre il solo progetto dell'interfaccia e riguarda tutti gli aspetti relativi all'interazione tra utente e calcolatore.

> [!info] Definizione di HCI (ACM SIGCHI, 1992)
> L'HCI è una disciplina che si occupa della progettazione, valutazione e realizzazione di sistemi interattivi basati su computer destinati all'uso umano e dello studio dei principali fenomeni che li circondano.

> [!info] Interdisciplinarietà della HCI
> L'HCI è una definizione molto ampia che si colloca tra molte discipline; infatti il documento ACM SIGCHI (1992) recita:
>
> *"L'HCI nel suo complesso è un'area interdisciplinare. Sta emergendo come una specializzazione all'interno di parecchie discipline, con enfasi differenti: la scienza dei computer (la progettazione delle applicazioni e l'ingegnerizzazione delle interfacce umane), la psicologia (l'applicazione delle teorie dei processi cognitivi e l'analisi empirica dei comportamenti degli utenti), la sociologia e l'antropologia (le interazioni fra la tecnologia, il lavoro e l'organizzazione), e l'industrial design (i prodotti interattivi)."*

> [!info] Origine della HCI e argomenti principali
> Questa disciplina ha le sue origini in due aree disciplinari molto diverse:
> - **Computer Science (Informatica):** ispirata alle idee dei pionieri che già dagli anni '60 avevano iniziato a studiare nuove e più strette modalità di interazione fra uomo e calcolatore.
> - **Ergonomia** (dal greco *ergon* = lavoro, *nomos* = legge): la scienza sviluppata soprattutto a partire dal secondo dopoguerra per studiare la compatibilità (*fit*) tra le caratteristiche fisiche dell'uomo e della macchina, analizzando la posizione ottimale dell'ambiente e delle apparecchiature di lavoro in funzione dei compiti da svolgere.
>
> Oggi, i temi principali considerati dalla disciplina della HCI sono i seguenti:
> - Metodologie e processi per la progettazione delle interfacce fra persona e macchina;
> - Metodi e tecniche per l'implementazione e realizzazione delle interfacce (per esempio, algoritmi, strumenti e librerie software);
> - Tecniche per valutare e confrontare le interfacce;
> - Progettazione e sviluppo di nuove interfacce e di nuove tecniche di interazione;
> - Sviluppo di modelli descrittivi e previsionali, e di teorie dell'interazione.

---
# Usabilità e User Experience (Modulo 2)

## Accettabilità di un sistema software
Secondo **Jakob Nielsen**, l'accettabilità di un sistema software dipende da più attributi: compatibilità, affidabilità, utilità, utilizzabilità (usabilità) e altri ancora.
L'**usabilità** si articola a sua volta in cinque componenti fondamentali:
- **Facilità di apprendimento** (*Learnability*);
- **Efficienza d'uso** (*Efficiency*);
- **Facilità di memorizzazione** (*Memorability*);
- **Numero ridotto di errori** (*Errors*);
- **Soddisfazione nell'uso** (*Satisfaction*).

### ISO su usabilità
Esistono diversi standard ISO sull'usabilità:
- **ISO 9126**: qualità del prodotto software (*Software Product Qualities*).
- **ISO 9241-11**: definizioni e concetti di usabilità (sostituisce la versione del 1988).
- **ISO 9241-210**: processi di progettazione centrata sull'uomo per sistemi interattivi (*Human-centred design processes for interactive systems*).
- **ISO 9241-220**: processi per abilitare, eseguire e valutare la progettazione centrata sull'uomo nelle organizzazioni (sostituisce ISO TR 18529).
- **ISO/IEC 25066**: formato comune di settore per i rapporti di valutazione dell'usabilità (*Common Industry Format for Usability — Evaluation Reports*).
- **ISO/IEC 25022**: misura della qualità in uso (include le misure di efficacia, efficienza e soddisfazione), in sostituzione di ISO TR 9126-4.
- **ISO/IEC 25023**: misura della qualità del sistema e del prodotto software (include le misure degli attributi di usabilità), in sostituzione di ISO/IEC TR 9126-2 e 9126-3.

Quello con la definizione più interessante per noi è l'**ISO 9241-11**:
> [!info] Definizione di usabilità secondo ISO 9241-11
> *"L'usabilità è la misura in cui un prodotto può essere usato da specifici utenti per raggiungere specifici obiettivi con efficacia, efficienza e soddisfazione in uno specifico contesto d'uso."*
> - **Efficacia:** l'accuratezza e la completezza con cui gli utenti raggiungono determinati obiettivi.
> - **Efficienza:** le risorse spese in relazione all'accuratezza e alla completezza con cui gli utenti raggiungono gli obiettivi (ottenere tale risultato).
> - **Soddisfazione:** il comfort e l'accettabilità del sistema (libertà dal disagio e atteggiamento positivo verso l'uso del prodotto).

Ma esistono anche altri standard ISO attualmente importanti:

#### ISO 9126-1
Lo standard **ISO 9126-1** (*Information Technology – Software Product Quality*) sottolinea l'importanza di progettare per la qualità, intesa come capacità interna ed esterna del prodotto di supportare il raggiungimento degli obiettivi degli utenti e delle loro organizzazioni. L'usabilità è definita come *"la capacità del prodotto software di essere compreso, appreso, usato e di risultare attraente per l'utente, quando usato sotto condizioni specificate"*.
> [!example] Schema dell'ISO 9126
> ![[Pasted image 20261005142147.png]]

Oggi, questo standard (del 1991–2001) è stato sostituito dallo standard **ISO/IEC 25000**.

#### ISO 25000 (SQuaRE)
Sviluppato dal gruppo di lavoro ISO/SC7 WG6 (*"Software product and system quality"*), lo standard **SQuaRE** (*Systems and Software Quality Requirements and Evaluation*) è composto da 21 sotto-progetti che definiscono modelli di qualità del prodotto (software, dati, servizi, qualità in uso) e funge da **strumento di raccordo** tra le diverse visioni in gioco (committente, fornitore, progettista e utente finale) promuovendo un approccio sinergico tra tutte le parti.

##### ISO/IEC 25000
Pubblicato nel 2011, definisce le caratteristiche di qualità del software e del sistema.
Non entra nel merito di **"cosa" fa** il software (proprietà funzionali), ma di **"come" opera** (proprietà qualitative). Come detto precedentemente, sostituisce l'ISO/IEC 9126-1 e riprende alcune definizioni degli standard multi-parte ISO 9241-11 (*Guidance on usability*), 14 (*Menu dialogues*) e 110 (*Ergonomics of human-system interaction*).

Questo standard prevede 3 tipi di qualità:
- **Qualità interna**: verificabile con ispezioni o strumenti di analisi di proprietà statiche sul codice software;
- **Qualità esterna**: verificabile da tecnici con test dinamici esclusivamente in ambienti simulati;
- **Qualità in uso**: verificabile in ambienti reali (o anche simulati) **con la partecipazione di utenti finali**, per definire in modo affidabile e concreto le difficoltà che l'utente finale può incontrare durante l'interazione con il nuovo sistema/servizio.

> [!question] DOMANDA DELLA PROVA SCRITTA: Confronto tra definizioni di Usabilità (Nielsen, ISO 9126 e ISO 9241)
> Limitandoci alle definizioni standard, riportare la definizione dell'usabilità secondo **Nielsen** e definire analogie e differenze con **ISO 9126** e **ISO 9241**:
> - **Nielsen** articola l'usabilità in 5 componenti:
>   - Apprendibilità (*Learnability*)
>   - Memorabilità (*Memorability*)
>   - Efficienza (*Efficiency*)
>   - Basso livello di errori (*Errors*)
>   - Soddisfazione (*Satisfaction*)
> - **ISO 9126** la definisce come: *"Capacità del prodotto software di essere compreso, appreso, usato e attrattivo per l'utente, quando usato sotto condizioni specificate"*.
> - **ISO 9241-11** la definisce come: *"La misura in cui un prodotto può essere usato da specifici utenti per raggiungere specifici obiettivi con efficacia, efficienza e soddisfazione in uno specifico contesto d'uso"*.
>
> **Analogie:** Nel 9241 sono presenti l'efficienza, la soddisfazione e la capacità dell'utente di raggiungere gli obiettivi in maniera accurata e completa (**efficacia**). Le tre definizioni convergono quindi sugli stessi principi di base espressi da Nielsen, sovrapponendosi l'una sull'altra con piccole sfumature.
> **Differenze:** La definizione di Nielsen ha un taglio più metodologico/accademico legato alle proprietà dell'interfaccia, mentre gli standard ISO pongono l'accento sul contesto operativo: l'**ISO 9241-11** fa esplicito riferimento a *utenti specifici, obiettivi specifici e contesto d'uso specifico*, mentre l'**ISO 9126** mantiene una formulazione più generica legata alle qualità del prodotto software istanziate in *"condizioni specificate"*.

---
### Le tre dimensioni dell'usabilità (Concetto relativo)
L'usabilità si misura sempre rispetto a 3 variabili indipendenti:
- **Utenti specifici**;
- **Obiettivi specifici**;
- **Contesti d'uso specifici** (caratterizzati dagli utenti del prodotto, dai *task* che eseguono e dall'ambiente fisico, tecnico e organizzativo in cui il prodotto è usato).

Non esiste quindi un'usabilità "assoluta": è sempre relativa a chi usa il prodotto, per fare cosa e dove. Inoltre, occorre sempre chiedersi **quando** la valutiamo: la prima volta che l'utente usa il sistema, o dopo che lo ha utilizzato a lungo?

#### Comprendere gli utenti ("Non esiste la taglia unica")
Comprendere le persone nei contesti in cui vivono, lavorano e apprendono è fondamentale per aiutare i designer a progettare prodotti interattivi che offrano buone esperienze e rispondano ai bisogni reali.

> [!example] Esempio di comprensione degli utenti
> Uno strumento di pianificazione collaborativa per una **missione spaziale** avrà esigenze completamente diverse da uno strumento per clienti e agenti di vendita in un **negozio di arredamento**, pur essendo entrambi "strumenti collaborativi".

Ciò che funziona per un gruppo di utenti può essere del tutto inappropriato per un altro: i prodotti interattivi vanno progettati **diversamente per tipi diversi di utenti**:
![[Pasted image 20261006141356.png]]
- **Bambini vs Adulti:** per i *bambini*, quiz interattivi e personaggi dei fumetti aiutano a mantenere alta la motivazione nell'apprendimento e nel gioco; gli *adulti*, al contrario, apprezzano discussioni parlate su vari argomenti e trovano irritanti i personaggi dei fumetti.
- **Accessibilità e disabilità:** l'usabilità deve tenere conto degli utenti con **disabilità**, siano esse permanenti o temporanee.
- **Sfatare i miti sugli utenti anziani:** spesso si dà per scontato che le persone anziane necessitino sempre di interfacce a caratteri giganti a causa del calo della vista o della destrezza manuale. In realtà, gli studi scientifici dimostrano che molti settantenni e ottantenni sono perfettamente in grado di interagire con interfacce standard e smartphone (email, shopping online, giochi, social media). Quando mostrano resistenza alle nuove tecnologie, spesso non è per incapacità, ma perché non vogliono perdere tempo con distrazioni digitali inutili.
- **Differenze culturali nel design:** la consapevolezza culturale è essenziale per i prodotti globali. Un esempio classico è il **formato delle date** nei moduli online: negli USA si usa `MM/GG/AA` (`05/21/20`), mentre in Italia e in Europa si usa `GG/MM/AA` (`21/05/20`).

### L'evoluzione dell'utente: Learnability vs Memorability
Gli utenti evolvono nel tempo con l'esperienza. Per questo motivo i progettisti devono distinguere e bilanciare due proprietà fondamentali:
- **Learnability (Apprendibilità):** quanto è facile *imparare* a usare il sistema per la prima volta (fondamentale per gli **utenti novizi**).
- **Memorability (Memorizzabilità):** quanto è facile *ricordare* come si usa il sistema dopo un periodo di inattività (fondamentale per gli **utenti occasionali** e per i sistemi utilizzati di rado ma che richiedono sicurezza e rapidità d'azione, come i **sistemi di allarme**, dove in caso di emergenza non c'è tempo di consultare manuali).

> [!info] Bilanciare Learnability e Memorability
> - Ogni sistema dovrebbe essere facile da ricordare, in modo che l'**utente occasionale** (che resta novizio `[A]`) possa tornare a usarlo dopo qualche tempo senza bisogno di consultare il manuale.
> - Allo stesso tempo, ogni sistema dovrebbe permettere all'**utente continuativo** (che da novizio diventa esperto `[B]`) di imparare a utilizzarne le funzioni con la massima efficienza ed efficacia in tempi rapidi (es. tramite scorciatoie da tastiera o funzioni avanzate).

### I benefici del progettare per l'usabilità e l'Usabilità Web
Includere lo studio dei fattori umani nello sviluppo software e hardware porta benefici economici concreti sia a breve sia a lungo termine:
- **Benefici a breve termine (durante lo sviluppo):** definire i requisiti utente e testare prototipi fin dall'inizio abbatte i costi di correzione degli errori. Secondo la regola di **Pressman (1992)**, il costo di una modifica cresce esponenzialmente con l'avanzare del progetto:
  - **1 unità** durante la fase di definizione;
  - **1,5 – 6 unità** durante lo sviluppo;
  - **60 – 100 unità** durante la manutenzione dopo il rilascio!
- **Benefici a lungo termine (dopo il rilascio):**
  - *Aumento delle vendite* (Karat, 1994);
  - *Aumento della produttività dell'utente* (Karat, 1997);
  - *Riduzione dei costi di formazione/addestramento* (Dray e Karat, 1994);
  - *Diminuzione delle richieste di supporto e assistenza tecnica* (Reed, 1992).

> [!example] Usabilità Web (Studio Forrester Research / Pemberton, 2002)
> In uno studio condotto su circa 8.500 utenti sul perché scelgano un sito web rispetto a un concorrente che offre gli stessi servizi, l'**usabilità è risultata la seconda proprietà più importante in assoluto**:
> 1. **Buon contenuto:** 75%
> 2. **Usabilità:** 66%
> 3. **Velocità di download:** 58%
> 4. **Freschezza del contenuto:** 54%
> *(Tutte le altre proprietà hanno ottenuto meno del 14%).*

---
## User Experience (UX) e User Experience Design (UXD)

> [!info] Definizione di User Experience (UX)
> - **Jesse Garrett:** *"La User Experience comprende tutti gli aspetti dell'interazione dell'utente finale con l'azienda, i suoi servizi e i suoi prodotti. Ogni prodotto usato da qualcuno ha una User Experience: giornali, bottiglie di ketchup, poltrone reclinabili, cardigan."*
> - **Don Norman (2004):** *"Non basta costruire prodotti che funzionino, che siano comprensibili e usabili, dobbiamo costruire anche gioia ed entusiasmo, piacere e divertimento e, sì, anche bellezza per la vita delle persone."*

La **User Experience** riguarda ciò che le persone provano relativamente a un prodotto: il piacere e la soddisfazione quando lo usano, lo guardano o lo toccano, dall'impressione generale fino agli effetti dei dettagli più piccoli (come la fluidità di rotazione di un selettore o il suono di un clic). I designer parlano di **UXD (*User Experience Design*)**, aggiungendo la "D" per incoraggiare un *Design Thinking* concentrato sulla qualità dell'esperienza dell'utente anziché sul solo insieme di metodi tecnici.

### Qualità dell'esperienza e "Progettare *per* l'esperienza"
Un'esperienza di qualità può assumere diverse forme:
- **Esperienza veloce:** come scattare una foto istantanea per catturare il momento perfetto.
- **Esperienza ludica:** come interagire con un giocattolo interattivo, dove il divertimento guida l'azione.
- **Esperienza integrata:** come la visita a un museo, dove ogni elemento contribuisce a un'esperienza completa e coinvolgente.

> [!warning] Non si può progettare un'esperienza, ma solo progettare *per* un'esperienza
> I designer non possono progettare direttamente un'esperienza soggettiva o sensoriale, ma possono **creare le caratteristiche progettuali che la evocano** (*designing for an experience*). Ad esempio, progettare l'involucro di uno smartphone affinché sia liscio, quasi setoso e comodo nel palmo della mano non "crea" meccanicamente l'emozione, ma predispone le condizioni fisiche per generare un'esperienza sensoriale ricca e soddisfacente.

> [!example] Il Fenomeno iPod e l'Apple Store
> - **Il successo dell'iPod:** lanciato nei primi anni 2000, l'iPod ha dimostrato che un Interaction Design di successo nasce da una UX di altissima qualità, basata su 4 fattori chiave: **design slanciato ed elegante**, **semplicità d'uso** (interfaccia intuitiva), **varietà di colori** (personalizzazione ed espressione) e **branding memorabile** (nomi come *iTunes* e *iPod*).
> - **L'Apple Store (esperienza fisica):** lo stesso principio è stato applicato ai negozi fisici Apple, progettati per incoraggiare l'interazione diretta, attirando le persone e guidandole nell'esplorazione, scoperta e prova libera dei dispositivi.

### Aspetti fondamentali e Modelli della UX
La UX si fonda su **5 aspetti chiave**: **Usabilità** (facilità d'uso e apprendimento), **Funzionalità** (capacità di svolgere le attività richieste), **Estetica** (appeal visivo), **Contenuti** (qualità e rilevanza delle informazioni) e **Fascino Emotivo** (connessione emotiva con l'utente).

In letteratura esistono due modelli principali per descrivere l'esperienza utente:
1. **Modello di Hassenzahl:** distingue tra:
   - **Aspetti Pragmatici:** quanto è semplice, pratico e ovvio per l'utente raggiungere i propri obiettivi funzionali.
   - **Aspetti Edonici:** quanto è evocativa, stimolante e piacevole l'interazione con l'oggetto.
2. **Technology as Experience (McCarthy e Wright):** spiega l'esperienza dell'utente in termini di percezione, aspettative e senso che la persona attribuisce alla propria interazione con la tecnologia, unendo filoni **sensoriali, cerebrali ed emotivi**.

### Obiettivi di Usabilità vs Obiettivi della User Experience
1. **I 6 Obiettivi di Usabilità** (ottimizzano l'interazione per permettere di portare a termine i compiti):
   - **Efficacia (*Effectiveness*):** il prodotto fa esattamente ciò che si presume debba fare.
   - **Efficienza (*Efficiency*):** il modo in cui il prodotto sostiene gli utenti nello svolgimento rapido delle attività una volta appreso (es. il pulsante **"Acquista ora con 1-Click" di Amazon**).
   - **Sicurezza (*Safety*):** proteggere l'utente da condizioni pericolose e situazioni indesiderate attraverso tre strategie: **prevenire errori gravi** (evitare l'attivazione involontaria di tasti critici), **fornire vie di ritorno** (funzioni di *Undo* / Annulla) e **finestre di conferma** (per valutare le azioni prima di eseguirle).
   - **Utilità (*Utility*):** fornire il giusto set di funzionalità per lo scopo (es. strumenti di calcolo potenti in un software di contabilità).
   - **Apprendibilità (*Learnability*):** permettere di iniziare subito e diventare competenti senza fatica.
   - **Memorabilità (*Memorability*):** permettere di ricordare o ricostruire rapidamente come svolgere le operazioni anche dopo mesi di inutilizzo.
2. **Gli Obiettivi della User Experience:**
   - **Aspetti desiderabili:** godibile, motivante, provocante, coinvolgente, sfidante, sorprendente, piacevole, aumenta la socievolezza, gratificante, eccitante, supporta la creatività, emotivamente appagante.
   - **Aspetti non desiderabili:** noioso, spiacevole, frustrante, tratta con sufficienza, fa sentire in colpa, fa sentire stupidi, irritante, stucchevole, infantile, fa solo scena.

### Micro-interazioni e Manuali d'uso
- **Micro-interazioni (Dan Saffer):** sono i piccoli momenti di interazione quotidiana che, pur sembrando secondari, hanno un impatto enorme sulla UX complessiva. Includono:
  - *Controlli fisici:* il piacere di ruotare una manopola con il perfetto livello di resistenza e fluidità;
  - *Gesti touch:* far scorrere il dito dal basso dello schermo per far comparire un menu;
  - *Feedback audio:* il suono soddisfacente del cestino quando viene svuotato sullo schermo.
- **Perché i manuali d'uso non vengono letti:** gli utenti non leggono **mai** i manuali prima di usare un prodotto (nessuno legge il manuale dello smartphone prima di fare la prima telefonata), ma vi ricorrono solo quando hanno già un problema specifico. I motivi principali sono: mancanza di tempo (*"me la cavo lo stesso"*), difficoltà a trovare l'informazione che serve, assenza del manuale a portata di mano nel momento del bisogno o linguaggio incomprensibile.
  - **Regola di Donald Norman sul cattivo design:** *"Tutte le volte che trovo indicazioni su come usare qualcosa, si tratta di un oggetto progettato male."* Occorre quindi progettare i sistemi in modo da poter fare a meno dei manuali, almeno nelle fasi iniziali.

---
## Il Modello di Interazione di Donald Norman
I **modelli di interazione** aiutano a comprendere cosa accade nel dialogo tra utente e sistema, analizzando ciò che l'utente desidera (nel proprio *dominio applicativo*, es. la gestione di un ospedale) e ciò che il sistema fa, così da identificare le cause delle difficoltà d'uso.

### I 7 stadi dell'azione di Norman
Donald Norman descrive l'interazione umana con qualsiasi oggetto attraverso un **ciclo di feedback** articolato in **3 macro-fasi** e **7 stadi**:

1. **SCOPO:**
   - **1. Formare lo scopo:** *Che scopo voglio raggiungere?* (es. *"Desidero aprire il getto d'acqua calda per fare la doccia"*).
2. **ESECUZIONE (Azione sul mondo):**
   - **2. Formare l'intenzione:** *Che cosa intendo fare per raggiungere lo scopo?* (es. *"Intendo operare sul rubinetto"*).
   - **3. Specificare un'azione:** *Quali azioni specifiche devo compiere per farlo?* (es. *"Ruoto con la mano destra verso sinistra fino in fondo"*).
   - **4. Eseguire l'azione:** *Lo faccio materialmente.*
3. **VALUTAZIONE (Interpretazione del mondo):**
   - **5. Percepire lo stato del mondo:** *Come è cambiato il mondo dopo la mia azione?* (es. *"Sento che il rubinetto non ruota più, vedo il flusso d'acqua e sento che è calda"*).
   - **6. Interpretare lo stato del mondo:** *Che cosa significa ciò che percepisco?* (es. *"Comprendo che il rubinetto è arrivato a fine corsa e che l'acqua calda è conseguenza della mia azione"*).
   - **7. Valutare il risultato rispetto allo scopo:** *Ho raggiunto il mio scopo?* (es. *"Sì, ho raggiunto il mio scopo"*).

### I Due Golfi di Norman: Esecuzione e Valutazione
Norman utilizza questo modello per spiegare perché alcune interfacce mettono in difficoltà l'utente, individuando **due "golfi"** (ostacoli cognitivi da superare):

> [!info] Golfo dell'Esecuzione e Golfo della Valutazione
> 1. **Golfo dell'Esecuzione:** è la distanza tra le intenzioni dell'utente (la formulazione delle azioni per raggiungere l'obiettivo) e le azioni effettivamente permesse dal sistema. Più il golfo è piccolo, più l'interazione è immediata ed efficace.
> 2. **Golfo della Valutazione:** è la distanza (e lo sforzo cognitivo richiesto) tra la presentazione fisica dello stato del sistema e le aspettative dell'utente, ovvero la difficoltà nel percepire e interpretare lo stato del sistema per capire se lo scopo è stato raggiunto.

### Come progettare per la facilità d'uso: Affordance e Feedback
Per rendere un sistema facile da usare, il progettista deve ridurre al minimo l'ampiezza dei due golfi agendo su due leve fondamentali:
- **Per ridurre il Golfo dell'Esecuzione $\rightarrow$ _Affordance_ (invito all'uso):** progettare gli oggetti e i controlli in modo che le azioni possibili corrispondano in modo evidente e naturale alle intenzioni dell'utente, oltre a garantire un buon *mapping* (corrispondenza spaziale/logica tra comandi ed effetti, evitando casi ambigui come due pomelli identici sotto un ventilatore con lampadina in cui non si capisce quale accenda la luce e quale le pale).
- **Per ridurre il Golfo della Valutazione $\rightarrow$ _Feedback_ (retroazione):** fare in modo che il sistema risponda a ogni azione dell'utente rendendo il proprio stato fisico interpretabile in modo univoco, visibile e immediato.
