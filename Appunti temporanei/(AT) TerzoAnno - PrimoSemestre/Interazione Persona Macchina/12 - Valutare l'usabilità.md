Nei **test di usabilità** (tecnica *user-based* tipica anche della valutazione di progetto, vedi [[9 - Metodi di valutazione dell'usabilità]]), un campione rappresentativo di utenti utilizza il sistema, o un suo prototipo, in un ambiente controllato sotto l'osservazione di valutatori esperti, i quali raccolgono dati oggettivi e soggettivi sull'interazione per individuare le criticità e trarne le conclusioni progettuali.
## Tipologie di test di usabilità
A seconda di come vengono formulate le richieste sottoposte ai partecipanti, i test di usabilità si dividono in due tipologie principali:
- **Test di compito** (*task-based*): agli utenti viene chiesto di svolgere specifici compiti puntuali, scelti in modo da esercitare e mettere alla prova le funzioni principali del sistema.
- **Test di scenario**: agli utenti viene indicato un obiettivo complessivo e realistico da raggiungere, senza elencare esplicitamente la sequenza di compiti elementari necessari; spetta quindi all'utente impostare in autonomia la propria strategia d'azione.
### Esempio di test di compito
Su un sito di e-commerce alimentare viene chiesto all'utente di eseguire i seguenti compiti:
- **Task 1**: Registrarsi al sito.
- **Task 2**: Verificare se è accettato il pagamento con circuito Visa e qual è l'importo minimo di un ordine.
- **Task 3**: Verificare quali sono i tempi di consegna previsti.
- **Task 4**: Acquistare una confezione da 500 g di tonno sott'olio.
- **Task 5**: Cercare un prodotto specifico nel catalogo.
- **Task 6**: Verificare lo stato degli ordini effettuati.
- **Task 7**: Verificare se esistono offerte speciali sulla pasta.
### Esempio di test di scenario
Sullo stesso sito di e-commerce, anziché fornire una lista di azioni separate, viene proposto all'utente uno scenario d'uso aperto che ne stimola l'autonomia decisionale:

> Domani sera hai due amici a cena, ma non hai tempo di cucinare a lungo né di andare al mercato. Decidi quindi di fare la spesa online pagando con carta Visa: collegati al sito e ordina gli ingredienti per una cena veloce, poco costosa ma simpatica.
## Logistica e modalità di svolgimento
Una volta stabilita la tipologia di prova, occorre definire l'ambiente e l'assetto logistico in cui condurre le sessioni. Tradizionalmente esistono due configurazioni principali, che differiscono soprattutto per attrezzature e costi:

![[Pasted image 20261216153421.png]]

- **In laboratorio (costi alti)**: il test si svolge in strutture dedicate, dotate di cabina di regia separata da uno **specchio unidirezionale**, telecamere, microfoni e software di registrazione sincronizzata, così da osservare l'utente nel massimo controllo ambientale senza farlo sentire invaso.
- **Informale (costi bassi)**: il test viene allestito in una normale stanza o in un ufficio con strumentazione essenziale, riducendo drasticamente i costi pur mantenendo un'elevata capacità di far emergere i problemi principali.
### Organizzazione informale
Quando non si dispone di un laboratorio attrezzato con specchio unidirezionale, la sessione informale viene organizzata disponendo tre figure attorno a uno stesso tavolo, ciascuna con un ruolo ben preciso:

![[Pasted image 20261216163213.png]]

