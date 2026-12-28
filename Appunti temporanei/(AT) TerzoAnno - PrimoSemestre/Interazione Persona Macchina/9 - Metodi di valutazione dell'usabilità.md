I questionari permettono di raccogliere dati sia nella fase di valutazione sia per la raccolta di feedback, mentre le interviste sono un metodo per dialogare con l'utente e ottenere una sua valutazione diretta. La tecnica del focus group (intervista di gruppo) serve invece a discutere insieme a più utenti per confrontare opinioni e punti di vista sul sistema, mentre con l'osservazione (nei test d'uso) si guarda l'utente mentre interagisce col prototipo per comprendere, osservare e valutare quali problemi affronta e capire come migliorare il sistema per evitare quelle criticità.

Queste tecniche sono definite **tecniche user-based**: le proprietà dell'usabilità vengono valutate osservando come il sistema, o un prototipo del sistema, viene utilizzato da utenti reali (o da loro rappresentanti) che svolgono compiti veri.

Nelle **ispezioni**, invece, dei valutatori esperti esaminano l'interfaccia utente con lo scopo di trovare possibili problemi di usabilità e fornire giudizi basati sulla loro conoscenza ed esperienza.
## Ispezioni vs test di usabilità
![[Pasted image 20261124154134.png]]

L'ispezione euristica (usata ad esempio nella fase 3 del caso di studio) serve a controllare un sistema verificando se rispetta le **10 euristiche di Nielsen** (introdotte nel 1990), così da individuare eventuali criticità dell'interfaccia.

I test di usabilità sono invece tecniche *user-based* (fase 5 del caso di studio) che coinvolgono direttamente gli utenti reali e sfruttano la loro esperienza concreta per vedere se emergono problemi d'uso.

Come mostra l'immagine, i due metodi trovano in parte gli stessi difetti e in parte problemi diversi, ed entrambi possono segnalare anche dei **falsi problemi** (criticità teoriche che nella pratica non ostacolano davvero l'utente). Nel sistema restano comunque problemi che non vengono segnalati né dalle ispezioni né dai test di usabilità: non tutti i problemi sono prevenibili o individuabili perché cercarli tutti sarebbe troppo costoso e oneroso. Ci si concentra quindi sulle parti più delicate e dove i dubbi sono più visibili, correggendo eventuali difetti residui nelle versioni successive del prodotto.
## Stili di valutazione
La valutazione di un sistema può aver luogo in ambienti differenti:
- **Laboratori di usabilità**: dispongono di attrezzature dedicate non presenti negli ambienti di lavoro classici (come telecamere, microfoni e sistemi di registrazione). Nei laboratori il contesto viene controllato e manipolato per trovare più problemi possibili, anche a costo di simulare situazioni un po' artificiali o poco realistiche.
- **Ambiente di lavoro**: è il contesto reale in cui gli utenti utilizzeranno il sistema. Questi ambienti presentano spesso fattori di disturbo (come rumori o interruzioni) che rendono più difficile lo studio e l'osservazione, ma in compenso permettono di osservare il sistema mentre viene usato davvero dagli utenti.

La valutazione può essere effettuata da **esperti** oppure coinvolgendo **utenti reali** (o unendo i due approcci). La scelta del metodo di valutazione più adatto si basa su diversi fattori (classificazione di Dix):
- **Progetto vs Implementazione**: la fase in cui si valuta, cioè se si lavora ancora su bozze e prototipi iniziali oppure su un sistema già implementato.
- **Stile di valutazione**: in laboratorio (controllato) oppure sul campo (ambiente reale), con esperti o con utenti.
- **Livello di soggettività e tipo di misure**: quanto il metodo dipende dal giudizio dell'ispettore e se produce misure **qualitative** (opinioni, difficoltà) o **quantitative** (tempi di esecuzione, numero di errori).
- **Informazioni fornite, immediatezza e intrusività**: il livello di dettaglio dei risultati, la rapidità con cui si ottiene risposta e quanto l'osservazione interferisce col comportamento naturale dell'utente.
- **Risorse richieste**: tempo, budget, attrezzature, spazi, competenze dei valutatori e disponibilità degli utenti.

