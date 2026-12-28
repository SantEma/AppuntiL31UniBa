Nel mondo dell'usabilità le indicazioni progettuali si distinguono lungo due dimensioni:
- **Generalità**: indica quanto un'indicazione sia ampia e applicabile quasi in ogni situazione (da bassa ad alta generalità).
- **Coercitività**: indica il grado di vincolo, cioè se le indicazioni sono seguite a discrezione del progettista (bassa coercitività) oppure se sono obbligatorie (alta coercitività).

Dall'incrocio di queste due dimensioni nascono quattro tipologie:
![[Pasted image 20261120152749.png]]
- **Principi**: enunciati generali basati su evidenze scientifiche certe (alta generalità, bassa coercitività).
- **Linee guida**: raccomandazioni particolari, più concrete e operative, spesso corredate da dimostrazioni ed esempi (bassa generalità, bassa coercitività).
- **Standard**: insieme di regole ufficiali da applicare nel progetto (alta generalità, alta coercitività).
- **Regole di progetto**: regole vincolanti definite per uno specifico sistema (bassa generalità, alta coercitività).

Tra gli standard ISO principali figurano **ISO 13407** (processi di progettazione centrata sull'uomo, poi confluito nella ISO 9241-210), **ISO 9241** (requisiti ergonomici per l'interazione uomo-sistema, suddivisa in numerose parti come la *Part 11* sull'usabilità e la *Part 110* sui principi del dialogo) e **ISO 14915** (ergonomia del software per interfacce multimediali). La **ISO 9241-110** è rivolta ad analisti dei requisiti, progettisti di strumenti e guide di stile, sviluppatori, valutatori e acquirenti.

## I sette principi del dialogo
Secondo la norma ISO 9241-110 esistono sette principi generali accompagnati da raccomandazioni pratiche per distinguere le **buone pratiche** dagli **errori da evitare**.

### Adeguatezza al compito
>[!NOTE] Secondo la definizione
>Un sistema è adeguato al compito quando supporta l'utente in modo efficace ed efficiente, permettendogli di concentrarsi sull'obiettivo e non sullo strumento.

Tra le raccomandazioni più importanti nell'adeguatezza al compito c'è l'**automatizzazione di tutto ciò che è possibile**, scegliendo quindi strumenti, dispositivi e formati di input adatti.

Per esempio, una buona pratica è mostrare subito in un'unica vista gli orari di partenza e arrivo dei treni con le informazioni sottostanti ordinate dalle più rilevanti alle più specifiche. Per un biglietto digitale è inoltre fondamentale non mostrare codici tecnici come `Code error`, poiché non spiegano nulla all'utente e appesantiscono la vista.
Infatti **troppi elementi a schermo che si sovrappongono** impediscono una visuale libera del contenuto principale, portando l'utente a confondersi o a chiudere l'app.
![[Pasted image 20261120154207.png]]
### Autodescrizione
**Un dialogo è autodescrittivo** quando l'utente riesce sempre a capire dove si trova nell'applicazione, cosa può fare e come muoversi. In questo modo si riducono il **golfo dell'esecuzione** e il **golfo della valutazione**.
Queste raccomandazioni comprendono le guide contestuali all'utente, i feedback di interazione e la descrizione chiara di input e formati attesi.
![[Pasted image 20261120155334.png]]
Un testo grigio piatto non comunica in modo altrettanto chiaro rispetto a un pulsante con bordi, riempimento e contrasto evidenti.

Da questo si evince che bisogna **evitare** scritte piatte che rendono poco riconoscibili le azioni cliccabili, specialmente sui dispositivi touch (dove manca il passaggio del cursore del mouse).
### Conformità alle aspettative dell'utente
Il dialogo rispetta le aspettative quando è coerente con il contesto, usa un linguaggio familiare e segue le convenzioni culturali e d'uso consolidatesi nel tempo.

Nelle interfacce in lingue *right-to-left* (come arabo o ebraico), il layout deve rispecchiare correttamente il verso di lettura culturale.
Gli elementi vanno inoltre posizionati in punti ben precisi e prevedibili; prendiamo ad esempio un sito di e-commerce:
- logo in alto a sinistra per tornare alla home
- ricerca in alto
- account e carrello in alto a destra
- informazioni legali e contatti nel footer

Il menu deve essere chiaro sin da subito: se il layout delle pagine cambia durante la navigazione o le voci non si trovano nelle posizioni attese, si rischia di **disorientare l'utente**.
Una buona pratica basata sui **design system** è condividere intestazione, menu, pulsanti, card, moduli e footer tra i siti della Pubblica Amministrazione (Comuni, scuole, enti), così da permettere ai cittadini di riutilizzare ciò che hanno già appreso.

È importante gestire a livello grafico anche **l'attesa dei caricamenti**, facendo capire all'utente che il sito o l'app sta lavorando per lui e non si è bloccato.
![[Pasted image 20261120162816.png]]
Sul piano temporale, risposte $\le 0{,}1\text{ s}$ appaiono immediate, tra $0{,}1\text{ s}$ e $1\text{ s}$ non spezzano la continuità del compito, fino a $10\text{ s}$ mantengono l'attenzione focalizzata, mentre oltre $10\text{ s}$ richiedono un chiaro indicatore di avanzamento (con stima o percentuale).

È altrettanto importante curare la **posizione** dei messaggi, collocando feedback e campi attivi vicino al punto di attenzione dell'utente per evitare che passino inosservati.
### Adeguatezza all'apprendimento
>[!NOTE] Secondo la definizione
>Un dialogo è adeguato all'apprendimento se supporta e guida l'utente nell'apprendimento del sistema.

![[Pasted image 20261120163847.png]]
Guardando l'esempio di *Wordle*, notiamo come le regole essenziali siano mostrate subito a schermo. Anche l'app della fotocamera segue questo meccanismo: relega nella modalità *Pro* le funzioni avanzate che l'utente base non userebbe, lasciando in primo piano solo *Video* e *Fotocamera*.

![[Pasted image 20261120164106.png]]
I **feedback intermedi** e l'**aiuto alla familiarizzazione** aiutano molto a capire subito come funziona il prodotto, guidando l'utente in un apprendimento graduale.
L'esempio sopra mostra infatti lo stato di avanzamento dei passaggi iniziali attraverso **piccoli traguardi** (la stessa logica usata nelle app di tracciamento di una spedizione per mostrare i vari step dell'ordine in arrivo).
### Controllabilità
>[!NOTE] Secondo la definizione
>Un dialogo è controllabile se l'utente è in grado di iniziare e tenere sotto controllo la direzione e i tempi dell'interazione fino al raggiungimento dell'obiettivo.