- **Utente**: siede davanti al **sistema in prova** e ha accanto il foglio con le **istruzioni** (i task). Durante l'esecuzione applica la tecnica del *think aloud*.
- **Osservatore**: siede accanto all'utente in posizione leggermente defilata (la freccia tratteggiata indica che ne segue con attenzione le azioni sullo schermo) e prende **appunti** sulle difficoltà, sulle esitazioni e sugli errori riscontrati, **senza mai intervenire**.
- **Facilitatore**: siede di lato e coordina l'intera sessione; accoglie il partecipante, spiega le regole iniziali (chiarendo che sotto esame è il sistema e non l'utente), consegna i compiti, sollecita l'utente a continuare a parlare ad alta voce se resta in silenzio e interviene solo in caso di blocco totale, evitando comunque di suggerire la soluzione.
### Thinking aloud
Proprio come evidenziato nello schema dell'organizzazione informale, uno degli strumenti qualitativi più efficaci durante l'osservazione è il protocollo del **thinking aloud** (*pensare ad alta voce*). Con questa tecnica si chiede all'utente di verbalizzare continuamente ciò che gli passa per la mente mentre interagisce con l'interfaccia, esplicitando in particolare:
- **che cosa sta cercando di fare** in quel momento;
- **che cosa vede**;
- **come pensa di dover proseguire** per raggiungere l'obiettivo;
- **quali dubbi, aspettative o difficoltà** sta provando.
### I test di usabilità oggi
Oggi i test di usabilità possono essere condotti sia **in presenza** sia **da remoto**, sfruttando strumenti digitali che hanno semplificato notevolmente la raccolta dei dati:
- **In presenza**: basta un comune computer portatile per registrare simultaneamente schermo, volto (tramite webcam) e voce del partecipante. Al posto dei vecchi prototipi cartacei si testano direttamente prototipi interattivi ad alta fedeltà realizzati con strumenti come **Figma**, affiancando laddove necessario anche dispositivi di *eye tracking* per tracciare i movimenti dello sguardo.
- **Da remoto moderato**: la sessione avviene in videochiamata con condivisione dello schermo, mantenendo la guida del facilitatore e l'applicazione del *thinking aloud*. Questa modalità abbatte le barriere geografiche e rende molto più agevole coinvolgere utenti lontani oppure **persone con disabilità**, che possono partecipare dal proprio ambiente abituale utilizzando le proprie tecnologie assistive.
- **Da remoto non moderato**: ci si affida a piattaforme online dedicate che propongono automaticamente i compiti e registrano le sessioni in autonomia. Questo approccio consente di raggiungere un bacino vastissimo di partecipanti in pochissimo tempo, ma comporta un limite importante: non essendoci un facilitatore collegato in diretta, nessuno può intervenire per approfondire un comportamento inatteso o chiedere all'utente *"a cosa stai pensando?"*.

>[!IMPORTANT] Consenso informato
>In qualunque modalità si svolga il test (in presenza o da remoto), prima di iniziare è obbligatorio sottoporre al partecipante un **consenso informato scritto**: l'utente ha il diritto di sapere in anticipo **che cosa verrà registrato, per quale scopo** e come saranno trattati i dati raccolti, oltre ad avere la piena libertà di **interrompere la sessione in qualsiasi momento**.
## Organizzazione e preparazione del test
Per condurre una valutazione rigorosa, un test di usabilità non si improvvisa ma segue un processo strutturato in quattro fasi principali, illustrato nello schema seguente:

![[Pasted image 20261216163811.png]]