In base a questi aspetti, le tecniche di valutazione si dividono principalmente in **ispezioni** (con esperti) e **metodi user-based** (con utenti).
### Ispezioni
Le ispezioni sono uno stile di valutazione **economico**, ma risultano **soggettive** poiché basate sull'esperienza del singolo valutatore, e per questo sono difficili da standardizzare. Alcuni esempi sono il *cognitive walkthrough* e la valutazione euristica.
### Metodi user-based
I metodi user-based sono **molto affidabili**, ma richiedono grande precisione nella scelta del campione e per questo trovarne uno davvero valido e rappresentativo risulta difficoltoso. Sono anche dispendiosi e rendono complesso valutare l'esecuzione di task avanzate nelle fasi successive al **training degli utenti sul sistema** (cioè quando l'utente dovrebbe aver già imparato a usarlo con padronanza), specialmente per via della breve durata delle sessioni di test.

A loro volta i metodi user-based si dividono in 3 categorie:
#### Osservazione
I metodi basati sull'osservazione si dividono in due sottogruppi:
- **Osservazione diretta**: dei supervisori osservano gli utenti mentre svolgono le task loro assegnate (in laboratorio o nell'ambiente di lavoro), annotando difficoltà ed errori.
- **Thinking aloud**: mentre usa il sistema, il supervisore chiede all'utente di ragionare ad alta voce per esplicitare dubbi, aspettative e scelte.
#### Survey
Le tecniche di survey si dividono in 3 strumenti:
- **Interviste**: gli sperimentatori dialogano con gli utenti e trascrivono le loro esperienze e opinioni.
- **Questionari**: anche personale esterno al progetto può sottoporre questionari a chi ha usato il sistema per raccogliere risposte specifiche e confrontabili su determinate situazioni.
- **Focus group**: discussioni di gruppo moderate da un esperto di Human-Computer Interaction per far emergere punti di vista condivisi o contrastanti.
#### Sperimentali
Sono test controllati (spesso in laboratorio o tramite confronti come gli *A/B test*) in cui si verificano delle ipotesi precise manipolando alcune variabili (ad esempio due versioni di una schermata) e misurando in modo oggettivo e statistico le prestazioni degli utenti, come tempi di completamento e tasso di errore.
### Valutazioni basate sulle euristiche
Il sistema viene analizzato verificandone la conformità rispetto a principi generali ed empirici (spesso chiamati "regole d'oro"), per questo detti **euristiche**, ovvero buone pratiche generalmente accettate. Le euristiche possono essere più o meno dettagliate, ma in genere si preferisce usare pochi principi brevi e molto generali piuttosto che linee guida troppo lunghe e rigide.
#### Euristiche nelle app odierne
Le **10 euristiche di Nielsen**, viste nelle lezioni precedenti, restano tuttora valide anche nelle applicazioni odierne (cambiano gli esempi pratici rispetto alle interfacce del passato, ma i principi sono gli stessi):
1. **Visibilità dello stato**: tracciamento di un ordine o di una consegna in tempo reale.
2. **Corrispondenza col mondo reale**: portafoglio digitale disegnato con le carte simili a tessere fisiche.
3. **Libertà e controllo**: modificare o eliminare un messaggio appena inviato.
4. **Consistenza e standard**: gesti di navigazione coerenti con le linee guida di iOS e Android.
5. **Prevenzione degli errori**: il riepilogo dei dati prima di confermare un bonifico istantaneo.
6. **Riconoscere, non ricordare**: suggerimento delle ricerche recenti nelle mappe.
7. **Flessibilità ed efficienza**: scorciatoie da tastiera e *command palette* come `Ctrl+K`.
8. **Design minimalista**: mostrare solo ciò che serve (al contrario, banner dei cookie, pop-up delle newsletter e chat che coprono parzialmente il contenuto appena si apre una pagina sono un tipico esempio di violazione).
9. **Messaggi di errore**: avvisi chiari come *"Pagamento non riuscito"* accompagnati dalla causa del problema e da come risolverlo, senza codici tecnici.
10. **Guida e documentazione**: suggerimenti contestuali mostrati al primo utilizzo di una funzione invece di costringere a scaricare l'intero manuale.

![[Pasted image 20261202160550.png]]

Come già visto, le euristiche di Nielsen si possono mettere direttamente in relazione con i sette principi del dialogo dello standard **ISO 9241-110** (con l'*adeguatezza alla individualizzazione* specifica della norma ISO e il *design minimalista* specifico di Nielsen).
### Ma cos'è la valutazione euristica?
La valutazione euristica viene svolta da **esperti di usabilità** che ispezionano l'interfaccia schermata per schermata. Generalmente si conduce eseguendo **task rappresentativi** e confrontando l'interfaccia con una lista di euristiche di riferimento, come quelle di Nielsen. Dopodiché l'esperto controlla sia ciò che lo schermo presenta a livello grafico, sia come risponde il sistema all'interazione con i vari elementi: valuta quindi sia gli elementi **statici** sia la loro **dinamicità**.

Il termine *discount* ("scontato / economico") introdotto da Nielsen nel 1993 indica che è un metodo **veloce e poco costoso** rispetto ai test di laboratorio con utenti reali. Nonostante il costo ridotto, riesce a individuare una grande quantità di problemi, garantendo un **ottimo rapporto costi-benefici**.

![[Pasted image 20261202161723.png]]

Questo grafico riassume uno studio condotto da Nielsen nel 1993 assieme a Landauer, intitolato ***Persone diverse trovano problemi diversi***: ogni esperto nota alcuni difetti ma se ne lascia sfuggire altri, che verranno invece individuati da altri valutatori, e così via:
- L'asse $x$ rappresenta il numero di valutatori indipendenti che analizzano la stessa interfaccia.
- L'asse $y$ rappresenta la percentuale totale dei problemi scoperti.

Analizzando la funzione scopriamo che:
- **Circa 5 valutatori (il punto ottimale)**: la curva sale rapidamente e si arriva a scoprire intorno al **75%** dei problemi.
- **Da 10 a 15 valutatori**: la curva si appiattisce quasi del tutto; raddoppiare o triplicare gli esperti fa salire molto i costi ma porta a scoprire pochissimi errori nuovi (la maggior parte saranno doppioni già trovati dai primi 5).
### Caso Citibank
Per comprendere l'impatto concreto di una cattiva progettazione dell'interfaccia, si può analizzare il celebre incidente che ha coinvolto Citibank nell'agosto del 2020. La banca avrebbe dovuto accreditare ai creditori della società Revlon circa 7,8 milioni di dollari di soli interessi, ma per sbaglio finì per trasferire quasi 900 milioni di dollari, versando cioè l'intero capitale del prestito.

(le fortune tutte agli altri)
L'origine del problema risiedeva nel funzionamento del software utilizzato (Oracle Flexcube): per impedire il pagamento del capitale non bastava una singola opzione chiara, ma era necessario compilare più campi distinti, e l'operatore ne aveva impostato correttamente soltanto uno. La gravità della situazione è dimostrata dal fatto che nemmeno la procedura di controllo "a sei occhi", basata sulla verifica da parte di tre persone diverse, riuscì a individuare l'anomalia prima che il caso finisse in tribunale.

Analizzando l'accaduto con la logica di una tabella di ispezione euristica, il difetto si colloca nella **schermata di pagamento**, dove l'importo effettivo in uscita non risultava evidente perché dipendeva da più impostazioni separate e poco autoesplicative. I principi violati sono due: la **prevenzione degli errori** e la **visibilità dello stato del sistema**. Una possibile soluzione progettuale sarebbe stata mostrare un riepilogo esplicito della somma reale in uscita, accompagnato da una conferma rafforzata in presenza di importi fuori scala. Le prime ricostruzioni tendevano a liquidare l'episodio come un semplice "errore umano", mentre la valutazione di usabilità non cerca la colpa nella persona, ma indaga i difetti strutturali nel progetto dell'interfaccia.
### Grado di severità
Quando si conduce una valutazione euristica, bisogna ricordare che il giudizio di un singolo esperto resta pur sempre un'opinione individuale e va trattato come tale. Il vero punto di forza del metodo emerge quando si combinano le analisi di 3–5 valutatori in un unico elenco più ampio, eliminando i duplicati. Una volta uniti i risultati, a ciascun valutatore viene chiesto di assegnare un punteggio a ogni problema presente nella lista, valutando sia le criticità scoperte personalmente sia quelle segnalate dai colleghi.

Per questa operazione si adotta generalmente una **scala a 5 punti**, in cui il valore **0** indica che l'esperto non ritiene si tratti di un problema, mentre il valore **4** identifica una vera e propria "catastrofe di usabilità", lasciando ai punteggi intermedi i difetti di gravità minore (cosmetici, minori o maggiori). Calcolando la media dei voti ricevuti da ciascun problema si riesce a individuare quali sono le criticità più urgenti. Se tutti i valutatori concordano sul fatto che un difetto sia una catastrofe, quell'intervento andrà immediatamente in cima alla lista delle correzioni; gli errori classificati più in basso potranno invece essere risolti gradualmente.
### Limiti del metodo e procedura
Per quanto economica e rapida, la valutazione euristica presenta 3 inconvenienti:
- **Forte dipendenza dall'esperienza del valutatore**: chi conosce poco l'usabilità o il dominio applicativo rischia di trascurare problemi reali o segnalare falsi allarmi.
- **Genericità delle euristiche**: come detto prima, le formulazioni delle euristiche sono molto generali e lasciano ampio margine di interpretazione.
- **Terminologia poco rigorosa**: il metodo offre un supporto limitato nell'uso di un vocabolario preciso, con il rischio che le segnalazioni prodotte dagli ispettori risultino troppo vaghe e difficili da tradurre in modifiche concrete.

Per garantire risultati attendibili e ridurre la soggettività, la valutazione euristica segue una procedura organizzata in tre fasi distinte.

Nella **fase di progettazione** si costituisce innanzitutto il team di valutazione e si definiscono i compiti (task) specifici che ogni ispettore dovrà eseguire sul sistema. Si passa poi alla **fase di esecuzione**, nella quale ciascun membro del team svolge i compiti **in modo rigorosamente individuale**: lavorare separatamente permette di far emergere criticità diverse sul sistema o sul prototipo, che ogni ispettore annota nella propria tabella di valutazione. Infine, nella **fase di analisi dei problemi**, il team si riunisce per discutere e confrontare i difetti rilevati singolarmente. L'esito di questo confronto è la stesura di una tabella di valutazione finale, contenente l'elenco consolidato dei problemi unici di usabilità, ognuno corredato dal rispettivo **grado di severità**.
### Rivisitazione delle euristiche di Giorgio Brajnik
Proprio per ovviare al limite della genericità delle euristiche originali di Nielsen, Giorgio Brajnik ha proposto una versione rivista e leggermente annotata dei principi. L'idea alla base di questa revisione è affiancare a ogni euristica un insieme di **domande concrete e specifiche** che aiutino l'ispettore a condurre un'analisi più approfondita e meno dispersiva, ferma restando la necessità per il valutatore di integrare l'elenco con ulteriori domande pertinenti al contesto.
![[Pasted image 20261202163502.png]]
#### Esempio
![[Pasted image 20261202163531.png]]
Nell'esempio sopra, per verificare concretamente la **visibilità dello stato del sistema** su un sito web, Brajnik affianca al principio generale domande pratiche come *"Dove mi trovo?"*, *"La pagina ha un titolo informativo?"*, *"Dove posso andare?"* oppure *"Se la pagina è il risultato della compilazione di una form, è chiaro qual è stato l'esito?"*.