Un esempio concreto è il **punto di ripartenza controllato** nello streaming multimediale: la riproduzione riprende automaticamente da dove ci si era fermati, ma l'utente può comunque ricominciare o spostarsi in qualsiasi punto.
### Tolleranza verso gli errori
Permette di raggiungere il risultato desiderato nonostante errori di input, con poche o nulle azioni correttive, attraverso il controllo dei danni, la correzione e la gestione degli errori (con raccomandazioni quali prevenzione di azioni non lecite, spiegazione chiara, recupero, correzioni automatiche controllabili, convalida dei dati, minimo sforzo e richieste di conferma).
### Adeguatezza alla individualizzazione
>[!NOTE] Secondo la definizione
>Un dialogo è adeguato alla individualizzazione se l'utente può modificare l'interazione e la presentazione dell'informazione per adattarle alle proprie necessità e capacità individuali.

Seguono vari esempi per comprendere meglio questo principio:
- ***Rappresentazioni alternative***: passaggio tra vista a elenco e a griglia o tra tema chiaro e tema scuro senza alterare il contenuto.
- ***Vocabolario personalizzabile***: sostituzione rapida del testo/abbreviazioni sulla tastiera o nomi personalizzati per i dispositivi smart home riconosciuti dall'assistente vocale.
- ***Metodo d'interazione***: inserimento di una data a scelta tramite digitazione, calendario o dettatura vocale.
- ***Scorciatoie, accessibilità e centro di controllo***: personalizzazione delle scorciatoie da tastiera con controllo conflitti e ripristino; impostazioni di sistema per l'accessibilità (dimensione e grassetto del testo, riduzione movimento, pulsante mouse per mancini, contrasto); configurazione dei comandi rapidi nel centro di controllo dello smartphone con possibilità di tornare ai valori predefiniti.
![[Pasted image 20261120165241.png]]
## Le 10 euristiche di Nielsen
Ogni euristica di Nielsen può essere accostata ai sette principi del dialogo della ISO 9241, così da notare come approcci diversi convergano sugli stessi pilastri dell'usabilità:
1. **Visibilità dello stato del sistema**: informare costantemente l'utente di ciò che sta accadendo tramite feedback appropriati e tempestivi.
2. **Allineamento tra il mondo del sistema e quello dell'utente**: usare parole e concetti familiari all'utente, presentando le informazioni in un ordine naturale e logico.
3. **Design estetico e minimalista**: evitare informazioni irrilevanti o raramente necessarie che tolgono visibilità ai contenuti davvero importanti.
4. **Coerenza e standard**: parole, situazioni e azioni simili devono mantenere sempre lo stesso significato seguendo le convenzioni della piattaforma.
5. **Riconoscimento anziché memorizzazione**: oggetti, azioni e istruzioni d'uso devono essere visibili o facilmente recuperabili quando servono, riducendo il carico sulla memoria.
6. **Controllo e libertà da parte dell'utente**: offrire sempre "uscite di emergenza" evidenti per abbandonare uno stato indesiderato senza lunghe procedure, supportando *Undo* (annulla) e *Redo* (ripeti).
7. **Flessibilità ed efficienza d'uso**: permettere agli utenti esperti di velocizzare le operazioni frequenti (es. tramite scorciatoie), mantenendo il sistema semplice anche per i meno esperti.
8. **Aiutare l'utente a riconoscere, diagnosticare e rimediare agli errori**: i messaggi di errore vanno espressi in linguaggio semplice (senza codici), indicando il problema in modo preciso e suggerendo una soluzione.
9. **Prevenzione degli errori**: una progettazione accurata deve anzitutto prevenire il verificarsi stesso degli errori.
10. **Guida e documentazione**: anche se il sistema dovrebbe essere usabile senza manuale, eventuali informazioni di supporto devono essere facili da cercare e focalizzate sui compiti dell'utente.

Il confronto tra i due approcci mostra che la **ISO 9241-110** raggruppa le qualità del dialogo in sette macro-principi normativi articolati in raccomandazioni dettagliate, mentre le **euristiche di Nielsen** offrono una lista sintetica e molto operativa (usata soprattutto nelle ispezioni euristiche) che incrocia gli stessi aspetti da angolazioni leggermente diverse.

![[Pasted image 20261120170001.png]]
### Altri principi e linee guida
Altri **principi di usabilità** noti in letteratura sono:
- Le 8 regole d'oro di Shneiderman
- I principi di design di Norman
- I principi sull'usabilità funzionale nei requisiti di Juristo et al. (2007)

Altre **linee guida e design system** diffusi nella pratica sono:
- Material Design 3 di Google
- Human Interface Guidelines di Apple
- Fluent 2 di Microsoft
- Designers Italia per i servizi della Pubblica Amministrazione