1. **Pianificazione** (avviata già a inizio progetto): stabilisce la strategia complessiva e produce il **Piano di test**.
2. **Preparazione**: a partire dal piano di test e dai **requisiti** del sistema, porta alla predisposizione di tutti i **materiali** operativi (modulo per le informazioni anagrafiche e il consenso, descrizione di compiti o scenari, griglie per la raccolta di annotazioni e misure, questionario per l'intervista finale e configurazione della stazione di test).
3. **Esecuzione**: coinvolge direttamente gli **utenti** campione e genera i **dati raccolti** (appunti, misure quantitative, registrazioni audio/video e interviste finali), potendo attivare cicli di **iterazione** con la fase di preparazione per affinare prove o prototipi.
4. **Analisi e proposte**: rielabora tutte le evidenze emerse e le sintetizza nel **Rapporto di valutazione**, corredato dalle proposte di miglioramento dell'interfaccia.

Entrando nel merito della **preparazione del test**, prima di avviare le sessioni i valutatori devono quindi definire con precisione sei elementi:
- gli **obiettivi** specifici della valutazione;
- le **misure** (metriche) da raccogliere;
- la **tipologia di test** più adatta (di compito o di scenario, in presenza o da remoto);
- il **profilo e il numero di utenti** da campionare;
- il **reclutamento** effettivo degli utenti campione;
- la **preparazione dei materiali** e dell'ambiente di prova.

Il numero di partecipanti da coinvolgere e la durata delle singole sessioni non sono fissi in assoluto, ma dipendono dagli **obiettivi del test** e dalla **complessità del sistema** da valutare:

![[Pasted image 20261216164015.png]]
## Quanti utenti servono? La regola dei 5 utenti di Nielsen
Per giustificare l'impiego di campioni ridotti durante lo sviluppo iterativo, **Jakob Nielsen** (sulla base del modello matematico formulato insieme a Landauer) ha studiato l'andamento della percentuale di problemi di usabilità scoperti al crescere del numero di utenti coinvolti nel test:

![[Pasted image 20261216164049.png]]

Il grafico mette in relazione il **numero di utenti campione** (asse orizzontale) con la **percentuale di problemi di usabilità trovati** (asse verticale), evidenziando una curva a rendimenti decrescenti analoga a quella vista per le ispezioni euristiche:
- **Un singolo utente non basta**: il primo partecipante fa emergere circa un terzo dei problemi di usabilità, poiché ogni persona interagisce in modo differente e può imbattersi in ostacoli diversi.
- **La soglia ottimale dei 5 utenti (~85%)**: nei primi passaggi la curva sale molto rapidamente e, testando il sistema con **5 utenti campione**, si arriva in media a scoprire circa l'**85% dei problemi di usabilità**.
- **Rendimenti decrescenti oltre i 5 utenti**: superato il quinto partecipante la curva si appiattisce progressivamente; arrivare a 12 o 15 utenti sulla **stessa versione** del sistema aumenta costi e tempi senza portare a molte scoperte nuove, poiché si finisce per riosservare più volte gli stessi difetti.

>[!NOTE] Il principio iterativo di Nielsen
>*"Dopo il quinto utente, sprecherete il vostro tempo osservando più volte gli stessi risultati, senza imparare molto di nuovo. Dopo avere osservato 5 utenti, eliminate i problemi individuati e provate di nuovo con 5 utenti."*

Conviene quindi distribuire il budget su **più cicli brevi da 5 utenti ciascuno**, correggendo l'interfaccia tra un ciclo e il successivo, anziché concentrare tutti gli utenti in un unico grande test finale.
### L'effetto di mascheramento
Un ulteriore motivo che rende indispensabile procedere per iterazioni successive è il cosiddetto **effetto di mascheramento**:

![[Pasted image 20261216164225.png]]

Come illustra lo schema, nell'**iterazione $n$** la presenza di problemi di usabilità gravi e macroscopici (le grandi macchie scure) blocca o rallenta gli utenti fin dai primi passaggi, **impedendo di vedere altri difetti** situati più avanti nel flusso di interazione o più sottili. Solo dopo aver eliminato quei blocchi principali e aver sottoposto la versione corretta a un nuovo test (**iterazione $n+1$**), gli utenti riescono a esplorare in profondità il sistema, portando alla luce le criticità secondarie che in precedenza rimanevano mascherate.
### La regola dei 5 utenti oggi
Alla luce della pratica moderna e delle indicazioni aggiornate del **Nielsen Norman Group**, la regola dei 5 utenti va interpretata con equilibrio a seconda del contesto:
- **Quando vale ancora**: resta pienamente efficace nei **test qualitativi e iterativi**, il cui scopo è individuare rapidamente i problemi principali dell'interfaccia, correggerli e ritestare il prototipo in cicli ravvicinati su un gruppo omogeneo di utenti.
- **Quando non basta**:
  - se il sistema è destinato a **più gruppi o categorie distinte di utenti** (con ruoli, competenze o comportamenti molto diversi), non bastano 5 persone in totale ma occorre testare separatamente ciascun gruppo;
  - nei **test quantitativi**, quando l'obiettivo è misurare e confrontare metriche con affidabilità statistica (come tempi di esecuzione o tassi di successo), servono campioni molto più ampi, nell'ordine di circa **40 utenti** secondo il *Nielsen Norman Group*;
  - in sistemi particolarmente ampi o articolati, inoltre, **con soli 5 utenti si può trovare anche molto meno dell'85% dei problemi**, rendendo necessario prevedere più cicli iterativi o campioni più numerosi.
## Il caso Sonos (2024–2025)
Le conseguenze concrete di una valutazione inadeguata prima del rilascio sono ben esemplificate dal recente **caso Sonos**:
- **Il lancio del 2024**: Sonos, noto produttore di altoparlanti e sistemi audio per la casa, rilascia una nuova app mobile completamente riprogettata per sostituire in blocco quella precedente.
- **Le criticità emerse**: subito dopo l'aggiornamento, gli utenti segnalano la **mancanza o il peggioramento di funzioni quotidiane** essenziali e gravi **problemi di accessibilità** per chi utilizza uno *screen reader*.
- **L'epilogo**: il CEO è costretto a scusarsi pubblicamente e ad annunciare aggiornamenti correttivi ogni due settimane per ripristinare gradualmente l'usabilità del prodotto; ciononostante, nel **gennaio 2025** il CEO lascia l'incarico e la vicenda dell'app viene indicata come la causa principale delle dimissioni.

(Io sonos, tu seis, egli ses, che minchiata ahahah)

Dal punto di vista dell'ingegneria dell'usabilità, questo episodio lascia **tre insegnamenti fondamentali**:
1. **Testare anche con gli utenti esistenti**, abituati ai flussi e alle funzioni consolidate del prodotto, e non soltanto con nuovi utenti.
2. **Verificare la parità funzionale** prima di sostituire un sistema già in uso e **includere sempre nel campione persone con disabilità** (come gli utilizzatori di *screen reader*).
3. **Rilasciare in modo graduale per iterazioni e versioni beta**, evitando di distribuire un rifacimento completo tutto insieme senza una validazione progressiva sul campo.
## Misure per la valutazione dell'usabilità
Per valutare in modo concreto la qualità di un sistema i test di usabilità prendono in considerazione tre misure fondamentali, direttamente collegate alle tre dimensioni dello standard **ISO 9241-11** (efficacia, efficienza e soddisfazione):
- **Tasso di successo** (*success rate*, misura dell'**efficacia**): la percentuale di compiti portati a termine correttamente dagli utenti.
- **Tempo di completamento** (misura dell'**efficienza**): il tempo impiegato dagli utenti per eseguire ciascun compito.
- **Soddisfazione dell'utente** (misura della **soddisfazione**): il giudizio soggettivo di comfort e gradimento espresso dai partecipanti, rilevato tipicamente tramite questionari post-test e interviste finali.
### Esempio di calcolo del tasso di successo
![[Pasted image 20261216165931.png]]

L'immagine mostra un esempio pratico di matrice dei risultati ottenuta sottoponendo **$6$ compiti** (**Compito 1 – Compito 6**, sulle colonne) a un campione di **$4$ partecipanti** (**Utente 1 – Utente 4**, sulle righe), per un totale complessivo di $4 \times 6 = \mathbf{24\text{ prove}}$.

Per non limitarsi a una valutazione rigidamente binaria (riuscito/fallito), l'esito di ogni singola prova viene classificato secondo tre livelli (proposti da Nielsen), a ciascuno dei quali è associato un punteggio:
- **`S` – Successo** (peso $= 1$): l'utente completa il compito correttamente e in autonomia.
- **`P` – Successo parziale** (peso $= 0{,}5$): l'utente porta a termine solo una parte del compito oppure raggiunge l'obiettivo con difficoltà significative o imprecisioni, ricevendo quindi metà punteggio.
- **`F` – Fallimento** (peso $= 0$): l'utente non riesce a completare il compito, commette un errore bloccante o abbandona la prova.

Contando le occorrenze all'interno della tabella si ottengono:
- **$9$ successi pieni (`S`)**: $2$ per l'Utente 1 (compiti 3, 6), $0$ per l'Utente 2, $4$ per l'Utente 3 (compiti 1, 3, 4, 6) e $3$ per l'Utente 4 (compiti 1, 3, 6);
- **$4$ successi parziali (`P`)**: $0$ per l'Utente 1, $2$ per l'Utente 2 (compiti 3, 5), $1$ per l'Utente 3 (compito 5) e $1$ per l'Utente 4 (compito 5);
- **$11$ fallimenti (`F`)**: le restanti prove, che contribuiscono con valore nullo al numeratore.

Applicando la formula del **tasso di successo** (somma dei successi pieni più i successi parziali pesati a $0{,}5$, divisa per il numero totale di prove eseguite):

$$\text{Tasso di successo} = \frac{\text{successi} + (\text{successi parziali} \times 0{,}5)}{\text{numero prove}} = \frac{9 + (4 \times 0{,}5)}{24} = \frac{9 + 2}{24} = \frac{11}{24} \approx 45{,}8\% \approx \mathbf{46\%}$$

Oltre a fornire un indice sintetico dell'efficacia complessiva (**46%**, un valore piuttosto basso che indica come il sistema non sia ancora maturo per il rilascio), la tabella permette un'immediata **lettura diagnostica**:
- **Analisi per colonne (criticità dei compiti)**: il **Compito 2** registra un fallimento totale (`F` per tutti e 4 gli utenti) e segnala un grave difetto progettuale da correggere con priorità assoluta; anche il **Compito 4** ($3$ fallimenti su $4$) e il **Compito 5** (nessun successo pieno, $3$ successi parziali e $1$ fallimento) evidenziano ostacoli rilevanti nel flusso d'uso, mentre i **Compiti 3 e 6** risultano i più intuitivi.
- **Analisi per righe (differenze tra utenti)**: permette di osservare la variabilità individuale del campione, passando dall'**Utente 2** (che non riesce a completare pienamente nessun compito) all'**Utente 3** (che ottiene $4$ successi pieni, $1$ parziale e un solo fallimento).
## Preparazione dei materiali e dell'ambiente di prova
Una volta definiti gli obiettivi, il campione di utenti e le metriche da raccogliere, l'ultimo passo prima di avviare le sessioni consiste nell'allestire una postazione priva di disturbi e predisporre i materiali operativi del test, calibrando l'organizzazione in base allo scopo della valutazione.

>[!NOTE] Test formativi e test sommativi
>In funzione degli obiettivi, i test di usabilità si dividono in due categorie principali:
>- **Test formativi** (*formative*): svolti durante il ciclo iterativo di sviluppo su bozze o prototipi (spesso con pochi utenti e in modo rapido, secondo la *discount usability*) per "dare forma" al prodotto individuando subito i difetti da correggere.
>- **Test sommativi** (*summative*): svolti a fine sviluppo o su un sistema già completo (con un'organizzazione più strutturata e 10/15 o più utenti) per valutare nel complesso pregi e difetti del prodotto o confrontarlo con sistemi concorrenti.

Per lo svolgimento ordinato delle prove occorre preparare quattro materiali fondamentali:
- **Scheda utente**: un modulo per raccogliere il profilo, il livello di esperienza e l'ecosistema tecnologico di ciascun partecipante. Per interpretare bene i risultati conviene inquadrare ogni utente lungo **due dimensioni indipendenti**: la **conoscenza del dominio applicativo** (ad esempio l'abitudine a viaggiare in aereo) e la **familiarità con la tecnologia** (ad esempio l'esperienza con gli acquisti online). Nel reclutamento vanno inoltre evitati due errori tipici: prendere persone a caso solo per "fare numero" (servono potenziali utenti realmente interessati alle funzioni del sistema) e usare membri del team di progetto, che conoscono troppo bene il prodotto per fornire prove attendibili.
- **Descrizione scritta dei compiti o degli scenari**: le istruzioni vanno **sempre fornite per iscritto** in modo chiaro e conciso, così che tutti gli utenti si trovino nelle medesime condizioni senza essere influenzati da spiegazioni a voce diverse di volta in volta. Nella formulazione dei compiti bisogna inoltre indicare **solo il problema da risolvere**, evitando di suggerire implicitamente i passaggi da compiere (dire *"Registrati con la tua email, entra nella sezione acquisti e apri i prodotti in scatola"* nasconderebbe infatti le reali difficoltà di navigazione).
- **Modulo di raccolta delle osservazioni e delle misure**: una scheda ad uso dell'osservatore, predisposta per ogni utente e compito (spesso affiancata da stampe delle schermate su cui annotare al volo i problemi). L'osservatore dovrebbe aver già eseguito personalmente i compiti prima del test per conoscere bene il sistema; i suoi appunti in tempo reale restano preziosi **anche quando la prova viene registrata**, perché rivedere un'ora di video richiede diverse ore di analisi e avere già segnato i momenti critici fa risparmiare molto tempo. Se si usano prototipi di carta o la tecnica del Mago di Oz (vedi [[5 - Prototipi]]), serve inoltre una persona dedicata esclusivamente a simulare le risposte del sistema.
- **Domande per l'intervista finale**: una traccia strutturata o un questionario ad uso dell'intervistatore per il colloquio di fine sessione.
### Scheda utente e consenso informato oggi
Oggi la **scheda utente** viene aggiornata per riflettere l'ecosistema digitale quotidiano dei partecipanti, limitandosi alle sole informazioni utili allo studio:
- *Quali dispositivi usi ogni giorno?*
- *Con quale frequenza usi applicazioni o servizi simili a quello in esame?*
- *Utilizzi tecnologie assistive* (come *screen reader*, ingranditori di schermo o comandi vocali)?
- *Fascia d'età* (preferita rispetto alla data di nascita puntuale).

Allo stesso tempo, nel modulo di **consenso informato** (in linea con il GDPR) bisogna specificare con chiarezza:
- **che cosa viene registrato** durante la prova (schermo, voce e volto);
- **per quale scopo** vengono raccolti i dati e **per quanto tempo** saranno conservati;
- **chi potrà visionare le registrazioni** (di norma solo il team di valutazione e di progetto, salvo una liberatoria esplicita per una diffusione più ampia);
- il **diritto di interrompere la sessione in qualsiasi momento**, senza alcuna conseguenza.

Vale sempre il principio di **minimizzazione dei dati**: non va richiesto alcun dato non necessario alla valutazione (per esempio nessun dato sanitario o sulla salute).
## Esecuzione del test
La fase di esecuzione vera e propria è condotta **singolarmente, un utente alla volta** e si divide in tre momenti:
1. **Briefing agli utenti**
2. **Conduzione del test**
3. **Intervista individuale (o focus group) finale**
### Briefing agli utenti
Prima di iniziare la prova è indispensabile mettere il partecipante a proprio agio per ridurre al massimo l'inevitabile **"stress da esame"**. Il facilitatore deve spiegare con chiarezza che **lo scopo del test è valutare il sistema, non l'utente in sé**: se si incontrano ostacoli o qualcosa non riesce, non è per incapacità di chi prova ma perché il sistema è progettato male.

Dopo aver ricordato che le registrazioni avvengono nel pieno rispetto della normativa sulla privacy e aver concesso, se opportuno, un breve momento iniziale di familiarizzazione col sistema, viene consegnato all'utente il foglio con la descrizione scritta dei compiti o degli scenari.
### Conduzione del test e ruolo del facilitatore
Durante lo svolgimento dei compiti gli osservatori restano in silenzio e **solo il facilitatore è autorizzato a parlare con l'utente**, limitando i propri interventi allo stretto indispensabile per non alterarne il comportamento.

Nei test basati sul protocollo *thinking aloud*, il facilitatore deve guidare e rassicurare il partecipante usando solo frasi neutre che lo incoraggino a continuare a pensare ad alta voce, come:
- *"A cosa stai pensando?"*
- *"Non scoraggiarti, tenta ancora"*

Bisogna invece evitare domande dirette sugli elementi dell'interfaccia o sulle azioni appena compiute, come:
- *"A cosa serve quel bottone?"*
- *"Perché hai cliccato lì?"*

Domande di questo tipo creano infatti un'**interferenza cognitiva** sul *thinking aloud*: interrompono il ragionamento spontaneo dell'utente, lo costringono a giustificarsi o gli suggeriscono involontariamente dove guardare. Il facilitatore non deve mai suggerire la soluzione e interviene per interrompere un singolo compito (passando al successivo) solo quando l'utente si trova davanti a un blocco che non riesce in alcun modo a superare.
### Intervista o focus group finale
Al termine della prova pratica si svolge una breve **intervista individuale** con ogni partecipante, oppure un **focus group** finale riunendo il gruppo di utenti, per discutere insieme i **punti di forza e di debolezza** dell'applicazione, gli aspetti da migliorare e ciò che è stato maggiormente gradito. Per condurre questa fase in modo ordinato è molto utile appoggiarsi al **questionario ad uso dell'intervistatore** preparato in anticipo.

Queste interviste forniscono indicazioni preziose sulla soddisfazione soggettiva, ma **non devono mai sostituire l'analisi diretta della prova d'uso**: gli utenti tendono infatti a esprimere impressioni generiche (talvolta persino positive dopo aver incontrato evidenti difficoltà) e raramente sono in grado di individuare con precisione la causa progettuale dei problemi vissuti.
## Analisi dei risultati e rapporto di valutazione
Concluse le sessioni, il team di valutazione esamina a freddo i dati raccolti, gli appunti degli osservatori e le registrazioni audio/video sincronizzate, in cui ogni esitazione, espressione del volto o commento rappresenta un indizio utile per ricostruire l'origine delle difficoltà. In questa fase vanno evitati due errori tipici dei valutatori inesperti: limitarsi a riportare i giudizi espressi dagli utenti nelle interviste finali (trascurando i comportamenti reali osservati durante i compiti) oppure fermarsi a poche criticità macroscopiche senza elencare in modo analitico tutti i problemi emersi, grandi e piccoli.

Per ogni problema individuato si valuta la **gravità** (tenendo conto di quante volte si è presentato, dell'esperienza degli utenti coinvolti e del fatto che abbia impedito del tutto il completamento del compito o sia stato aggirato tramite un percorso alternativo) e si definisce di conseguenza un elenco di **interventi migliorativi** ordinati per priorità:
- **Priorità 1 (interventi indispensabili e urgenti)**: risolvono problemi bloccanti senza i quali il sistema non può essere usato per gli scopi previsti;
- **Priorità 2 (interventi necessari)**: risolvono problemi gravi che però non impediscono l'uso del sistema grazie a percorsi alternativi;
- **Priorità 3 (interventi auspicati)**: risolvono difetti minori o poco frequenti, superabili dall'utente con difficoltà limitate.

Tutto questo lavoro confluisce nella stesura del **Rapporto di valutazione**, in cui i singoli problemi vengono numerati, descritti in modo tracciabile (spesso con l'aiuto di *screenshot*) e affiancati dalle raccomandazioni progettuali. Oltre ai risultati, il documento attesta anche la validità del metodo seguito, riportando obiettivi, profilo e rappresentatività del campione, compiti assegnati, tabella di sintesi delle misure, esiti delle interviste e allegati.
## Altre tecniche basate sull'utente
Oltre ai test di usabilità esistono altre tecniche *user-based* (vedi [[9 - Metodi di valutazione dell'usabilità]]) utili per raccogliere feedback o studiare aspetti specifici dell'interazione.
### Inchieste (Survey)
Le **inchieste** si dividono in **questionari online**, **focus group** e **interviste individuali**. Permettono di raccogliere opinioni, aspettative e giudizi anche su gruppi molto ampi di persone, ma **non possono sostituire i test di usabilità**: rilevano infatti ciò che gli utenti *dicono* o *ricordano* della propria esperienza, non il loro comportamento reale davanti all'interfaccia.
### Esperimenti di laboratorio statisticamente significativi
A volte i progettisti obiettano che un test di usabilità con pochi partecipanti non abbia validità statistica: in realtà lo scopo di un normale test di usabilità è pratico e progettuale (osservare reazioni oggettive davanti al sistema per scovare difetti e correggerli), non dimostrare una legge generale. Quando invece si vuole verificare formalmente una teoria o confrontare soluzioni isolando singole variabili si ricorre agli **esperimenti di laboratorio statisticamente significativi**.

Alcuni esempi classici sono gli studi su:
- la **leggibilità dei testi a schermo** (dimensione e tipo di font, combinazioni di colori, contrasto ottimale, ecc.);
- l'**efficacia dei banner pubblicitari** o di specifici layout sulle pagine web.

A differenza dei normali test di usabilità, questi esperimenti richiedono una **metodologia scientifica rigorosa** (definizione formale delle ipotesi, controllo delle variabili, scelta di un campione ampio e statisticamente rappresentativo e analisi statistica dei dati) che qui non trattiamo nel dettaglio.
#### Leggibilità oggi: il caso iOS 26 (2025)
Un caso recente legato proprio alla leggibilità si è verificato nel **2025**, quando **Apple ha presentato iOS 26** introducendo un nuovo linguaggio grafico basato su **trasparenze e sfocature**. Subito dopo le prime versioni di prova, utenti ed esperti di accessibilità hanno segnalato testi meno leggibili e un **contrasto insufficiente** in diverse schermate; Apple è quindi corsa ai ripari attenuando le trasparenze durante la fase beta e rimandando alle impostazioni di accessibilità del sistema.

Con il metodo sperimentale un problema di questo tipo si studia partendo dalla **formulazione di un'ipotesi** precisa (ad esempio ipotizzando che *una maggiore trasparenza dello sfondo porti a una lettura più lenta o a più errori*). Alla luce dell'ipotesi si seleziona un **campione variegato** che includa persone con e senza difficoltà visive e se ne misurano le prestazioni nelle diverse varianti dell'interfaccia, eseguendo infine un **confronto statistico** tra le condizioni per verificare se la differenza sia realmente significativa.
### Controllo delle risposte fisiologiche
Un'ulteriore tecnica consiste nel rilevare le reazioni fisiche e involontarie dell'utente mentre interagisce con il sistema, utilizzando apparecchiature dedicate. In particolare ci si concentra sul tracciamento dei **movimenti oculari** e sulla misurazione di parametri fisiologici legati allo sforzo mentale e alle **reazioni emotive**, come la **sudorazione**, l'**attività cardiaca**, l'attività cerebrale (studiata anche nelle ricerche sul **sonno**) e il **tono muscolare**.

Oggi l'analisi delle risposte fisiologiche si basa soprattutto su quattro elementi:
- **Eye tracking diffuso**: strumenti ormai accessibili per tracciare fissazioni, percorsi dello sguardo e mappe di calore;
- **Sensori indossabili**: dispositivi di uso comune come gli *smartwatch*, utili per monitorare battito cardiaco e indicatori di stress in modo poco invasivo;
- **EEG portatili**: dispositivi leggeri usati nella ricerca per stimare il **carico cognitivo** dell'utente durante l'interazione;
- **Uso con cautela (privacy e GDPR)**: i dati biometrici e fisiologici rientrano nelle **categorie particolari di dati previste dall'art. 9 del GDPR** e richiedono quindi **consenso esplicito**, raccolta dei **dati minimi indispensabili** e un'**interpretazione prudente** dei risultati.
## Classificazione dei problemi
A prescindere dalla tecnica di valutazione adottata, tutti i problemi di usabilità individuati devono essere classificati in base alla loro importanza e gravità:
- **Problema irrilevante**: imperfezione minima o puramente estetica che non ostacola l'uso del sistema.
- **Problema secondario**: difficoltà lieve o sporadica, superabile dall'utente con poco sforzo.
- **Problema rilevante**: ostacolo significativo che rallenta o complica sensibilmente l'interazione, pur senza impedirla del tutto.
- **Problema bloccante**: difetto critico che impedisce all'utente di portare a termine il compito e che **deve essere necessariamente risolto prima del rilascio del sistema**.

>[!IMPORTANT] Barriere di accessibilità = problemi bloccanti
>Un problema che impedisce a chi utilizza uno *screen reader* (o altre tecnologie assistive) di completare un acquisto **non è un problema secondario: è un problema bloccante**. Ad esempio, un pulsante *"Paga"* privo di etichetta accessibile oppure un testo essenziale con contrasto insufficiente bloccano del tutto l'utente e devono essere risolti obbligatoriamente prima del rilascio.
### Gravità e accessibilità
Dal **28 giugno 2025** è entrato in applicazione l'**European Accessibility Act (EAA)** (vedi [[10 - Accessibilità]]), la direttiva europea che estende gli obblighi di accessibilità ai servizi digitali del settore privato come **e-commerce, servizi bancari, biglietteria e trasporti** (prevedendo un periodo di transizione fino al **2030** per i servizi già attivi prima di quella data).